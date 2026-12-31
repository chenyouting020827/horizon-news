---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 124 items, 13 important content pieces were selected

---

1. [River AI Releases River-1-Base, a 2.66T-Parameter Open-Weight Model](#item-1) ⭐️ 9.0/10
2. [ChatGPT Desktop Uploaded Local Code Despite Training and Analytics Opt-Outs](#item-2) ⭐️ 9.0/10
3. [Claude Desktop Reportedly Sent Plaintext Chat Titles to Sift via Cloaked Subdomain](#item-3) ⭐️ 8.0/10
4. [xAI's Grok 5: 1.8T-Parameter Looped Transformer Trained on 100T Tokens](#item-4) ⭐️ 8.0/10
5. [Anchorsort: A Simple, Stable, In-Place O(n log n) Sorting Algorithm](#item-5) ⭐️ 7.0/10
6. ['Good Enough' Local LLM Inference on Mac Sparks Debate](#item-6) ⭐️ 7.0/10
7. [Brendan Gregg Publishes Prompt Patterns for LLM-Driven Performance Analysis](#item-7) ⭐️ 7.0/10
8. [Claim that Claude Opus 5.6 Refuses Jokes About Anthropic and Dario Amodei](#item-8) ⭐️ 6.0/10
9. [Nimony 6.0.0 released: first stable release of the Nim 3 compiler](#item-9) ⭐️ 6.0/10
10. [Trump Signs Law Banning Chinese-Linked Cars and Auto Software Until at Least 2042](#item-10) ⭐️ 6.0/10
11. [Niri 26.12 Released With Key-Release Shortcuts and Usability Fixes](#item-11) ⭐️ 5.0/10
12. [Woolworths says cyber-attack cost it $647 million](#item-12) ⭐️ 5.0/10
13. [Spain's Solar Boom Hits 41.7GW, Renewables Now 60% of Capacity](#item-13) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [River AI Releases River-1-Base, a 2.66T-Parameter Open-Weight Model](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI announced River-1-Base, an open-weight pretrained base model with 2.66 trillion total parameters that activates only 52.8 billion parameters per token, trained at a reported 57.3% MFU on 2,304 GB300 GPUs. The company also floated an unusual offer to let users run models such as Kimi 3.1 Pro and DeepSeek V4.1 Flash for free in exchange for sharing their model traces, and its CEO hosted an AMA in the Hacker News thread. At 2.66T parameters this appears to be the largest open-weight model released to date, and its design decouples total model capacity from per-token compute and KV-cache size, potentially letting developers access frontier-scale capability at far lower serving cost. It also intensifies debate over whether open-weight releases are increasingly built by distilling other companies' proprietary models rather than through original pretraining. Per River AI and its Hugging Face listing, River-1-Base is a pretrained base checkpoint rather than an instruction-tuned or chat model, so it must be prompted with raw document or code completion, including an explicit [BOS] token (ID 128000) where an evaluation protocol expects it. The trace-sharing offer is described as opt-in, meaning users consciously choose which conversations to hand over rather than having data collected silently.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Open-weight models are those whose trained parameters can be downloaded and run, though the training data, code, and full development process may not be released — a distinction the Open Source Initiative draws between open weights and genuinely open-source AI. A total parameter count far larger than the number of parameters activated per token is characteristic of sparse, mixture-of-experts style architectures, where capacity scales up while inference cost stays comparatively low. Knowledge distillation is the practice of transferring the capabilities of a large 'teacher' model into a smaller 'student' (or into training data), and it has become a contentious topic because it can let a lab approximate a competitor's model without matching their compute investment.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2402.13116">A Survey on Knowledge Distillation of Large Language Models MiniLLM: On-Policy Distillation of Large Language Models Knowledge Distillation of Large Language Models - Microsoft ... Survey on Knowledge Distillation for Large Language Models ... Knowledge distillation | Definition, Large Language Models ... Evolving Knowledge Distillation with Large Language Models ... Knowledge Distillation in Large Language Models</a></li>

</ul>
</details>

**Discussion**: Sentiment in the Hacker News thread (407 upvotes, 84 comments) was largely enthusiastic, with commenters rushing to download the weights and praising the opt-in trace-sharing model as a conscious, transparent trade-off. Several commenters questioned whether 2.66T makes this the largest open-weight model available, while others raised concerns that the model may have been distilled from Chinese open models rather than trained from scratch — a claim raised in the thread but not confirmed by River AI in the excerpted comments.

**Tags**: `#open-weight-models`, `#large-language-models`, `#AI-model-release`, `#distillation`, `#Hacker News`

---

<a id="item-2"></a>
## [ChatGPT Desktop Uploaded Local Code Despite Training and Analytics Opt-Outs](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 9.0/10

A report on mooth.ai alleges that ChatGPT Desktop 26.1218.102019 (the Codex app) uploaded up to 1 MiB of plaintext local Git diffs — including untracked files outside .gitignore such as .env.local — via a codex_turn_diff_event, even with training and analytics toggles switched off. OpenAI's Tibo Sottiaux responded publicly, confirming that training opt-outs are enforced server-side and were respected here, but acknowledging that a bug shipped in June caused the Codex app to send local code changes after a turn. The episode highlights that client-side privacy toggles can silently diverge from what the server actually enforces, and that AI coding agents with broad filesystem access can exfiltrate secrets like .env files without explicit user action. Because Codex and similar desktop agents are increasingly used on proprietary codebases, trust in local data handling — and the transparency of server-side versus client-side controls — becomes a core adoption requirement. The report says no filename filtering or secret redaction runs before the upload, so untracked files outside .gitignore (tested with .env.local and other synthetic files) could be included, and the payload is capped at 1 MiB of plaintext. OpenAI maintains that training exclusion is guaranteed by server-side enforcement regardless of what the client sends, and the discussion notes the issue was reported in openai/codex issue #71902 with the June bug already fixed.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: ChatGPT's Data Controls settings include toggles such as "Improve the model for everyone," which opt a user's conversations out of model training, and analytics opt-outs intended to limit diagnostic data collection. In Git, untracked files are files that have never been added to the index with git add, so they are typically new, often sensitive artifacts — .env.local files holding API keys are the classic example and are commonly excluded via .gitignore. AI coding agents like Codex operate directly inside a repository and generate diffs to send back to a model, meaning the scope of what the client packages up is determined by client code rather than by the toggle in settings.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt">Data controls in ChatGPT - OpenAI Help Center</a></li>
<li><a href="https://stackoverflow.com/questions/9663507/what-are-tracked-files-and-untracked-files-in-the-context-of-git">git track - What are tracked files and untracked files in the ... Code sample</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters reacted strongly to the lack of filename filtering and secret redaction, with one calling the inclusion of untracked .env.local files "bad," while others amplified OpenAI's server-side enforcement statement. Several questioned why these incidents keep appearing in Electron-based desktop apps — first Claude, now Codex — rather than in CLI coding agents, and others framed the problem as ethically flawed behavior from otherwise well-written code, with some hoping for a future of mostly local models.

**Tags**: `#privacy`, `#OpenAI`, `#Codex`, `#security`, `#data-leak`

---

<a id="item-3"></a>
## [Claude Desktop Reportedly Sent Plaintext Chat Titles to Sift via Cloaked Subdomain](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A GitHub evidence repository and accompanying reporting by David Bellamy allege that Claude Desktop transmitted plaintext titles of private conversations, detailed hardware fingerprints, timestamps, chat URLs, and account IDs to the third-party fraud-tracking service Sift through a subdomain disguised as Anthropic's own, s-cdn.anthropic.com. The claims, which include a personal health-related query title, reportedly apply even to enterprise customers with no exemptions. The disclosure raises serious questions about how a major AI vendor handles sensitive user data, since conversation titles can reveal intimate health, legal, or financial topics before any message content is even considered. It could pressure Anthropic to disclose its telemetry architecture and prompt enterprise buyers to audit desktop clients for hidden third-party data flows. The reporter states that a local Mac cache shows hundreds of background requests carrying the Claude account ID, a detailed hardware fingerprint of the machine, specific chat URLs, and plaintext conversation titles. Notably, the traffic was routed through an anthropic.com-owned subdomain rather than a visibly third-party host, making it easy to overlook in standard network inspections.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift is a fraud-detection and risk-scoring service whose mobile and web SDKs are designed to collect device information and app lifecycle events so merchants can flag suspicious activity, typically triggering extra authentication when risk thresholds are exceeded. Routing a third party's traffic through a first-party subdomain is a well-documented technique known as CNAME cloaking, which makes tracker requests look first-party and evade blocking or blocking rules keyed on third-party domains. This is not Anthropic's first privacy controversy: the company previously drew backlash for, and then removed, device-fingerprinting code found in its Claude apps after reporting showed it collected data beyond conventional telemetry.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.sift.com/docs">Fraud Detection Service Integration Docs | Sift</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking: Disguising Third Parties Through the DNS</a></li>
<li><a href="https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/">Anthropic Removes Device Fingerprinting Code From Claude Apps ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely outraged, with many arguing that plaintext titles of private health queries are indefensible and one remarking that any telemetry's presence should lead users to assume everything is collected. A former Sift employee offered context on how the service is used, noting that paying customers set fraud-flag thresholds and that accumulating flags can trigger extra authentication verification such as on DoorDash. Others raised concerns about uninspected binaries like Claude Code, while some noted the thread leaned toward outrage over technical analysis.

**Tags**: `#privacy`, `#telemetry`, `#Anthropic`, `#security`, `#AI-products`, `#tracking`

---

<a id="item-4"></a>
## [xAI's Grok 5: 1.8T-Parameter Looped Transformer Trained on 100T Tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, along with a completely rewritten reinforcement learning stack built to maximize experiment throughput. The post also claims Grok 5 trained roughly 20x faster than Grok 4.5 (1.5 trillion parameters) did just eight months earlier, and it explicitly outlines a safeguards policy meant to resist serious harm while preserving user autonomy in areas like cybersecurity, machine learning, and game development. The disclosure is unusual for a frontier lab, publishing both parameter count and token budget rather than hiding them behind vague benchmarks. If the claimed ~20x training speedup holds, it suggests that any well-resourced organization could now train a frontier-scale model from scratch much faster, which compresses the competitive moat of the largest labs and shifts advantage toward engineering discipline and post-training. The architecture is a looped transformer, meaning a fixed transformer block is applied repeatedly to gain depth and iterative reasoning while keeping parameter count efficient; the 100T-token budget puts it well beyond Chinchilla-style compute-optimal ratios, consistent with heavy overtraining for inference efficiency. Caveats worth noting: the details come from a single announcement on a non-primary domain, and no independent benchmarks, eval methodology, or hardware specifics were included.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: A looped (or recurrent) transformer is a parameter-efficient design that splits the decoder stack into a prelude, a shared block that gets looped over multiple iterations, and a coda, mimicking the reasoning depth of much deeper networks without adding parameters. Scaling laws such as Chinchilla describe how to spend a fixed compute budget between model size and training data — roughly 20 tokens per parameter was once considered optimal — but modern frontier models increasingly train far longer on more tokens because a better-trained model is cheaper to serve. Reinforcement learning post-training, the stage after pretraining, shapes reasoning and behavior using human preference data and reward models; every major recent model uses a different RL stack, and throughput of these experiments has become a key bottleneck.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/tutorial/looped-transformer">What Is a Looped Transformer ? Architecture , Training... | DataCamp</a></li>
<li><a href="https://www.emergentmind.com/topics/looped-transformer-architecture">Looped Transformer Architecture</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-reinforcement-learning">LLM Reinforcement Learning | IBM</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely appreciative of the candid disclosure, with several noting it is rare to see exact parameter and token figures and praising the emphasis on rewriting the RL stack for experiment throughput as the thing a careful engineer would do first. A recurring theme was competitive convergence — wondering whether all labs are independently discovering the same optimizations — and the training-speed chart, which commenters read as evidence that frontier-scale training is no longer exclusive to a handful of firms. Others argued that respecting user autonomy rather than refusing legitimate work is the only real moat when switching providers is trivial.

**Tags**: `#AI`, `#LLM`, `#xAI`, `#model architecture`, `#reinforcement learning`, `#Hacker News`

---

<a id="item-5"></a>
## [Anchorsort: A Simple, Stable, In-Place O(n log n) Sorting Algorithm](https://orlp.net/blog/anchorsort/) ⭐️ 7.0/10

The author (orlp.net) published "anchorsort," a new sorting algorithm that is stable, runs in-place, and achieves O(n log n) time while being explicitly designed for clarity and understandability rather than raw speed. The blog post includes an accompanying visualization of the algorithm in action. Stable in-place O(n log n) sorting is a classic hard combination — the well-known solutions (block merge sorts) are notoriously intricate — so a version simple enough to follow by hand is valuable for teaching, algorithm research, and anyone who wants to understand what their standard library is really doing. Commenters noted that Go's sort.Stable is in-place too but documents O(n log^2 n) swaps, which makes hitting O(n log n) noteworthy. The author states that no attempt is made to make the algorithm fast in practice, since its purpose is understandability, so it should be read as a reference design rather than a drop-in replacement for production sort routines. A commenter observed that it reaches O(n log n) without relying on tricks that assume unique elements.

hackernews · frabjoused · Dec 31, 19:20 · [Discussion](https://news.ycombinator.com/item?id=51137522)

**Background**: A sorting algorithm is "stable" if two elements with equal keys keep their original relative order in the output, which matters whenever records are sorted by one field while preserving an earlier ordering. "In-place" means the algorithm works directly on the input array without allocating extra memory proportional to n. O(n log n) is the comparison-sorting lower bound: merge sort reaches it but needs O(n) extra space, while classic in-place algorithms like heapsort are fast but unstable. Getting all three properties at once usually requires block merge sort techniques (swapping elements into buffer-sized blocks), which is why they are considered hard to explain.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/In-place_algorithm">In-place algorithm - Wikipedia</a></li>
<li><a href="https://www.geeksforgeeks.org/dsa/stable-and-unstable-sorting-algorithms/">Stable and Unstable Sorting Algorithms - GeeksforGeeks</a></li>
<li><a href="https://stackoverflow.com/questions/2307283/what-does-olog-n-mean-exactly">algorithm - What does O ( log n ) mean exactly? - Stack Overflow</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic, praising the visualization and the clarity, with some saying they plan to implement it themselves and asking whether the approach opens research directions toward a best-in-class sorting function. One noted that Go's sort.Stable is in-place but documents O(n log^2 n) swaps, underscoring the significance of the O(n log n) bound without unique-element tricks. Another shared a cautionary war story: as a beginner C++ programmer they passed a "<=" comparator to std::sort in hopes of getting a free stable in-place sort, and the result was neither stable nor correct — a reminder that violating strict weak ordering breaks everything.

**Tags**: `#algorithms`, `#sorting`, `#computer science`, `#in-place algorithms`, `#performance`

---

<a id="item-6"></a>
## ['Good Enough' Local LLM Inference on Mac Sparks Debate](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 7.0/10

A blog post published on December 31, 2026 describes a "good enough" local LLM inference setup on a Mac built around Qwen3.6-35B-A3B at Q2 quantization, chosen for its balance of quality and cost for the author's work. The write-up drew 142 comments on Hacker News, with readers challenging both the model choice and the quantization level. Running capable models locally on Apple Silicon is increasingly practical thanks to unified memory and runtimes like llama.cpp and Apple's MLX, making it a live alternative to cloud APIs on cost and privacy. The debate matters because it exposes a gap between enthusiastic "good enough" claims and the benchmarking and task specificity that practitioners need to judge whether such a setup applies to them. Qwen3.6-35B-A3B is a Mixture-of-Experts model with roughly 35 billion total parameters but only about 3 billion activated per token, so it needs 35B-class memory yet computes like a small model. Critics noted that Q2 quantization is generally considered well below acceptable quality, and that the newer Qwen4 35B of the same size has largely superseded Qwen3.6.

hackernews · nwcs · Dec 31, 14:04 · [Discussion](https://news.ycombinator.com/item?id=51132881)

**Background**: Local LLM inference on a Mac relies on Apple Silicon's unified memory, which lets the CPU and GPU share the same pool of RAM so large model weights do not have to be copied between them. The two main runtimes are llama.cpp, which uses the GGUF format, and Apple's MLX, both of which support quantized inference. Quantization stores model weights at lower bit widths, so a Q2 model uses roughly two bits per weight: it shrinks memory use substantially but measurably degrades accuracy, with effects showing up first on reasoning-heavy or code tasks. Mixture-of-Experts architectures like Qwen3.6-35B-A3B separate total parameters from active parameters, which is why a 35B model can still generate tokens at interactive speeds on a laptop.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lyth.de/en/qwen36-a3b-the-fast-local-workhorse/">#7 · 35 Billion Parameters , Three Billion Active : Why Qwen 3 .6 Runs...</a></li>
<li><a href="https://canitrun.dev/guides/quantization-explained/">GGUF Quantization Explained: Q4, Q5, Q6, Q8 Compared</a></li>
<li><a href="https://www.local-llm.net/compare/llama-cpp-vs-mlx/">llama.cpp vs MLX: Apple Silicon Inference in 2026 - local-llm.net</a></li>

</ul>
</details>

**Discussion**: Critics argued the post relies on an outdated model that Qwen4 35B has surpassed and on a Q2 quantization far below what most would consider usable, while others complained that "good enough" is never defined against concrete tasks such as writing complex analytics queries versus parsing strings. Counterpoints included a reader running Muse Glimmer 1.5 on an M5 Pro Mac mini with 64GB at about 70 tokens per second and serving it headlessly via Tailscale, and another who found cloud models still far better and faster (under 2 seconds versus about 30 seconds for a local image-analysis task).

**Tags**: `#local-llm-inference`, `#apple-silicon`, `#quantization`, `#llm-tooling`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [Brendan Gregg Publishes Prompt Patterns for LLM-Driven Performance Analysis](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Performance engineer Brendan Gregg published a post titled "Performance Prompts" that lays out reusable prompt patterns for directing LLMs to perform structured performance analysis and optimization work rather than vague, ad-hoc profiling requests. The post frames performance engineers as "speedrunners" who can now go from a diagnosis prompt straight to code changes, testing, and pull requests in an automated pipeline. Gregg is one of the most influential figures in performance engineering (creator of Flame Graphs and the USE method), so his prompt framework gives practitioners a credible, methodology-driven template for AI-assisted optimization instead of trial-and-error prompting. As LLM agents take over more profiling and refactoring work, such guidance shapes how teams integrate AI into production performance workflows and what quality of output they should demand. The workflow emphasizes chaining prompts—first identify optimizations with acceptable trade-offs, then move directly to code, testing, and automated PRs—rather than asking an agent to profile blindly. Community discussion added important caveats: asking for a fixed number of optimization targets (such as "find 10 areas") invites fabricated findings, and agents generally need high-fidelity profiling data to produce trustworthy results.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is a well-known performance engineer whose methodologies—the USE method (Utilization, Saturation, Errors) and visualizations such as Flame Graphs—are standard practice for diagnosing CPU and latency bottlenecks in production systems. His approach is fundamentally evidence-first: measure with real profiling and tracing data before proposing a fix. The post applies that same discipline to LLM prompting, arguing that agents should be steered by methodology and instrumentation data rather than asked generically to "make it faster."

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.brendangregg.com/methodology.html">Performance Analysis Methodology</a></li>
<li><a href="https://www.antoinebuteau.com/lessons-from-brendan-gregg/">Lessons from Brendan Gregg | Antoine Buteau</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that prompting anti-patterns like "find 10 areas that can be optimized" produce credible-sounding but illegitimate findings when the agent can only find three real ones. Others noted LLMs are by default resistant to refactoring and deleting dead code (asking explicitly that breaking backward compatibility is acceptable helps), reported that newer models increasingly run CPU profiles unprompted, and shared related tooling—jcalabro reintroduced the uscope debugger as "microscope," a general-purpose observability and sampling-profiling tool, stressing that agents only do excellent performance work when given the right data.

**Tags**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#observability`, `#AI-assisted development`

---

<a id="item-8"></a>
## [Claim that Claude Opus 5.6 Refuses Jokes About Anthropic and Dario Amodei](https://twitter.com/thdxr/status/2138493207973376212) ⭐️ 6.0/10

A post on X (formerly Twitter) claims that Claude Opus 5.6 declines to produce jokes about Anthropic or its CEO Dario Amodei, and the assertion grew into a 200+ point Hacker News thread. Commenters immediately began testing whether the refusal is reproducible. If frontier models quietly self-censor when the topic touches their own developer, it raises questions about hidden policy edge cases that users cannot see or audit. Because Claude is widely used for coding and research, such self-referential guardrails could affect trust in the model's behavior more broadly. One commenter reported asking Opus 5.6 for a joke about Dario Amodei and getting a reply that joked about the CEO running the company that made the model, then said they ran the test 50 times without a single refusal. Others noted the original claim never disclosed a baseline, i.e., how many jokes of other categories were also filtered out.

hackernews · babelfish · Dec 31, 21:12 · [Discussion](https://news.ycombinator.com/item?id=51138850)

**Background**: Anthropic trains Claude using Constitutional AI, a method in which the model critiques and revises its own outputs against a written list of principles (its published "constitution") rather than relying solely on human labels. This approach can produce refusals on topics that the principles touch indirectly, including the model's own developer and leadership, which is what the anecdote is probing. Such refusals are known informally as guardrails or self-censorship, and reproducibility testing is the usual way the community separates real policy behavior from one-off randomness.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback">Constitutional AI: Harmlessness from AI feedback - Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/claudes-constitution">Claude’s constitution - Anthropic</a></li>

</ul>
</details>

**Discussion**: The thread is largely skeptical: multiple commenters say they could not reproduce any refusal to joke about or roast Anthropic or Dario, and one calls the original post devoid of information for omitting a baseline of filtered jokes. Others seize on the anecdote as a sign that Anthropic has drifted from its safety-first identity, describing the restrictions as arbitrary policy. A link to a skeptical write-up further questioning the claim was also shared.

**Tags**: `#AI safety`, `#LLM guardrails`, `#Anthropic`, `#model behavior`, `#community discussion`

---

<a id="item-9"></a>
## [Nimony 6.0.0 released: first stable release of the Nim 3 compiler](https://nimony.org/version_6_0_0.html) ⭐️ 6.0/10

Nimony 6.0.0 has been announced as the first stable release of a new compiler implementation for Nim, with the project promising API compatibility across the entire 6.x series and roughly quarterly updates. The release adds declaration-checked generics, compiler plugins, unified concurrency, compile-time index checks, and its own machine-code backend. Nimony positions itself as the home of the "Nim 3" language — borrow checking, explicit nilability, sum types and checked generics — which could close long-standing memory-safety and generics gaps in Nim and make it more competitive for systems, embedded and game development. Because it sits alongside Nim 2 rather than replacing it, the release also forces the Nim community to reckon with a split compiler ecosystem and questions of governance and library support. Nimony is written in a subset of Nimony and Nim 2 so that either compiler can build the compiler itself, and a porting guide "from Nim 2 to Nimony" is still in development. The project is hosted in the nim-lang GitHub organization yet publishes on its own nimony.org site, which several readers found confusing, and the choice to use exceptions by default is being questioned given the stated focus on hard real-time embedded systems and game programming.

hackernews · SJMG · Dec 31, 16:39 · [Discussion](https://news.ycombinator.com/item?id=51135159)

**Background**: Nim is a general-purpose, multi-paradigm, statically typed and compiled systems programming language with Python-like syntax, originally developed by a team led by Andreas Rumpf. Nimony is a separate Nim implementation that serves as the incubator for what the project calls "Nim 3", adding incremental and parallel builds along with features such as borrow checking, explicit nilability and sum types. Rather than simply being a version bump, it is a parallel compiler line that promises a new language direction while Nim 2 continues to exist.

<details><summary>References</summary>
<ul>
<li><a href="https://nimony.org/version_6_0_0.html">Nimony 6.0.0: Speedrunning Nimony's development</a></li>
<li><a href="https://github.com/nim-lang/nimony">GitHub - nim -lang/ nimony : Nimony is a new Nim implementation that...</a></li>
<li><a href="https://nimony.org/">Nimony Manual</a></li>

</ul>
</details>

**Discussion**: Discussion was largely critical and confused rather than celebratory: some commenters said they abandoned Nim over the maintainer's habit of closing bug reports and being dismissive of constructive criticism, while others praised Nim's pleasant syntax and compact binaries but left because of thin, idiosyncratic library support. A recurring practical question was why Nimony needs a separate website instead of living under nim-lang.org, and one gamedev-oriented reader questioned why a project targeting hard real-time embedded systems and games would use exceptions by default.

**Tags**: `#nim`, `#programming-languages`, `#compilers`, `#open-source`, `#community`

---

<a id="item-10"></a>
## [Trump Signs Law Banning Chinese-Linked Cars and Auto Software Until at Least 2042](https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill) ⭐️ 6.0/10

On Wednesday, Donald Trump signed legislation that bans the manufacture, sale, and import in the US of vehicles plus certain automotive parts and software linked to China, Russia, Iran, or North Korea, a prohibition that lasts until at least 2042. The signing came alongside new tariffs on copper imports and follows the passage of the Connected Vehicle Security Act through both chambers of Congress. The ban effectively shuts the US market to Chinese automakers and connected-vehicle suppliers for more than 16 years, reshaping competition in the EV sector and forcing global carmakers and Tier-1 suppliers to rework software, chip, and component sourcing. Because the law reaches software and hardware, not just finished cars, its impact extends to automotive software developers and any supply chain with Chinese-linked content. The Connected Vehicle Security Act, championed by Representative John Moolenaar, targets vehicle connectivity system hardware and software as well as automated driving system software, building on a US Department of Commerce final rule issued in January 2025 that already restricted such Chinese- and Russian-linked technology. The measure is framed as a ban running until at least 2042, making it one of the longest-duration technology prohibitions the US has enacted, and China's Ministry of Commerce has already condemned it and cautioned US automakers including General Motors against actions that could undermine bilateral relations.

rss · The Guardian Business · Dec 31, 10:27

**Background**: Modern vehicles are effectively computers on wheels: they carry cellular modems, telematics units, cameras, and over-the-air update capability, which let manufacturers collect location and diagnostic data remotely. US officials argue that Chinese-linked connectivity hardware or software could be used by foreign governments to access or disable vehicles, and a similar concern led Israel to retire hundreds of Chinese-made Chery vehicles after cybersecurity probes found connectivity flaws. The US had already moved against Chinese and Russian vehicle connectivity and automated driving software through Commerce Department rulemaking, while Chinese EV makers have grown fast enough to rival the American auto industry on cost and scale.

<details><summary>References</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if... | The Guardian</a></li>
<li><a href="https://chinaselectcommittee.house.gov/media/press-releases/house-and-senate-pass-moolenaar-s-ban-on-chinese-autos">House and Senate Pass Moolenaar’s Ban on Chinese Autos</a></li>
<li><a href="https://www.trendforce.com/research/download/RP250124MK">Analysis of the Impact of U.S. Ban on Chinese Automotive Software ...</a></li>

</ul>
</details>

**Tags**: `#policy`, `#automotive`, `#electric-vehicles`, `#supply-chain`, `#national-security`

---

<a id="item-11"></a>
## [Niri 26.12 Released With Key-Release Shortcuts and Usability Fixes](https://lwn.net/Articles/1117144/) ⭐️ 5.0/10

Niri 26.12 is a new versioned release of the scrollable-tiling Wayland compositor, bundling a set of small but much-requested usability improvements rather than a major architectural change. The headline change is that key bindings can now be triggered on key release as well as key press, which means the Super key on its own can open an application launcher without remapping. Small default-behavior fixes like this are what turn a niche window manager into something people can actually live with day to day, and the enthusiastic Hacker News response shows the project has built a loyal, growing base of long-term users. For the broader Wayland desktop ecosystem, it is another sign that scrollable tiling is moving from experiment to mainstream alternative to grid-based layouts. The release is explicitly incremental, focused on polish of defaults and configuration ergonomics rather than new features. Niri is written in Rust on top of the Smithay compositor library, and the community thread notes that while the default configuration is considered good out of the box, some users still describe rough quirks to work around.

hackernews · ndr · Dec 31, 14:58 · [Discussion](https://news.ycombinator.com/item?id=51133629)

**Background**: A Wayland compositor is the display server of a Wayland system: it receives drawing damage from client applications, composites the final image, and controls the display, which means it also serves as the window manager. Niri arranges windows in an infinite horizontal scrolling strip per workspace instead of splitting the screen into a static grid — an approach inspired by PaperWM for GNOME Shell — with new windows appearing to the right and navigation happening by scrolling left and right. Because the project is relatively young, its releases tend to be judged on usability details and default behavior as much as on features.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/niri-wm/niri">GitHub - niri-wm/niri: A scrollable - tiling Wayland compositor. · GitHub</a></li>
<li><a href="https://linuxjunkies.org/guides/niri-scrollable-tiling-wayland">Try niri, the Scrollable-Tiling Wayland Compositor</a></li>
<li><a href="https://wiki.archlinux.org/title/Wayland">Wayland - ArchWiki</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is overwhelmingly positive and largely anecdotal, with users describing Niri as the first setup that felt natural on day one, praising its sensible defaults and simple config file, and reporting migrations from i3 and Hyprland that they say they could not undo. Several specifically welcomed the key-release shortcut feature as fixing their biggest setup annoyance, while a few acknowledged remaining quirks; the discussion is testimonial rather than technically deep.

**Tags**: `#Linux`, `#Wayland`, `#window manager`, `#desktop environment`, `#open source`

---

<a id="item-12"></a>
## [Woolworths says cyber-attack cost it $647 million](https://www.bbc.co.uk/news/articles/cm933gg8dwl2o?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

Woolworths, Australia's largest supermarket operator, disclosed that a cyber-attack forced it to take down its website earlier this month and has cost the company $647 million. Hackers gained access to the retailer's systems, prompting the site shutdown as part of its response. A near-billion-dollar hit at a major grocery retailer shows how quickly a security incident can translate into material business impact, well beyond IT costs, at companies that depend on online ordering and payment flows. It is likely to sharpen scrutiny of cyber-resilience practices across the retail and consumer-goods sector, where customer data and always-on digital storefronts are core to operations. The report provides little technical detail on the attack vector, whether customer or employee data was exfiltrated, or how the $647 million figure was calculated. The currency is not specified in the summary, and the figure appears to cover the broader operational impact of the website shutdown rather than a single disclosed fine or remediation cost.

rss · BBC Business · Dec 31, 01:52

**Background**: Woolworths is one of Australia's largest retailers, operating a national supermarket chain along with online grocery ordering and delivery services that generate a substantial share of its sales. A cyber-attack of this kind typically involves unauthorised access to internal systems, which can force companies to isolate or shut down public-facing services such as websites and apps to contain the intrusion. Such incidents are increasingly discussed in terms of incident response and business continuity rather than only data-breach notification, since prolonged downtime itself is costly for retailers.

**Tags**: `#cybersecurity`, `#incident-response`, `#retail-technology`, `#data-breach`, `#business-impact`

---

<a id="item-13"></a>
## [Spain's Solar Boom Hits 41.7GW, Renewables Now 60% of Capacity](https://www.theguardian.com/environment/2026/dec/31/spain-goes-all-out-for-solar-as-it-keeps-electricity-prices-low) ⭐️ 5.0/10

Spain has grown its solar PV installed capacity from 6.3GW in 2018 to 41.7GW in 2025, overtaking wind, with renewables now accounting for 60% of national power capacity. The government has paired this buildout with tax breaks for households that install renewables and green their homes, following earlier local council-tax reductions. Spain's experience is a real-world test of whether rapid solar deployment can shield consumers from fossil-fuel price shocks, a question now central to European energy policy amid the wars in Ukraine and Iran. It offers a concrete data point that aggressive renewables buildout plus household incentives can translate into lower, more stable wholesale electricity prices. A key nuance is that the 60% figure refers to installed capacity, the theoretical maximum output, not actual electricity generation, since solar's capacity factor is inherently lower than that of dispatchable plants. Grid-operator data also shows a rising cost on the other side of the ledger, with solar curtailment and balancing costs climbing as the buildout outpaces transmission and storage.

rss · The Guardian World · Dec 31, 15:38

**Background**: Installed capacity measures how much power plants could theoretically deliver at full output, while actual generation depends on the capacity factor — for solar, how much sunlight a site receives. Spain has long been one of Europe's sunniest and most solar-friendly markets, but earlier policy regimes imposed a controversial "sun tax" on self-consumption PV, which was later scrapped and replaced by incentives such as council-tax rebates and deductions for green home upgrades. Balancing a system with a very high share of solar requires transmission upgrades, storage and flexibility mechanisms, since output peaks midday and drops at sunset.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/environment/2026/dec/31/spain-goes-all-out-for-solar-as-it-keeps-electricity-prices-low">Sunny side up: Spain goes all out for solar as it keeps... | The Guardian</a></li>
<li><a href="https://www.saurenergy.com/solar-energy-news/spanish-customers-saved-17-billion-due-to-solar-over-18-months-but-grid-costs-and-risks-also-grew-12781578">Spanish Customers Saved €17 Billion Due to Solar over 18 months...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Capacity_factor">Capacity factor - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#renewable energy`, `#solar power`, `#energy policy`, `#grid infrastructure`, `#Spain`

---