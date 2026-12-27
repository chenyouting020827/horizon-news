---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 110 items, 14 important content pieces were selected

---

1. [Asahi Linux 7.4 Report Details Apple Silicon Reverse Engineering](#item-1) ⭐️ 8.0/10
2. [Essay Warns AI Labs Are 'Pulling Up the Ladder' on Frontier Model Access](#item-2) ⭐️ 7.0/10
3. [JSON Huang: parsing JSON entirely on GPUs with parallel prefix scans](#item-3) ⭐️ 7.0/10
4. [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity, Up From 1% in 2023](#item-4) ⭐️ 7.0/10
5. [New Collision Attacks Push Reduced-Round SHA-512 to 38 of 80 Steps](#item-5) ⭐️ 7.0/10
6. [AI Debt Insurance Costs Hit Record Highs, Sparking Bubble Fears](#item-6) ⭐️ 7.0/10
7. [dav1d 1.6.0 "Concorde" Fixes Thread Wake-Up Waste in AV1 Decoder](#item-7) ⭐️ 7.0/10
8. [Ask HN: Readers Share Their Favorite Deep, Elegant Explanations](#item-8) ⭐️ 7.0/10
9. [Anubis, the Anime-Girl Proof-of-Work Gate Blocking AI Scrapers](#item-9) ⭐️ 7.0/10
10. [40C3 "Model Citizens": Chaos Communication Congress Info Page and Talk Highlights](#item-10) ⭐️ 6.0/10
11. [New Stool Test Detects 90% of Colorectal Cancer, but Sensitivity Trails Cologuard](#item-11) ⭐️ 6.0/10
12. [Tinyapps.org, a catalog of sub-1.44MB software, resurfaces on Hacker News](#item-12) ⭐️ 5.0/10
13. [CCC Talk Peers Into the Everyday Software of North Korean IT Workers](#item-13) ⭐️ 5.0/10
14. [Bunnings and Electrolux Hit by Payment-Page Script Injection](#item-14) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Asahi Linux 7.4 Report Details Apple Silicon Reverse Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its 7.4 progress report, documenting ongoing reverse-engineering work on Apple Silicon, including a detailed explanation of the Taptic Engine trackpad and of the project's audio sample rate handling. The report notes that speaker support on M1 and M2 machines, previously locked to 48 kHz to mirror macOS, was expanded to 96 kHz on speakers and 192 kHz on headsets. Asahi Linux is the main path for running Linux natively on Apple Silicon Macs, and each progress report both advances hardware support and lowers the barrier for other developers to help, since the documentation explains how the undocumented hardware actually behaves. This release matters because it shows steady, deep progress on tricky components like haptics and audio that casual users notice immediately. The write-up explains that the Taptic Engine is a tiny spring-loaded weight driven by electromagnetic induction, precise enough that carefully timed vibrations can constructively interfere at a chosen point on the trackpad surface; it also covers the "sample rate shenanigans" involved in unlocking higher audio rates. The report additionally tracks upstream Linux kernel progress, and community commenters note that Touch ID remains unsupported, which is why some users are still holding off on installing.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a community project that ports the Linux kernel and related software to Apple Silicon-powered Macs; Apple does not publish documentation for much of this hardware, so volunteers must reverse-engineer it, including the instruction set architecture and peripherals. Apple's trackpads do not physically move: Force Touch sensors measure applied pressure, and a Taptic Engine linear actuator generates haptic feedback to simulate a click. Because macOS has long been the only available driver reference, Asahi developers had to figure out the audio hardware's behavior themselves, which is why the early driver simply locked the sample rate to 48 kHz.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Force_Touch">Force Touch - Wikipedia</a></li>
<li><a href="https://developer.apple.com/design/human-interface-guidelines/playing-haptics">Playing haptics | Apple Developer Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters were uniformly enthusiastic, with several saying Asahi's write-ups are a treasure trove of information and that communicating this way is the project's best feature — arguably more important than the code itself — and a model other open source projects should follow. Some users said they prefer Asahi Linux over alternatives for setups like NixOS on an M1 Pro, while others said the depth of the audio sample rate reverse engineering impressed them and that they are waiting for Touch ID support before installing.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#reverse engineering`, `#Linux kernel`, `#open source hardware support`

---

<a id="item-2"></a>
## [Essay Warns AI Labs Are 'Pulling Up the Ladder' on Frontier Model Access](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange published an opinion essay titled "Pulling Up the Ladder, Locking Down the Future" arguing that AI labs and large corporations are restricting access to frontier models and thereby threatening the ability of ordinary people and independent researchers to conduct open research. The post sparked a large Hacker News discussion with roughly 555 points and 233 comments debating independence, regulation and the concentration of AI power. The piece taps into a genuinely important emerging policy and industry question: whether a handful of labs should effectively gatekeep the most capable AI systems, and what that means for who is allowed to do research. It lands amid growing policy interest in compute governance — using control over chips and data centers as a regulatory lever — which could solidify the advantage of a few well-resourced players. The author noted in the comments that he cut a lot of tangential material, including a section arguing that frontier models deserve to be in the public domain, and may write a separate post on it. The post is opinion commentary rather than a technical release, and much of the debate hinges on the gap between open-weight models and truly open-source AI research.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: Frontier models are foundation models that represent the leading edge of AI capability at a given time, typically trained with enormous compute and able to handle many tasks without separate specialized systems. Access to them is largely controlled by a small number of labs, which can offer them via APIs, release them as open-weight models, or keep them private. A related policy idea, compute governance, treats chips and data-center capacity as the main lever for measuring, allocating or restricting AI development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisco.com/site/us/en/learn/topics/artificial-intelligence/what-is-a-frontier-model.html">What is a frontier model? - Cisco</a></li>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>
<li><a href="https://artificialanalysis.ai/models/open-source">Comparison of Open Source AI Models across... | Artificial Analysis</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly engaged but split on the framing: one (dw_arthur) expressed depression at seeing Terence Tao query an open model about math, fearing that research may soon require employment at a handful of US corporations. skybrian argued that independence, not equality, is the realistic goal — being prepared to switch LLM providers is more feasible than competing with Google or Anthropic — while yuvalr1 rejected the implication that dictatorship or rogue AI are the only alternatives, and brushfoot praised the author's argument about laws being broken to end slavery and win civil rights.

**Tags**: `#AI policy`, `#AI access/open research`, `#centralization of power`, `#tech industry commentary`, `#HN discussion`

---

<a id="item-3"></a>
## [JSON Huang: parsing JSON entirely on GPUs with parallel prefix scans](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post titled "JSON Huang" presents an algorithm that parses JSON documents entirely on the GPU by reducing the problem to parallel primitives — maps, monoids, and prefix scans — transforming a raw byte sequence into a flat "tape" of JSON tokens. It is the first part of a series and is paired with the author's `pleasant` parser library, and the post drew 348 points and 64 comments on Hacker News. JSON parsing has so far been optimized mainly with CPU SIMD techniques (notably simdjson), so demonstrating a GPU-native formulation is notable for analytics and database engines that increasingly stage JSON data in GPU memory to bridge OLTP and OLAP workloads. Real-world impact, however, hinges on whether the gains survive host-to-device transfer costs and batch-size thresholds. The post does not yet include benchmarks against simdjson — the author says he is working locally on beating simdjson in both raw throughput and energy efficiency, using profiling to guide optimization. Commenters flagged the lack of measurements that account for data-transfer overhead and of baseline comparisons, and noted that for small documents GPU parsing is unlikely to pay off.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: Parallel prefix scan (all-prefix-sums) is a classic GPU building block: an associative, commutative operation applied over a sequence and computed in parallel, used to build things like sorts and data structures, with well-known single-pass implementations such as decoupled look-back. JSON parsing is traditionally a sequential, branch-heavy task, and the fastest CPU implementations (e.g. simdjson) use SIMD instructions to scan many bytes at once. Moving such work to a GPU introduces an extra hurdle: host-to-device transfers, which are high-throughput for large batches but incur per-transfer setup overhead that can dominate for small payloads.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda">Chapter 39. Parallel Prefix Sum (Scan) with CUDA | NVIDIA ...</a></li>
<li><a href="https://www.eecs.umich.edu/courses/eecs570/hw/parprefix.pdf">Parallel Prefix Sum (Scan) with CUDA - University of Michigan</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly positive but methodologically skeptical: the StringZilla author reported that his library's v6 release candidate already ships SIMD CPU plus NVIDIA/AMD/Apple GPU JSON backends and that he uses them in his UStore DBMS engine, while other commenters argued small documents won't benefit from GPUs and asked for transfer-aware benchmarks and simdjson baselines. One commenter shared Apple Metal experiments in which a GPU ripgrep implementation was 3.4–3.8× faster than stock ripgrep on selective searches over a 256 MiB log.

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#systems research`

---

<a id="item-4"></a>
## [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity, Up From 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI published a data insight estimating that Nvidia's AI chips now consume 6–9% of the world's total EUV lithography capacity, up sharply from roughly 1% in 2023. The figure quantifies how fast AI accelerator production has grown relative to the entire global supply of EUV exposure tool time. It shows AI hardware demand is no longer a niche slice of semiconductor manufacturing but a material consumer of the scarcest step in advanced chipmaking, meaning GPU supply is increasingly constrained by lithography capacity rather than just packaging or memory. That matters for anyone forecasting AI compute scaling, since the same EUV capacity is shared with smartphone, CPU, and networking chip production. Epoch AI derives its estimates from company disclosures, analyst research, and technical details about individual chips rather than from fab-level measurements, so the 6–9% range is an estimate with an explicit uncertainty band. EUV exposure is only one step in the chain — high-bandwidth memory, advanced packaging, and wafer starts all act as linked constraints, and leading-edge GPU dies require many EUV layers, which is why a small share of wafer volume translates into a much larger share of EUV tool time.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**Background**: EUV lithography uses 13.5 nm extreme ultraviolet light to print the finest circuit patterns on silicon, and it is required for the most advanced logic and memory nodes. ASML in the Netherlands is currently the only company that manufactures these machines, making EUV capacity a hard physical ceiling on how many leading-edge chips the world can produce. Because each EUV layer requires dedicated scanner time, analysts often measure AI chip production in terms of the share of global EUV wafer-exposure capacity it absorbs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://www.asml.com/en/products/euv-lithography-systems">EUV lithography systems – Products | ASML</a></li>
<li><a href="https://www.techbloat.com/how-semiconductor-lithography-limits-gpu-and-ai-chip-supply.html">Why EUV Lithography Limits GPU and AI -Chip Supply</a></li>

</ul>
</details>

**Discussion**: Commenters were split between surprise that the share is lower than expected and alarm that a single Dutch company controls the entire EUV supply, with one noting that disrupting one firm could slow AI. Others speculated about when China might develop its own EUV capability, and a more philosophical thread imagined a far future where etched silicon is nearly free and computation is limited only by energy and heat dissipation.

**Tags**: `#semiconductors`, `#EUV lithography`, `#AI hardware`, `#Nvidia`, `#supply chain`

---

<a id="item-5"></a>
## [New Collision Attacks Push Reduced-Round SHA-512 to 38 of 80 Steps](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new IACR ePrint paper (2026/3595) presents improved collision attacks on step-reduced SHA-512, reaching 37 and 38 steps — a jump from 28 steps as of 2024 — while lowering the cost of a 38-step collision from 2^99 down to 2^53.58, roughly 1,479 V100-hours of computation. The authors report that the same methods extend to SHA-256 at 38–39 steps. SHA-2 remains the backbone of TLS certificates, code signing, and most blockchain systems, so every step gained in reduced-round cryptanalysis sharpens the estimate of its true security margin. The pace of improvement — ten extra steps and a cost reduction of more than 45 bits in about a year — is what makes this paper notable, even though it does not threaten deployed SHA-512. The attack applies only to step-reduced variants of SHA-512, which iterates its compression function for 80 steps; the full function is nowhere near broken, and commenters note that deeper-round results (reportedly up to 57 rounds) already exist in the literature under different attack models. One of the co-authors, Hongbo Yu, also co-authored the 2005 papers that broke MD5 and SHA-1, and the 38-step SHA-256 extension corresponds to roughly 60% of that function's 64 steps.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4), processing 64-bit words through a compression function iterated 80 times; in SHA-2, 'steps' and 'rounds' are the same thing. A collision attack finds two different messages that produce the same hash digest, which would undermine signatures and integrity checks that rely on the hash. Because attacking the full function is infeasible, cryptanalysts study reduced-round variants to measure how quickly the security margin shrinks, expressing cost in the number of compression-function evaluations required — here 2^53.58, achievable on a modest GPU cluster.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA -512 (37- and 38- step ...) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA - 2 - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (487 points, 156 comments) was broadly positive but strongly caveated: commenters stressed that 80-step SHA-512 is nowhere near broken, that deeper-round attacks (57 rounds) already exist, and that unlike MD5 and SHA-1 — broken within a decade — SHA-2 has stood for 25 years. One widely echoed view was a 'cryptomaxxing' argument for larger keys and internal states, on the grounds that AI is accelerating the rate at which attacks improve, while another reader noted the ePrint site was briefly unavailable.

**Tags**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#cryptanalysis`

---

<a id="item-6"></a>
## [AI Debt Insurance Costs Hit Record Highs, Sparking Bubble Fears](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

The Financial Times reports that the cost of insuring against default on AI-related debt has climbed to record levels, and the story drew 84 points and 29 comments on Hacker News. Commenters noted that credit default swap spreads on AI-linked borrowers now look extreme, with one citing CoreWeave trading near 1400 basis points. Record CDS spreads on AI debt signal that credit markets are increasingly skeptical that the massive AI data center buildout will generate enough cash flow to service the debt funding it. Because that buildout relies heavily on project-level debt, asset-backed securities and private credit, a repricing of AI credit risk could ripple well beyond the technology sector into banks, insurers and bondholders. A CDS is a derivative that pays out if a borrower defaults, so its spread is effectively a market-priced gauge of perceived default risk; the FT piece frames the surge as a notable shift in sentiment rather than a technical milestone. Caveats abound: the HN thread is commentary rather than a technical development, the original article is paywalled, and commenters also raised a distinct concern about insurers excluding "cyber incidents" from liability policies.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**Background**: Credit default swaps are contracts that function like insurance on a borrower's debt: the buyer pays periodic premiums and receives a payout if a credit event such as default occurs, which is why widening spreads are read as rising anxiety about repayment. The AI buildout is being financed with enormous amounts of debt — Morgan Stanley has estimated roughly $800 billion of private credit will be needed between 2025 and 2028 for AI data centers, power and fiber — often structured as asset-backed securities or commercial mortgage-backed securities tied to lease payments. That has led investors such as Aswath Damodaran to argue that while the dot-com crash burned equity, today's AI cycle could burn credit, echoing the 1999–2000 telecom and fiber buildout where much of the infrastructure ended up dark.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Credit_default_swap">Credit default swap - Wikipedia</a></li>
<li><a href="https://coloprice.com/guides/ai-data-center-financing/">AI Data Center Financing: Debt, Equity, and Neoclouds</a></li>
<li><a href="https://www.geckomode.ai/blog/ai-debt-machine-circular-financing">The AI Debt Machine: Circular Financing, Off-Balance-Sheet Data...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was broadly skeptical, with the dominant analogy being the telecom and fiber bubble: as one commenter put it, "GPUs and data centers" are today's "fiber and supporting infrastructure," and while the eventual bets may prove right, spectacular failures will come first. Others added quantitative context — bank CDS peaked just above 400 basis points during the 2008 crisis — and a practical side note that one user's umbrella policy addendum now excludes losses from "cyber incidents," raising questions about whether insurers are seeing more claims or simply being cautious.

**Tags**: `#AI infrastructure`, `#credit markets`, `#bubble`, `#finance`, `#industry analysis`

---

<a id="item-7"></a>
## [dav1d 1.6.0 "Concorde" Fixes Thread Wake-Up Waste in AV1 Decoder](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

The dav1d project released version 1.6.0, codenamed "Concorde", which reworks the decoder's thread scheduling model to eliminate a wake-up inefficiency: in 1.5.5, every time a thread picked up a task it would wake another thread, which would then grab the lock, find an empty queue, and go back to sleep. The new scheduling model avoids that churn, delivering a meaningful performance improvement for the decoder. dav1d is the AV1 decoder used by FFmpeg and VLC, so improvements here reach a large share of software AV1 playback on desktop and mobile platforms. Removing needless context switches matters because multithreaded decoding efficiency directly affects whether AV1 — an open, royalty-free codec with substantial bitrate savings — is practical for real-time streaming on modest hardware. The change is an incremental but well-documented systems-engineering fix rather than an architectural overhaul, targeting the common pattern where worker threads are signalled but find no queued work (a classic condition-variable wake-up problem). The release notes are written as a deep dive into the scheduling model, which is why commenters drew a direct parallel to PostgreSQL's LISTEN/NOTIFY wake-up rework done before PostgreSQL 19.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**Background**: AV1 (AOMedia Video 1) is an open, royalty-free video coding format designed for internet video transmission, achieving roughly 30% bitrate reduction over VP9 at comparable quality. dav1d is the VideoLAN project's high-performance AV1 decoder, started by VLC lead developer Jean-Baptiste Kempf, and it is the default AV1 software decoder in FFmpeg. Because AV1 decoding is computationally expensive, decoders spread frames across many worker threads; a well-known pitfall in such designs is the "spurious" or wasted wake-up, where a thread is woken from waiting on a condition variable only to find the work it was waiting for is gone.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AV1">AV1 - Wikipedia</a></li>
<li><a href="http://aomedia.org/specifications/av1/">AV1 Video Codec - Alliance for Open Media</a></li>
<li><a href="https://en.wikipedia.org/wiki/Spurious_wakeup">Spurious wakeup - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely appreciative, with one noting this is exactly the same problem and solution that PostgreSQL's LISTEN/NOTIFY tackled before PostgreSQL 19, where threads were woken only to move a queue pointer and go back to sleep. Others asked about theoretical maximum decoding speeds, whether the work extends to AV2, and wished for broader AV1 adoption by streaming platforms, with one arguing for pushing toward fully assembly-based implementations.

**Tags**: `#AV1`, `#dav1d`, `#video decoding`, `#multithreading`, `#codec`

---

<a id="item-8"></a>
## [Ask HN: Readers Share Their Favorite Deep, Elegant Explanations](https://news.ycombinator.com/item?id=51073273) ⭐️ 7.0/10

A Hacker News "Ask HN" thread posed the question "What is your favorite deep, elegant, or beautiful explanation?", mirroring the annual question series run by John Brockman's Edge.org, and drew 298 points and 321 comments. Respondents offered explanations spanning special relativity, computability theory, economics, evolutionary biology, and the nature of computing itself. It demonstrates that long-form, intellectually substantive discussion still thrives on a technical forum, and it produces a crowd-curated reading list of explanations that reframe how readers understand physics, computation, and markets. For a tech audience, threads like this act as informal science communication, surfacing concepts that rarely appear in day-to-day engineering news. The thread is part of an ongoing series of Brockman/Edge.org-style daily questions the poster has been running on HN since December 13, 2026, with future prompts already scheduled through January 1, 2027 on topics such as what scientific idea is ready for retirement and whether machines think. At 298 points and 321 comments, the item scores 7.0/10 not because of a technical breakthrough but because of unusually high comment quality.

hackernews · joddystreet · Dec 27, 12:48

**Background**: Edge.org's annual question, conceived by literary agent and editor John Brockman, asks a single open-ended question each year to a large circle of scientists and thinkers, and the resulting essay collections are widely read. An "Ask HN" post is a Hacker News submission that asks the community a question rather than linking to an article, often yielding wide-ranging personal and technical answers. Among the concepts raised: magnetism is partly a relativistic side effect of electric fields (since moving charges and stationary protons are length-contracted differently, making a current-carrying wire appear charged in a moving frame); the halting problem is the proof that no program can in general decide whether another program will finish; Coase's "The Nature of the Firm" explains firms as a response to the transaction costs of contracting; and Dawkins' "The Selfish Gene" reframes evolution as competition among replicating genes.

**Discussion**: Commenters converged on a few standout answers: one praised the derivation of magnetism from special relativity as a case where a phenomenon previously learned as brute fact suddenly becomes coherent; another highlighted a 1983 Steve Jobs talk describing computers as "exceptionally simple, but they're really fast"; and others pointed to Geoffrey K. Pullum's poem proving the halting problem undecidable, Coase's explanation of why firms exist, and Dawkins' selfish gene. The overall sentiment is enthusiastic appreciation of explanations that make the familiar strange and the complicated obvious.

**Tags**: `#hacker-news`, `#science-communication`, `#mathematics`, `#physics`, `#community-discussion`

---

<a id="item-9"></a>
## [Anubis, the Anime-Girl Proof-of-Work Gate Blocking AI Scrapers](https://www.keyspace.blog/p/the-anime-girl-protecting-websites) ⭐️ 7.0/10

Anubis, an open-source proof-of-work anti-bot system from TecharoHQ that greets visitors with an anime-girl interstitial page while their browser solves a small computational challenge, is seeing real-world deployment mainly on Git forges and free and open-source project sites to deter AI scraper bots. Its published numbers from one deployment show roughly 6.1 million requests per day, with only 2.1 million (33.6%) getting past Anubis and an estimated 117 thousand of those being actual human users. As AI companies aggressively crawl the open web for training data, small sites and FOSS infrastructure face crushing server costs, and Anubis represents a lightweight, self-hosted alternative to handing traffic over to a commercial gatekeeper like Cloudflare. The debate it has sparked — over pass-through rates, false positives on legitimate visitors, and whether caching is simply a better fix — is becoming a reference point for how the "small internet" defends itself. Anubis is an open-source "Web AI Firewall Utility" that weighs an incoming HTTP connection using one or more challenges before letting it reach upstream resources, and the low share of traffic passing through — with many of those still bots — is the main technical criticism leveled at it. Commenters also point to prior art in Hashcash and to the lack of session-cookie-aware rate limiting as gaps the current design leaves open.

hackernews · thunderbong · Dec 27, 19:34 · [Discussion](https://news.ycombinator.com/item?id=51077295)

**Background**: Proof-of-work challenges combat bots by making each request cost a little computation: attackers who want to scrape at scale must pay a CPU bill that scales with volume, while a normal visitor's browser absorbs a fraction of a second of work. Hashcash, developed in the late 1990s and widely discussed as anti-spam in the mid-2000s, pioneered this idea, with proposals to embed the puzzle in HTTP using a 402 Payment Required response. Anubis packages the concept into a drop-in reverse proxy placed in front of a site, often used by Git forges where single requests are expensive to serve; alternatives include commercial bot management like Cloudflare and plain caching layers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anubis_(software)">Anubis (software) - Wikipedia</a></li>
<li><a href="https://github.com/TecharoHQ/anubis">GitHub - TecharoHQ/anubis: Weighs the soul of incoming HTTP ...</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Bot_Management_and_Anti-Automation_Cheat_Sheet.html">Bot Management and Anti-Automation Cheat Sheet</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion is largely skeptical: commenters argue the ~33.6% pass-through rate means Anubis mostly annoys legitimate users who could be better served by putting a cache server in front, and several report being repeatedly refused on normal private connections or seeing it stop almost no bots, with Cloudflare doing the real work. Others dig into the design, arguing for validating logged-in session cookies across IPs with rate limiting, and recounting Hashcash history to suggest chained puzzles that let operators dial the cost up far more precisely than a naive single challenge.

**Tags**: `#anti-bot`, `#proof-of-work`, `#web-scraping`, `#AI-scrapers`, `#web-infrastructure`

---

<a id="item-10"></a>
## [40C3 "Model Citizens": Chaos Communication Congress Info Page and Talk Highlights](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

The official info page for the 40th Chaos Communication Congress (40C3), themed "Model Citizens" and held 27–30 December at Hamburg Messe, is now live, with livestreams at streaming.media.ccc.de/40c3. A Hacker News thread on the page (177 upvotes, 85 comments) surfaces standout talks such as "Routing ohne CPU," "Fuzzing is not dead," and "Formal verification in Lean," plus Max Schrems' critique of the EU's GDPR Omnibus. The Chaos Communication Congress is one of the world's largest hacker conferences alongside DEF CON, and its talks heavily shape European discourse on security, privacy, and digital rights. Because all sessions are streamed and archived for free, the event's program influences researchers, activists, and policymakers well beyond the roughly four days in Hamburg. Commenters flagged three technically dense talks to watch — "Routing ohne CPU," "Fuzzing is not dead," and "Formal verification in Lean" — while lightning-talk submissions for 40C3 were announced on the CCC event blog. The most politically charged session cited was Max Schrems' GDPR Omnibus talk, which reportedly criticized the European Commission's fundamental-rights assessment for covering only one paragraph on "freedom to conduct a business" without mentioning privacy as a fundamental right.

hackernews · sebastian_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**Background**: The Chaos Communication Congress is an annual four-day conference held at the end of each year since 1984 by the Chaos Computer Club (CCC), Germany's oldest and largest hacker association; since 2005 it has run from 27–30 December, and it covers security, cryptography, privacy, and online freedom of speech. Formal verification, the subject of one highlighted talk, is the practice of mathematically proving or disproving that a system meets a formal specification — as done for verified projects like the CompCert C compiler and the seL4 kernel. The GDPR Omnibus referenced in another talk is the European Commission's package to simplify and consolidate EU digital rules, which privacy advocates argue weakens the General Data Protection Regulation's protections.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed: commenters shared the direct livestream link and praised specific talks (routing without CPU, fuzzing, Lean formal verification) and Max Schrems' GDPR Omnibus critique, which one called "insane" and deserving of a "Worst Regulation Award." At the same time, one prominent complaint was that "the selection of interesting talks gets more slim by the year," and a developer of the NewPipe app was asked to improve CCC video discovery beyond an unordered list of all events.

**Tags**: `#chaos-communication-congress`, `#conference`, `#security`, `#privacy`, `#formal-verification`

---

<a id="item-11"></a>
## [New Stool Test Detects 90% of Colorectal Cancer, but Sensitivity Trails Cologuard](https://www.sciencedaily.com/releases/2026/12/261220230524.htm) ⭐️ 6.0/10

A new stool-based colorectal cancer screening test is reported to detect 90% of colorectal cancer cases, according to a ScienceDaily report dated December 2026. Commenters on Hacker News were quick to note that the widely used Cologuard stool DNA test already reports roughly 94% sensitivity. Non-invasive home screening tests are the main lever for raising colorectal cancer screening rates among people who avoid colonoscopy prep and scheduling, so any new entrant in this space is expected to matter for public health programs. At the same time, the reaction shows that headline detection percentages are not enough to move the field forward when an established option appears to be at least as good. The reported 90% figure refers only to sensitivity (the true positive rate) and is lower than Cologuard's approximately 94%, with no specificity, positive predictive value, or false-positive rate given in the coverage. In practice, the key difference between stool tests and colonoscopy is that colonoscopy can remove precancerous polyps before they turn into cancer, while stool tests primarily flag disease that already exists.

hackernews · brandonb · Dec 27, 18:46 · [Discussion](https://news.ycombinator.com/item?id=51076855)

**Background**: Sensitivity measures how often a test correctly identifies people who have the disease, while specificity measures how often it correctly clears people who do not; a test can be highly sensitive yet generate many false positives if its specificity is low. Cologuard is a multi-target stool DNA test that looks for both blood and DNA changes in a mailed-in sample, and it is approved for average-risk adults aged 45 and older. Government-run programs in several countries already mail stool kits every two years, typically using the cheaper fecal immunochemical test (FIT), which detects blood but has lower sensitivity for advanced precancerous lesions than stool DNA testing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Sensitivity_and_specificity">Sensitivity and specificity - Wikipedia</a></li>
<li><a href="https://www.exactsciences.com/cancer-testing/cologuard-stool-test">Cologuard® test | Exact Sciences</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0749379725001461">Multi-Target Stool DNA and the Fecal Immunochemical Test: A ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was largely skeptical of the promotional headline: commenters argued 90% is below Cologuard's ~94%, stressed that a positive stool test means weeks of anxiety and a follow-up colonoscopy anyway, and emphasized that colonoscopy's ability to remove polyps before they become cancerous makes it superior to any stool test. One commenter added that detection statistics are meaningless without a false-positive rate, while another praised government-mailed stool kits as cheap, low-friction policy that greatly lowers the barrier to testing.

**Tags**: `#health-tech`, `#medical-diagnostics`, `#cancer-screening`, `#false-positives`, `#hn-discussion`

---

<a id="item-12"></a>
## [Tinyapps.org, a catalog of sub-1.44MB software, resurfaces on Hacker News](https://tinyapps.org/) ⭐️ 5.0/10

Tinyapps.org, a long-running curated catalog of software weighing 1.44MB or less for Windows and macOS, is drawing renewed attention after being posted to Hacker News. The site now serves mainly as an irregular tech blog and document vault, but its FAQ still defines a 'tiny app' as any program fitting on a single floppy disk, ranging from the 448-byte Tiny IDEA to the 1400k QNX Demo Disk, which packed a browser, web server, TCP/IP stack and windowing system onto one floppy. The renewed interest reflects a broader backlash against software bloat and the rise of 'small tech' and local-first tooling, where users favor fast, self-contained, dependency-light applications. As a practical resource, the catalog preserves dozens of obscure but functional utilities—such as the 409k OffByOne browser with HTML 3.2 support—that remain useful for retro computing, constrained environments and minimalism-minded users. The catalog's selection rule is strict—the FAQ notes apps must fit within 1.44MB and ideally not require VB, MFC or .NET runtimes—and entries span system tools like WipeCMOS (1k) and Berkeley Utilities (about 20k each) through macOS utilities like CocoaWget (532k). Some entries, notably the QNX Demo Disk, now link only to the Wayback Machine because the original vendor removed the download and never responded to requests.

hackernews · _mpn_ · Dec 27, 13:45 · [Discussion](https://news.ycombinator.com/item?id=51073734)

**Background**: The 1.44MB threshold comes from the old 3.5-inch high-density floppy disk, which holds 2,880 sectors of 512 bytes each (1,440 KiB)—a quirk in how disk capacity was marketed rather than a decimal or binary megabyte. In the 1990s that limit shaped what software people could download over slow 28.8Kbps modems, and 'lightweight software' now refers to apps that start quickly, omit rarely used features and avoid the bundled dependencies that make modern programs large. Tinyapps.org was founded in that era and has since evolved into an archive of these compact programs.

<details><summary>References</summary>
<ul>
<li><a href="https://tinyapps.org/faq.html">tinyapps.org / FAQ tinyapps.org / system Tinyapps: Why a Floppy-Sized Software Catalog Is Trending tinyapps.org / macOS tinyapps.org / misc tinyapps.org / network</a></li>
<li><a href="https://en.wikipedia.org/wiki/Floppy_disk">Floppy disk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lightweight_software">Lightweight software - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment on Hacker News was mainly nostalgic and additive rather than critical: one commenter recalled running a Windows 95 shareware newsletter that drew 120k subscribers and was acquired by CNET, while another pointed to Anim8or, a 1.19MB 3D animation tool for Windows 98 (now over 4MB), and a third noted that Blender once fit on a single floppy at Ton Roosendaal's insistence. Others linked complementary resources such as the Arch Linux wiki's application list and an HN thread on the same site from nine years ago.

**Tags**: `#software curation`, `#lightweight software`, `#retro computing`, `#Windows`, `#macOS`

---

<a id="item-13"></a>
## [CCC Talk Peers Into the Everyday Software of North Korean IT Workers](https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers) ⭐️ 5.0/10

A talk at the Chaos Communication Congress (40C3) titled "Jucheware: Inside the Everyday Software of North Korean IT Workers" presented a rare, largely descriptive survey of the non-adversarial software used almost exclusively inside North Korea. Rather than focusing on the state-aligned hacking tools that security researchers usually study, the speaker walked through the look and feel of everyday domestic applications and tools. Almost all public research on North Korean technology is driven by threat intelligence, so a look at ordinary domestic software offers a rare window into the day-to-day working environment of the country's IT workforce. That workforce has become a major policy concern as thousands of North Korean developers have been documented seeking remote jobs abroad to funnel revenue to the state. The presentation draws examples from the North Korean software ecosystem, but observers noted it stays at the level of interface demonstrations: one commenter said the only real value was showing the tools' UX, with little insight into how the software is actually used. The framing also included a comparison to the "corporate world" that the same commenter dismissed as moot and unhelpful.

hackernews · freelaptops · Dec 27, 16:16 · [Discussion](https://news.ycombinator.com/item?id=51075346)

**Background**: The Chaos Computer Club (CCC) is Europe's largest association of hackers, and its annual Chaos Communication Congress is the continent's biggest gathering of its kind, covering technology, society and utopia. A term blending "Juche" (the North Korean state ideology of self-reliance) with "software," "Jucheware" refers to home-grown North Korean programs built largely in isolation from the global software industry. Understanding this domestic ecosystem is unusually difficult, since ordinary North Korean software rarely circulates outside the country.

<details><summary>References</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers">Jucheware : Inside the Everyday Software of North Korean IT Workers</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club">Chaos Computer Club - Wikipedia</a></li>
<li><a href="https://edition.cnn.com/interactive/2025/08/05/world/north-korea-it-worker-scheme-vis-intl-hnk/index.html">How North Korean IT workers leverage AI and vulnerable Americans...</a></li>

</ul>
</details>

**Discussion**: The single substantive commenter said they enjoyed the curiosity value of peering into North Korean day-to-day tools, but was disappointed by the talk itself, arguing it lacked context on how the software is actually used and what typical work for these IT workers might look like. A second comment was off-topic.

**Tags**: `#North Korea`, `#software UX`, `#IT workers`, `#CCC talk`, `#technology and society`

---

<a id="item-14"></a>
## [Bunnings and Electrolux Hit by Payment-Page Script Injection](https://www.theguardian.com/australia-news/2026/dec/27/electrolux-online-payments-restored-on-australian-websites-after-malicious-script-discovered-in-cyber-attack) ⭐️ 5.0/10

Bunnings has emailed all of its online shoppers warning that they may have been affected by a hack earlier in December, while Electrolux disclosed that credit card details of roughly 18,000 Australian customers may have been stolen. Electrolux said it discovered a "potential breach", shut down its e-commerce operations on Christmas Day, and told customers malicious code had been sitting on its retail websites for months before online payments were restored. The incident shows how a single tampered script on a checkout page can silently harvest card data from every shopper for months, exposing large retailers and their customers simultaneously. Because such code typically arrives through third-party scripts and analytics tools rather than the retailer's own servers, it highlights supply-chain risk across the e-commerce ecosystem and is likely to trigger breach-notification and regulatory scrutiny in Australia. The compromise is consistent with a Magecart-style web skimming attack, in which injected JavaScript copies card numbers, expiry dates, CVVs and billing addresses as shoppers type them, before any server-side encryption occurs. Electrolux has not detailed how the code was planted or exactly how long it persisted beyond saying "months", and Bunnings has notified all online customers rather than a confirmed subset.

rss · The Guardian World · Dec 27, 04:26

**Background**: Web skimming (also called e-skimming or formjacking) is a client-side attack in which criminals inject malicious JavaScript into a legitimate merchant's checkout page so that payment data is captured in the shopper's browser and sent to an attacker-controlled server. The code is often introduced indirectly, by compromising a third-party service such as an A/B testing tool, payment widget, analytics provider, ad pixel or cookie banner — the hallmark of a supply-chain attack. Because the retailer's own systems may never be breached directly, such compromises can go undetected for long periods.

<details><summary>References</summary>
<ul>
<li><a href="https://cside.com/blog/what-is-online-card-skimming">What Is Online Card Skimming? How Attackers Steal Payment…</a></li>
<li><a href="https://www.vikingcloud.com/blog/how-to-spot-and-stop-e-skimming-before-it-hijacks-your-customers--and-your-credibility">How to Spot and Stop E-Skimming Before It Hijacks Your ...</a></li>
<li><a href="https://www.cloudflare.com/learning/security/what-is-a-supply-chain-attack/">What is a supply chain attack? - Cloudflare What Is a Supply Chain Attack? Types, Examples, and Prevention Supply chain attack - Wikipedia Understand the Attack Surface: Retail Supply Chain ... What Is a Supply Chain Attack in Cybersecurity? - Definition ... Supply chain attacks - Security | MDN - MDN Web Docs</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data-breach`, `#e-commerce`, `#supply-chain-security`, `#privacy`

---