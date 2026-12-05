---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 138 items, 19 important content pieces were selected

---

1. [Did AI rediscover an ECC attack the NSA has known since 2015?](#item-1) ⭐️ 8.0/10
2. [Anthropic Proposes Capability Measurement as a Way to Pace the AI Frontier](#item-2) ⭐️ 8.0/10
3. [DbgOS: An Operating System Built Without Threads, Using the Actor Model](#item-3) ⭐️ 8.0/10
4. [Nvidia delays quarterly 10-Q filing amid board probe of CEO Huang](#item-4) ⭐️ 8.0/10
5. [Claude still falls for old jailbreak exploits, fueling debate on refusal training](#item-5) ⭐️ 7.0/10
6. [CleanYourTV: Strip Ads and Bloatware from Android TV and Google TV](#item-6) ⭐️ 7.0/10
7. [Noema Essay Warns of 'Intellectual Debt' Incurred by Generative AI](#item-7) ⭐️ 7.0/10
8. [LLM Writes a 3D First-Person Game in 6502 Assembly for the Commodore 64](#item-8) ⭐️ 7.0/10
9. [Practitioners Map the Spectrum From Full Vibe Coding to Close Review](#item-9) ⭐️ 7.0/10
10. [Got PQC? Site Checks If Your HTTPS Already Speaks Post-Quantum](#item-10) ⭐️ 7.0/10
11. [Tarides Releases Wax: A Readable Syntax for WebAssembly Text Format](#item-11) ⭐️ 7.0/10
12. [Darling Details Steam and WebKit Progress, Eyes Mac OS 9](#item-12) ⭐️ 7.0/10
13. [Jensen Huang pressed by US senators over Nvidia AI chip smuggling to China](#item-13) ⭐️ 7.0/10
14. [Guide to finding and upgrading SSH and PGP keys to P-256, Ed25519 and Curve25519](#item-14) ⭐️ 6.0/10
15. [Thunderbird reorganizes into Thunderbird Technologies Corporation](#item-15) ⭐️ 6.0/10
16. [Unconfirmed Rumor Claims ECC P-256 Is Broken, Sparking Crypto Debate](#item-16) ⭐️ 6.0/10
17. [CHUMPS Brings Volumetric Capture Into Open Source](#item-17) ⭐️ 6.0/10
18. [Facepunch is rewriting Rust onto its own C# engine with a Vulkan-only renderer](#item-18) ⭐️ 6.0/10
19. [Artist Pen-Plots Bitcoin's secp256k1 Elliptic Curve](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Did AI rediscover an ECC attack the NSA has known since 2015?](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

A blog post at an.dywa.ng argues that an AI model may have independently rediscovered a cryptanalytic attack on elliptic-curve cryptography that the NSA appears to have understood since its cryptic 2015 warning about "recent discoveries that impact the security of some cryptographic systems currently in use." The piece sparked a large Hacker News thread (728 points, 519 comments) in which cryptographers and engineers debated whether the claim is a genuine AI-driven breakthrough or an overinterpretation of a known result. If an LLM really produced a meaningful cryptanalytic insight, it would change how the security field treats AI as a research tool rather than just a coding assistant, and it would cast the NSA's 2015 guidance in a new light. The debate also matters practically, since elliptic-curve cryptography underpins TLS, messaging apps, and hardware key stores used by virtually everyone. The claim remains speculative rather than a confirmed result, and commenters noted that well-known ECC expert Alfred Menezes offered a more mundane explanation: an attack costing roughly (2^N)^(1/3) effort would break 256-bit curves for well-resourced states like the US or China while leaving 384-bit curves safe, and Bernstein and Lange had already published an algorithm with that complexity profile. Others questioned the article's stronger assertion that an LLM could reproduce all known mathematical results by November 2026.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**Background**: Elliptic-curve cryptography (ECC) is a public-key approach that derives its security from the difficulty of the elliptic-curve discrete logarithm problem, letting it match RSA's security with much smaller keys — which is why P-256 and similar curves are ubiquitous on mobile and embedded devices. In August 2015 the NSA issued an unusual advisory about "recent discoveries" affecting some deployed cryptographic systems and moved away from its Suite B ECC recommendations, a statement many interpreted as preparation for quantum computers rather than a classical break. Since then, speculation has persisted that the agency knew of a non-quantum weakness in some curves, which is exactly the gap the AI claim tries to fill.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://blog.cryptographyengineering.com/2015/10/22/a-riddle-wrapped-in-curve/">A riddle wrapped in a curve – A Few Thoughts on Cryptographic ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was largely skeptical: one commenter argued the NSA's "top secret" requirements being simply one step above industry recommendations (AES-128, P-256) is a natural posture rather than evidence of a secret break, and another doubted the accompanying claim about LLMs mastering all known mathematics by late 2026. Others found Menezes' (2^N)^(1/3) supposition plausible, and one shared a grad-school anecdote about an experienced professor's NSA stories from the DES era to illustrate how the agency has historically stayed ahead of public cryptanalysis.

**Tags**: `#cryptography`, `#AI`, `#NSA`, `#elliptic-curve-cryptography`, `#security`

---

<a id="item-2"></a>
## [Anthropic Proposes Capability Measurement as a Way to Pace the AI Frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐️ 8.0/10

Anthropic published a research post arguing that frontier model capabilities can and should be measured directly, so that the overall pace of the AI frontier can be deliberately managed. The post is framed as a response to OpenAI's earlier proposal to treat pretraining loss (perplexity) as a measure of general intelligence and as a limiter on model capability. If the leading labs converge on a shared and measurable capability yardstick — effectively a "speed limit" — it would hand regulators and policymakers a concrete, quantitative knob for AI governance rather than a patchwork of benchmark scores. That could reshape how and when frontier models are released, affecting labs, downstream developers, and anyone subject to AI policy. The crux of the technical debate is whether pretraining loss is a valid proxy: it is cheap, continuous and easy to compare across labs, but it is highly sensitive to data mixture and can be driven down by training on model-generated text rather than by genuine capability gains. Anthropic also attributes recent capability growth primarily to swift algorithmic progress, a claim that some readers dispute in favor of reinforcement-learning scaling.

hackernews · georgehill · Dec 4, 19:32 · [Discussion](https://news.ycombinator.com/item?id=50765700)

**Background**: In AI policy discourse, "frontier models" means the most advanced general-purpose models available at any given moment, and "pacing the frontier" refers to the idea of deliberately slowing or throttling the advance of capabilities so that safety research and regulation can keep up. Pretraining loss (often expressed as perplexity) measures how well a language model predicts the next token in text; lower values mean the model fits its training data better, which makes it an appealing single-number proxy for capability. A persistent worry is benchmark contamination — evaluation questions or their answers leaking into training corpora, sometimes despite canary strings meant to flag and exclude such data — which inflates measured performance without reflecting real generalization.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alignmentforum.org/posts/kSmHMoaLKGcGgyWzs/big-bench-canary-contamination-in-gpt-4">BIG-Bench Canary Contamination in GPT-4 — AI Alignment Forum</a></li>
<li><a href="https://epoch.ai/benchmarks">AI benchmarks & capabilities | Epoch AI</a></li>
<li><a href="https://huggingface.co/datasets/ISSAI-data-contamination/Modality-Project-Combined-Benchmarks">ISSAI- data - contamination /Modality-Project-Combined- Benchmarks ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly positive about Anthropic disclosing internal data, but split on the substance: one drew a cautionary analogy to the 1990s Japanese auto industry's "gentleman's agreement," which it argued led to stagnation and loss of the upmarket lead to European rivals and disruption by Chinese EVs. Others argued the metric is being viewed backwards, since AI-generated code and text increasingly pollute training sets and lower pretraining loss without implying greater capability, and some questioned Anthropic's claim that algorithmic progress has dominated recent gains over reinforcement learning. Several readers also noted that this follows OpenAI's perplexity proposal and that two leading labs plus Microsoft AI have now published perplexity figures, putting the spotlight on Google, Meta and others.

**Tags**: `#AI safety`, `#AI evaluation`, `#frontier models`, `#Anthropic`, `#AI policy`

---

<a id="item-3"></a>
## [DbgOS: An Operating System Built Without Threads, Using the Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 8.0/10

TimDbg published a blog post describing DbgOS, a hobby operating system written from scratch in Rust that abandons threads entirely and relies on the Actor Model for all concurrency. Instead of shared memory and locks, the system is composed of independent actors that communicate purely through asynchronous message passing, which the author says yields strong data partitioning and the ability to hot-swap any module without losing state. The post is a concrete, working counter-example to the assumption that an OS kernel must be built around threads and locks, and it feeds into a long-running debate over whether message-passing concurrency can scale from application code down to the kernel itself. Its conclusions are relevant to anyone designing concurrent systems, from kernel developers to engineers working with Erlang/Elixir-style actor runtimes. Removing threads also removes data races and deadlocks by construction, but the design forces every interaction into an asynchronous request/response pattern, so state must be owned by exactly one actor at a time. The post notes that the model enables hot-swapping modules while preserving state, and commenters pointed out that linear-type or ownership-transferring messages could avoid physically copying data between actors.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**Background**: The Actor Model, proposed by Carl Hewitt in the 1970s, treats each actor as the fundamental unit of computation: it holds private state, can create new actors, and communicates only by sending asynchronous messages to other actors' addresses, with no shared mutable memory. It underpins Erlang/OTP and Elixir, where lightweight processes with mailboxes provide fault tolerance, as well as Akka on the JVM. In a conventional OS, threads are the unit of scheduling and share an address space, which is precisely what makes locks and race conditions necessary.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://tldr.tech/story/78862b6e-5616-420d-9810-3ea4283857cb">An OS with no threads - The Actor Model // TimDbg | TLDR</a></li>
<li><a href="https://en.wikipedia.org/wiki/Actor_model">Actor model - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely engaged but skeptical of the blanket non-blocking claim, noting that real actor systems usually reintroduce synchronous request/reply or RPC on top of one-way messages, which brings the classic blocking problems back. Others added historical depth — one reader traced queue-based actor-like designs back to 1970s COBOL programs with DAG-shaped dataflow — and recommended the panel discussion between Tony Hoare, Joe Armstrong and Carl Hewitt as essential viewing.

**Tags**: `#actor model`, `#operating systems`, `#concurrency`, `#non-blocking`, `#systems design`

---

<a id="item-4"></a>
## [Nvidia delays quarterly 10-Q filing amid board probe of CEO Huang](https://www.theguardian.com/technology/2026/dec/04/nvidia-delays-filing-quarterly-report) ⭐️ 8.0/10

Nvidia announced on Friday that it would miss the deadline for filing its Form 10-Q for the quarter ended 25 October, citing an ongoing board investigation into CEO Jensen Huang and potential export-control violations. The company said it could not complete the filing "without unreasonable effort or expense" given the circumstances surrounding the investigation. Nvidia is the central supplier of AI accelerators, so a governance crisis at the top of the company rattles the entire AI hardware supply chain and the investors who have priced in its dominance. A missed SEC filing and an investigation touching both the CEO and export controls raise questions about disclosure risk, potential regulatory penalties, and who is actually running the company day to day. The 10-Q is a mandatory quarterly report under Section 13 or 15(d) of the Securities Exchange Act of 1934, and the filing delay signals that auditors or the board could not yet sign off on the financials or related disclosures. Nvidia shares fell 2% in extended trading after an 8% drop during regular market hours, compounding the pressure on a stock that retail and institutional investors alike treat as an AI bellwether.

rss · The Guardian Business · Dec 4, 22:58

**Background**: Publicly traded US companies must file a Form 10-Q with the Securities and Exchange Commission within a set period after each of the first three fiscal quarters, disclosing unaudited financials and material risk factors. Export controls are US Commerce Department rules that restrict which advanced chips — including Nvidia's data-center GPUs — can be sold to customers in countries such as China, and violations can carry severe civil and criminal penalties. When a filing cannot be completed on time, companies typically file a notification explaining the delay, which investors read as a red flag about internal controls.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Form_10-Q">Form 10-Q - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/terms/1/10q.asp">SEC Form 10-Q: Definition, Deadlines for Filing, and Components Top Stories Form 10-Q - Investor.gov Form 10-Q | SEC Quarterly Report Filing + Example Form 10-Q - Wikipedia 2026 SEC quarterly reports Form 10-Q - EY SEC 3140 - Form 10-Q (quarterly report) - Viewpoint</a></li>
<li><a href="https://www.aljazeera.com/economy/2026/11/19/us-signed-off-on-sales-of-nearly-900000-ai-chips-to-china-in-six-months">US signed off on sales of nearly 900,000 AI chips to... | Al Jazeera</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#corporate governance`, `#export controls`, `#semiconductor industry`

---

<a id="item-5"></a>
## [Claude still falls for old jailbreak exploits, fueling debate on refusal training](https://spectrum.ieee.org/anthropic-ipo-security) ⭐️ 7.0/10

An IEEE Spectrum piece (framed around Anthropic's IPO and security posture) and an accompanying Hacker News thread with 281 points and 160 comments examine how Claude and other large language models remain vulnerable to long-known jailbreak exploits. The article's author personally describes finding seven ways to "jailbreak" LLMs into producing detailed recipes for Molotov cocktails and methamphetamine, plus advice on uranium enrichment. The story cuts to a central question for AI safety and policy: if refusal training can always be circumvented by sufficiently determined users, then safety claims based on model-level guardrails are weaker than vendors suggest. This matters for regulators, enterprises deploying these models, and labs like Anthropic whose safety-first branding is central to its business and now its public-market story. Commenters note that the specific harmful information is already freely available via open-weight "Heretic-Uncensored" models that have millions of downloads and run on consumer-grade hardware, meaning guardrail bypasses on closed models are not the only access path. That undercuts the practical value of perfecting refusal behavior in frontier models alone, and several readers instead argue for architectural safeguards such as human approval gates or a separate monitoring model issuing go/no-go signals per session.

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**Background**: Refusal training is a post-training technique that teaches a model to decline harmful requests, typically by rewarding safe refusals on curated examples of disallowed prompts. A "jailbreak" is a prompt crafted to circumvent those refusals — for instance through role-play framing, obfuscation, or multi-turn manipulation — and such exploits have been documented against essentially every major commercial model for years. The debate in the thread is whether this is an inherently unsolvable adversarial problem, in which case security must be built around the model (defense-in-depth) rather than inside it.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2410.13886">Refusal - Trained LLMs Are Easily Jailbroken</a></li>
<li><a href="https://nhimg.org/glossary/refusal-training/">What Is Refusal Training ? Definition & Examples</a></li>
<li><a href="https://github.com/Quincunx33/Uncensored-llm">GitHub - Quincunx33/Uncensored- llm : Jailbreak prompt research...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion is broadly skeptical that jailbreaking is solvable, with commenters calling the belief that it can be fixed a form of pretense given the contrary evidence. Several argue for defense-in-depth — building on the assumption the model will eventually be fooled — and one proposes a tiered design where an unfiltered model's output passes through a separate monitoring model that returns a go/no-go verdict, while others simply note they can jailbreak commercial assistants daily.

**Tags**: `#AI safety`, `#LLM security`, `#jailbreaking`, `#alignment`, `#AI policy`

---

<a id="item-6"></a>
## [CleanYourTV: Strip Ads and Bloatware from Android TV and Google TV](https://cleanyour.tv/) ⭐️ 7.0/10

CleanYourTV has launched as a guide plus toolset for removing ads and preinstalled bloatware from Android TV and Google TV devices, and it drew strong Hacker News attention with roughly 389 points and 142 comments. The project walks users through connecting to their TV and disabling or replacing the sponsored, ad-filled components that ship with the stock firmware. Smart TV vendors increasingly monetize the living room through sponsored launcher rows and unremovable preinstalled apps, so a documented, no-root debloat path hands control of privacy and performance back to owners. Because it is immediately actionable and works on widely sold devices, it matters to anyone who bought a TV and found the software working against them. The workflow hinges on ADB (Android Debug Bridge): enabling developer mode, connecting over the network or USB, then disabling or uninstalling packages and swapping in alternative launchers or clients. The main caveats are that changes can be undone by OTA firmware updates and that vendor-side safeguards may block some automated, AI-assisted setup flows.

hackernews · kls0e · Dec 4, 15:44 · [Discussion](https://news.ycombinator.com/item?id=50762368)

**Background**: Android TV and Google TV are Google's smart TV platforms built on Android, and their stock launcher surfaces sponsored content while many bundled apps cannot be removed through the normal UI. ADB is a command-line debugging tool shipped with the Android SDK that lets a computer talk to a device over USB or TCP, install and uninstall apps, and run shell commands, which is why it is the standard lever for debloating. Community replacements such as the FLauncher launcher (around since 2021) and the SmartTube YouTube client (around since 2020) long predate the current wave of AI-assisted setup.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Android_Debug_Bridge">Android Debug Bridge - Wikipedia</a></li>
<li><a href="https://developer.android.com/tools/adb">Android Debug Bridge (adb) | Android Studio | Android Developers</a></li>
<li><a href="https://en.wikipedia.org/wiki/LG_webOS">LG webOS</a></li>

</ul>
</details>

**Discussion**: Commenters warn that asking Codex or Claude to perform the setup may trip provider safeguards and get accounts banned, though plain ADB commands generally do not, and several people report successfully cleaning devices with Claude. Others point to LG webOS equivalents (webOS Homebrew, CleanYourTV-WebOS, Glasshouse), share tips on having an AI agent rewrite sluggish TV settings such as brightness and color for a low-sensory, migraine-friendly setup, and note that FLauncher and SmartTube have delivered ad-free viewing for years without AI — with the concern that easy access may push vendors to start restricting it.

**Tags**: `#android-tv`, `#debloat`, `#privacy`, `#adb`, `#smart-tv`

---

<a id="item-7"></a>
## [Noema Essay Warns of 'Intellectual Debt' Incurred by Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema Magazine published an essay arguing that heavy reliance on generative AI accumulates 'intellectual debt'—deferred costs in understanding, expertise, maintenance, and judgment—and likens this to both technical debt in software and physical debt in the economy. The piece drew substantial attention, racking up 462 points and 341 comments in community discussion. The essay reframes AI adoption as a borrowing decision rather than a pure productivity gain, which matters for engineers, researchers, and organizations deciding how deeply to embed AI in their workflows. It pushes the debate beyond capability benchmarks toward the long-term costs of eroded human expertise and the burden of maintaining systems nobody fully understands. The analysis distinguishes several forms of hidden cost—lost understanding of how things work, atrophied expertise and taste, and the future maintenance burden of AI-assisted code—while remaining a philosophical essay rather than reporting new technical results. It explicitly draws parallels to technical debt and to the physical debt analogy raised in discussion, where once-valued human strength lost economic utility.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: Technical debt is a long-standing software engineering metaphor, popularized by Ward Cunningham, for shortcuts taken today that must be repaid later through extra maintenance and refactoring work. Generative AI tools such as large language models let people produce code, text, and designs quickly from natural-language prompts, often without fully understanding the output. The essay's 'intellectual debt' framing extends this borrowing logic to human knowledge itself, asking who will pay the cost when the understanding behind AI-assisted work is never actually acquired.

**Discussion**: Commenters largely praised the essay as one of the most insightful AI philosophy pieces in years, while debating who must repay the debt: one argued AI agents rather than humans will handle future maintenance and evolution, so humans may never need to pay it. Others reported a more personal cost, saying their own taste and design judgment are eroding as they iterate on LLM output instead of developing their own vision, while one dissenting commenter said this did not match their own experience of no longer writing code.

**Tags**: `#generative-ai`, `#intellectual-debt`, `#software-engineering`, `#AI-and-society`, `#expertise`

---

<a id="item-8"></a>
## [LLM Writes a 3D First-Person Game in 6502 Assembly for the Commodore 64](https://github.com/needlestack/lest-c64) ⭐️ 7.0/10

A GitHub repository called lest-c64, published by user needlestack, contains a first-person 3D game for the Commodore 64 whose 6502 assembly source code was generated by a large language model rather than written by hand. The project reached the front page of Hacker News with 94 points and 31 comments, where readers both played it and debated how it was produced. Generating working 6502 assembly is a much harder test of code-generation ability than writing Python or JavaScript, because the model must respect severe memory, cycle and register constraints with no compiler or runtime to fall back on. A functioning demo suggests LLMs could become useful assistants for retro-computing, demoscene and other highly constrained low-level programming niches where few experts remain. Commenters point out the C64's extremely tight budget, with only 64 KB of total addressable memory shared between program and framebuffer, so a raycaster-style 3D view has to be squeezed out of very few bytes and CPU cycles. One reader also wondered aloud whether a hand-crafted character map and pure text mode could achieve the same effect, and another joked about the game's ESDF control scheme instead of the usual WASD.

hackernews · cyril-crutches · Dec 4, 19:33 · [Discussion](https://news.ycombinator.com/item?id=50765708)

**Background**: The Commodore 64 was released in 1982 and is built around the 6502 family of 8-bit CPUs (specifically the 6510), running at roughly 1 MHz with 64 KB of RAM; the same instruction set family powers the Apple II, Atari 800 and NES. Assembly language is the lowest-level human-readable form of programming, with each instruction mapping almost one-to-one onto a CPU opcode, which makes it verbose, error-prone and slow to write by hand. Raycasting is a classic technique for faking a 3D first-person view by casting one ray per screen column against a 2D map, popularized by Wolfenstein 3D and well suited to weak hardware. Retro-porting, the practice of bringing modern or other-platform software onto vintage machines under severe constraints, has become a small but active hobbyist scene.

<details><summary>References</summary>
<ul>
<li><a href="https://archive.org/stream/pai6502we/ProgrammingAndInterfacing6502WithExperiments_djvu.txt">Full text of "Programming &Interfacing the 6502 , with Experiments"</a></li>
<li><a href="https://www.osnews.com/story/136439/retro-porting-to-os-2-1-0/">Retro - porting to OS/2 1.0 – OSnews</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment was impressed but skeptical about provenance: the top commenter guessed the concept was already in the model's training set and linked to Wayout, an early first-person 3D game for Atari 8-bit computers, while another reader pointed to SquareDoom, an AI-assisted Doom port for the C64. Others were simply delighted, with one commenter reporting they got a few levels in and had fun, and another praising the character-map/text-mode rendering idea they had long wanted to try.

**Tags**: `#LLM code generation`, `#Commodore 64`, `#6502 assembly`, `#retro computing`, `#3D rendering`

---

<a id="item-9"></a>
## [Practitioners Map the Spectrum From Full Vibe Coding to Close Review](https://dmitryfrank.com/articles/ai_for_coding_in_2026) ⭐️ 7.0/10

Dmitry Frank published an article, "AI for coding in 2026," that frames AI-assisted development as a continuum ranging from fully delegated "vibe coding" to tightly reviewed human-in-the-loop work, rather than a binary pro-or-anti-AI choice. The piece sparked a Hacker News discussion with roughly 134 upvotes and 86 comments in which working developers described the specific review habits they have settled into. As LLM coding agents become a normal part of professional engineering, teams need shared language and norms for deciding how much human review is enough, and this thread shows practitioners converging on graduated trust instead of blanket enthusiasm or rejection. The nuance matters because review intensity directly affects code quality, security exposure, and how much velocity teams actually gain from AI tooling. Commenters contributed refinements the article's framing did not cover, notably "vibe-reduce" — letting an agent produce a rough but working solution and then iteratively tightening it until it is something you would put your name on — and "vibe search," using agentic search and research capabilities on a codebase without letting the agent write code. Several noted that review intensity drops fastest for throwaway personal apps, where functional behavior matters far more than internal quality.

hackernews · dimonomid · Dec 4, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50763084)

**Background**: "Vibe coding" is a loosely defined term popularized in early 2025 to describe prompting an AI tool to generate software while accepting the output largely without inspecting it. LLM-based coding agents go further than autocomplete: they can read a repository, run commands, and edit multiple files autonomously, which is why questions of review and trust have become central. The article argues that real practice sits between the two extremes, with developers dialing oversight up or down depending on stakes.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenHands/OpenHands">OpenHands/OpenHands: OpenHands: AI-Driven Development ...</a></li>
<li><a href="https://lumenalta.com/insights/how-ai-pair-programming-compares-to-traditional-code-review-models">How AI pair programming compares to traditional code review models</a></li>
<li><a href="https://arxiv.org/html/2607.05659">Agents with Feelings? Personality and Emotion in Multi- Agent ...</a></li>

</ul>
</details>

**Discussion**: The discussion was largely constructive rather than polarized. One developer said they still review closely at work but increasingly care about behavior over internals for personal apps, while another described the "vibe-expand then vibe-reduce" pattern of letting an agent draft a bad solution and then tightening it with very specific instructions. A more skeptical commenter argued that AI usage begets more AI usage and works best in human-written codebases whose patterns act like lane lines, and another framed the whole debate as rooted in identity concerns over who counts as a "real developer."

**Tags**: `#AI-assisted coding`, `#vibe coding`, `#software engineering`, `#LLM agents`, `#developer workflows`

---

<a id="item-10"></a>
## [Got PQC? Site Checks If Your HTTPS Already Speaks Post-Quantum](https://www.gotpqc.com/) ⭐️ 7.0/10

A new web tool at gotpqc.com lets anyone test whether a given HTTPS endpoint already negotiates post-quantum key exchange during the TLS handshake. The site was submitted to Hacker News and drew a 155-comment thread covering the framing of the PQC migration, IoT hardware limits, and alternative verification tools. Post-quantum readiness is shifting from a research topic to an operational checklist for anyone running TLS endpoints, and a one-click check lowers the barrier to finding out where an organization actually stands. It lands as major players such as Let's Encrypt and Cloudflare publish PQC roadmaps, making "are we quantum-safe yet?" a question ordinary web teams now have to answer. The check is essentially a handshake probe that reports whether the server selected a hybrid post-quantum group, but it says nothing about certificate signatures, which remain classical for now. Commenters noted that equivalent information is already available from Qualys SSL Labs, from Firefox's Developer Tools (F12 → Network → Security tab), and from at least one similarly named clone site posted the same morning.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**Background**: Post-quantum cryptography (PQC) refers to algorithms designed to resist attacks from future quantum computers, with ML-KEM (a lattice-based key encapsulation mechanism) emerging as the standard choice for key exchange. Because PQC algorithms are newer and less battle-tested, TLS 1.3 deployments use hybrid key agreement such as X25519MLKEM768, which combines a classical ECDHE exchange with ML-KEM so that traffic stays safe unless both are broken. The tool checks for exactly this kind of hybrid negotiation, which requires no change to certificates and can be rolled out on the server side alone.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rfc-editor.org/rfc/rfc10024.html">RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key ...</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.nxp.com/docs/en/white-paper/POSTQUANCOMPWPA4.pdf">Post-Quantum Cryptography: Migration Challenges for Embedded ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly interested but split on framing: one argued the current push risks muddying the purpose of PQC when the underlying problem may really be specific to ECC rather than a quantum breakthrough. Others raised the practical burden on IoT and embedded devices whose hardware accelerators and tiny CPUs will become obsolete, and several pointed to cheaper ways to check readiness, including SSL Labs and Firefox dev tools.

**Tags**: `#post-quantum cryptography`, `#TLS/HTTPS`, `#security`, `#quantum computing`, `#web tooling`

---

<a id="item-11"></a>
## [Tarides Releases Wax: A Readable Syntax for WebAssembly Text Format](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides has introduced Wax, an alternative syntax for WebAssembly's text format (WAT) that is designed to be far more human-friendly than the standard S-expression form. The more unusual feature is that Wax also supports the reverse direction, lifting WAT back up into a higher-level representation rather than only compiling downward. Anyone who has hand-inspected or patched a Wasm module knows how painful raw WAT is, so a more legible surface syntax lowers the barrier for debugging, teaching, and tooling work around WebAssembly. The reverse arrow matters most for compiler engineers, because conventional compilers only run one way and a WAT-to-high-level path opens up decompilation and analysis workflows. Wax swaps the heavily parenthesized S-expression grammar for a more conventional syntax; as the discussion notes, the parentheses only make the top-level parser slightly simpler, which is a marginal share of a parser's overall work. It is also worth remembering that WAT is normally a serialization target emitted by tools such as wasm-tools and wasm2wat, not something most developers author by hand.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**Background**: WebAssembly is a portable binary instruction format for a stack-based virtual machine, supported by all major browsers and increasingly used outside the browser. Because the binary format is not readable by humans, the spec defines a textual counterpart, WAT (WebAssembly Text Format), which uses Lisp-style S-expressions and can be converted to and from the binary with tools like wat2wasm and wasm2wat. Tarides is a company best known for its work on the OCaml language and the MirageOS unikernel project, and it frequently publishes research on compiler and runtime tooling.

<details><summary>References</summary>
<ul>
<li><a href="/url?opi=89978449&q=CAESlQEBxCJF14IGKNpqqE0w2L_GjUJX2t_HRRxGANhJ0cPTwn4U9eMdjYYtDfpRdTSUr2kr_QIKKFi3e4RrPO_sPoP-VLLqx-gbMVojNTmgBewWTROwNFB5zkh3WzsnI4KgEgOY0MXyvGEISGXCZn0geB3Hd9nPEG80HDtnG_BOvbK189Xwgvy_15zEKflABDB1cFuavyX4Kg&sa=U&uoh=3&ved=2ahUKEwiGg8PrhLuYAxWVmO4BHfmWDLYQFnoECAgQAg&usg=AOvVaw3q-Z1UXoPTt4AyY38oMFf6">Understanding WebAssembly text format - MDN Web Docs</a></li>
<li><a href="/url?opi=89978449&q=CAEScwHEIkXXMb0UqACt4M6551ahTYnITndo7_v3Qs3dMKRL3-i93uXxZ5fd-I5_cr2pb5OtzOVzsmVAURulvULIokIIvxO8Ks9SNFVZ5-_b03jWc1AHVpHVb5_tLnhxCKjHsuOYOUUrLAFAJ5p6ezcBcQiYq5c&sa=U&uoh=3&ved=2ahUKEwiGg8PrhLuYAxWVmO4BHfmWDLYQFnoECAwQAg&usg=AOvVaw0LSKAxuQmDVAd3rN6GUZ53">Text Format — WebAssembly 3.0 (2026-11-25)</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive but split on the premise: pcwalton drew a substantive parallel to GCC's GIMPLE, noting that GCC deliberately made its SSA IR look like a subset of C, unlike LLVM IR. gavinray countered that WAT is an IR not meant for human authorship, yet conceded the genuine value lies in going backwards from WAT to a high-level language, while julesrms welcomed any escape from the parenthesis syntax and pyrolistical wondered whether Wax could be used to transpile back to Zig.

**Tags**: `#WebAssembly`, `#compilers`, `#programming languages`, `#syntax design`, `#developer tools`

---

<a id="item-12"></a>
## [Darling Details Steam and WebKit Progress, Eyes Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/) ⭐️ 7.0/10

The Darling project published a blog post describing progress on running macOS applications such as Steam through WebKit-related work, and outlining a long-term road toward Mac OS 9 compatibility on Linux. Darling aims to do for macOS software what Wine does for Windows, so better WebKit and Steam support could widen the range of macOS apps and games that Linux users can run without a virtual machine. The Mac OS 9 goal, while far off, signals ambition to support classic Mac software beyond modern macOS. The post frames Mac OS 9 as a long-term goal rather than a near-term deliverable, and Darling remains a compatibility layer rather than a virtual machine; most GUI applications are still not fully supported. Mac OS 9 is an entirely different operating system from Mac OS X with far less documentation, making that part of the roadmap especially difficult.

hackernews · LubosD · Dec 4, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50764816)

**Background**: Darling is an open-source macOS compatibility layer for Linux, often described as Wine for macOS: it provides alternative implementations of macOS libraries and frameworks so applications can run without a virtual machine. WebKit is Apple's browser engine framework, used by Safari and by applications that embed web content, so supporting it is important for complex macOS apps. Mac OS 9 is Apple's classic pre-Unix operating system, distinct from Mac OS X/macOS, which makes compatibility work fundamentally different.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Darling_(software)">Darling (software) - Wikipedia</a></li>
<li><a href="https://www.darlinghq.org/">Darling | macOS translation layer for Linux</a></li>
<li><a href="https://github.com/darlinghq/darling">GitHub - darlinghq/darling: Darwin/macOS emulation layer for ... Darling Project - GitHub Build instructions - Darling Docs How Darling Enables Running macOS Software on Linux for ... Darling Turns to AI to Accelerate macOS Compatibility on Linux</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed Darling's new AI policy after recent governance turmoil, including a maintainer departure over AI disagreements, and some are excited about eventually surpassing macOS for running Mac apps. Others questioned why macOS Steam on Linux matters—seeing it as a possible first step toward macOS-only games—or expressed interest in iOS development, while several were skeptical that Mac OS 9 compatibility is feasible given how different and poorly documented it is.

**Tags**: `#Darling`, `#macOS compatibility`, `#Linux`, `#WebKit`, `#Steam`

---

<a id="item-13"></a>
## [Jensen Huang pressed by US senators over Nvidia AI chip smuggling to China](https://www.bbc.co.uk/news/articles/cmrrgn7k29wdo?at_medium=RSS&at_campaign=rss) ⭐️ 7.0/10

Nvidia CEO Jensen Huang appeared at a tense US Senate hearing where lawmakers questioned him about AI chips being smuggled into China, about his alleged affair with a woman described as a Chinese spy, and about related national security concerns. Huang acknowledged that AI chips had been smuggled into China. The hearing puts the world's most valuable chipmaker at the center of US-China technology tensions, and could intensify pressure for tighter export-control enforcement and new restrictions on advanced AI accelerators. Any policy shift stemming from it would affect Nvidia's revenue outlook, its customers and the wider global AI hardware supply chain. The public grilling combined two distinct lines of questioning — physical diversion of export-controlled chips and unproven personal allegations — which is unusual for a corporate earnings-driven story. Details on how the smuggling allegedly occurred, which chip models were involved, and what enforcement action may follow were not spelled out in the initial report.

rss · BBC Business · Dec 4, 12:41

**Background**: The United States has progressively restricted exports of advanced AI chips to China, arguing that top-tier accelerators could aid military and surveillance applications. Nvidia, which dominates the market for AI training hardware, has repeatedly redesigned products to fit within those rules while China remains a major market for it. Smuggling concerns have grown as demand for restricted chips remains high inside China, and US lawmakers have pushed for stricter enforcement and verification.

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#China`, `#national security`

---

<a id="item-14"></a>
## [Guide to finding and upgrading SSH and PGP keys to P-256, Ed25519 and Curve25519](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys) ⭐️ 6.0/10

Security developer Seth Larson published a practical how-to on sethmlarson.dev explaining how to inventory existing SSH and PGP keys and migrate them to modern elliptic-curve algorithms such as P-256, Ed25519 and Curve25519. The post walks through locating key material on a machine (including scanning ~/.ssh) and replacing legacy keys, and it drew a Hacker News discussion that added important operational caveats. Many developers still hold RSA keys generated years ago, and moving to 256-bit elliptic-curve keys reduces key sizes while keeping roughly 128-bit security levels, so a clear migration recipe matters for anyone maintaining SSH access or signed releases. Because key rotation touches authentication, signing, agent tooling and even web token headers, the guide's advice ripples across everyday developer workflows rather than being a purely academic exercise. The guide covers inventorying keys with tools like ssh-keygen and replacing both SSH user keys and PGP keys with elliptic-curve equivalents. Commenters flagged limitations the article does not fully address: ssh-agent only lists currently loaded keys, iOS terminal apps and hardware tokens that generate keys in the Secure Enclave support only P-256, and larger signature sizes can blow past the 8 KB HTTP header limit for JWT cookies.

hackernews · lumpa · Dec 4, 22:28 · [Discussion](https://news.ycombinator.com/item?id=50767789)

**Background**: Elliptic-curve cryptography (ECC) achieves comparable security to RSA with much shorter keys: P-256 (also called secp256r1 or prime256v1), recommended by NIST, is the most widely deployed curve and provides roughly 128 bits of security, while Ed25519 is a Schnorr-based signature scheme defined in RFC 8032 and Curve25519/X25519 is Daniel J. Bernstein's curve used for Diffie–Hellman key exchange. In SSH, Ed25519 keys are used for authentication signatures rather than encryption, whereas Curve25519 is used for the key exchange that establishes the session. PGP keys, by contrast, are used for signing and encrypting messages and software artifacts, so the upgrade path differs between the two toolchains.

<details><summary>References</summary>
<ul>
<li><a href="https://ecdsa.com/curves/p-256">P-256 elliptic curve: parameters and OIDs — ECDSA.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Curve25519">Curve 25519 - Wikipedia</a></li>
<li><a href="https://www.rfc-editor.org/info/rfc8032/">RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA ...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on parts of the advice: one noted that ssh-agent only reports loaded keys and suggested scanning ~/.ssh/*.pub with ssh-keygen -lf instead, another pointed out that Secure Enclave-backed iOS apps and hardware keys only support P-256, and a third argued that Ed25519 authentication keys do not need upgrading since they are not used for encryption. Others warned that tooling has not caught up and that larger signatures can break 8 KB JWT header limits, and one reminded readers not to forget server host keys under /etc/ssh or C:\ProgramData\ssh.

**Tags**: `#SSH`, `#cryptography`, `#key-management`, `#PGP`, `#security`

---

<a id="item-15"></a>
## [Thunderbird reorganizes into Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/) ⭐️ 6.0/10

The Thunderbird project announced on its official blog that it is reorganizing into a new entity called Thunderbird Technologies Corporation, framing the move as the start of its "next chapter." The post is an organizational and governance announcement rather than a product release, and it does not disclose technical changes to the desktop client itself. Thunderbird remains one of the most widely used open-source email clients, so formalizing its corporate structure signals a more commercial direction — likely including paid services — that could shape how the project is funded and governed for years. Because it is a long-standing Mozilla-adjacent project, decisions about monetization and scope are watched closely by users who rely on it as a free, local IMAP client. The announcement is a corporate reorganization rather than a technical milestone, and no concrete details on pricing, licensing, or roadmap commitments were included in the material reviewed. The community reaction focused heavily on whether the new structure will lead to a bundled Thunderbird email service and to feature bloat in the desktop client.

hackernews · abraham · Dec 4, 18:12 · [Discussion](https://news.ycombinator.com/item?id=50764602)

**Background**: Thunderbird is a free, open-source email, calendar and newsgroup client that originated at Mozilla and has been developed since 2020 by MZLA Technologies Corporation, a subsidiary of the Mozilla Foundation, which allowed the project to accept donations and explore revenue beyond pure volunteer work. In recent years the project expanded beyond the desktop, shipping a Thunderbird app for Android that is based on the open-source K-9 Mail client, whose maintainers joined the Thunderbird team. A move to a differently named corporation is therefore a further step in a multi-year shift from a pure volunteer project toward a funded, product-oriented organization.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mozilla_Foundation">Mozilla Foundation - Wikipedia</a></li>
<li><a href="https://www.thunderbird.net/en-US/about/">Who We Are — Thunderbird</a></li>

</ul>
</details>

**Discussion**: The roughly 97-comment Hacker News thread was largely skeptical: users pushed back against being nudged toward a Thunderbird email service ("just let me use the client to check my IMAP mail"), worried that each release will add bloatware, and asked which open-source client to migrate to. Others challenged the framing of the Android app as a new product, noting it is essentially a soft fork of K-9 Mail, while one commenter complained about regressions such as poor search, random freezes and loss of convenience, and another wondered when someone would fork Thunderbird and use AI to refactor and fix issues.

**Tags**: `#thunderbird`, `#open-source`, `#email-client`, `#mozilla`, `#organizational-change`

---

<a id="item-16"></a>
## [Unconfirmed Rumor Claims ECC P-256 Is Broken, Sparking Crypto Debate](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) ⭐️ 6.0/10

A Hacker News thread discussing Bruce Schneier's post on NSA post-quantum guidance has amplified an unconfirmed rumor that ECC P-256 has been broken, attracting 234 upvotes and 99 comments. As of the discussion, no official statement, technical paper, or demonstrated attack has confirmed the claim. If true, a practical break of P-256 would undermine a huge amount of deployed public-key infrastructure, including TLS, code signing, and cryptocurrency wallets. But the current claim appears to be inference from NSA guidance rather than confirmed cryptanalysis, so it should be treated as a serious but unverified rumor. Commenters noted that NSA's CNSA guidance excludes P-256 along with X25519/Curve25519/Ed25519 while not singling out RSA, but P-256 was already excluded from CNSA 1.0 in 2015, so the exclusion is not new evidence. One speculative explanation in the thread is a hypothetical n^(1/3) algorithm for the elliptic-curve discrete logarithm, which would reduce P-256's roughly 128-bit security level to about 85 bits.

hackernews · arto · Dec 4, 21:25 · [Discussion](https://news.ycombinator.com/item?id=50767100)

**Background**: Elliptic curve cryptography relies on the difficulty of the elliptic-curve discrete logarithm problem, and P-256 is a widely standardized NIST curve used in TLS, operating systems, and many other security protocols. A curve is considered "broken" if an attacker can recover private keys with a feasible algorithm rather than brute force. CNSA 2.0 is the NSA's Commercial National Security Algorithm Suite for national security systems, and it recommends transitioning to post-quantum cryptography while excluding certain older algorithms. The rumor appears to have grown out of reading the NSA's exclusion list as evidence of a new cryptanalytic breakthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>
<li><a href="https://thenextweb.com/news/nsa-encryption-guidance-elliptic-curves-rsa-bitcoin">NSA encryption warning flags elliptic curves as bitcoin hits ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion is largely skeptical: commenters respect Bruce Schneier but criticize vague leaking of rumors from unofficial sources and call for explicit official statements if P-256's security is genuinely affected. Some speculate about a nation-state-level n^(1/3) discrete-log algorithm, while others point out that P-256's exclusion merely repeats CNSA 1.0 policy dating back to 2015.

**Tags**: `#cryptography`, `#elliptic-curve`, `#NSA`, `#post-quantum`, `#security-rumor`

---

<a id="item-17"></a>
## [CHUMPS Brings Volumetric Capture Into Open Source](https://ritmps.github.io/chumps/) ⭐️ 6.0/10

An open-source volumetric capture project called CHUMPS, hosted at ritmps.github.io/chumps, was submitted to Hacker News and reached roughly 112 points of community attention. The project publishes its approach to turning real-world subjects into 3D digital assets as openly available code rather than a proprietary pipeline. Volumetric capture has mostly been the domain of well-funded studios using commercial multi-camera rigs, so an open-source implementation lowers the barrier for independent developers, researchers and VR/3D reconstruction hobbyists. It also gives the computer-vision community a transparent, inspectable reference for building reproducible capture pipelines instead of black-box vendor tools. The project is published as a web-hosted open-source release at ritmps.github.io/chumps, and the news item carries no evidence of a specific benchmark, hardware rig or dataset claim. As with most volumetric pipelines, practical usefulness will depend on the input capture setup, camera calibration quality and the compute needed for reconstruction.

hackernews · bongoherbert · Dec 4, 18:01 · [Discussion](https://news.ycombinator.com/item?id=50764457)

**Background**: Volumetric capture converts a person, object or space into 3D digital data that can be viewed from any angle, typically by filming the subject from many viewpoints at once and reconstructing the geometry with computer-vision techniques. This differs from ordinary video or 2D photography because the output is a true three-dimensional representation suitable for VR, AR and free-viewpoint playback. Such systems usually rely on multi-camera arrays, depth sensors like LiDAR or time-of-flight cameras, and photogrammetry or multi-view stereo algorithms to fuse the captured data into a coherent model.

<details><summary>References</summary>
<ul>
<li><a href="https://www.makeuseof.com/what-is-volumetric-capture-and-how-does-it-work/">What Is Volumetric Capture and How Does It Work?</a></li>
<li><a href="https://www.sony.com/en/SonyInfo/technology/stories/entries/Volumetric_Capture/">Volumetric Capture Technology That Goes... - Sony Group Portal</a></li>
<li><a href="https://tarheels.live/comp523groupg/">Volumetric Capture – COMP 523 GROUP G</a></li>

</ul>
</details>

**Tags**: `#volumetric capture`, `#open source`, `#3D reconstruction`, `#computer vision`, `#Hacker News`

---

<a id="item-18"></a>
## [Facepunch is rewriting Rust onto its own C# engine with a Vulkan-only renderer](https://rust.facepunch.com/news/skin-deep#RustEngine) ⭐️ 6.0/10

Facepunch announced in a blog post ("Skin Deep") that the survival game Rust is being moved off Unity and rebuilt on an in-house engine written in C#, with the team noting that the only graphics API it supports is Vulkan. The game was already written in C#, but previously sat on top of Unity's C# abstractions; it will now run on Facepunch's own engine and rendering stack. Rust is one of the most prominent long-running multiplayer titles on Steam, so a well-known studio leaving Unity for a bespoke engine is a notable signal for game developers weighing engine lock-in against the cost of owning their own technology. The decision to target Vulkan only, rather than a Direct3D 12 / Metal / Vulkan split, also makes the project an interesting test case for how viable a single low-level cross-platform API is in production on Windows. Commenters highlighted the Vulkan-only choice as the most noteworthy technical detail: dropping Direct3D 12 on Windows and Metal on macOS simplifies the renderer implementation but raises questions about macOS support and about whether Vulkan drivers are mature enough to be a safe default on Windows. It is also still unclear how much code was salvaged from the Unity version versus rewritten, and what long-term design rationale drove the move.

hackernews · flykespice · Dec 4, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50765213)

**Background**: Vulkan is a cross-platform, open-standard low-level graphics and compute API maintained by the Khronos Group, first announced at GDC 2015 and derived from AMD's Mantle; it gives developers much finer control over the GPU than older APIs like OpenGL and Direct3D 11, and is roughly comparable to Apple's Metal and Microsoft's Direct3D 12. Unity, by contrast, is a general-purpose commercial engine that wraps platform APIs behind C# scripting abstractions, letting studios ship on many platforms without writing their own renderer. Writing a custom engine in C# means Facepunch keeps the language and tooling its team already knows while removing the engine vendor from the stack.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vulkan_graphics_API">Vulkan graphics API</a></li>
<li><a href="https://vulkan.org/">Home | Vulkan | Cross platform 3D Graphics</a></li>
<li><a href="https://developer.nvidia.com/vulkan">Vulkan Open Standard Modern GPU API | NVIDIA Developer</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly positive about the move and about C# itself, with one calling it a well-designed language with a strong ecosystem and wishing more interesting projects used it. The main technical debate centered on the Vulkan-only renderer, read either as evidence that Vulkan is now mature enough to be a sane Windows default or as a simpler-implementation trade-off Facepunch accepted; others wanted to know the porting methodology and how much of the Unity codebase survived.

**Tags**: `#game-development`, `#csharp`, `#vulkan`, `#game-engine`, `#unity`

---

<a id="item-19"></a>
## [Artist Pen-Plots Bitcoin's secp256k1 Elliptic Curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve) ⭐️ 6.0/10

An artist published a series of pen-plotted artworks visualizing secp256k1, the elliptic curve that underpins Bitcoin's signatures, and made prints available for purchase. The post pairs the drawings with the history of why secp256k1 was chosen over NIST's officially recommended P-256 curve. The project turns an abstract cryptographic object into something tangible, giving non-specialists an entry point into elliptic-curve cryptography and the long-running debate over trust in standardized curve parameters. It also drew a knowledgeable Hacker News thread that corrected common misconceptions about "backdoored curves." The plots render the curve's points in a way that mixes faithful mathematical structure with deliberate artistic interpretation, and the artist says secp256k1 was picked precisely because its constants are more "curious" than those of other curves. Commenters noted that prints are actually offered, and one reader described turning related elliptic-curve art into sterling silver pins.

hackernews · futurecat · Dec 4, 16:47 · [Discussion](https://news.ycombinator.com/item?id=50763308)

**Background**: secp256k1 is the specific elliptic curve Bitcoin uses for its ECDSA signing keys; elliptic-curve cryptography is considered secure because point multiplication is easy while reversing it (the discrete logarithm problem) is believed to be infeasible for well-chosen curves. NIST's P-256 curve contains a constant derived from a seed the NSA supplied without explanation, which fueled long-standing suspicion among cryptographers. Separately, Dual_EC_DRBG was a NIST-standardized random number generator that was later shown to be vulnerable to a backdoor for anyone holding a corresponding private key.

<details><summary>References</summary>
<ul>
<li><a href="https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve">I pen plotted secp 256 k 1 (Bitcoin's elliptic curve ) | Harmonique by</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dual_EC_DRBG">Dual_EC_DRBG - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely appreciative, with one sharing silver pins they had cast from Hajouji and Trettel's related elliptic-curve art and another asking which parts of the images are mathematics and which are artistic license. Security expert tptacek pushed back on the framing, noting that Dual EC is not a curve at all but a public-key-keyed random number generator, that no backdoored curves are known, and that such fears are not why Bitcoin uses secp256k1.

**Tags**: `#cryptography`, `#secp256k1`, `#data-visualization`, `#bitcoin`, `#elliptic-curves`

---