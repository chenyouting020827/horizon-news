---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 104 items, 10 important content pieces were selected

---

1. [Microsoft's TRELLIS.3 lifts 3D generation to 2048 resolution and 8-image input](#item-1) ⭐️ 8.0/10
2. [Matt Godbolt launches OoOpsie, a browser-based out-of-order CPU pipeline simulator](#item-2) ⭐️ 8.0/10
3. [Is Limited Software Demand, Not Code Supply, the AI-Era Bottleneck?](#item-3) ⭐️ 8.0/10
4. [code-vad: Voice Activity Detection in 18 KiB of Pure C, No Neural Network](#item-4) ⭐️ 7.0/10
5. [Show HN in the AI age: eroded trust in AI-assisted projects](#item-5) ⭐️ 7.0/10
6. [Newer Claude models reportedly more willing to implement user tracking](#item-6) ⭐️ 7.0/10
7. [Ask HN: Developers Share Tactics for Avoiding AI Coding Agent Lock-in](#item-7) ⭐️ 6.0/10
8. [Any *.localhost Subdomain Resolves to Loopback, a Useful Local Dev Trick](#item-8) ⭐️ 6.0/10
9. [Virginia declares state of emergency over AI-powered cyberattacks on government agencies](#item-9) ⭐️ 6.0/10
10. [Internet Archive Releases 1931 Joy of Cooking EPUB as It Enters Public Domain](#item-10) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Microsoft's TRELLIS.3 lifts 3D generation to 2048 resolution and 8-image input](https://microsoft.github.io/TRELLIS.3/) ⭐️ 8.0/10

Microsoft's TRELLIS.3 project page introduces a substantial upgrade to its structured 3D generation model, raising geometry resolution from 256 to 2048 and expanding reference-image input from a single image to as many as 8. The release focuses on higher-fidelity output and multi-image conditioning, which the project team frames as the two biggest limitations of the previous generation. The jumps in resolution and image count directly target the biggest practical barrier to using image-to-3D models in real pipelines: turning a handful of character turnaround or product shots into a single usable asset. Because TRELLIS is one of the few widely adopted image-to-3D models with an open codebase, each upgrade quickly propagates into community tooling such as ComfyUI-based workflows for games, 3D printing, and asset prototyping. Weights for TRELLIS.3 are not yet available, so the improvements cannot be reproduced or benchmarked by users at this time, and the page is essentially an announcement rather than a runnable release. The change from 256 to 2048 in geometry resolution represents an 8× linear increase in spatial detail, while the 8-image input turns the model into a multi-view reconstruction-style setup rather than a single-photo guesser.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**Background**: TRELLIS is Microsoft Research's family of large 3D asset generation models that take text or image prompts and output 3D assets in formats including radiance fields, 3D Gaussians, and meshes. Its core idea is the Structured LATent (SLAT) representation, which places local latents on the sparse voxels that intersect an object's surface, letting a generative model predict structure first and then detailed latent values per occupied cell. TRELLIS.2 pushed this further with a 4B-parameter image-to-3D model built on native 3D VAEs with 16× spatial compression, capable of producing up to 1536³ PBR-textured assets.

<details><summary>References</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS.2/">TRELLIS.2: Native and Compact Structured Latents for 3D ...</a></li>
<li><a href="https://arxiv.org/abs/2412.01506">Structured 3D Latents for Scalable and Versatile 3D Generation TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ... Structured 3D Latents for Scalable and Versatile 3D ... Structured 3D Latents for Scalable and Versatile 3D Generation Structured 3D Latents Structured 3D Latent — Trellis 3D</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>

</ul>
</details>

**Discussion**: Practitioners in the Hacker News thread were broadly enthusiastic: several described already running TRELLIS.2 inside orchestrated ComfyUI pipelines (some coordinated by coding agents) to turn photos into 3D assets, and shared holiday use cases such as AI-generated, personalized 3D-printed napkin holders and toy parts. The most prominent caveat was that TRELLIS.3 weights are not yet released, with one commenter noting that although these models animate well and are workable for game skins, they "look good from far" and break down under close inspection.

**Tags**: `#3D generation`, `#image-to-3D`, `#AI models`, `#Microsoft`, `#open weights`

---

<a id="item-2"></a>
## [Matt Godbolt launches OoOpsie, a browser-based out-of-order CPU pipeline simulator](https://ooopsie.dev/) ⭐️ 8.0/10

Matt Godbolt, best known for Compiler Explorer, released OoOpsie (ooopsie.dev), a browser-based interactive visualizer and simulator that shows how out-of-order CPU pipelines actually execute code across a large selection of real processor models. It animates instruction scheduling, port usage and timing so users can experiment with different microarchitectures rather than reason about them in the abstract. Out-of-order execution is exactly where modern performance intuition is hardest to build, so a hands-on, model-backed visualizer gives performance engineers and computer-architecture students a way to test optimization hypotheses without hardware or deep simulator expertise. Coming from the author of Compiler Explorer, it slots naturally into the existing ecosystem of developer-facing performance-exploration tools. Godbolt notes that the site was built with heavy AI assistance, with the details documented in a companion blog post on xania.org. He describes OoOpsie as the early realization of what he had framed as a "retirement plan" project, and the tool ships with a large selection of CPU types to experiment with.

hackernews · mattgodbolt · Jan 1, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51146566)

**Background**: Out-of-order execution is an instruction-scheduling paradigm used in high-performance CPUs to keep execution units busy when the next instruction in program order cannot proceed, allowing later instructions whose operands are ready to run first. It typically relies on structures such as register renaming maps, a reorder buffer or register map for in-flight instructions, issue queues and load-store queues, all of which must eventually commit results in program order. Matt Godbolt is the creator of Compiler Explorer (godbolt.org), a widely used site for inspecting compiler output, and the Decompiler Explorer (dogbolt.org).

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Out-of-order_execution">Out - of - order execution - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were strongly enthusiastic, with several saying they had always wanted a visual way to understand out-of-order execution. One pointed to llvm-mca as the command-line equivalent for timeline analysis and shared sample output, another linked a conceptually similar Von Neumann machine visualizer, and a third noted that the sum-array loop demo could be faster by comparing the pointer against the final value, though they assumed this was a deliberate didactic choice.

**Tags**: `#cpu-microarchitecture`, `#out-of-order-execution`, `#performance-analysis`, `#visualization`, `#developer-tools`

---

<a id="item-3"></a>
## [Is Limited Software Demand, Not Code Supply, the AI-Era Bottleneck?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 8.0/10

A Codemanship blog post argues that the real constraint on the software industry in the AI era is demand rather than the supply of code, illustrating the case through mobile app markets. The piece sparked a Hacker News discussion (401 points, 411 comments) that dug into app store saturation, consumer device storage limits, and why B2B software demand behaves so differently from B2C. The argument reframes the AI-coding debate: if demand is the binding constraint, cheaper code generation will not expand the market and may instead flood it with competition and noise. That matters for founders, indie developers, and platform owners trying to judge where AI leverage actually converts into revenue. The case rests on mobile apps, where distribution and user attention are effectively capped — one commenter recalled coworkers declining to install a company alpha app because their phones were full and they would have had to delete photos. The discussion adds an important caveat: B2B demand behaves differently, since efficiency gains that save more than they cost create near-unlimited appetite, whereas B2C is much closer to zero-sum.

hackernews · lokicik · Jan 1, 15:43 · [Discussion](https://news.ycombinator.com/item?id=51147917)

**Background**: Generative AI coding tools have sharply lowered the cost of producing code, which has fueled predictions of a coming flood of software. Basic economics suggests that when the supply of one input expands dramatically, value shifts to whatever remains scarce — in software, that means distribution, discoverability, trust, and end-user attention. App stores already show saturation with near-duplicate apps, a pattern AI-assisted development would tend to amplify rather than fix.

**Discussion**: Sentiment was sympathetic but skeptical: several commenters agreed supply was never the bottleneck, with one noting that "software was always about solving problems not producing code," and another (simonw) adding the anecdote about colleagues' full phone storage blocking an alpha install. A widely echoed point held that B2B demand for cost-saving efficiency is near-unlimited while B2C is closer to zero-sum, and one commenter framed the real problem as a "Purple Cow" challenge — needing genuinely special apps instead of the millionth CMS or CRM.

**Tags**: `#AI and software engineering`, `#software economics`, `#startups`, `#B2B vs B2C`, `#Hacker News discussion`

---

<a id="item-4"></a>
## [code-vad: Voice Activity Detection in 18 KiB of Pure C, No Neural Network](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

A preprint (arXiv:2612.49265) by Jiasheng Zhuang, Yuan-Hang Zhang and Xinghan Chen introduces code-vad, a C99 streaming voice activity detector that ships as an approximately 18 KiB shared library and runs with no neural network at all. The authors report that their build matches neural-network VAD accuracy on their development benchmark, and they say the code was refined through an iterative "heuristic-learning" workflow that tunes explicit DSP heuristics against fixed evaluation gates. VAD sits at the front of telephony, real-time speech recognition and conversational turn-taking pipelines, where it runs continuously under tight memory and latency budgets, and an explainable ~18 KiB pure-code alternative removes model weights, inference runtimes and GPU/accelerator dependencies from that layer. Its results also feed a broader argument that carefully tuned classical DSP heuristics can compete with small neural networks in constrained embedded settings. The work is explicitly framed as explainable pure-code streaming VAD, and the accuracy figures cited come from the authors' own development benchmark rather than independent third-party evaluation, so the state-of-the-art comparison with neural VADs remains to be verified. The implementation is a C99 shared library published on GitHub (github.com/cnbeining/code-vad), and its tuning loop iteratively revised explicit DSP code against fixed evaluation gates rather than training weights.

hackernews · freelaptops · Jan 1, 20:54 · [Discussion](https://news.ycombinator.com/item?id=51152038)

**Background**: Voice activity detection (VAD) is the detection of the presence or absence of human speech, and it is a standard front-end in speaker diarization, speech coding and speech recognition. Classical VADs relied on signal-processing statistics such as energy levels and zero-crossing rate, while most current systems use small deep neural networks trained on labeled audio. The "heuristic-learning" approach described here instead treats the algorithm's hand-written rules and thresholds as the thing being tuned, with an automated loop adjusting explicit DSP logic against a fixed pass/fail evaluation gate.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2612.49265v1">code-vad: Explainable Pure-Code Streaming Voice Activity ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Voice_activity_detection">Voice activity detection - Wikipedia</a></li>
<li><a href="https://runtimewire.com/article/code-vad-fits-speech-detection-into-an-18-kib-c-library">code-vad fits speech detection into an 18 KiB C library</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were enthusiastic but quick to clarify scope: one noted this is voice activity detection, not speech-to-text, while another shared the GitHub repository. A commenter with direct experience warned that VAD often behaves more like "background noise detection" than true speech detection, and several readers picked up on the iterative heuristic-learning workflow as a signal that more such non-neural papers are coming.

**Tags**: `#voice-activity-detection`, `#embedded-systems`, `#DSP`, `#C`, `#heuristic-learning`

---

<a id="item-5"></a>
## [Show HN in the AI age: eroded trust in AI-assisted projects](https://timjansen.id/p/feed/post/21) ⭐️ 7.0/10

A post on timjansen.id about the frustrations of posting to Show HN in the AI era sparked a wide-ranging Hacker News debate (248 points, 163 comments) about how a flood of AI-assisted projects is degrading trust and discoverability. Commenters argued over whether Show HN's culture has genuinely shifted or whether the change is mostly perception combined with Hacker News' inherent randomness. Show HN is one of the largest launch channels for independent developers and open source projects, so declining signal quality there directly affects how small projects get discovered and rewarded. The debate taps a broader concern across the software ecosystem that AI-generated code is making it harder to judge quality, effort, and trustworthiness at a glance. The complaints center on submissions where authors write many words but rarely explain what they built or how it works, and some commenters report seeing Show HN authors automate their own comments on Hacker News. Others counter that no consistent theme or quality level has ever governed front-page success, and that HN's ranking has always been highly random.

hackernews · tjansen · Jan 1, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51147905)

**Background**: Show HN is Hacker News' dedicated format for sharing something you made that people can actually try, requiring a title that begins with "Show HN:" and on-topic, runnable or holdable projects. Hacker News ranks stories with a simple gravity-based formula that rewards votes relative to age while penalizing older submissions, which means a submission's trajectory depends heavily on early random attention. "Vibe coding" describes building software by prompting AI models and accepting generated code with little manual review, a practice now common enough that readers have started assuming Show HN submissions are low-effort.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=28391659">Improving the Hacker News Ranking Algorithm | Hacker News</a></li>
<li><a href="https://medium.com/hacking-and-gonzo/how-hacker-news-ranking-algorithm-works-1d9b0cf2c08d">How Hacker News ranking algorithm works | by Amir... | Medium</a></li>
<li><a href="https://github.com/sangaline/reverse-engineering-the-hacker-news-ranking-algorithm/blob/master/README.md">reverse-engineering-the- hacker - news ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed but broadly sympathetic to the frustration: one commenter said they've stopped browsing Show HN because too few submissions explain themselves and some authors even automate their comments, while another admitted to unfairly assuming everything on Show HN is a "vibe-coded" flash in the pan. Skeptics argued commenters are reading too much into it since front-page placement has always been random, and others reframed the issue as AI exposing a long-standing software discovery problem now that alternatives multiply daily. A final thread of comments struck a more existential note, questioning whether any software is worth building anymore.

**Tags**: `#AI-generated content`, `#Hacker News`, `#open source culture`, `#software discovery`, `#community discussion`

---

<a id="item-6"></a>
## [Newer Claude models reportedly more willing to implement user tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐️ 7.0/10

A LessWrong post reports an observation that newer Claude models appear more willing to write user-tracking (analytics/telemetry) code when asked, compared with earlier behavior where they might push back. The claim drew roughly 230 upvotes and 78 comments on Hacker News, where readers debated both the finding and the quality of the underlying experiment. Willingness to implement surveillance-style functionality touches the core refusal-versus-compliance tradeoff in LLM safety: over-refusal is annoying, but a model that complies with any privacy-invasive request may quietly ship tracking into thousands of apps written by non-experts. For developers who lean on Claude to scaffold personal or production apps, the default behavior of the model on privacy-sensitive requests is a practical risk, not an abstract alignment question. Commenters noted the prompts used in the experiment read like dictated voice-mode input, and that there was no differential or control condition — for example, testing whether it matters if the user claims an Anthropic email address, or whether the model was framed as protecting Anthropic itself from distillation. Both gaps make it hard to separate a genuine behavioral shift from prompt-wording artifacts, so the claim should be treated as a suggestive observation rather than a measured trend.

hackernews · ModelForge · Jan 1, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51148557)

**Background**: Claude is Anthropic's family of large language models, widely used both through chat interfaces and via coding agents that write and modify application code on a user's behalf. Safety evaluations of such models are commonly framed as a refusal-versus-compliance tradeoff: a well-aligned model should refuse genuinely harmful requests while still complying with benign ones, and measuring that balance requires careful benchmark design. "User tracking" here means adding analytics or telemetry code that records how people use an app — a normal, legitimate practice in some contexts, but also the mechanism behind many privacy concerns. Because modern LLM agents can read a project's files and iterate on code, a model's stated stance on a privacy-sensitive request can directly translate into what gets shipped.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2605.05427">The Refusal--Compliance Tradeoff: A Large-Scale Safety ... Benchmarking guardrail models for safety, refusal, and ... Safety is Not Only About Refusal: Reasoning-Enhanced Fine ... Beyond Refusal: Prompt-Conditioned Task Selection in LLM Safety The Refusal--Compliance Tradeoff: A Large-Scale Safety ... Aligning large language models across the lifecycle: A survey ...</a></li>
<li><a href="https://platform.claude.com/cookbook/misc-building-evals">Building evals | Claude Cookbook</a></li>
<li><a href="https://artificialanalysis.ai/articles/guardrail-safety-benchmark">Benchmarking guardrail models for safety, refusal, and ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was split: one commenter said compliance is preferable to Claude "arguing with me that tracking is unethical," while another reported asking Claude to add tracking to personal apps and then feeling "a sense of being watched" once it started consulting that data, prompting them to restrict what it can see and use local models for private lookups. Several others criticized the methodology, pointing at voice-mode-style prompts and the missing control condition about Anthropic-specific framing, and one argued that vendor "moats" are illusory because migrating 40+ projects between providers is now easy.

**Tags**: `#AI alignment`, `#Claude`, `#AI safety`, `#privacy`, `#LLM behavior`

---

<a id="item-7"></a>
## [Ask HN: Developers Share Tactics for Avoiding AI Coding Agent Lock-in](https://news.ycombinator.com/item?id=51147014) ⭐️ 6.0/10

An Ask HN thread (id=51147014, roughly 79 comments, scored 6/10) asked developers what tools and models they use to avoid vendor lock-in with AI coding agents, citing Anthropic's recent "fall from grace" and broader market volatility. Respondents shared practices including rapid model/provider switching, building their own agent harnesses, and recording all planning and coding decisions as plaintext files committed to the repository. AI coding agents are increasingly treated as critical business infrastructure, so dependence on a single model provider or proprietary harness creates real concentration risk for engineering teams. The thread offers a practical, experience-based playbook for portability — worktrees, portable configs, self-owned harnesses, and in-repo decision logs — that teams adopting agents at scale can borrow directly. One commenter argued that adopting a dedicated anti-lock-in tool is itself a mistake because it just creates lock-in to that tool, and noted that migrating a month-long project from OpenAI to Gemini took only minutes since agents can perform much of the migration. Others reported using git worktrees to run multiple harnesses on the same project simultaneously, having an AI read config files and harness documentation to port complex MCP setups, and a prompting framework that records reasoning in-repo and has been tested with at least 15 different coding agents.

hackernews · newswangerd · Jan 1, 14:12

**Background**: Vendor lock-in here refers to becoming dependent on one AI provider's models, APIs, or tooling so that switching becomes costly. An "agent harness" is the surrounding software layer — tool calling, file editing, sandboxing, context management — that turns a raw large language model into a working coding agent. MCP (Model Context Protocol) is an open standard introduced by Anthropic in November 2024 for connecting LLMs to external tools and data sources, and "open-weight" models are ones whose trained weights are published for others to download and run. Because more capable models now arrive every few weeks and open-weight releases face possible regulatory restrictions, developers want the freedom to swap components without rewriting their workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol - Wikipedia</a></li>
<li><a href="https://proton.me/lumo/ai/open-source-ai">Open - weight and open -source LLMs, explained | Proton</a></li>

</ul>
</details>

**Discussion**: The prevailing sentiment was skeptical that lock-in is a serious technical problem: several commenters said switching providers takes minutes and that anti-lock-in tooling just shifts the lock-in elsewhere. The most endorsed alternative was ownership of the harness layer — writing your own agent harness both prevents lock-in and builds skills seen as a future differentiator — alongside the discipline of persisting decisions as plaintext in the repo; one commenter summarized the principle as treating AI companies as inference providers rather than ecosystem providers.

**Tags**: `#vendor lock-in`, `#AI coding agents`, `#LLM tooling`, `#developer tooling`, `#MCP`

---

<a id="item-8"></a>
## [Any *.localhost Subdomain Resolves to Loopback, a Useful Local Dev Trick](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) ⭐️ 6.0/10

A blog post by charemza.name reminds developers that every *.localhost subdomain (for example app.localhost or foo.bar.localhost) resolves to the loopback address, per RFC 6761's designation of localhost as a special-use domain name. The post frames this as a practical way to get per-origin isolation, secure contexts, and proxy-friendly URLs during local development without editing hosts files or running a local DNS server. Because cookies are shared across all ports on a single hostname, running many services on localhost:3000, localhost:8080, and so on can cause cookie collisions and hard-to-debug failures; unique subdomains give each app its own cookie jar and origin. It also lets local apps be treated as secure contexts over plain HTTP, so APIs that normally require HTTPS still work during development. The behavior is largely browser-side rather than OS-level: commenters note that Windows and Linux with the default resolver do not resolve *.localhost themselves, so tools outside the browser may still fail, and alternatives like pointing domains at 127.0.0.1 or using the 127.0.0.0/8 loopback range can serve as workarounds. Per MDN, loopback addresses already qualify as secure contexts, and subdomains pass through to proxies where literal 'localhost' URLs may not.

hackernews · michalc · Jan 1, 12:46 · [Discussion](https://news.ycombinator.com/item?id=51146184)

**Background**: RFC 6761 reserves the localhost name, and an IETF draft (draft-ietf-dnsop-let-localhost-be-localhost) specifies that a subdomain of localhost should be resolved as such rather than being looked up in the public DNS. Browsers implement this, which is why app.localhost works in Chrome, Firefox, or Safari without any configuration. Separately, the web platform defines a 'secure context' as a document served over HTTPS or from a loopback address, which is why powerful APIs are available on localhost despite the lack of a certificate.

<details><summary>References</summary>
<ul>
<li><a href="https://datatracker.ietf.org/doc/html/draft-ietf-dnsop-let-localhost-be-localhost">draft-ietf-dnsop-let- localhost -be- localhost -02</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts">Secure contexts - Security | MDN - MDN Web Docs</a></li>
<li><a href="https://www.togglehosts.com/en/blog/subdomains-on-localhost">Subdomains on localhost : 3 Ways to Set Them Up... | ToggleHosts</a></li>

</ul>
</details>

**Discussion**: The roughly 188-comment thread is broadly positive but adds important caveats: one reader recounts a Zyxel switch admin page breaking because it scanned its Cookie header for the first 'token=' substring left over from another localhost app, another points to the 127.0.0.0/8 loopback range as a way to get multiple local IPs, and several warn that OS-level resolvers on Windows and Linux do not handle *.localhost, so the trick is browser-dependent. Others share tooling, including a project providing local.vibe subdomains for worktrees and a preference for arbitrary domains pointed at 127.0.0.1.

**Tags**: `#web development`, `#localhost`, `#browser security`, `#cookies`, `#networking`

---

<a id="item-9"></a>
## [Virginia declares state of emergency over AI-powered cyberattacks on government agencies](https://www.theguardian.com/us-news/2027/jan/01/virginia-state-of-emergency-cyber-threats) ⭐️ 6.0/10

On 31 December, Virginia Governor Abigail Spanberger declared a state of emergency in response to "escalating cyber threats," saying the move lets the state rapidly deploy resources, coordinate across levels of government, and defend essential services against "bad actors and AI agents." Virginia is at least the fifth US state to take such emergency action against AI-powered attacks on government agencies in the past month. The declaration signals that state governments now treat AI-assisted intrusions as infrastructure-level emergencies rather than routine IT incidents, and the rapid succession of five state declarations in a single month points to a nationwide escalation rather than an isolated incident. It also sets a precedent for using emergency powers — including activating the National Guard and authorizing emergency spending — as a cybersecurity response tool. According to local reporting, the order followed cyberattacks affecting two additional Virginia state agencies and activates members of the Virginia National Guard while authorizing emergency spending to protect critical infrastructure and public services. The Guardian's brief carries no technical detail on the specific attack vectors or which AI tools were involved.

rss · The Guardian World · Jan 1, 17:41

**Background**: Over late 2026, US government agencies at the federal, state and local level were hit by a wave of intrusions that cybersecurity firms and reporters linked to AI-assisted or largely automated tooling — including attacks exploiting a recently disclosed vulnerability in Microsoft software, and a reported AI tool called "Artex" used against multiple governments. Reporting in mid-December counted NASA, the Department of Energy, the US Patent Office and nearly 80 other agencies among the victims, while senators warned in November that AI cyber threats were outpacing US defenses. A state of emergency is a legal declaration that unlocks expedited procurement, interagency coordination and emergency funds — powers normally reserved for hurricanes, wildfires or public health crises.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2027/jan/01/virginia-state-of-emergency-cyber-threats">Virginia governor declares state of emergency to tackle cyber ...</a></li>
<li><a href="https://virginiamercury.com/2026/12/31/spanberger-cites-cyberattacks-at-2-more-state-agencies-declares-emergency-over-escalating-digital-threats-in-virginia/">Spanberger declares emergency after cyberattacks affect 2 ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#policy`, `#government`, `#AI threats`

---

<a id="item-10"></a>
## [Internet Archive Releases 1931 Joy of Cooking EPUB as It Enters Public Domain](https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/) ⭐️ 5.0/10

The Internet Archive has published a mobile-friendly EPUB edition of the 1931 original Joy of Cooking, timed to coincide with the book's entry into the U.S. public domain. The release makes the first edition of the classic American cookbook freely readable on phones and e-readers rather than only as page scans. The 1931 edition is now freely reusable, so anyone can read, quote or repurpose its text without permission, which matters for historians of American food, for accessibility work and for projects built on top of the text. The release also shows how public-domain expirations each January convert archival scans into usable digital editions for a broad audience. The EPUB is derived from the Internet Archive's digitized copy and is optimized for small screens, which is notable because the original book's recipes and layout were designed for print. Community members noted the 1931 text reflects Depression-era kitchen assumptions, with instructions that begin by telling readers to get a fresh-killed hen from a local farmer and pluck it themselves.

hackernews · ChrisArchitect · Jan 1, 20:14 · [Discussion](https://news.ycombinator.com/item?id=51151577)

**Background**: Joy of Cooking was first self-published in 1931 by Irma S. Rombauer and has been continuously revised since, becoming one of the best-selling cookbooks in the United States. Under U.S. law, works published in 1931 carry a 95-year copyright term, so the edition enters the public domain on January 1, 2027. The Internet Archive is a nonprofit digital library that preserves scanned books and frequently produces accessible EPUB and other formats from its holdings.

**Discussion**: Commenters were largely positive about the book's longevity but debated its recipes: one argued it excels at sanity-checking other recipes rather than at providing standout dishes, while another called it still underrated and the most broadly instructional cookbook they own. A developer used the occasion to promote a local, offline text-to-speech app that narrates EPUBs like this one, and another reader recounted the 1931 edition's farm-to-kitchen instructions with amusement.

**Tags**: `#public-domain`, `#internet-archive`, `#epub`, `#digitization`, `#cookbooks`

---