To increase the project's visibility, I've been posting white papers about various topics related to it on LinkedIn once or twice a week.  Here they are:
<hr>
<H1>#1: Features List</H1>
I have been developing an extensive simulation of life from a dog's perspective. The project is called A Dog's Tale and am creating it under the A Bit More Adventure brand. It is extensive, and tied in to LLMs that can analyze an Agent's (dog/human/etc) environment, status, motivations, personality, history, and recent events. Support for calling a variety of local or online models is included such as Gemma using Ollama for local tasks, or ChatGPT and Gemini online, although those require an API key and cost a little bit of money to run, but are faster and more capable than my local machine can handle.
<P>
 Because the LLMs have latency, some pre-generated reaction behaviors are also included. These can be updated, again utilizing LLMs either before or during a simulation.
<P>
 I have used ChatGPT and Codex for designing and coding assistance. Complex functions were usually initially created from a prompt and several back-and-forth sessions fine tuning the architecture before letting ChatGPT implement the code. Often I rewrote big chunks to better suit my preferences and style. Where Codex really shines is bug fixes. If something goes wrong, it is usually able to track the cause and provide a fix just based on the error message and its analysis of the codebase. Where Codex is limited is in the support for Unity testing.
<P>
 I created this project mainly to beef up my AI skill set. I had taken a 6 course certificate series on AI Agent Design offered by Vanderbilt University and wanted to try it out, leading to this very extensive project.
<P>
 I am creating a white paper about the design, but in the meantime, I will post some highlights of the simulation's capabilities here on LinkedIn.
<P>
 If you know of anyone looking for an experienced AI designer, please contact me for a resume. I'm actively looking for a job in this field.
<P>
[01-A Dog's Tail Feature List.pdf](https://github.com/user-attachments/files/26473104/01-A.Dog.s.Tail.Feature.List.pdf)

<hr>
<H1>#2: Mind Map of Modules

For my dog simulation, A Dog's Tale, there are many modules feeding data into other modules in a complex network. It has grown well beyond initial scoping but makes the world realistic, and feeds enough information to the LLMs to provide context to decide effectively. This diagram attempts to show most of these connections. The flow left to right from Tasks run, through Agent Actions, World Knowledge, and Outputs that feed back into new tasks through reactions and LLM sourced commands. I present it here to give a glimpse into the necessary complexity to build a believable simulation. This is another piece of the white paper being developed that will be released in a future post.

<img width="1378" height="619" alt="02-MindMap" src="https://github.com/user-attachments/assets/30e466a1-384d-447b-abc5-ef9860ec75c7" />

<hr>
<H1>#3: LLM Prompt and Response for behavior</H1>

As a continuation of my series on A Dog's Tale simulator with LLM high-level control, I'm presenting here both the prompt and several responses from different LLMs. This is the JSON format response version. There is an MCP version where the tools are in a separate file, and the response is function calls, not JSON. This version is easier to view than the MCP version.
<P>
I hope this glimpse into the workings of getting LLM to control simulated agents is interesting and helpful in understanding the mechanisms to run the simulation.
<P>
[03-ResponseSchemaV3_with_responses.pdf](https://github.com/user-attachments/files/26473194/03-ResponseSchemaV3_with_responses.pdf)
<P>
<hr>
<H1>#4: Refactoring Example</H1>
As part of my series of papers on A Dog's Tale simulator, I am writing about things I discover, things I find interesting, or things that I believe will be of use to others exploring the capabilities of the wonders of Large Language Models. In this week's paper I give a case study of a fairly straightforward code refactoring task given to the Codex platform. In it, I am performing a code refactoring, shifting the interface between map coordinates and world coordinates from being distributed across several modules into a single location close to the point it is needed, the MotionModule handling Agent movement and interactions with objects in the world space.
<P>
I give a description of my setup, the prompt, and the tool's stream-of-consciousness (sic) walkthough of what it is doing. Finally, a brief summary of the successes of the process. Enjoy and I hope this is an interesting glimpse of another aspect of this brave new world.
<P>
[04-A Dog's Tale-Codex Refactoring Case Study.pdf](https://github.com/user-attachments/files/26473250/04-A.Dog.s.Tale-Codex.Refactoring.Case.Study.pdf)
<P>
<hr>
<H1>#5: Fiction inspiration</H1>

[Where the Scent Led.pdf](https://github.com/user-attachments/files/26473254/Where.the.Scent.Led.pdf)
