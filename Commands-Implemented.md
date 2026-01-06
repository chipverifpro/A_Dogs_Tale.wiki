Plan Format

Each plan contains a list of intentions:

{
  "agentId": "npc_023",
  "intentions": [
    {
      "type": "add_task",
      "parameters": {
        "task": "wait",
        "seconds": 1.0
      }
    }
  ]
}

Rules:
	•	Use only tasks listed in this catalog.
	•	Use only the parameters documented for that task.
	•	Unknown tasks/fields may be ignored or rejected.
	•	Prefer simple tasks + wrappers (sequence, try, timeout, repeat, until_success) over complex branching.

⸻

Task Catalog

1) wait

Pause.

{ "task": "wait", "seconds": 0.5 }

seconds (float) range: 0.0 .. 30.0 (engine clamps)

⸻

2) bark

Make a bark signal.

{ "task": "bark", "volume": 5 }

	•	volume (int) range: 1 .. 10
	•	1 = very quiet, 5 = normal, 10 = alarm-loud

⸻

3) emote

Non-verbal body language (debug/log/animation trigger).

{ "task": "emote", "name": "play_bow" }

name (string) examples: "growl", "wag_tail", "play_bow", "look_cute"

⸻

4) sniff

Perform a sniff action (can set blackboard results).

{ "task": "sniff", "seconds": 1.0 }

	•	seconds (float) range: 0.1 .. 10.0

(Recommended outputs: set blackboard keys like sniff.found=true or sniff.category="Food".)

⸻

5) set_walk_mode

Switch movement style.

{ "task": "set_walk_mode", "mode": "sneak" }

	•	mode (enum string): "walk" | "run" | "sneak" | "crawl" | "backpedal" | "strafe"
	•	(Must match your WalkMode enum names)

⸻

6) move_to_cell

Move to a grid cell.

{ "task": "move_to_cell", "locationCell": [10, 5], "stopRadius": 0.35 }

	•	locationCell ([int,int]) = [x,y]
	•	stopRadius (float) range: 0.05 .. 2.0 (default ~0.35)

⸻

7) move_to_location

Move to a world-space location (XZ plane; y/height ignored or handled by engine).

{ "task": "move_to_location", "world": [12.5, 7.25], "stopRadius": 0.5 }

	•	world ([float,float]) = [x,z] in world coordinates
	•	stopRadius (float) range: 0.05 .. 5.0

⸻

8) move_to_object

Move toward a named/identified object (follows moving target).

{ "task": "move_to_object", "objectId": "food_bowl_01", "stopRadius": 0.6 }

	•	objectId (string) = stable world object identifier (your runtime decides lookup)
	•	stopRadius (float) range: 0.05 .. 5.0

⸻

9) move_manual

Manual movement “drive” (usually player-only). Most LLM plans should avoid this.

{ "task": "move_manual", "seconds": 0.5 }

	•	seconds (float) range: 0.1 .. 5.0
	•	Meaning: for the next N seconds, use manual input provider (engine-defined).
(If you don’t support this in your mapper yet, keep it player-only.)

⸻

10) random_nearby_move

Pick a nearby random destination and move there.

{ "task": "random_nearby_move", "radiusCells": 3, "stopRadius": 0.35 }

	•	radiusCells (int) range: 1 .. 10
	•	stopRadius (float) range: 0.05 .. 2.0

⸻

11) follow_scent_trail

Follow a specific scent trail. The scent to follow must be provided.

{
  "task": "follow_scent_trail",
  "scentAgentId": 123,
  "minStrength": 0.05,
  "maxSteps": 30
}

	•	scentAgentId (int) = which scent source to follow
	•	minStrength (float) = minimum combined strength to consider “found”
	•	maxSteps (int) = stop after N steps if not improving

(Implementation-dependent: may set blackboard keys like scent.follow.success, scent.follow.lastCell.)

⸻

Control-flow / wrappers

These tasks contain other tasks. They count as ONE scheduler item (one priority).

12) sequence

Run steps in order.

{
  "task": "sequence",
  "steps": [
    { "task": "set_walk_mode", "mode": "sneak" },
    { "task": "move_to_cell", "locationCell": [10, 5], "stopRadius": 0.35 },
    { "task": "emote", "name": "growl" }
  ]
}

	•	steps (array of task-objects) length: 1 .. 20 (suggested clamp)

⸻

13) try

Try a task; if it fails, do fallback. Optional onSuccess.

{
  "task": "try",
  "try": { "task": "sniff", "seconds": 1.0 },
  "onFail": { "task": "wait", "seconds": 0.2 },
  "onSuccess": { "task": "emote", "name": "wag_tail" }
}

	•	try (task-object) required
	•	onFail (task-object) optional
	•	onSuccess (task-object) optional

⸻

14) timeout

Run a child task; fail if it takes too long.

{
  "task": "timeout",
  "seconds": 3.0,
  "child": { "task": "move_to_cell", "locationCell": [10, 5], "stopRadius": 0.35 }
}

	•	seconds (float) range: 0.1 .. 30.0
	•	child (task-object) required

⸻

15) repeat

Repeat a child task N times. (Avoid infinite repeats in LLM plans.)

{
  "task": "repeat",
  "count": 3,
  "child": { "task": "random_nearby_move", "radiusCells": 2, "stopRadius": 0.35 }
}

	•	count (int) range: 1 .. 20 (suggested clamp)
	•	child (task-object) required

⸻

16) until_success

Keep retrying until the child succeeds (or timeout expires).

{
  "task": "until_success",
  "timeoutSeconds": 5.0,
  "attempt": {
    "task": "try",
    "try": { "task": "follow_scent_trail", "scentAgentId": 123, "minStrength": 0.05, "maxSteps": 10 },
    "onFail": { "task": "random_nearby_move", "radiusCells": 2, "stopRadius": 0.35 }
  }
}

	•	timeoutSeconds (float) 0.0 .. 30.0 (0 = no timeout; recommended: always provide)
	•	attempt (task-object) required

⸻

17) wait_until

Wait until a named condition becomes true (engine-defined), else fail after timeout.

{ "task": "wait_until", "condition": "heard_bark_close", "timeoutSeconds": 2.0 }

	•	condition (string) = one of a small allowed list (engine-defined)
	•	timeoutSeconds (float) range: 0.1 .. 10.0

(If you haven’t implemented condition lookup yet, keep this task local-only for now.)

⸻

Branching + blackboard

18) set_bool

Set a blackboard boolean key.

{ "task": "set_bool", "key": "is_sneaking", "value": true }

	•	key (string)
	•	value (bool)

⸻

19) check_bool

Succeed if blackboard key matches expected value; otherwise fail.

{ "task": "check_bool", "key": "is_sneaking", "expected": true }

	•	key (string)
	•	expected (bool)

(Used with try or branch.)

⸻

20) branch

Evaluate a named condition once and enqueue THEN or ELSE steps.

{
  "task": "branch",
  "condition": "sniff.found",
  "then": [
    { "task": "emote", "name": "excited" }
  ],
  "else": [
    { "task": "random_nearby_move", "radiusCells": 2, "stopRadius": 0.35 }
  ]
}

	•	condition (string) = either:
	•	a blackboard bool key (recommended), or
	•	a named engine condition (optional later)
	•	then (array of task-objects) optional
	•	else (array of task-objects) optional

Note: branch itself completes immediately after enqueueing.
Prefer sequence + try when possible; use branch sparingly.

⸻

LLM guidance for producing reliable plans
	•	Prefer short sequences (3–8 steps).
	•	Use timeout around movement/search actions.
	•	Use try instead of deep branching.
	•	Avoid repeat with large counts; prefer until_success with a timeout.
	•	Never assume immediate reaction timing—plans are slow, strategic.
