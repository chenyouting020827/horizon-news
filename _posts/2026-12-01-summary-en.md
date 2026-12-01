---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 134 items, 19 important content pieces were selected

---

1. [Anthropic Publishes 283-Page Lean-Formalized 'Galactic' Quantum Lattice Attack](#item-1) ⭐️ 9.0/10
2. [Dario Amodei's "We Must Pace the Frontier, Part 2" Sparks Heated HN Debate](#item-2) ⭐️ 8.0/10
3. [Daniel Lemire: writing a paper is no longer a signal of research ability](#item-3) ⭐️ 8.0/10
4. [Cloudflare Releases Open-Weight Clairic System One Extraction Models](#item-4) ⭐️ 7.0/10
5. [usb2shell Achieves Linux Root via Crafted USB Plug-In](#item-5) ⭐️ 7.0/10
6. [Belfort Labs Runs Llama 3.1 8B Under Homomorphic Encryption at 1.7 Tokens/s](#item-6) ⭐️ 7.0/10
7. [OpenAI Urges Evolving Limits on Superintelligence Relative to Humans](#item-7) ⭐️ 7.0/10
8. [Netflix's GlowNet upconverts low-fidelity SDR media into production-grade HDR](#item-8) ⭐️ 7.0/10
9. [Cloudflare Says Post-Quantum Cryptography Remains Safe](#item-9) ⭐️ 7.0/10
10. [Canada Detects AI-Linked Intrusion, Warns Public Sites May Go Offline](#item-10) ⭐️ 7.0/10
11. [CrowdGPT Proposes Training AI Models Collaboratively on Consumer GPUs](#item-11) ⭐️ 6.0/10
12. [Why Telephone Keypads Start at 1-2-3 While Keyboards Start at 7-8-9](#item-12) ⭐️ 6.0/10
13. [DoorDash cut LLM search costs 98% by caching search calls](#item-13) ⭐️ 6.0/10
14. [Guardian investigation alleges Amazon dark patterns and price fixing ensnare customers](#item-14) ⭐️ 6.0/10
15. [Nvidia's Jensen Huang to Testify Before Congress Over Alleged Spy Ties](#item-15) ⭐️ 6.0/10
16. [Cleveland Clinic Explainer Links Red Hair Genetics to Altered Anesthesia Sensitivity](#item-16) ⭐️ 5.0/10
17. [Advent of Puzzles: 25 daily logic puzzles in an advent-calendar format](#item-17) ⭐️ 5.0/10
18. [UK Police Identify 15 Suspects in Post Office Horizon Scandal Probe](#item-18) ⭐️ 5.0/10
19. [Analysis Weighs What Happens If the AI Investment Boom Turns to Bust](#item-19) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Anthropic Publishes 283-Page Lean-Formalized 'Galactic' Quantum Lattice Attack](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 9.0/10

Anthropic's formal-math GitHub repository released a 283-page paper titled 'Galactic quasi-polynomial quantum algorithms for integral and module lattices', accompanied by a Lean 4 formalization and part of a drop the repo describes as 'Four papers on lattices: a Lean 4 formalization'. The paper presents quasi-polynomial-time quantum algorithms against integral and module lattices, the mathematical structures underlying mainstream post-quantum schemes such as ML-KEM and ML-DSA. Lattice-based schemes are the core of the recently standardized post-quantum cryptography that governments and industry are migrating to, so any new algorithmic result against lattices draws immediate scrutiny even when it is only asymptotic. The episode is also notable as a demonstration of AI-produced mathematics backed by machine-checked Lean 4 proofs, which could reshape how research proofs are written and verified. The algorithms are 'galactic': their running-time bounds are asymptotic and they are not practical for the actual parameter sets used by ML-KEM and ML-DSA, and no cryptographically relevant quantum computer exists to run them anyway. Anthropic also reported no improvement in classical (non-quantum) attacks on mainstream lattice cryptosystems, so currently deployed post-quantum schemes are not considered broken.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**Background**: In theoretical computer science, a 'galactic' algorithm is one that only outperforms its competitors on inputs so large they could never occur in practice — the label signals a real theoretical result with no near-term operational impact. Lattice cryptography builds encryption on the presumed hardness of problems such as finding short vectors in high-dimensional lattices, and its 'module' variants underpin NIST's post-quantum standards ML-KEM (key encapsulation) and ML-DSA (signatures). Lean 4 is a proof assistant and functional programming language in which theorems can be stated and mechanically checked by a computer, so a Lean formalization lets others verify a proof's correctness without manually auditing every step.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Galactic_algorithm">Galactic algorithm - Wikipedia</a></li>
<li><a href="https://officechai.com/ai/anthropic-discovers-quantum-algorithm-against-ml-kem-and-ml-dsa-lattice-cryptography-but-post-quantum-encryption-remains-safe/">Anthropic Discovers Quantum Algorithm Against ML-KEM And ML ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed awe at the pace of progress, contrasting the 2015 'Unreasonable Effectiveness of Recurrent Neural Networks' post — where an RNN produced LaTeX that 'almost compiles' — with an AI now producing a 283-page proof of a significant quantum algorithms result. The dominant caution was that the result is galactic, i.e. asymptotic-only and useless against real ML-KEM/ML-DSA parameters, combined with relief that no cryptographically relevant quantum computer exists and that other unaffected post-quantum algorithms remain available; one commenter also joked that the file no longer matches its hash, and others linked two large companion threads (243 and 721 comments) for further context.

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#Lean 4 formalization`, `#AI for mathematics`, `#post-quantum cryptography`

---

<a id="item-2"></a>
## [Dario Amodei's "We Must Pace the Frontier, Part 2" Sparks Heated HN Debate](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Dario Amodei published "We Must Pace the Frontier, Part 2," arguing that all frontier AI companies should be required to grant embedded, roughly employee-level access to independent evaluators who can assess whether safety practices and risk controls are adequate and verify they operate as described. The post follows reporting that Anthropic paused some model releases over safety concerns, and it drew a large Hacker News thread (481 points, roughly 950 comments). The proposal comes from the CEO of one of the few labs actually building frontier models, so it carries real weight in the debate over AI governance and could shape how regulators think about third-party oversight. It also lands squarely in the tension between safety commitments and competitive pressure, since any voluntary slowdown only works if rivals follow suit. The core mechanism Amodei proposes is embedded evaluators with near-employee access, an unusually intrusive form of external oversight that goes beyond voluntary reporting or post-hoc audits. Notably, the linked post itself is thin, essentially pointing to an external CNN report on Anthropic pausing models, so most of the substance comes from the proposal as summarized and from the surrounding coverage.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**Background**: "Frontier" models are the newest, most capable large models from a small handful of labs such as Anthropic, OpenAI and Google DeepMind; because they sit at the leading edge of capability, they are the focus of safety policy debates. AI existential risk refers to the concern that sufficiently advanced AI could pose a catastrophic or extinction-level threat, and debates center on whether such capabilities are reachable, how fast self-improvement could occur, and whether alignment strategies would hold. Anthropic is a public benefit corporation whose stated mission is the responsible development of advanced AI, and it has positioned safety commitments as central to its identity.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://en.wikipedia.org/wiki/Existential_risk_from_artificial_intelligence">Existential risk from artificial intelligence - Wikipedia</a></li>
<li><a href="https://www.laurenceo.com/intelligence/glossary/frontier-ai-model">What Is Frontier AI model ? Definition and Why It Matters</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical: some dismissed existential-risk framing as implausible science fiction and asked for fiction that lays out a credible failure sequence, while others argued that no lab outside Anthropic or OpenAI has any incentive to slow down and that non-US competition should keep accelerating. A recurring theme was who actually sets the pace — one commenter pointed at Anthropic itself as the one pulling everyone along the capex treadmill — and several doubted that any announced pause would hold, noting past pauses were followed shortly by new model releases. At least one commenter lamented the inefficiency of competition and asked why AI development can't be pursued as cooperative international science.

**Tags**: `#AI safety`, `#AI governance`, `#frontier models`, `#existential risk`, `#AI competition`

---

<a id="item-3"></a>
## [Daniel Lemire: writing a paper is no longer a signal of research ability](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

In a blog post, Daniel Lemire argues that widespread LLM-assisted writing has made paper authorship a much weaker signal of research ability, since polished prose can now be produced without deep understanding. Peer reviewers and industry practitioners responding to the post report the same pattern: clean, well-formatted artifacts that pass superficial inspection but collapse under technical scrutiny. Peer review, hiring, and promotion in both academia and industry rely heavily on written artifacts as proxies for competence, so if those artifacts become cheap to generate, evaluation must shift toward interviews, code, reproduction, and demonstrated reasoning. The change affects researchers, reviewers, hiring managers, and anyone whose credibility was previously signaled by the ability to write a clear, data-backed document. The evidence is largely anecdotal: one reviewer on two top CS program committees reports that typos and grammar errors have nearly vanished from roughly 30 submissions read this year, while a large share of submissions have become essentially incomprehensible. In industry, engineers note that design documents which once marked the jump from Software Engineer to Senior Software Engineer can now be generated with minimal effort and without the author understanding the content.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**Background**: Peer review works on the assumption that a paper's clarity and rigor reflect the authors' understanding, which is why publication record functions as a proxy for research competence in hiring and promotion. Large language models are now good enough to rewrite, restructure, and even draft technical prose fluently, so the cost of producing a plausible-looking paper or design document has fallen sharply while the cost of actually doing the research has not. Lemire's post extends a broader debate about AI's effect on academic publishing and on written artifacts as credentials in software engineering.

**Discussion**: Commenters largely agreed with the diagnosis but split on what it means. Reviewers and industry engineers described the same erosion of written artifacts as signals, while others argued that writing a paper was never the research itself and should not be the thing rewarded, and a PhD candidate suggested the real answer is simply to raise the quality bar rather than count more papers.

**Tags**: `#LLMs`, `#academia`, `#peer-review`, `#software-engineering`, `#AI`

---

<a id="item-4"></a>
## [Cloudflare Releases Open-Weight Clairic System One Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has released open-weight versions of its Clairic System One extraction models, which are designed for document extraction and OCR tasks rather than free-form text generation. The release lets developers run these typed-extraction models locally instead of relying solely on Cloudflare's hosted Workers AI endpoint. Open weights give teams a local, self-hostable option for document AI, which matters for organizations with privacy, latency, or cost constraints that rule out sending documents to a hosted API. It also signals that narrow, task-specific extraction models are becoming a practical alternative to agentic LLM calls for structured data tasks. Clairic belongs to Cloudflare's "System One" class — models that perform one narrow job (reading typed values out of text and images) and write no prose, trading generative flexibility for speed and low cost. Discussion suggests the hosted model works best with predefined templates and schemas, so it is not a drop-in general-purpose OCR replacement for arbitrary documents.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**Background**: Extraction models differ from chat-style LLMs: instead of generating fluent text, they return structured fields such as invoice numbers, dates, or totals pulled from a document. Cloudflare first introduced Clairic as a preview model on Workers AI, its serverless inference platform, positioning it as fast, typed, and cheap. Running such models with open weights typically requires setting up your own inference stack, often combined with OCR and layout-detection tools.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic , a new System One class of extraction models</a></li>
<li><a href="https://www.stackone.com/blog/cloudflare-clairic-extraction-model/">What Is Cloudflare Clairic ? System One Extraction ... | StackOne</a></li>
<li><a href="https://huntscreens.com/products/cloudflare-clairic">Clairic : System One Extraction Models for Workers AI</a></li>

</ul>
</details>

**Discussion**: Practitioners on Hacker News were broadly positive, with one sharing a multi-stage local OCR pipeline combining Paddle and Granite Docling layout detection with custom table and text models plus merging and post-processing. Others asked for smaller Qwen or MoE Qwen backbones to make local runs easier, and one commenter noted the model appears template-bound rather than suited to general-purpose invoice OCR.

**Tags**: `#OCR`, `#document extraction`, `#open-weight models`, `#Cloudflare`, `#AI/ML`

---

<a id="item-5"></a>
## [usb2shell Achieves Linux Root via Crafted USB Plug-In](https://usb2shell.com/) ⭐️ 7.0/10

The usb2shell project demonstrates CVE-2026-98232, a stack out-of-bounds bug in the Linux SCSI core function scsi_cdl_enable() that is triggered automatically when the kernel scans a newly connected USB storage device. By reading up to 64 bytes of kernel stack and overwriting a single stack byte, the crafted device achieves root command execution within seconds of being plugged in, with no login, mount, or user click required. This goes well beyond the familiar "rubber duck" HID attack that merely emulates a keyboard: it is a genuine memory-corruption exploit reachable purely from the USB plug, and it works even on locked or idle machines. Anyone with a minute of physical access to a machine can obtain root largely undetected, which matters for laptops in shared spaces, kiosks, and any environment where physical access is loosely controlled. The flaw lives in the CDL (Command Duration Limits) support added in Linux 6.5, where the driver trusts length fields from the device's reply and uses a 64-byte stack buffer, so kernels from 6.5 onward are affected. It is fixed in 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3, meaning maintained distributions that update regularly are already covered.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**Background**: USB mass storage devices speak the SCSI command set, and the Linux kernel probes a newly attached device automatically — before any user mounts it — to discover its capabilities. That probing path parses descriptors supplied by the device itself, so a malicious device controls data the kernel consumes in privileged context. Memory-safety bugs in that parsing code become local privilege-escalation vectors, in contrast to attacks that rely on tricking a user into running something.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb2shell : Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://daily.dev/posts/usb2shell-root-on-linux-from-a-usb-plug-in-iju8hha6g">Usb2shell : Root on Linux from a USB Plug-In - daily.dev</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on dismissing it as just another rubber duck attack, stressing that it is a real SCSI driver exploit usable against locked or logged-out machines, though less alarming than a remote exploit. Others noted the fix landed in 7.2.8 (cut 25 September) so regularly updated distros are likely safe, and raised the wider worry that Linux filesystems are not hardened against malformed on-disk structures, making an auto-mounted found USB stick risky. One commenter cited QubesOS as a good model, since USB devices are confined to a disposable unprivileged VM.

**Tags**: `#linux-kernel`, `#security`, `#exploit`, `#usb`, `#vulnerability`

---

<a id="item-6"></a>
## [Belfort Labs Runs Llama 3.1 8B Under Homomorphic Encryption at 1.7 Tokens/s](https://bel.belfortlabs.com/) ⭐️ 7.0/10

Belfort Labs published a demonstration of end-to-end fully homomorphic encryption (FHE) inference on Meta's Llama 3.1 8B, generating tokens at roughly 1.7 tokens per second while the model weights and the prompt remain encrypted throughout computation. The result is presented as a working proof of concept rather than a production service, with a paper linked from the project's about page. It shows that private LLM inference is possible without trusting the machine that runs the model, which matters for regulated industries such as healthcare and finance that cannot send sensitive prompts to a normal cloud API. At the same time, 1.7 tokens/s makes clear how far FHE still is from interactive use, so the demo mainly sharpens the comparison with hardware-based confidential computing. The demo covers a dense 8B-parameter model only; FHE overhead typically grows sharply with model size and is especially awkward for mixture-of-experts architectures, and there is no indication yet of quality-preserving quantization or scaling to 70B-class models. Note also that FHE protects data in use, but the serving party still controls the decryption keys' path and the output channel, so the threat model depends on how key handoff and attestation are handled.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**Background**: Fully homomorphic encryption lets a server compute directly on encrypted data, so it never sees the plaintext prompt, the weights, or the intermediate activations; the client decrypts only the final result. The cost is enormous: encrypted arithmetic is orders of magnitude slower and memory-hungry compared with plaintext GPU inference. Llama 3.1 8B, released by Meta in July 2024, is a widely used open-weights 8-billion-parameter model that serves as a common benchmark for inference efficiency. The main alternative for private AI is confidential computing, which runs ordinary inference inside hardware trusted execution environments such as Intel TDX or NVIDIA H100 confidential mode, at near-native speed but with trust shifted to the chip vendor and the provider's attestation trail.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/meta-llama/Llama-3.1-8B">meta- llama / Llama - 3.1 - 8B · Hugging Face</a></li>

</ul>
</details>

**Discussion**: Commenters were intrigued but skeptical about practicality: one long-time follower of the space had hoped for better throughput and doubted FHE can scale efficiently to large MoE models, arguing confidential computing already offers comparable confidentiality when providers supply a solid attestation trail. Others said FHE likely needs fundamental research breakthroughs, noted that large organizations may prefer on-premises hardware (which they can even resell as idle capacity), and suggested local or self-hosted models will be the easier private-AI answer first. A sharper concern was the threat model: if a provider can replay a request and observe which weights activate, encryption of the prompt alone may not protect against inference-time leakage.

**Tags**: `#FHE`, `#privacy-preserving ML`, `#LLM inference`, `#confidential computing`, `#Llama`

---

<a id="item-7"></a>
## [OpenAI Urges Evolving Limits on Superintelligence Relative to Humans](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI published a policy position piece proposing two principles for future AI standards: there should be evolving limits on how smart superintelligence becomes relative to people, and progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place. The essay frames these as guardrails for a future in which people remain in control of the technology's direction. As one of the largest frontier labs, OpenAI's framing of "capability thresholds" and relative intelligence limits could shape how governments and standards bodies write AI rules, potentially affecting every developer building on frontier models. The proposal also lands in an ongoing fight over whether such rules are genuine safety measures or a regulatory moat that entrenches incumbent labs. The essay is a statement of principles rather than a concrete framework: it does not specify numeric thresholds, measurement methods, enforcement mechanisms, or who would decide when a limit has been exceeded. The "capability threshold" language parallels OpenAI's existing frontier-safety practice of tying stronger safeguards to specific dangerous capability levels, such as advanced cybersecurity abilities.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**Background**: Superintelligence refers to a hypothetical AI agent whose intelligence far surpasses the most gifted human minds, a concept that remains speculative since today's systems are narrow task-performers. Frontier labs increasingly use "capability thresholds" — predefined levels of risky ability such as cyber offense or bioweapon assistance — to decide when extra testing and safeguards kick in before a model is deployed. Because no binding international rules exist yet, voluntary lab policies and policy essays like this one effectively set expectations for how AI governance might be codified.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/path-to-astra/">Path to Astra: critical capabilities and frontier safeguards | OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Superintelligence">Superintelligence - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/commentisfree/2026/nov/09/ai-superintelligence-risk">Today’s AI won’t achieve superintelligence . | The Guardian</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters (352 comments) were largely skeptical: some argued the bigger near-term risk is decentralized misuse by bad actors rather than human-AI misalignment, while closed-AI critics described the proposals as a "default regulatory moat" protecting large incumbent providers. Others pushed more radical remedies, such as nationalizing industrial-scale compute and requiring large training runs to be done publicly, and one commenter questioned what "losing control of the future" even means when humans already struggle to comprehend complex proofs.

**Tags**: `#AI governance`, `#AI safety`, `#OpenAI`, `#regulation`, `#superintelligence`

---

<a id="item-8"></a>
## [Netflix's GlowNet upconverts low-fidelity SDR media into production-grade HDR](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 7.0/10

Netflix published a technical deep-dive on GlowNet, a neural-network pipeline that converts low-fidelity SDR media into production-grade HDR so that legacy and lower-quality content can be streamed in HDR at scale. Rather than hand-grading titles shot or mastered in standard dynamic range, the system performs the conversion automatically as part of Netflix's studio-side tooling. A large share of any streaming catalog was mastered in SDR, so an automated, model-driven path to HDR lets Netflix upgrade back-catalog titles without the cost and time of manual remastering. It also signals that learned inverse tone mapping is moving from research demos into production pipelines for high-volume media processing. According to Netflix's own tool documentation, GlowNet expands color gamut, dynamic range and bit depth in a single pass and can optionally upscale resolution as well, positioning it as a fidelity engine for Netflix Studio productions rather than a public product. That means the technique is aimed at studio-side mastering workflows, not at end-user or third-party footage.

hackernews · mfrw · Nov 30, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50704184)

**Background**: SDR (standard dynamic range) content carries a limited brightness range and color gamut, whereas HDR (high dynamic range) allows much brighter highlights, deeper blacks and wider color, which is why HDR titles look punchier on modern TVs. Converting SDR to HDR — often called inverse tone mapping — is hard because the missing highlight detail was never recorded, so the extra range has to be plausibly reconstructed. GlowNet does this with a neural network trained to infer that missing information, instead of traditional curve-based or hand-graded conversions.

<details><summary>References</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://tekno3d.com/">SDR to HDR & AI Video Enhancement Software | VESAI</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely steered the thread toward personal use cases rather than the engineering itself: one asked how best to upscale a pixelated 2012 Unreal Tournament gameplay clip, another asked whether GlowNet can be used without working on a Netflix production, and others pointed to Runway's Ruby as a comparable filmmaker-facing tool or wished Netflix would clean up older catalog shows like Red Dwarf. One commenter mused that such enhancement will soon happen before viewers ever see the footage, making today's artifacts a deliberate aesthetic choice.

**Tags**: `#video-processing`, `#hdr`, `#deep-learning`, `#netflix`, `#media-engineering`

---

<a id="item-9"></a>
## [Cloudflare Says Post-Quantum Cryptography Remains Safe](https://blog.cloudflare.com/pq-is-still-safe/) ⭐️ 7.0/10

Cloudflare published a blog post arguing that post-quantum cryptography, specifically the NIST standards ML-KEM and ML-DSA, remains safe despite recent cryptanalytic concerns. The post responds to questions about whether those algorithms still deserve to be trusted for migration. ML-KEM and ML-DSA are positioned as the foundation for most post-quantum deployments, including TLS key exchange and digital signatures, so any doubt about their security can affect industry migration timelines and trust. Cloudflare is a major edge network and early ML-KEM adopter, giving its assessment weight for organizations planning their cryptographic transition. The post argues that recent cryptanalytic results do not indicate a fundamental flaw in ML-KEM or ML-DSA, while commenters note that it does not fully address the theoretical existence of quasipolynomial solvers or whether ML-KEM remains the best long-term migration target. ML-KEM is a key-encapsulation mechanism and ML-DSA is a digital signature scheme, both standardized by NIST for post-quantum use.

hackernews · soheilpro · Dec 1, 01:34 · [Discussion](https://news.ycombinator.com/item?id=50709585)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to resist attacks from both classical computers and future quantum computers. NIST has standardized ML-KEM (derived from CRYSTALS-Kyber) for key encapsulation and ML-DSA (derived from CRYSTALS-Dilithium) for digital signatures, and expects them to form the foundation of most PQC deployments. Chrome and Cloudflare have already deployed ML-KEM in TLS key exchange, bringing post-quantum protection to mainstream web traffic.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://trade-assistance.com/blog/post-quantum-web-crypto-api-chrome-151/">Post - Quantum Cryptography Reaches the Browser: ML - KEM and...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical: one asked whether the mere existence of a quasipolynomial solver is itself a fundamental flaw even if it is not practical, and another said the post dodges whether ML-KEM is still the right migration target given future techniques. A third commenter defended the authors' cryptographic credentials, while another summarized the mood as trusting the algorithms only "for now."

**Tags**: `#post-quantum cryptography`, `#ML-KEM`, `#ML-DSA`, `#Cloudflare`, `#security`

---

<a id="item-10"></a>
## [Canada Detects AI-Linked Intrusion, Warns Public Sites May Go Offline](https://www.theguardian.com/world/2026/dec/01/canada-public-websites-warning-after-detecting-ai-cyber-attack) ⭐️ 7.0/10

The Canadian government's Office of the Chief Information Officer said it detected unauthorized activity in the country's digital networks over the past several weeks, apparently involving AI tools. Ottawa warned that some public-facing websites and services may be taken offline temporarily as a precaution while security patches are installed. This is one of the first cases where a national government has publicly linked a network intrusion to AI tooling and preemptively pulled citizen-facing services offline, which could set a precedent for how agencies respond to AI-assisted attacks. It signals that AI-driven offensive activity has moved from vendor warnings and research demos into incidents affecting real government service delivery. The disclosure is brief and gives no information on the attack vector, attribution, or which systems or departments were affected, and officials framed the shutdowns as precautionary rather than a response to confirmed compromise of public sites. Details such as the number of affected services and the patching timeline were not provided.

rss · The Guardian World · Dec 1, 03:19

**Background**: Government digital networks host citizen-facing portals for services such as taxes, benefits, immigration and permits, so even brief outages can disrupt public access. Security agencies have spent the past few years warning that large language models and automated tooling lower the cost of finding vulnerabilities, writing phishing lures and probing networks at scale. Because AI-assisted intrusions are hard to distinguish from conventional ones, responders often patch widely and take services offline as a hedge while they investigate.

**Tags**: `#cybersecurity`, `#AI-enabled attacks`, `#government IT`, `#critical infrastructure`, `#incident response`

---

<a id="item-11"></a>
## [CrowdGPT Proposes Training AI Models Collaboratively on Consumer GPUs](https://www.crowdgpt.net/) ⭐️ 6.0/10

CrowdGPT is a newly surfaced project that proposes pooling consumer GPUs — machines that are already powered on in homes and offices — to collaboratively train AI models instead of relying on new hyperscale datacenters. Its pitch claims the approach avoids building new datacenters and manufacturing additional hardware, making it a more ecological alternative to traditional centralized AI training. The idea taps into growing concern over AI's energy, water and hardware footprints, and if model-parallel training could work across loosely coupled consumer machines it would lower the barrier for smaller players to participate in frontier-style AI work. As a result, the project has drawn heavy scrutiny on Hacker News, where commenters question whether the environmental and technical premises hold up. Critics argue the core claim is misleading: data-center-grade optimization is essentially impossible to replicate at home, so the same training effort could require hundreds of times more energy, CO2 and silicon than in a datacenter, and a laptop GPU draws just as much power as the same GPU in a rack. Others note that training is limited by aggregate memory — a swarm of small GPUs cannot substitute for a cluster with roughly 2TB of memory — and that model parallelism across the open internet remains the key unsolved unlock.

hackernews · Vxtzq · Nov 30, 19:48 · [Discussion](https://news.ycombinator.com/item?id=50705136)

**Background**: Large AI models are normally trained in tightly interconnected GPU clusters inside datacenters, where high-bandwidth links and specialized software let thousands of chips share the work of a single model. Distributed and volunteer computing — splitting a workload across many independently owned machines — has a long history, but AI training is far more demanding because gradients and model weights must be synchronized constantly and every participant must be trusted not to tamper with results. That is why most crowdsourced AI efforts so far have focused on collecting training data or donating inference cycles rather than training a single large model end to end.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Distributed_computing">Distributed computing - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2510.09022">The Environmental Impacts of Language Model Training Keep...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly intrigued but skeptical: several argued the 'more ecological, no new hardware' framing should be removed because home GPUs are far less efficient per unit of work and the real bottleneck is memory, not raw chip count. Others raised coordination problems — bandwidth for shipping huge weight files, verification against tampering, and who decides the dataset and architecture — while a few saw the trend as inevitable and pointed to emerging research on model parallelism in decentralized settings.

**Tags**: `#distributed-training`, `#AI`, `#consumer-GPUs`, `#crowdsourcing`, `#environmental-impact`

---

<a id="item-12"></a>
## [Why Telephone Keypads Start at 1-2-3 While Keyboards Start at 7-8-9](https://retrocomputing.stackexchange.com/questions/15611) ⭐️ 6.0/10

A Retrocomputing Stack Exchange thread (originally from 2020) resurfaced on Hacker News, examining why telephone keypads place 1-2-3 on the top row while computer numeric keypads and calculators place 7-8-9 there. The discussion digs into Bell System human-factors testing, pre-button rotary dials, and the long history of letter-to-number mapping in phone numbers. The two competing layouts are a classic case study in interface design history: once a standard is shipped at massive scale, reversing it becomes practically impossible even when a different arrangement is arguably more natural. For anyone designing keyboards, keypads, or any physical or on-screen input layout, the thread shows how ergonomics, legacy hardware, and business decisions combine to lock in conventions that outlive their original rationale. The Bell System's Touch-Tone keypad (introduced in the early 1960s) was settled through human-factors research, and the letter groupings 2=ABC through 9=WXYZ were carried over from manual exchange names rather than invented for buttons. Commenters also point to oddities such as 1950s Bell toll-operator keysets with two rows of five keys running in opposite directions, and the Brunsviga 90T adding machine, whose key columns look bizarre until you realize they were built for British pre-decimal currency.

hackernews · Skyfall106 · Dec 1, 00:27 · [Discussion](https://news.ycombinator.com/item?id=50708988)

**Background**: Before push-button dialing, rotary phones forced users to pull the dial clockwise for each digit and release it; 1 required the shortest rotation and 0 the longest, which naturally maps to 1 appearing first and 0 last on a button pad. Computer numeric keypads, by contrast, descend from mechanical calculators and adding machines, where the 7-8-9-on-top arrangement was already established. The letter-to-number mapping (like 'PEnnsylvania 6-5000' becoming 736-5000) predates button dialing entirely and comes from named telephone exchanges used on dial-less manual lines.

**Discussion**: Commenters largely pushed back on the accepted answer rather than endorsing it: one argued that most responders were guessing, stressing that letter triplets were tied to numbers long before buttons existed and had nothing to do with mechanical calculators, while another noted the answer never even showed a rotary dial, whose 1-to-0 order maps naturally to 1-on-top. Others shared obscure artifacts, including the strange 1950s Bell operator keysets and the Brunsviga 90T adding machine, and quoted period details like 'Pennsylvania 6-5000' and a Promised Land passage dialing 'Tidewater-4 ten-oh-9' to illustrate exchange-name dialing.

**Tags**: `#retrocomputing`, `#design-history`, `#human-computer-interaction`, `#telephony`, `#user-interface`

---

<a id="item-13"></a>
## [DoorDash cut LLM search costs 98% by caching search calls](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐️ 6.0/10

DoorDash published an engineering blog post describing how it reduced the cost of its LLM-powered search feature by 98% while maintaining the same measured accuracy. According to Hacker News commenters who read the post, the bulk of the savings comes from caching the results of the external web-search API that the LLM calls, rather than from reducing model inference costs. Cost is one of the biggest barriers to shipping LLM features in production, so a large, reproducible saving at a company with DoorDash's traffic is a useful reference design for other engineering teams. It also highlights that in retrieval-augmented search, the paid search API and tool calls—not just the model tokens—can dominate the bill. A cache hit on a repeated or semantically similar query skips the downstream API call entirely, which is why caching gives such large percentage savings on search-heavy workloads. The trade-off is cache freshness and invalidation: cached search results can go stale, so teams typically combine time-based expiry with semantic similarity matching and track hit rates alongside accuracy metrics.

hackernews · ersinesen · Nov 30, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50703563)

**Background**: LLM-powered search usually works in two steps: the system calls a web search API or retrieval index to fetch candidate results, then feeds those documents into an LLM to write an answer. Both steps cost money—the search/retrieval API charges per query, and the LLM charges per input and output token. Caching is a standard optimization: response caching returns a stored answer for an identical request, while semantic caching embeds the query and serves a previous answer when a new query is close enough in meaning. DoorDash's reported win appears to come mostly from the first step, the paid search API calls.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/what-is-semantic-caching/">What is semantic caching ? Guide to faster, smarter LLM apps</a></li>
<li><a href="https://www.adaptiverecall.com/llm-caching/prompt-vs-response.php">Prompt Caching vs Response Caching Explained</a></li>
<li><a href="https://myengineeringpath.dev/genai-engineer/llm-caching/">LLM Caching — Semantic Cache , KV Cache ... | MyEngineeringPath</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical of the headline, with one arguing it was written to imply a 98% cut in model API costs when the reality is caching of web-search API results. Others noted that DoorDash's search has long been poor and they saw no recent improvement, one reader raised a methodological question about whether wrong answers and no-answer results were counted separately in the accuracy evaluation, and a few complained that the thread focused on criticizing the business instead of the engineering.

**Tags**: `#LLM cost optimization`, `#caching`, `#search`, `#DoorDash`, `#Hacker News discussion`

---

<a id="item-14"></a>
## [Guardian investigation alleges Amazon dark patterns and price fixing ensnare customers](https://www.theguardian.com/us-news/ng-interactive/2026/nov/30/amazon-dark-patterns-price-fixing-lawsuits) ⭐️ 6.0/10

A Guardian interactive investigation published on November 30, 2026 alleges that Amazon used manipulative "dark patterns" and pricing practices to lock in millions of shoppers and disadvantage third-party sellers. The report is built around cases such as Paul Saunders, an Evansville, Indiana, seller whose home-goods business grew from a garage experiment into a multimillion-dollar operation selling mattress toppers and pads on the platform, and it highlights litigation over Amazon's Subscribe & Save program. The story sits at the intersection of antitrust enforcement and consumer protection, adding public pressure on how the world's largest online retailer designs its checkout, subscription and pricing interfaces. If the allegations hold up in court or regulators act on them, the outcome could reshape subscription defaults, pricing rules and seller terms across the wider e-commerce industry. Amazon disputes the claims, calling the allegations about Subscribe & Save plans "factually implausible and legally unsupportable" in court documents, and says members receive an email before each delivery showing any price changes. The reporting aggregates lawsuits and seller accounts rather than presenting new technical findings, so the specific legal outcomes remain unresolved.

rss · The Guardian Business · Nov 30, 12:00

**Background**: "Dark patterns" are user-interface designs that steer people toward choices they would not otherwise make, such as hidden fees, pre-ticked add-on boxes, or unsubscribe buttons that are deliberately hard to find. Subscribe & Save is Amazon's recurring-delivery program that offers discounts in exchange for automatic repeat shipments, which makes its default settings and price-change notifications a natural focus for consumer-protection scrutiny. Concerns about such practices feed into broader antitrust cases accusing large platforms of self-preferencing and locking in both buyers and sellers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/ng-interactive/2026/nov/30/amazon-dark-patterns-price-fixing-lawsuits">‘Almost impossible to escape’: how Amazon won... | The Guardian</a></li>
<li><a href="https://acowebs.com/dark-patterns-ecommerce/">Dark Patterns in eCommerce : How Some Brands Manipulate Shoppers</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#antitrust`, `#dark-patterns`, `#consumer-protection`, `#e-commerce`

---

<a id="item-15"></a>
## [Nvidia's Jensen Huang to Testify Before Congress Over Alleged Spy Ties](https://www.theguardian.com/technology/2026/nov/30/nvidia-jensen-huang-house-panels) ⭐️ 6.0/10

Jensen Huang, described as Nvidia's recently reinstated CEO, is scheduled to appear Tuesday before three House panels — Foreign Affairs, the Select Committee on the Chinese Communist Party, and the Intelligence Committee — for a closed-door transcribed interview, then testify publicly Thursday before the Senate Banking Committee. Lawmakers are expected to press him on his ties to a woman suspected of being a Chinese intelligence asset, as well as on chip smuggling to China and the Trump administration's role in returning him to the company's helm. Nvidia is the central supplier of AI accelerators, so any congressional scrutiny of its leadership and of export-control enforcement directly touches the geopolitics of AI hardware. The hearing could reshape how strictly advanced chips are policed and turn Nvidia's CEO into a politically sensitive issue for the Trump administration, affecting customers, investors and supply-chain partners worldwide. The House session is closed-door but transcribed, meaning a formal record will exist even though the public will not see the questioning live, while the Senate Banking Committee hearing is open and is framed around oversight of US export controls under the banner of protecting America's AI advantage. The allegations involving the suspected intelligence asset remain unproven, and the article also raises the unusual claim that the Trump administration worked extensively to reinstall Huang as CEO.

rss · The Guardian Business · Nov 30, 11:00

**Background**: Nvidia designs the GPUs that power most large-scale AI training and inference, which has made it a focal point of US policy aimed at keeping the most advanced chips out of China. Washington's export controls restrict sales of top-tier AI accelerators to Chinese customers, and repeated reports of chips reaching China through third parties have fueled congressional interest in enforcement. Jensen Huang is the company's long-serving public face, so scrutiny of his personal conduct carries outsized weight for a firm whose products sit at the center of the US-China technology rivalry.

**Tags**: `#Nvidia`, `#US-China tech policy`, `#semiconductor export controls`, `#AI hardware`, `#national security`

---

<a id="item-16"></a>
## [Cleveland Clinic Explainer Links Red Hair Genetics to Altered Anesthesia Sensitivity](https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia) ⭐️ 5.0/10

A Cleveland Clinic article summarizes existing evidence that red hair, which is commonly caused by MC1R gene variants, is associated with altered pain perception and sensitivity to some anesthetics. The piece is an explainer rather than a new clinical trial or breakthrough, and it frames the redhead anesthesia link as a real but nuanced pharmacogenetic phenomenon. For anesthesiologists and patients, the topic is a practical reminder that genetic variation can affect drug response and pain perception, so individualized dosing and careful patient communication matter. It also shows how a widely repeated folk observation can be partly grounded in pharmacogenetics while still being easy to overstate. Cited evidence includes a 2005 Anesthesiology study reporting increased thermal pain sensitivity and reduced efficacy of subcutaneous lidocaine in redheads, and MC1R is a G protein-coupled receptor involved in pigmentation as well as inflammatory and pain pathways. However, the effect is not uniform: it depends on specific MC1R variants, the anesthetic used, and other clinical factors, so saying redheads are simply resistant to anesthesia is an oversimplification.

hackernews · illidan1000 · Dec 1, 00:50 · [Discussion](https://news.ycombinator.com/item?id=50709211)

**Background**: Red hair is largely caused by inherited variants in the MC1R gene, which encodes the melanocortin 1 receptor, a G protein-coupled receptor best known for regulating skin and hair pigmentation. MC1R is also expressed in pathways related to pain, inflammation, and the nervous system, which helps explain why researchers have looked at whether carriers respond differently to analgesics and anesthetics. Anesthesia sensitivity itself is complex and varies by drug class, dose, procedure, and individual physiology, so genetic findings are only one part of the clinical picture.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Melanocortin_1_receptor">Melanocortin 1 receptor - Wikipedia</a></li>
<li><a href="https://medlineplus.gov/genetics/gene/mc1r/">MC1R gene : MedlinePlus Genetics</a></li>
<li><a href="https://www.rdhmag.com/patient-care/article/14223142/redheads-and-anesthesia-analyzing-the-differences-in-pain-perception">Redheads and anesthesia : Analyzing the differences in pain perception</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters traded anecdotes: several redheads described waking during anesthesia and hearing anesthetists say it is always the redheads, and one commenter said an anesthesiologist mentioned the phenomenon back in 2005. Others were skeptical, with one commenter asking whether the redhead legend is just the law of small numbers and saying the article does not settle that, while another noted a Venezuelan population with mutations affecting anesthesia recovery.

**Tags**: `#genetics`, `#anesthesia`, `#medical-research`, `#HN-discussion`, `#human-biology`

---

<a id="item-17"></a>
## [Advent of Puzzles: 25 daily logic puzzles in an advent-calendar format](https://adventofpuzzles.io/) ⭐️ 5.0/10

A new indie website, Advent of Puzzles (adventofpuzzles.io), offers an advent-calendar-style experience with 25 logic puzzles that unlock one per day, and it drew roughly 200 upvotes and 52 comments on Hacker News. Players praised the difficulty ramp, noting that days 1-7 were simple while 8-10 became genuinely challenging. It shows how a small, polished web toy built around a seasonal format can win disproportionate community attention, a pattern familiar from Advent of Code. For puzzle and casual-game makers, it is a reminder that pacing and presentation matter as much as the puzzles themselves. The puzzles are described as graph-style connection challenges, and at least one instruction — "connect every pair" on day 1 — proved ambiguous enough to confuse players about whether same-colored pairs needed direct or transitive links. Commenters also reported that levels 9 and 10 are the same puzzle and that there is no way to share a score or victory after returning to the homepage.

hackernews · ruslan5t · Dec 1, 00:01 · [Discussion](https://news.ycombinator.com/item?id=50708657)

**Background**: Advent calendars traditionally reveal one small gift or image per day from December 1 to 25, and programmers have adopted the format through projects like Advent of Code, which publishes a daily coding puzzle each December. Puzzle websites in this genre rely on progressive difficulty to keep players coming back daily. The Witness, mentioned by one commenter, is a 2016 first-person puzzle game known for its line-drawing puzzles built on grid panels.

**Discussion**: The reception on Hacker News was enthusiastic, with commenters calling it "loads of fun" and "a cracking idea" that was well executed. Feedback focused on the difficulty curve (easy through day 7, hard from 8-10), a confusing day-1 instruction that needed clarification, a duplicated puzzle at levels 9 and 10, and a request for a share/score feature.

**Tags**: `#puzzles`, `#games`, `#web-app`, `#indie-project`, `#hacker-news`

---

<a id="item-18"></a>
## [UK Police Identify 15 Suspects in Post Office Horizon Scandal Probe](https://www.bbc.co.uk/news/articles/cw9876v28l8no?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

UK police said they have identified 15 suspects in the criminal investigation into the Post Office Horizon scandal, the long-running case in which faulty accounting software led to the wrongful prosecution of more than 900 sub-postmasters. The announcement marks a step forward in the criminal probe that has been running alongside the public inquiry into how the scandal happened. The Horizon scandal is widely described as the UK's most widespread miscarriage of justice, so naming suspects signals that accountability may finally extend beyond the overturned convictions to the people and organisations responsible for the software and the prosecutions. It is also a landmark case for the software industry, showing that defects in a widely deployed system can result in criminal liability and years of human harm. Being named a suspect does not mean the individuals have been charged, and police have not publicly identified them. The scandal involves convictions secured between 1999 and 2015, around 700 of them brought directly by the Post Office using Horizon evidence, with the Horizon system supplied by Fujitsu.

rss · BBC Business · Dec 1, 07:19

**Background**: Horizon is a point-of-sale and accounting system installed in UK Post Office branches from 1999, built and operated by Fujitsu. It repeatedly reported cash shortfalls that did not actually exist, and because the Post Office treated its data as reliable, sub-postmasters were accused of theft, fraud and false accounting — some were jailed, bankrupted or had their reputations destroyed. Campaigning by affected operators and reporting by outlets such as Computer Weekly eventually forced a public inquiry and legislation to quash hundreds of convictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.computerweekly.com/feature/Post-Office-Horizon-scandal-explained-everything-you-need-to-know">Post Office Horizon scandal explained... | Computer Weekly</a></li>
<li><a href="https://www.bbc.com/news/business-56859357">Convicted Post Office workers have names cleared</a></li>
<li><a href="https://www.theguardian.com/business/2024/apr/10/former-mp-tells-inquiry-post-office-was-operating-behind-scenes-deception-process">Ex-MP tells inquiry Post Office ran... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#software-ethics`, `#algorithmic-accountability`, `#justice-system`, `#software-failures`, `#uk-news`

---

<a id="item-19"></a>
## [Analysis Weighs What Happens If the AI Investment Boom Turns to Bust](https://www.investing.com/analysis/if-the-ai-boom-turns-to-bust-what-happens-next-200692586) ⭐️ 5.0/10

An investing.com analysis piece published under the headline "If the AI Boom Turns to Bust, What Happens Next?" explores the possible consequences of the current wave of AI-related investment turning into a downturn. Rather than reporting new data or events, it is a forward-looking scenario discussion framed around the risk of an AI investment bubble. The scale of capital flowing into AI data centers, chips and startups has become a major driver of equity markets and corporate capex, so any credible signal of a slowdown would ripple across hardware vendors, cloud providers and the wider tech sector. Such analysis matters to investors and industry planners trying to gauge how exposed their portfolios and roadmaps are to a potential AI spending correction. The piece is qualitative scenario commentary rather than a data-driven model, so it offers no specific forecasts, timelines or quantified downside estimates, and it should be read as an opinion column rather than research. Its value lies mainly in framing the question of what a spending pullback would mean, not in providing verifiable predictions.

rss · Investing.com Markets · Dec 1, 07:11

**Background**: An investment "boom" refers to a period when capital rushes into a sector faster than near-term revenue can justify, often pushing valuations well above historical norms; a "bust" is the subsequent reversal, when spending is cut and prices fall. In the AI context, the boom has centered on large-scale purchases of GPUs and other accelerators, construction of AI data centers, and heavy funding of AI startups. Because these purchases flow through supply chains — chip designers, foundries, memory makers, server assemblers and cloud operators — a downturn in AI spending would not stay confined to one company or country.

**Tags**: `#AI economics`, `#market analysis`, `#investment bubble`, `#AI industry`, `#financial risk`

---