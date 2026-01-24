At this point in development I decided to adjust ChatGPT's coding styles based on some perceived over complexities.  Here's my prompt and response.  I'll update this below with observations about how satisfied I am with future code.

<i>ChatGPT, Your software architecture decisions are more complex than I like to deal with.  I am a solo developer of a fairly large game and insist on knowing what every piece of code does.  I don't need complex modular code with lots of interfaces that seperate data and actions from each other.  I prefer linear code where applicable, such as  the AI request generation.  I'd prefer a single function that walks through the top level steps in a clear focused manner.  It should call sub sequences to do each step.  These can be distributed around the information source systems or locally to reformat the data as needed, but should also be very clear about their steps.  They can call their own subtasks, but the whole thing should try to be kept to about 3 layers deep.  Reduce the number of separate modules of code to bigger blocks that provide a clear capability contained within.  Don't go too far in putting un-intertwined pieces into a single block though.  Code that is per-agent belongs in the WorldModule system.  Non agent systems should have their own subsystem as we have been doing that the agents pass information to and from.  These interfaces may remain generic, but don't have to be flexible beyond the scope of this game.  One final note is that the game will not have battles or fighting in it.  I have considered this for some time, and feel that a solid experience can be formed without the physical conflict component present in most games.  This is more a thinking, puzzle solving, exploring, learning, environment.  Please keep these guidelines in context for further development.</i>


Got it — I’ll treat these as standing architecture and design constraints for A Dog’s Tale going forward.

Here’s how I’ll apply them in practice (so you can predict what you’ll get from me when we design or refactor code):

Code structure I’ll default to

One clear “top-level” function per feature flow (example: BuildAgentPromptAndRequest() or UpdateScentFieldAndFog()).

That function will read like a checklist of steps in order, with minimal jumping around.

Each step can call a small sub-sequence (helper methods), but I’ll keep it to ~3 layers deep:

Layer 1: “Do the whole thing” orchestration function

Layer 2: Step helpers (Prepare X, Collect Y, Format Z)

Layer 3: Small utilities only when truly needed (string formatting, filtering, etc.)



Modularity rules I’ll follow

Fewer, bigger blocks that each provide a recognizable capability (rather than lots of tiny modules + interfaces).

I’ll avoid “enterprise-style” abstractions (extra interfaces, data/action separation purely for style, excessive dependency injection, etc.) unless there’s a concrete benefit for your workflow.

Per-agent code stays in WorldModule (agent state, decision, prompt composition, memory, etc.).

Non-agent systems stay as their own subsystems (world sim, scent, UI, audio, quest/story, etc.), with agents passing data in/out.

Interfaces can remain generic, but I won’t make them flexible beyond what the game actually needs.


AI request generation specifically

When we touch LLM integration, I’ll prefer:

A single orchestration method like:

BuildLLMRequestForAgent(agent, worldState)
that internally does:


1. gather relevant state


2. summarize/compact it


3. assemble prompt/messages


4. send request


5. parse response and apply results



Each of those is a named sub-step with straightforward logic and comments.


No combat direction

Understood: no battles/fighting systems. When proposing gameplay loops, mechanics, UI, and AI behaviors, I’ll center them on:

exploration, navigation, discovery

puzzles, stealth/avoidance, social/communication, training/learning

environmental interactions and cause/effect problem solving

tension via time, risk, scarcity, uncertainty — not physical conflict


What you can expect from me in future suggestions

If I start drifting into overly modular patterns, I’ll pull it back to: a readable top-level flow + a few clear subroutines.

When I do propose a subsystem boundary, I’ll make sure it maps to a real capability you’d recognize (not “architecture for architecture’s sake”).


If you want, the next time we touch one of your existing “module-heavy” areas (LLM request builder, decision modules, world-state packing, etc.), I can show a before/after refactor shape that follows these rules while keeping your current behavior intact.