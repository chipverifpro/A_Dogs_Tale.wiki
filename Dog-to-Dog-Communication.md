This is a great place to formalize dog-centric communication, because it gives you a low-bandwidth, non-verbal messaging layer that sits below LLM planning and above raw perception.

Think of these as implicit signals, not sentences. Each signal carries intent + urgency + social context, not instructions.

Below is a clean, game-ready taxonomy you can directly turn into enums, events, or reaction rules.

⸻

Core design principle (important)

Dog communication is:
	•	Contextual (depends on posture, distance, relationship)
	•	Redundant (sound + posture + movement)
	•	Low precision (signals intent, not plans)

So don’t model “messages” like text.
Model Signals → Interpretation → Reactions.

⸻

1. Alert & Awareness Signals

Used to share environmental information quickly.

Bark: Alert Bark

Meaning:

“Something noteworthy is here.”

Variants by context
	•	Short, sharp → sudden stimulus
	•	Repeated → persistent concern
	•	Directional (facing target) → location hint

Triggers
	•	New sound
	•	New smell spike
	•	Visual movement

Typical reactions
	•	Nearby pack members:
	•	turn toward source
	•	raise alert level
	•	approach cautiously or investigate

⸻

Growl: Threat Presence

Meaning:

“There is danger, stay aware.”

Triggers
	•	Enemy nearby
	•	Territorial intrusion
	•	Escalating confrontation

Reactions
	•	Pack tightens formation
	•	Subordinates defer
	•	Aggressive members prepare to engage

⸻

2. Movement & Coordination Signals

Used for pack positioning without words.

Body Lean / Head Direction

Meaning:

“I’m about to move this way.”

Triggers
	•	Leader changing direction
	•	Tracking scent

Reactions
	•	Pack members align movement
	•	Reduce separation
	•	Follow without explicit command

This is huge for making pack movement feel natural.

⸻

Tail Position + Gait Change

Meaning:

“Change movement mode.”

Examples:
	•	High tail + slow step → alert / sneak
	•	Low tail + fast trot → retreat / reposition
	•	Relaxed tail → safe to wander

Reactions
	•	Sync walk mode (walk/run/sneak)
	•	Adjust spacing

⸻

3. Authority & Social Hierarchy Signals

Stand-Over Posture

Meaning:

“I assert dominance / lead here.”

Triggers
	•	Dispute
	•	New objective
	•	Resource claim

Reactions
	•	Subordinates yield position
	•	Avoid interrupting
	•	Follow decisions

⸻

Submissive Crouch / Averted Gaze

Meaning:

“I defer / no conflict.”

Reactions
	•	Aggression de-escalates
	•	Leader relaxes
	•	No retaliation

This can prevent fights mechanically.

⸻

4. Emotional State Broadcasts

Dogs constantly broadcast emotion; others respond automatically.

Whine / Soft Vocalization

Meaning:

“I need help / attention / reassurance.”

Triggers
	•	Low health
	•	Hunger
	•	Fear
	•	Isolation

Reactions
	•	Leader checks in
	•	Companion approaches
	•	Protective positioning

⸻

Play Bow

Meaning:

“This is safe / playful / non-hostile.”

Reactions
	•	Aggression suppressed
	•	Friendly interaction unlocked

Great for:
	•	calming tense situations
	•	juvenile NPCs
	•	misdirection puzzles

⸻

5. Tactical Combat Signals

Used during conflict.

Sharp Command Bark (Leader Only)

Meaning:

“Engage / act now.”

Reactions
	•	Immediate action boost
	•	Reduced hesitation
	•	Break stealth if necessary

This is not a spoken command — it’s a rally signal.

⸻

Low Sustained Growl

Meaning:

“Hold position / don’t rush.”

Reactions
	•	Prevent overextension
	•	Encourage defensive stance

⸻

6. Resource & Need Signals

Carry-and-Drop Object (Bowl, Stick, etc.)

Meaning:

“I want this problem solved.”

Triggers
	•	Hunger
	•	Thirst
	•	Stuck interaction

Reactions
	•	Humans respond
	•	Pack members assist or escort

⸻

Sniff + Pawing at Ground

Meaning:

“There is something important here.”

Reactions
	•	Pack investigates
	•	Digging behavior unlocked
	•	Scent focus increases

⸻

7. Long-Range / Ambient Signals

Howl

Meaning:

“I am here / come to me / territory signal.”

Reactions
	•	Distant pack members navigate toward
	•	Reinforcement arrives
	•	Morale boost

Use sparingly — high emotional weight.

⸻

How this maps cleanly into systems

Suggested data structure

enum PackSignalType
{
    Alert,
    Threat,
    MoveDirection,
    ChangePace,
    AssertDominance,
    Submit,
    Distress,
    Playful,
    Engage,
    Hold,
    RequestHelp,
    Investigate,
    Rally
}

Each signal has:
	•	Source
	•	Intensity
	•	Direction (optional)
	•	Context tags (threat, food, social)
	•	Decay time

Flow
	1.	Signal emitted
	2.	Nearby agents perceive signal
	3.	Each agent interprets based on:
	•	relationship
	•	rank
	•	current task
	4.	Reaction rules enqueue tasks

⸻

Important design win

These signals let you:
	•	Coordinate pack behavior without LLM calls
	•	Make NPCs feel intelligent even offline
	•	Reserve LLM for planning, not moment-to-moment coordination

⸻

If you want next steps, I can:
	•	map these signals to your existing Task / Reaction system
	•	design a SignalEmitter + SignalListener module pair
	•	help you decide which signals the player dog can intentionally trigger vs automatic ones


Below is a practical mapping from pack signals → reactions → tasks, designed to plug into the unified task queue you’re building (the one AgentTaskController owns). I’m going to assume:
	•	You have (or will have) TaskRequest { Source, Priority, CanInterrupt, Tag, IAgentTask Task }
	•	You have basic tasks like MoveToCell, Wait, FaceDirection/LookAt, and can add a couple lightweight ones (BarkTask, GrowlTask, SetWalkModeTask, SetFocusTargetTask).

⸻

1) Represent a pack signal as an event

A signal is just another “perception event” with metadata:

public enum PackSignalType
{
    AlertBark,
    ThreatGrowl,
    RallyBark,
    HoldGrowl,
    MoveDirectionBody,
    ChangePaceBody,
    DistressWhine,
    PlayBow,
    InvestigateSniffPaw,
    AssertDominance,
    Submit
}

public readonly struct PackSignalEvent
{
    public readonly string sourceAgentId;
    public readonly Vector3 worldPos;
    public readonly Vector3? direction;     // facing direction if relevant
    public readonly PackSignalType type;
    public readonly float intensity;        // 0..1
    public readonly float radiusMeters;
    public readonly float timeSeconds;
}

Your “sound logging by location/volume” becomes just another channel that can create PackSignalEvent entries.

⸻

2) Reaction rule format

Each agent interprets signals through reaction rules:

public sealed class SignalReactionRule
{
    public PackSignalType type;
    public int basePriority;           // 0..100
    public bool canInterrupt;
    public string tag;                 // "movement", "combat", "social"
    public float minIntensity;

    // Optional gating:
    public bool leaderOnly;            // only react if source is leader
    public float maxDistance;          // ignore far signals
}

Then a dispatcher:

public interface ISignalReactionMapper
{
    bool TryMap(PackSignalEvent e, AgentContext agent, out TaskRequest request);
}


⸻

3) Concrete mapping: Signals → Task sequences

A) Alert Bark → “Investigate/Orient”

Meaning: “Something noteworthy is here.”

Typical tasks:
	1.	FaceDirectionTask(e.direction or e.worldPos)
	2.	SetWalkModeTask(Sneak or Walk) depending on agent courage
	3.	MoveToCellTask(near source, cautious radius) or MoveToCellTask(best scent cell) if you’re tracking scent
	4.	WaitTask(0.25–0.5) to “scan/sniff”

TaskRequest:
	•	Priority: 40–70 (scaled by intensity, distance, relationship)
	•	CanInterrupt: false unless idle
	•	Tag: "investigate"

⸻

B) Threat Growl → “Threat posture / converge / prepare”

Meaning: “Danger; stay ready.”

Typical tasks:
	1.	SetWalkModeTask(Sneak)
	2.	MoveToCellTask(cover/near leader) or “tighten formation”
	3.	GrowlTask() (optional echo if pack is coordinated)
	4.	HoldPositionTask(0.5–2.0) (or “guard” loop)

TaskRequest:
	•	Priority: 70–95
	•	CanInterrupt: true (interrupt wandering, sniffing, low-value tasks)
	•	Tag: "combat"

⸻

C) Rally Bark → “Group up NOW”

Meaning: “Engage / regroup / act now.”

Typical tasks:
	1.	SetWalkModeTask(Run)
	2.	MoveToCellTask(leader position or rally point)
	3.	BarkTask(short) (optional)
	4.	Switch decision mode: SetStateTask(CombatReady) (if you have states)

TaskRequest:
	•	Priority: 80–100
	•	CanInterrupt: true
	•	Tag: "combat"

⸻

D) Hold Growl → “Do NOT rush / hold”

Meaning: “Hold position; don’t break stealth.”

Typical tasks:
	1.	StopMovementTask() (or SetDesiredVelocity(0))
	2.	SetWalkModeTask(Sneak/Crawl)
	3.	WaitTask(0.5–2.0) or GuardTask(duration)

TaskRequest:
	•	Priority: 75–95
	•	CanInterrupt: true if agent was moving
	•	Tag: "combat"

⸻

E) MoveDirection Body Lean → “Follow direction/inertia”

Meaning: “We’re moving this way.”

Typical tasks:
	1.	SetFocusDirectionTask(e.direction)
	2.	MoveToCellTask(cell in that direction, short hop)
(this is perfect to pair with your 3×3 scent-grid choice; it becomes “bias the chooser in that direction.”)

TaskRequest:
	•	Priority: 30–60
	•	CanInterrupt: usually false
	•	Tag: "movement"

⸻

F) ChangePace Body Language → “Match leader speed”

Meaning: “Switch walk mode.”

Typical tasks:
	1.	SetWalkModeTask(Walk/Run/Sneak)
	2.	WaitTask(0) (no-op placeholder if your system expects a task)

TaskRequest:
	•	Priority: 20–50
	•	CanInterrupt: false
	•	Tag: "movement"

⸻

G) Distress Whine → “Assist / comfort / escort”

Meaning: “Need help.”

Typical tasks (friend/packmate):
	1.	MoveToCellTask(near distressed agent)
	2.	LookAtTask(distressed)
	3.	WaitTask(0.5)
	4.	If you model “assist”: AssistTask(target) or GuardTask

TaskRequest:
	•	Priority: 50–85 (depends on relationship/pack role)
	•	CanInterrupt: true if ally is important
	•	Tag: "social" or "support"

⸻

H) Play Bow → “De-escalate / suppress aggression”

Meaning: “Not hostile; it’s play.”

Typical tasks:
	1.	ClearAggroTask() (if you track it)
	2.	SetEmotionTask(Calm) (optional)
	3.	WaitTask(0.5)
	4.	Optional: PlayTask(target) if you have it

TaskRequest:
	•	Priority: 10–40
	•	CanInterrupt: false
	•	Tag: "social"

⸻

I) Investigate Sniff/Paw → “Investigate this exact spot”

Meaning: “Important scent/object here.”

Typical tasks:
	1.	MoveToCellTask(e.worldPos cell)
	2.	SniffTask(duration) (or your scent sampling call)
	3.	DigTask() / InteractTask() (if relevant)

TaskRequest:
	•	Priority: 40–75
	•	CanInterrupt: depends on urgency
	•	Tag: "investigate"

⸻

J) Assert Dominance → “Yield / reposition”

Meaning: “Leader claims space.”

Typical tasks (subordinate):
	1.	StopMovementTask() if blocking
	2.	MoveToCellTask(step aside)
	3.	SubmitTask() (posture)

TaskRequest:
	•	Priority: 30–70 (depends on hierarchy)
	•	CanInterrupt: true if you’re in the way
	•	Tag: "social"

⸻

K) Submit → “Stand down”

Meaning: “I yield; no fight.”

Typical tasks (others):
	1.	ReduceThreatTask() / StopGrowlTask()
	2.	WaitTask(0.5) / BackOffTask()

TaskRequest:
	•	Priority: 20–60
	•	CanInterrupt: false
	•	Tag: "social"

⸻

4) Where to enqueue, and how to avoid spam

You’ll want two guardrails:

A) Cooldown per (agent, signal type, source)

Prevent repeating the same reaction 10 times per second.

Dictionary<(string source, PackSignalType type), float> lastReactTime;

B) Tag-based suppression

If a "combat" task is active, ignore low-priority "movement" and "social" signals.

⸻

5) A clean “ReactionModule → TaskController” pipeline

Per agent each tick:
	1.	Collect PackSignalEvents in hearing radius
	2.	Sort by “interest” (intensity, proximity, relationship, novelty)
	3.	For each event:
	•	map via rules → TaskRequest
	•	AgentTaskController.TryEnqueue(request) (or Enqueue with priority)
	•	stop after first accepted high-priority request (optional)

This keeps it deterministic and cheap.

⸻
