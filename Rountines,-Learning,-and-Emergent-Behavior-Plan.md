_Can we maintain a library of named routines?  They may be like what we're seeing today, or they may become more complex as the API/Senses/Actions expand.  If there is a library of higher level sequences we can use them to further build additional ones out of those.  Ex: basic commands [Sneak/Take/MoveTo/IfNoticed].  First Level: [Steal = "Sneak" to location but run away "if noticed", "take" item, "sneak" away or run away "if noticed"].  Second Level: [Collector = Explore rooms using a "Search" pattern, if an item is "found", attempt to "Steal".  Take item back "to home", "bury" it, and continue the "search".]. Let's keep a rating of success/failures for a routine so the most useful ones can get reused more.  We could even let the LLM run over time creating and tuning the new routines.  Hopefully some emergent higher level behaviors could develop._


Yes — and it fits your architecture really naturally if you treat “named routines” as macros that expand into TaskSpecs, plus a thin layer that tracks how well they work.

Here’s a solid v1 plan that won’t paint you into a corner.

⸻

Core idea
	•	A Routine is a named template that expands into a TaskSpec (usually a sequence spec).
	•	Routines can call other routines (composition).
	•	When a routine runs, you record outcomes (success/fail + optional reason) so you can rank and reuse what works.

This gives you:
	•	LLM-friendly authoring (it’s just specs)
	•	deterministic runtime (factory builds concrete tasks)
	•	space for emergent behavior later (routine evolution)

⸻

Data model

RoutineDefinition
	•	Id: "steal_v1"
	•	Version: int
	•	Description: short
	•	Inputs: a small schema (like targetKind, targetTag, useEventTarget, locationMode)
	•	Body: a TaskSpec (usually sequence, try, branch, timeout, etc.)
	•	Tags: "stealth", "loot", "collector"
	•	Preconditions: optional (eg “must have vision target”)
	•	CostEstimate: optional (rough “complexity”)

RoutineStats

Track per routine:
	•	Attempts
	•	Successes
	•	Failures
	•	EWMA_SuccessRate (smoothed)
	•	AvgDuration
	•	LastUsedTime
	•	CommonFailureReasons (top N)

You can compute a reuse score like:
score = ewmaSuccessRate * log(1+attempts) - penaltyForFailures - costEstimateWeight

⸻

Routine library structure

1) Static built-ins (handwritten)

Start with a few solid primitives/macros that you trust:
	•	steal_basic
	•	search_room_basic
	•	return_home
	•	bury_item

These serve as scaffolding and let you debug the system.

2) Dynamic routines (LLM-authored)

Stored as serialized JSON assets (or ScriptableObjects later).
	•	LLM proposes a new routine definition.
	•	You validate it (allowed TaskSpec names only, recursion limits, etc.).
	•	If accepted, it becomes available to agents.

3) Per-agent preferences

You can keep:
	•	a global library
	•	and per-agent “favorites” weighted by that agent’s personal outcomes.

⸻

Routine expansion (the important engine)

Add a special TaskSpec:
	•	routine_call with args:
	•	id: routine id
	•	args: dictionary of input parameters
	•	fallback: optional TaskSpec if routine missing/invalid

At expansion time:
	•	resolve routine by id
	•	substitute inputs (simple key/value substitution)
	•	return the expanded TaskSpec tree
	•	then TaskSpecFactory builds it into tasks

Rules:
	•	limit recursion depth (eg 4)
	•	limit expanded node count (eg 200 TaskSpecs)
	•	disallow unknown TaskSpec names

This keeps it safe and stable.

⸻

Outcome tracking

Where to measure success/failure:
	•	The cleanest place is AgentTaskExecutor:
	•	When the top-level TaskRequest finishes, record the result.
	•	For routines, you want the routine “root task” to report completion.
	•	Easiest: wrap expanded routine in Task_TagScope("routine:steal_basic")
	•	Executor logs task tree results with that tag.

If you don’t want to add tags yet:
	•	Give Task_Sequence an optional DebugName and pass routine id there.

Record:
	•	routine id
	•	status (Succeeded/Failed)
	•	duration
	•	optional failure reason (from TaskTickResult.FailureReason)
	•	context keys: sense type, target kind, distance bucket (helps analytics)

⸻

Your example routines in this system

Primitive building blocks (already close to what you have)
	•	Sneak → set_walk_mode("sneak")
	•	MoveTo → move_to_location/move_to_target/move_to_event
	•	IfNoticed → branch on a blackboard flag like vision.alerted == true
	•	Take → take_item (you’ll add later)
	•	RunAway → set_walk_mode("run") + move_to_location(safeSpot) or “move opposite target”

First-level routine: steal_basic

Pseudo-spec:
	•	sequence:
	•	set_walk_mode(sneak)
	•	move_to_target
	•	try( take_item, fail: run_away_if_noticed )
	•	move_away
	•	(sprinkle branch checks on “noticed”)

Second-level routine: collector

Pseudo-spec:
	•	repeat:
	•	routine_call(search_room_basic)
	•	branch(found_item):
	•	then: routine_call(steal_basic)
	•	else: continue
	•	routine_call(return_home)
	•	routine_call(bury_item)
	•	That “found_item” can be a blackboard flag set by your perception/reaction modules.

⸻

How “emergent” growth happens (later, but feasible)

Once you have:
	•	routines as data
	•	stats
	•	validation

You can let an LLM:
	1.	observe failure patterns (eg “steal fails when target speed high”)
	2.	propose a variant routine:
	•	add wait, add face_target, add timeout, add “retreat then re-approach”
	3.	deploy as steal_v2
	4.	A/B test:
	•	pick between steal_v1 and steal_v2 using reuse score + exploration rate (ε-greedy)
	5.	keep the winner

This becomes a lightweight evolutionary loop.

⸻

Minimal v1 build list (so you can ship incrementally)
	1.	RoutineLibrary (dictionary id → definition + stats)
	2.	routine_call TaskSpec + RoutineExpander (with recursion limits)
	3.	RoutineStats logging from executor when routine-tagged sequence ends
	4.	A simple selection method: “pick highest score routine among tags”

That’s enough to start creating “Steal” and “Collector” as named routines today.

⸻

If you want, I can give you the concrete code skeleton for:
	•	RoutineDefinition (serializable)
	•	RoutineLibrary (load + lookup + stats)
	•	RoutineExpander.Expand(TaskSpec root) (handles routine_call)
	•	executor hook to record outcomes

…and we’ll keep it compatible with your existing TaskSpec/Factory pipeline.