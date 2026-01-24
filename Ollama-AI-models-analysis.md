Can you compare these models supported by Ollama: gpt-oss:120b, gpt-oss:20b, gemma3:27b, gemma3:12b, gemma3:4b, gemma3:1b, deepseek-r1:8b, qwen3-coder:30b, qwen3-vl:30b, qwen-vl:8b, qwen3-v1:8b, qwen3-vl:4b, qwen3-30b, qwen3:8b, qwen3:4b.  Which are good at the requirements of the game, memory requirements, speed, etc.  Suggest a couple for quick useful responses, good for more complex reasoning.

<html>
<head>

</head>
<body>

<p class="p1">Great question — this is <i>exactly</i> the right way to think about Ollama models for an in-game LLM like <span class="s1"><b>A Dog’s Tale</b></span>.</p>
<p class="p2"><br></p>
<p class="p1">I’ll break this into:</p>
<p class="p3"><span class="s2"><ol start="1"><li>
<p class="p1"><b>What your game actually needs from a model</b><b></b></p>
</li><li>
<p class="p1"><b>Model family breakdown (what each is good/bad at)</b><b></b></p>
</li><li>
<p class="p1"><b>Memory &amp; speed expectations (practical Ollama reality)</b><b></b></p>
</li><li>
<p class="p1"><b>Clear recommendations</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">fast moment-to-moment NPC thinking</p>
</li><li>
<p class="p1">deeper planning / reasoning passes</p>
</li></ul></span></p>
</li></ol></span></p>
<p class="p2"><br></p>
<p class="p1">No fluff, just usable guidance.</p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h2><b>1. What your game needs (translated into model traits)</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">From your architecture and goals, your LLMs need to be good at:</p>
<p class="p2"><br></p>
<p class="p3"><span class="s2"><h3><b>Core requirements</b></h3></span></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1"><b>Persona adherence</b></span> (role + quirks + complications must <i>stick</i>)</p>
</li><li>
<p class="p1"><span class="s1"><b>Short-horizon reasoning</b></span> (react to world state, player actions)</p>
</li><li>
<p class="p1"><span class="s1"><b>Structured output</b></span> (JSON-ish plans, intents, tags)</p>
</li><li>
<p class="p1"><span class="s1"><b>Low latency</b></span> for frequent calls</p>
</li><li>
<p class="p1"><span class="s1"><b>Occasional deeper reasoning</b></span> (planning, narrative beats)</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2"><h3><b>What you<span class="Apple-converted-space"> </span></b></h3><h3><b>don’t</b></h3><h3><b><span class="Apple-converted-space"> </span>need</b></h3></span></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Benchmark-chasing math proofs</p>
</li><li>
<p class="p1">Massive long-term memory inside the model</p>
</li><li>
<p class="p1">Ultra-high creativity at the cost of determinism</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">This already rules some models in/out.</p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h2><b>2. Model family breakdown (what they’re actually good at)</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2"><h3><b>🧠 GPT-OSS (OpenAI open weights)</b></h3></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Models</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">gpt-oss:120b</p>
</li><li>
<p class="p1">gpt-oss:20b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Strengths</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">Excellent </span><b>instruction following</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Strong </span><b>persona consistency</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Very good at </span><b>structured responses</b><b></b></p>
</li><li>
<p class="p1">Feels the most “ChatGPT-like” in behavior</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Weaknesses</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Heavy</p>
</li><li>
<p class="p1">Slower than equivalent Qwen sizes</p>
</li><li>
<p class="p1">120b is <i>massive</i> for local inference</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">120b</span>: <span class="s2"><b>Overkill</b></span> for runtime NPCs</p>
</li><li>
<p class="p1"><span class="s1">20b</span>: Very strong “thinking NPC brain” if hardware allows</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h3><b>🧩 Gemma 3 (Google)</b></h3></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Models</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">gemma3:27b</p>
</li><li>
<p class="p1">gemma3:12b</p>
</li><li>
<p class="p1">gemma3:4b</p>
</li><li>
<p class="p1">gemma3:1b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Strengths</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Fast</p>
</li><li>
<p class="p1">Clean responses</p>
</li><li>
<p class="p1">Smaller models are very lightweight</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Weaknesses</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><b>Weaker persona anchoring</b><b></b></p>
</li><li>
<p class="p1">Tends to be “polite assistant” unless heavily constrained</p>
</li><li>
<p class="p1">Less reliable for structured output</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">27b</span>: Decent mid-range generalist</p>
</li><li>
<p class="p1"><span class="s1">12b</span>: OK but not special</p>
</li><li>
<p class="p1"><span class="s1">4b / 1b</span>: Too shallow for believable agents</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1">Gemma is better for <span class="s1"><b>UI helpers</b></span> than <span class="s1"><b>NPC minds</b></span>.</p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h3><b>🧪 DeepSeek-R1</b></h3></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Model</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">deepseek-r1:8b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Strengths</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">Surprisingly strong </span><b>reasoning per parameter</b><b></b></p>
</li><li>
<p class="p1">Good causal thinking</p>
</li><li>
<p class="p1">Good at “why / therefore / next”</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Weaknesses</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Slower than expected for 8b</p>
</li><li>
<p class="p1">Sometimes verbose</p>
</li><li>
<p class="p1">Persona drift unless reinforced</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">Excellent </span><b>planner / evaluator</b><b></b></p>
</li><li>
<p class="p1">Less ideal for high-frequency NPC chatter</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h3><b>🧠 Qwen 3 (Alibaba) – your strongest overall family</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2"><h4><b>Qwen 3 Core</b></h4></span></p>
<p class="p4"><b>Models</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">qwen3-30b</p>
</li><li>
<p class="p1">qwen3:8b</p>
</li><li>
<p class="p1">qwen3:4b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Strengths</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">Excellent </span><b>instruction following</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Very good </span><b>JSON / schema discipline</b><b></b></p>
</li><li>
<p class="p1">Strong reasoning for size</p>
</li><li>
<p class="p1">Fast inference</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Weaknesses</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Slightly drier tone than GPT-OSS</p>
</li><li>
<p class="p1">Needs explicit persona blocks (which you already do)</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1"><span class="s1">30b</span>: Serious brain, still usable locally</p>
</li><li>
<p class="p1"><span class="s1">8b</span><span class="s2">: </span><b>Sweet spot</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">4b</span>: Fast but starts losing nuance</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h4><b>Qwen 3 Coder</b></h4></span></p>
<p class="p4"><b>Model</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">qwen3-coder:30b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Skip for NPCs</p>
</li><li>
<p class="p1">Over-optimized for code patterns</p>
</li><li>
<p class="p1">Not better for planning or dialogue</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h4><b>Qwen VL (Vision-Language)</b></h4></span></p>
<p class="p4"><b>Models</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">qwen3-vl:30b</p>
</li><li>
<p class="p1">qwen-vl:8b</p>
</li><li>
<p class="p1">qwen3-vl:4b</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Verdict</b><b></b></p>
<p class="p3"><span class="s2"><ul><li>
<p class="p1">Only worth it if you plan:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">screenshot → interpretation</p>
</li><li>
<p class="p1">vision-based world understanding</p>
</li></ul></span></p>
</li><li>
<p class="p1">Otherwise unnecessary overhead</p>
</li></ul></span></p>
<p class="p3"><span class="s2"><hr></span></p>
<p class="p3"><span class="s2"><h2><b>3. Memory &amp; speed (realistic Ollama expectations)</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1">Approximate <span class="s1"><b>RAM/VRAM needs</b></span> (FP16-ish):</p>



Model Size | RAM Needed | Speed
-- | -- | --
1–4b | 4–8 GB | Very fast
8b | 8–12 GB | Fast
12b | 12–16 GB | Medium
20b | 16–24 GB | Medium-slow
27–30b | 24–32 GB | Slow
120b | 80–120 GB | Offline / server




<p class="p1">For <span class="s1"><b>Unity runtime NPC calls</b></span>, anything above <span class="s1"><b>30b</b></span> is impractical unless you heavily batch or cache.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>4. Clear recommendations (this is the money part)</b></h2></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>✅ Best models for<span class="Apple-converted-space"> </span></b></h3><h3><b>quick, useful NPC responses</b></h3></span></p>
<p class="p3"><br></p>
<p class="p1">(low latency, frequent calls)</p>
<p class="p3"><br></p>
<p class="p4"><b>Top pick</b><b></b></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><b>qwen3:8b</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Excellent instruction following</p>
</li><li>
<p class="p1">Strong persona adherence</p>
</li><li>
<p class="p1">Fast enough for gameplay ticks</p>
</li><li>
<p class="p1">Handles JSON plans cleanly</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p4"><b>Backup / lightweight</b><b></b></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">qwen3:4b</span> (for low-end machines)</p>
</li><li>
<p class="p1"><span class="s1">gemma3:4b</span> (if you want ultra-fast, shallow reactions)</p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h3><b>🧠 Best models for<span class="Apple-converted-space"> </span></b></h3><h3><b>complex reasoning / planning</b></h3></span></p>
<p class="p3"><br></p>
<p class="p1">(lower frequency calls)</p>
<p class="p3"><br></p>
<p class="p4"><b>Top pick</b><b></b></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><b>qwen3-30b</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Strong planning</p>
</li><li>
<p class="p1">Reliable structure</p>
</li><li>
<p class="p1">Still “local feasible”</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p4"><b>Alternative</b><b></b></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">deepseek-r1:8b</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Great for “think hard, then summarize”</p>
</li><li>
<p class="p1"><span class="s1">Good as a </span><b>background planner agent</b></p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p4"><b>If you want GPT-like behavior</b><b></b></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">gpt-oss:20b</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">Excellent persona + narrative feel</p>
</li><li>
<p class="p1">Slower, but very strong</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>5. Suggested hybrid setup for<span class="Apple-converted-space"> </span></b></h2><h2><b>A Dog’s Tale</b></h2></span></p>
<p class="p3"><br></p>
<p class="p1">This fits your modular LLM architecture <i>perfectly</i>:</p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>Runtime NPC thinking (frequent)</b></h3></span></p>


<pre><code>qwen3:8b</code></pre>


<p class="p1"><span class="s1"><h3><b>Planning / narrative beats / reflection</b></h3></span></p>


<pre><code>qwen3-30b   OR   deepseek-r1:8b</code></pre>


<p class="p1"><span class="s1"><h3><b>Optional fallback / low-spec mode</b></h3></span></p>


<pre><code>qwen3:4b</code></pre>


<p class="p1">Your <span class="s1"><b>persona system + world state injection</b></span> will matter <i>more</i> than raw model size past this point — and Qwen 3 responds very well to that kind of structured prompting.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p1">If you want, next we can:</p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">Map </span><b>which model handles which LLMTaskController role</b><b></b></p>
</li><li>
<p class="p1"><span class="s1">Tune </span><b>temperature / top_p per model</b><b></b></p>
</li><li>
<p class="p1">Design a <span class="s1"><b>model switch heuristic</b></span> (fast → deep → summarize)</p>
</li></ul></span></p>
<p class="p3"><br></p>
<p class="p1">This is a really solid model list — you’re choosing wisely.</p>

</body>
</html>