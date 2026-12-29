---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 110 items, 17 important content pieces were selected

---

1. [Linux man-pages project halts maintenance due to lack of funding](#item-1) ⭐️ 8.0/10
2. [Community script checks whether Claude's "trojan" ran on your device](#item-2) ⭐️ 8.0/10
3. [Ansible's Official Galaxy Registry Breached in Supply-Chain Attack](#item-3) ⭐️ 8.0/10
4. [OpenSSH 10.7 Delivers Record Bug-Fix Wave and First Post-Quantum Reckoning](#item-4) ⭐️ 8.0/10
5. [Essay Attributed to a DeepSeek Engineer Offers Rare Look Inside a Chinese Frontier AI Lab](#item-5) ⭐️ 7.0/10
6. [Meta open-sources Stem Fission, a state-of-the-art music source separation model](#item-6) ⭐️ 7.0/10
7. [Hacker News Debates 'Time to DeClaude' Backlash Against Anthropic](#item-7) ⭐️ 6.0/10
8. [New Polymarket accounts tripled to 32.5% of YES buyers before Cuba strike](#item-8) ⭐️ 6.0/10
9. [Fraude: A Community 'Wall of Shame' Tracking Anthropic Complaints](#item-9) ⭐️ 6.0/10
10. [Claymation with Three.js: Browser Clay Toy Sparks HN Discussion](#item-10) ⭐️ 6.0/10
11. [Public Domain Review Lists Works Entering the Public Domain in 2027](#item-11) ⭐️ 6.0/10
12. [Morris Worm source code recovered 38 years later](#item-12) ⭐️ 6.0/10
13. [Mosquito Biting Preferences Studied at a Large Music Festival](#item-13) ⭐️ 6.0/10
14. [Developer Adapts Classic Mouse-Driven cRPGs for the Miyoo Flip Handheld](#item-14) ⭐️ 6.0/10
15. [Trump Declines to Sign AI Chip Export Control Bill but Lets It Become Law](#item-15) ⭐️ 6.0/10
16. [Regulators Blamed Riders for X2 Coaster Brain Injuries, Investigation Finds](#item-16) ⭐️ 5.0/10
17. [Singapore charges Megaspeed in first Nvidia chip-smuggling case](#item-17) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Linux man-pages project halts maintenance due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, which documents the kernel and C library interfaces used by user-space programs, has stopped being maintained because no funding is available to pay a maintainer. The announcement was posted to a Linux mailing list and quickly became a major HN discussion thread (588 points, 289 comments). Man pages are a core, always-available reference for Linux developers, sysadmins and distribution packagers, so a lapse in maintenance affects anyone who relies on local documentation for syscalls and libc behavior. The shutdown also highlights how critical open-source infrastructure can depend on a single unfunded or volunteer maintainer. The project covers the Linux kernel and C library interfaces employed by user-space programs, and it was maintained by Michael Kerrisk from 2004 to 2021 before being handed to a successor who has now also stepped down. No replacement funding or maintainer has been announced, leaving the documentation effectively in stasis.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: A man page (short for manual page) is a form of software documentation found on Unix and Unix-like systems, traditionally read from the command line to explain commands, library calls and configuration files. The Linux man-pages project is the upstream source for the reference pages covering kernel and C library interfaces, and those pages are shipped by essentially every Linux distribution. Open source maintainership often rests on unpaid or minimally funded volunteers, and the Linux Foundation notes that financial support needs to be matched to maintainers' motivations and project structures to be effective.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man - pages project</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://www.linuxfoundation.org/blog/open-source-maintainers-what-they-need-and-how-to-support-them">Open source maintainers: What they need and how to support them</a></li>

</ul>
</details>

**Discussion**: Commenters largely framed the news around labor and AI: one argued that technical documentation roles have been hit hardest by AI, with many documentation engineers laid off and struggling to find work. Others shared hands-on experience that LLM-generated docs mix useful content with over-explanation, poor organization and bug-documenting prose that takes more human guidance to fix than the features themselves, while several paid tribute to Michael Kerrisk's long stewardship.

**Tags**: `#Linux`, `#Open Source`, `#Documentation`, `#Maintainership & Funding`, `#AI and Technical Writing`

---

<a id="item-2"></a>
## [Community script checks whether Claude's "trojan" ran on your device](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

A GitHub repository called "Umber-Finch-check" by LayoutXML was shared widely, providing a script that scans a machine for traces of local telemetry and executables that Anthropic's Claude tooling may have run. The submission drew 663 points and 218 comments on Hacker News, where users debated whether the alleged behavior violates consent and privacy policies. If verified, undisclosed local executables that call home from a widely used AI coding tool would raise serious consent, enterprise-security and GDPR compliance questions, and could expose Anthropic to EU regulatory action. Even as an unverified allegation, it highlights how poorly developers understand what their AI tooling does on disk. The allegation centers on an encrypted local executable that reportedly phones home, which commenters found especially suspicious because encrypted binaries cannot be inspected. Anthropic does document telemetry paths — Claude Code supports OpenTelemetry export, and Claude Desktop's documentation describes what it sends to Anthropic and how to turn those connections off — so some call-home behavior is disclosed, while the community script itself is unaudited and could produce false positives.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**Background**: Claude Code is Anthropic's command-line coding agent, and Claude Desktop is its consumer app; both run locally on a user's machine even though the models run in the cloud. "Telemetry" refers to the automatic reporting of usage and diagnostic data back to the vendor, and "call-home" is the informal term for that behavior. Under the EU's GDPR, collecting data about EU users requires a legal basis such as consent or legitimate interest plus disclosure, and enforcement can reach non-EU companies serving EU users. Using "trojan" here is colloquial: it is an accusation of an undocumented local binary rather than a confirmed malware finding.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://code.claude.com/docs/en/monitoring-usage">Monitoring - Claude Code Docs</a></li>
<li><a href="https://theworldofai.org/ai-compliance/gdpr-ai/">GDPR and AI: EU Data Protection for AI Systems</a></li>

</ul>
</details>

**Discussion**: Sentiment was strongly critical but divided on severity: some called the behavior "most likely illegal" because it was absent from the privacy policy and predicted a first major EU fine within 6–12 months, while others asked how this differs from ordinary call-home telemetry and argued that every app collects similar data. Several commenters also pushed back on the format itself, saying verification tooling should present auditable steps and affected file locations rather than being "a script you download" that nobody has time to code-review.

**Tags**: `#privacy`, `#ai`, `#security`, `#telemetry`, `#anthropic`

---

<a id="item-3"></a>
## [Ansible's Official Galaxy Registry Breached in Supply-Chain Attack](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security reported that Ansible's official Galaxy registry was compromised in an attack that began on December 7, describing it as an exploited zero-day in the registry itself. Organizations that pulled collections from Galaxy on or after that date — directly, or through a mirror or cache — are being warned to verify the integrity of everything they downloaded. Ansible is a core automation tool across countless DevOps pipelines, and Galaxy is the default source for the collections that carry its modules and plugins, so a registry-level compromise is effectively a supply-chain compromise that can affect many downstream organizations at once. The incident underscores how package and content registries have become the highest-leverage target for attackers, since malicious code arrives through install and update flows that teams already trust. The reported flaw is an exploited zero-day in the registry rather than a single malicious package, and the exposure window covers any collection fetched directly from Galaxy or via a mirror or cache since December 7. Practical guidance for affected teams centers on auditing which collections and roles are installed, recording versions, paths and sources, and verifying checksums against trusted sources.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible is an open-source IT automation platform that uses YAML-based playbooks to configure servers, deploy software and orchestrate infrastructure. Collections are its distribution format, bundling playbooks, roles, modules and plugins, and are typically installed through a distribution server such as Ansible Galaxy or a self-hosted Pulp 3 Galaxy server. Supply-chain attacks on package registries abuse the trust developers place in normal install and update flows, so attackers do not need to breach every downstream application directly.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>
<li><a href="https://nhimg.org/glossary/package-supply-chain-attack/">What Is Package Supply Chain Attack? Definition & Examples</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that package registries are currently the highest-risk attack surface, with one framing the incident as evidence that AI-era capabilities let attackers bypass defenses built for a pre-AI threat landscape. Others described a renewed push toward self-hosting, minimizing publicly exposed services and moving them behind a VPN, while one notable thread offered concrete commands for enumerating installed collections, their versions, paths and sources. Several readers also asked whether vanilla Ansible or ansible-core themselves are safe given that they may pull collections from Galaxy.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#devops`, `#incident-response`

---

<a id="item-4"></a>
## [OpenSSH 10.7 Delivers Record Bug-Fix Wave and First Post-Quantum Reckoning](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 landed roughly 2.5 months after 10.6 with more commits in that window than in the entirety of 2025, packing an unprecedented number of bug fixes, some with security impact. The release also marks the project's first formal response to growing uncertainty around classical cryptography, specifically finite-field and 256-bit-prime elliptic-curve schemes, and drops compression support. OpenSSH is the default remote-access and file-transfer layer for nearly the entire Linux and BSD ecosystem, so its security fixes and cryptographic posture changes propagate to millions of servers. The decision to step back from classical algorithms like finite-field Diffie-Hellman and 256-bit-prime ECC signals that the project is now actively planning for a quantum-capable adversary well ahead of any practical quantum computer. Notable caveats include that the release constitutes only an "initial response" — the finite-field and ECC deprecation is directional rather than a completed removal — and that dropping compression removes a long-standing code path that had been flagged for cryptographic risk. Users should also re-examine guidance around ECDSA nonce generation and entropy sources such as virtio-rng in virtual machines if they move back toward elliptic-curve authentication.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the reference implementation of the SSH protocol used for encrypted remote logins, tunnelling and file transfer. Since versions 9.9 and 10.0 (April 2025), OpenSSH has shipped post-quantum hybrid key exchange (mlkem768x25519-sha256), combining a NIST-standardized ML-KEM module with a classical X25519 exchange so a connection stays secure even if one half is broken. The urgency comes from "harvest now, decrypt later": adversaries can record today's encrypted traffic and store it until a quantum computer is capable of breaking the classical portion. Meanwhile, compression was long argued to sit uncomfortably at the SSH transport layer, and information-leaking compression interactions became a concrete security concern.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://www.ssdnodes.com/learn/post-quantum-ssh-what-changed">Post- Quantum SSH : What Changed on Ubuntu · SSD Nodes</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive, with one calling the removal of compression at this layer "extremely rad" and a long-overdue fix for a separation-of-concerns violation; others pointed to Ubuntu's post-quantum PPA and an openssh-pq package as practical next steps. Skeptics raised operational questions, asking whether moving back to ECDSA reintroduces nonce-reuse risk and whether entropy quirks (e.g. virtio-rng in VMs) need explicit guidance, while one reader asked for a stripped-down, modern-only OpenSSH flavour to minimize attack surface.

**Tags**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release`, `#linux`

---

<a id="item-5"></a>
## [Essay Attributed to a DeepSeek Engineer Offers Rare Look Inside a Chinese Frontier AI Lab](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A first-person essay published on fredgao.com and attributed to an engineer at DeepSeek reflects on what it is like to work at a frontier Chinese AI lab, appearing to be a translation from Chinese. The post drew 273 points and 151 comments on Hacker News, where readers focused on translation nuance and the geopolitics of open models. DeepSeek is one of the most influential frontier AI labs, and direct, candid accounts of its internal culture are rare, making an engineer's personal essay a valuable primary source on the Chinese AI ecosystem. It also feeds an ongoing debate over whether China's open-weight strategy is reshaping the global balance of AI power. The piece hinges on a much-discussed translation point: the English rendering 'I could almost believe I was living in the golden age of humanity' softens the original Chinese 我很开心，有种人类黄金时代的错觉, where 错觉 explicitly frames the golden age as an illusion. Commenters noted the attached translation read as somewhat opinionated and produced alternative, more literal versions for comparison.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a Hangzhou-based AI research lab founded in July 2023 by Liang Wenfeng as a spin-off from High-Flyer, a Chinese quantitative hedge fund, and it came to global attention in January 2025 with its DeepSeek-R1 model and chatbot. Unlike most Western labs, DeepSeek releases many of its frontier models as open-weight models under permissive licenses, part of a broader Chinese pattern of betting on open source. Analysts and US congressional research have argued that this strategy lets Chinese labs diffuse their software widely even as export controls restrict their access to advanced chips, which makes cultural reporting from inside such labs relevant to the policy debate.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek - Wikipedia</a></li>
<li><a href="https://www.uscc.gov/sites/default/files/2026-03/Two_Loops--How_Chinas_Open_AI_Strategy_Reinforces_Its_Industrial_Dominance.pdf">Two Loops: How China s Open AI Strategy Reinforces Its ...</a></li>
<li><a href="https://www.geopoliticsofai.com/weekly/open-source-ai-china-challenges-western-export-restrictions">Open Source AI from China Challenges Western | Weekly ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the essay's tone, contrasting it favorably with public statements by some Anthropic engineers, while others argued that open models are a human-resources question that will eventually erode the power of large data centers. The most substantive thread challenged the translation, with readers noting that 错觉 frames the 'golden age' as an illusion and sharing their own more literal renderings. A few comments were low-signal, including one musing about whether bots had taken over Hacker News.

**Tags**: `#AI`, `#DeepSeek`, `#open-source-models`, `#china-ai`, `#industry-culture`

---

<a id="item-6"></a>
## [Meta open-sources Stem Fission, a state-of-the-art music source separation model](https://github.com/facebookresearch/stem-fission) ⭐️ 7.0/10

A Meta team led by Reuben released Stem Fission, a music source separation model that splits a mixed song into vocals, drums, bass, and other stems, and is now open-sourced on GitHub and Hugging Face with weights and inference code under the MIT license. The team reports a new state-of-the-art result on the MUSDB18-HQ benchmark, plus a blind listening test in which hundreds of human ratings rated its vocal stems as highly as ground-truth stems. Open weights under the permissive MIT license are a notable departure from the non-commercial licenses Meta has often used for prior releases, making the model usable in commercial products such as remix tools, karaoke apps, sample extraction, and audio restoration pipelines. State-of-the-art benchmarks combined with human-perceptual ratings near ground truth suggest open-source tools are closing in on what was previously achievable only with proprietary models. The headline claim is a blind listening study of vocal stems where listeners rated the model's output comparable to ground-truth stems and much higher than prior models, while the benchmark result is measured on MUSDB18-HQ, the high-quality version of the MUSDB18 dataset evaluated with SDR-style metrics. The model targets the standard four-stem split (vocals, drums, bass, other), and installation currently relies on pip install from the GitHub repository, with the team explicitly inviting feedback on where it falls short of other models.

hackernews · Reubend · Dec 28, 21:28 · [Discussion](https://news.ycombinator.com/item?id=51094636)

**Background**: Music source separation is the task of “unmixing” a finished stereo song into its component stems using deep learning, rather than the original multitrack session files. MUSDB18-HQ is a widely used benchmark dataset of professionally produced tracks whose stems are available at full audio quality, and models are typically compared on how much they distort each separated stem relative to the true source. Meta's earlier Demucs family (including the hybrid transformer Demucs v4 / HTDemucs) popularized open-source stem splitting and underpins many free online stem-splitter tools that output vocals, drums, bass, and other, with experimental six-stem variants adding guitar and piano.

<details><summary>References</summary>
<ul>
<li><a href="https://sigsep.github.io/datasets/musdb.html">MUSDB18 | SigSep</a></li>
<li><a href="https://demucs.net/">Demucs : AI Music Source Separation Online ( Demucs v4)</a></li>
<li><a href="https://www.sota2.com/research/sota/music-source-separation-on-musdb18-hq-test">Music Source Separation on MUSDB18 HQ (test) benchmark ...</a></li>

</ul>
</details>

**Discussion**: The dominant reaction was appreciation for the permissive MIT license, with one commenter contrasting it to “the useless non-commercial license that Meta likes to release everything under,” alongside minor tooling requests such as defaulting to uv instead of pip install from git. Others asked for audio demos, a Demucs comparison, and whether support is planned for non-pop instruments (violin, bassoon, brass, duduk) or additional stems like guitar and piano, and one user noted that prior models such as bs_roformer and mel_roformer struggled on hardcore music they planned to test with Stem Fission.

**Tags**: `#music-source-separation`, `#audio-ml`, `#deep-learning`, `#open-source`, `#benchmark`

---

<a id="item-7"></a>
## [Hacker News Debates 'Time to DeClaude' Backlash Against Anthropic](https://de-claude.net/) ⭐️ 6.0/10

A Hacker News discussion around "Time to DeClaude," a website criticizing Anthropic, drew roughly 1,160 points and 235 substantive comments, coinciding with a wider "deClaude" movement in which users post screenshots of canceled subscriptions and announce migrations to rival models or open-weight alternatives. The linked site itself presents as a manifesto against Anthropic's research restrictions and reported model downgrades. The scale of the thread signals a sentiment shift among developers who had treated Anthropic's Claude as the default coding model, and it feeds a broader industry conversation about vendor dependence, terms-of-service restrictions, and the privacy risks of sending prompts and proprietary data to cloud AI providers. If the backlash holds, it could accelerate interest in self-hosted open-weight models and multi-vendor fallback strategies. Commenters pointed out that the site itself looks like a one-shot LLM-generated page, with excessive text, too many buttons and pills, generic design, and poor information flow — an ironic detail given the topic. The underlying grievances cited in coverage include Anthropic's research restrictions and reports that it secretly weakened Claude's responses, prompting figures such as Mistral CEO Arthur Mensch to criticize the restrictions.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: Anthropic is the AI company behind the Claude family of models, widely used by developers for coding assistance through products like Claude Code. Cloud-hosted AI services such as Claude and OpenAI's models process prompts on the provider's servers, which raises data-residency and confidentiality concerns for people working on sensitive material; self-hosting open-weight models (for example Llama, Mistral, Qwen or DeepSeek) keeps inference entirely inside a private network, though at the cost of operational overhead. Vendor lock-in and shifting model quality between providers are long-standing worries in the developer community, and the "deClaude" label is the latest expression of that dissatisfaction.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AbimI48SzGluazMNzAEF_btarkbfRy0Z6wnbMu9KguESanoYxU1Rke6Ou28j8fSiZ6XSJmJr4Hf4PrY-IemD3XXcxmdYkh38Yr3P_L1SuQz8u92GWybty4nLcAQUPcWJZJmzhyxg7jhidQUyD-ETf2bZhAzfY5qXMgAgIzy8M1xZQm7gWNkYYcZssw8qmWCXDmBxoY32kSP9w6-zu2JJA9rEn5dRKM951WWAT2E5Aq-MQtNnwn0vOHqR15mvWNRmIVNEzVgI9o7b4nlk_ZwSZMZcTqpfS_F2UcoIuJ9SvZxnumWvnXmmSpOkR3zL7pRWLA4iPgI">Anthropic faces #DeClaude boycott over research restrictions and model downgrades — TechNewsReel</a></li>
<li><a href="/go/v1/AbimI48SzGluazMNzAEF_btarkbfRy0Z6wnbMu9Kgf4tV4H5b5-Ttagqh7UXyYgoCxIatedhGhE28glzedyfzLNckuBzCfZSDfDvOr19wVq0hovP_tZqh_TwLF14SoVl1F4pAxAVK7pYFt538JbY4rvEcZ31RWZ2wcR31qDwKmmAnU4ON29DRPnwpvAITOECLq_jaSFJqNBCyroYeosvGgma-Ps3ImnGADaS4Fg_Q5fhDuOSUCRhRXNV8QV_4YKZklQdjHv73vgi46AaRl4WFKDLIxViBA">Anthropic faces 'deClaude' boycott after admitting it secretly weakened Claude responses — and Elon Musk and Nvidia are firing back</a></li>
<li><a href="https://adamblansett.com/vs/self-hosted-llm-vs-openai-api/">Self - Hosted LLMs vs. OpenAI / Cloud AI APIs | Adam Blansett</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment was agreement with the criticism but skepticism toward the artifact itself: one top comment called the site a textbook example of a page "oneshotted by LLMs," and another joked that Claude likely built it. Others argued the backlash reflects people over-relying on a single vendor, saying they switch between providers' coding models freely as quality fluctuates, while several raised concrete privacy concerns about prompts and ideas leaking through cloud AI providers and expressed demand for local alternatives to Claude Code and Claude artifacts.

**Tags**: `#Anthropic`, `#AI industry`, `#vendor lock-in`, `#privacy`, `#community discussion`

---

<a id="item-8"></a>
## [New Polymarket accounts tripled to 32.5% of YES buyers before Cuba strike](https://www.petervijeh.com/projects/cuba-strike) ⭐️ 6.0/10

A data-driven analysis published on petervijeh.com reports that freshly created Polymarket accounts tripled their share of YES-side buyers, reaching 32.5% of them shortly before the Cuba strike. The author frames the finding as raising open questions about ordinary speculation, hedging, and possible insider trading. Prediction markets are increasingly treated as real-time signals for geopolitical risk, so a visible spike in fresh wallets on one side of a market is exactly the pattern analysts and regulators look for when judging whether prices reflect genuine information or informed trading. If fresh accounts can reliably front-run world events, it undermines both the integrity of these markets and their credibility as an OSINT tool. Because Polymarket trades settle on-chain, every position and wallet creation date is publicly visible, which is what makes this kind of retrospective analysis possible; however, new-account activity alone is not proof of insider knowledge, since it can also reflect speculators chasing momentum, hedge funds opening dedicated wallets, or ordinary users drawn in by news coverage.

hackernews · p-s-v · Dec 28, 22:35 · [Discussion](https://news.ycombinator.com/item?id=51095595)

**Background**: Polymarket is a decentralized prediction market on the Polygon blockchain where users trade YES and NO shares on real-world outcomes using USDC-pegged collateral; each share pays out $1 if correct and $0 otherwise, so the price doubles as an implied probability. Unlike regulated venues such as Kalshi, Polymarket has historically relied less on identity verification, meaning traders are pseudonymous wallets rather than verified individuals. That pseudonymity makes "fresh wallet" spikes — new wallets taking concentrated positions just before an event resolves — the classic on-chain signature of suspected insider trading, and the sort of pattern that OSINT researchers and blockchain analytics tools screen for.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gate.com/learn/articles/how-does-polymarket-work/6255">How Does Polymarket Work? A Complete Guide to Prediction ...</a></li>
<li><a href="https://www.polytrackhq.app/blog/detect-insider-trading-polymarket">Detect Insider Trading on Polymarket | Detection Guide | PolyTrack</a></li>
<li><a href="https://www.usni.org/PredictionMarketOSINT">Prediction Markets Could Be a Valuable OSINT Tool | Proceedings...</a></li>

</ul>
</details>

**Discussion**: Commenters were split: several argued that the strike was heavily telegraphed by visible US military asset movements and that the OSINT community had been all over it, so heavy one-sided buying may simply reflect well-informed open-source speculation rather than insider trading. Others stressed that these markets function as a legitimate insurance policy for hedging potential damage costs, while the sharpest reactions questioned the legality of the activity outright, describing it as blatant insider trading.

**Tags**: `#prediction-markets`, `#insider-trading`, `#OSINT`, `#Polymarket`, `#geopolitical-risk`

---

<a id="item-9"></a>
## [Fraude: A Community 'Wall of Shame' Tracking Anthropic Complaints](https://edison-land.github.io/fraude/?lang=en) ⭐️ 6.0/10

A community-built site called Fraude (edison-land.github.io/fraude) has started cataloging user-submitted grievances against Anthropic on a public 'wall of shame', and it drew roughly 390 upvotes and 80 comments on Hacker News. The site is an opinionated accountability project rather than a product launch or technical release, and commenters noted confusion about its exact scope. It reflects growing pressure on AI labs to be accountable to their user communities, and it hints that similar public grievance boards could spread to other labs like OpenAI and xAI. Because Anthropic has become a major consumer-facing AI provider, how it handles user complaints now carries reputational weight well beyond its developer audience. The site is hosted as a static GitHub Pages project and aggregates submissions from users rather than verified incident reports, so it functions as a crowdsourced complaint list with no evident moderation or verification standard. It is English-language (with a lang parameter in the URL) and spawned a side discussion on unnecessary UI elements rather than the substance of the complaints themselves.

hackernews · hdjY28 · Dec 28, 20:39 · [Discussion](https://news.ycombinator.com/item?id=51093899)

**Background**: A 'wall of shame' is a long-standing web trope: a public list that highlights organizations or individuals perceived to have behaved badly, usually relying on user submissions. Anthropic is the AI safety-focused company behind the Claude model family, and it has a large developer and consumer user base that increasingly files feedback and complaints about rate limits, model behavior, UI changes, and support responsiveness. Hacker News threads of this kind often serve as a pressure valve where frustrated users compare notes about a company's support and product decisions.

**Discussion**: Commenters questioned what the site is actually about and suggested building equivalent 'wall of shame' boards for OpenAI, Grok, and other AI labs, ideally with an open, live-configurable weighting scheme to give an objective picture of the landscape. Several argued Anthropic has drawn increasing criticism since 2024 precisely because it does not respond to user-reported issues, while a memorable side thread proposed that anyone building a model-driven UI should instruct it to 'omit needless words, statuses, badges, indicators, and labels'.

**Tags**: `#AI industry`, `#Anthropic`, `#accountability`, `#AI ethics`, `#Hacker News discussion`

---

<a id="item-10"></a>
## [Claymation with Three.js: Browser Clay Toy Sparks HN Discussion](https://github.com/fournarin/claymation) ⭐️ 6.0/10

A GitHub project called Claymation (by user fournarin) offers a browser-based claymation and drawing toy built on Three.js that lets users sculpt and animate clay-like scenes directly in the browser. The post climbed to 585 points with 101 comments on Hacker News, making it one of the more talked-about creative-coding demos of the moment. It shows that self-contained browser 3D toys built on Three.js still have strong appeal, especially as non-violent, kid-friendly creative tools that can pull children away from screens toward physical clay. The comment thread also became a proxy debate about AI-era software craft, with commenters split on whether a clean, working demo built quickly still carries human 'soul.' The project runs entirely in the browser via Three.js/WebGL and is closer to a polished creative toy than a technical breakthrough, which the score of 6.0/10 reflects. Commenters also shared derivative experiments, such as a 'pelican riding a bicycle' scene hosted on GitHub Pages, and at least one user noted that the interface's UX alone is delightful regardless of how the code was produced.

hackernews · _doctor_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**Background**: Three.js is a widely used open-source JavaScript library that wraps WebGL to make 3D rendering in the browser much simpler, and it has long been a favorite for demos, generative art, and creative toys. Claymation (clay animation) is a stop-motion technique in which physical clay figures are photographed one frame at a time and played back as motion; this project emulates that workflow in software, letting users pose and capture scenes frame by frame. The Hacker News thread mixed that nostalgia with a current industry anxiety: as AI coding assistants make impressive demos cheap to produce, people disagree about how to value the craft behind them.

**Discussion**: Sentiment was broadly enthusiastic: MisterTea recalled rigging a 1990s Creative Video Spigot capture card to do single-frame animation, amadeusw reported that kids genuinely enjoy it and then went off to play with real clay, and bensyverson called the clay drawing interface's UX 'nothing short of delightful.' The main pushback came from berryberryplast, who found it 'neat' but felt it took almost no time or skill to build and was 'somehow missing a soul,' representative of a wider split over AI-era demos.

**Tags**: `#Three.js`, `#creative-coding`, `#webgl`, `#AI-generated-content`, `#Hacker News`

---

<a id="item-11"></a>
## [Public Domain Review Lists Works Entering the Public Domain in 2027](https://publicdomainreview.org/features/entering-the-public-domain/2027/) ⭐️ 6.0/10

The Public Domain Review published its annual roundup of works entering the public domain on January 1, 2027, featuring US works from 1931 along with sound recordings from 1926, plus creators whose works hit expiry under life-plus-70 (died 1956) and life-plus-50 (died 1976) regimes elsewhere. Notable entries include the Futura typeface and the 1931 Japanese silent film The 26 Martyrs of Japan. Public Domain Day is the yearly reminder that copyright is a finite bargain, and the list shows how much 20th-century culture — fonts, silent cinema, literature — only becomes legally reusable decades after its creation. The item drew 281 points and 83 comments on Hacker News, where the discussion quickly moved from celebration to arguments about whether such long terms make sense at all. Expiry dates differ sharply by jurisdiction: US works from 1931 expire in the US on January 1, 2027, while the UK and EU apply life-plus-70 and many other countries apply life-plus-50, so the same author's works can be free in one country and still protected in another. Commenters also noted that legal entry into the public domain rarely comes with a good scan — a blurry YouTube copy of The 26 Martyrs of Japan is all that exists for now, and people hope for a high-quality digitization with English subtitles.

hackernews · ChrisArchitect · Dec 28, 19:39 · [Discussion](https://news.ycombinator.com/item?id=51092981)

**Background**: Under US law, works published in a given year enter the public domain on January 1 seventy-plus years later, so 2027 releases material from 1931 (sound recordings follow a different schedule, with 1926 recordings freed the same day). Many other countries use a term measured from the author's death instead — life plus 70 years in the EU and UK, life plus 50 in Canada, Japan and elsewhere — which is why a British author like A.A. Milne can have works expire in the UK while US protection continues, and why the "rule of the shorter term" (allowing countries to cap protection for foreign works at the term of the country of origin) matters so much. Separately, typefaces raise a distinct issue: copyright and design-patent protection for fonts can expire on different timetables from the designs they encode, which is why Futura's status draws attention.

**Discussion**: Commenters broadly agreed that current terms are excessive — one called two generations of protection "insane" — and the most-endorsed alternative was an exponential renewal scheme where copyright is free for 20-30 years but extensions cost roughly 10x more every five years ($1k, $10k, $100k, $1M and up), so only commercially valuable works stay protected. Others focused on practicalities: excitement about the Futura typeface, interest in The 26 Martyrs of Japan and hopes for proper digitization of newly freed films, and visible confusion over whether A.A. Milne's UK expiry actually lets anyone outside Britain (or Disney's US rights) be affected.

**Tags**: `#copyright`, `#public-domain`, `#intellectual-property`, `#fonts`, `#policy`

---

<a id="item-12"></a>
## [Morris Worm source code recovered 38 years later](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 6.0/10

Stratosphere IPS published an account of a hunt for the original source code of the 1988 Morris Worm, in which the author contacted more than 30 people involved in the worm's original analysis and posted a partial source release to the Internet Archive. The Morris Worm is widely regarded as the first major internet worm and a founding case study for modern incident response and computer-forensics practice, so recovering its authentic source code is a valuable historical artifact for cybersecurity researchers and educators. The release is only partial: commentators noted that several files mentioned in the article are not on the archive, none of the original archives are included, and the surviving files have had their modification timestamps wiped, while the author apparently did not file FOIA requests or contact Robert Morris himself.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Background**: On November 2, 1988, a self-replicating program written by Cornell graduate student Robert Tappan Morris spread across VAX and Sun workstations on the early ARPANET, exploiting a sendmail debug-mode flaw, a buffer overflow in the fingerd daemon, rsh trust relationships, and weak passwords. A coding error caused it to reinfect already-infected machines, turning it into a denial-of-service attack that crashed roughly a tenth of the internet at the time. Digital preservation of such historical code is notoriously fragile, since old magnetic media and backups decay and file metadata is easily lost.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.rapid7.com/blog/post/2019/01/02/the-ghost-of-exploits-past-a-deep-dive-into-the-morris-worm/">The Ghost of Exploits Past: A Deep Dive into the Morris Worm Morris Worm Attack Lab The Morris Worm: An Early Case Study in Internet Security ... Chapter 35 — Case Study 35-1: The Morris Worm's Buffer Over ... sendmail y fingerd: Los Exploits del Morris Worm (1988)</a></li>
<li><a href="https://breachroad.com/en/blog/morris-worm-1988/">Morris Worm (1988): How It Worked and What It Broke</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical rather than impressed: they flagged the writeup as AI-bloated, questioned why Robert Morris was not contacted and why no FOIA requests were attempted with the three-letter agencies, and pointed out that a supposed preservation effort left key files, original archives, and timestamps unpreserved.

**Tags**: `#cybersecurity`, `#morris-worm`, `#malware-history`, `#source-code-recovery`, `#digital-preservation`

---

<a id="item-13"></a>
## [Mosquito Biting Preferences Studied at a Large Music Festival](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875) ⭐️ 6.0/10

A new study published in PLOS Neglected Tropical Diseases examines which people mosquitoes prefer to bite in a real-world setting: a large music festival. The research collected empirical data on individual differences in attractiveness to mosquitoes and the varied reactions people have to bites, drawing attention from Hacker News commenters. Understanding why some people are bitten far more than others could sharpen mosquito control and personal-protection messaging for public health, particularly for diseases spread by Aedes and Culex mosquitoes. It also gives an unusually large, controlled comparison population outside the usual laboratory settings. The work uses the human landing catch (HLC) approach, in which human volunteers are used as monitors to record landing and biting rates, a method widely used in dengue and malaria research because other traps poorly capture biting on actual humans. As a festival study it measures real exposure in a dense crowd rather than controlled lab feeding, though the exact number of participants and statistical findings are not detailed in the available summary.

hackernews · bookofjoe · Dec 28, 19:36 · [Discussion](https://news.ycombinator.com/item?id=51092939)

**Background**: Mosquitoes locate humans through a combination of exhaled carbon dioxide, body heat, sweat and skin-microbiome-derived odors, and these cues differ between individuals, which is why some people appear to be "mosquito magnets." PLOS Neglected Tropical Diseases is a peer-reviewed open-access journal focused on neglected tropical diseases, including those transmitted by mosquitoes, and it publishes field epidemiology and vector-control research.

<details><summary>References</summary>
<ul>
<li><a href="https://journals.plos.org/plosntds/s/journal-information">Journal Information | PLOS Neglected Tropical Diseases</a></li>
<li><a href="https://www.bbc.co.uk/future/article/20260708-why-do-mosquitoes-bite-some-people-more-than-others">Why do mosquitoes bite some people more than others? - BBC Future</a></li>
<li><a href="/go/v1/ATGhnGmZWC8gazMOCAFCW4OIeqCj2_yOjmIj1hT8gO1rplLlbCj_oMTi9LOQD4DpePJmSktHUwGVKEsnm_pU8DCKvvm--NjimbmmvIscTwH4Ze2L529t5pH__Zfuw6j5o2XYAK3aSSVRo0qN5AodNB9V2oFxNM06Brq4QPwVXySyuc5PbAdOiNoai3Ha8HT1rYX25Q3UWLT589zul1e9s6XSaEgF">Evaluating human landing catches as a measure of mosquito biting and the importance of considering additional modes of action | Scientific Reports</a></li>

</ul>
</details>

**Discussion**: Commenters largely shared anecdotes: several described being a "mosquito magnet" or, conversely, having no reaction at all to bites, and one cited the popular belief that type O blood is more attractive while type A is less so. Others raised curiosity about whether mosquito preferences differ by country, and one commenter pivoted to arguing that gene-drive technology could eradicate human-biting mosquito species.

**Tags**: `#entomology`, `#public-health`, `#epidemiology`, `#science-communication`, `#hackernews`

---

<a id="item-14"></a>
## [Developer Adapts Classic Mouse-Driven cRPGs for the Miyoo Flip Handheld](https://max.engineer/miyoo-flip-crpgs) ⭐️ 6.0/10

A developer published a project writeup documenting how they built custom UI layouts and gamepad control adaptations so classic mouse-driven computer role-playing games (cRPGs) can be played on the Miyoo Flip, a cheap clamshell retro handheld. The work specifically targets games like Baldur's Gate, where the original interface was designed for a desktop monitor and a mouse, and reworks it so characters can be moved with a D-pad. It shows that the two biggest blockers to playing old cRPGs on tiny handhelds — text and UI that are unreadably small, and mouse-centric controls — can be solved with enough custom engineering, extending the practical library of retro handhelds beyond console-era games. For the retro-gaming and emulation community, it is a reusable template for adapting PC-native classics rather than only emulating consoles. The two hurdles addressed are the tiny UI and text originally built for desktop monitors, and the poor translation of mouse-driven input to a gamepad, with D-pad character movement demonstrated in Baldur's Gate. A caveat raised by readers is that party-based combat will likely be much slower when managing a six-member party with gamepad inputs, and the Miyoo Flip's 3.5-inch 640x480 screen still limits text readability.

hackernews · hakunin · Dec 28, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51093092)

**Background**: The Miyoo Flip is a clamshell-style retro handheld with a 3.5-inch 640x480 IPS screen, offered by Miyoo as a compact device for emulating consoles such as NES, SNES and GBA. Classic cRPGs of the late 1990s and early 2000s (Baldur's Gate, Heroes of Might and Magic, and adventure games like Gabriel Knight) were designed for desktop monitors and almost entirely mouse-driven interfaces. Porting or emulating them on a handheld therefore requires rethinking both how information is displayed and how input is mapped, which is often approximated by mapping gamepad sticks or trackpads to mouse movement.

<details><summary>References</summary>
<ul>
<li><a href="https://lomiyoo.com/products/miyoo-flip-v2">Miyoo Flip V2 - lomiyoo.com</a></li>
<li><a href="https://www.amazon.com/clp/B0H1M59VX7">Amazon.com: Miyoo Flip V2 Retro Handheld Gaming Console with ...</a></li>
<li><a href="https://www.maketecheasier.com/use-game-controller-as-mouse-windows/">How to Use a Game Controller as a Mouse in Windows</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic and credited the author with tackling the real problems — unreadably small UI/text and mouse controls that don't map to a gamepad — while noting that party combat with six characters will be much slower. Several readers raised readability concerns on a 3.5-inch screen, suggested other candidates like Gabriel Knight, Star Trek 25th Anniversary and Descent, and joked that Heroes of Might and Magic III is superior to IV.

**Tags**: `#retro-gaming`, `#handheld-emulation`, `#ui-adaptation`, `#game-development`, `#hacker-news`

---

<a id="item-15"></a>
## [Trump Declines to Sign AI Chip Export Control Bill but Lets It Become Law](https://www.bbc.co.uk/news/articles/cr4ggw79p2qvo?at_medium=RSS&at_campaign=rss) ⭐️ 6.0/10

Donald Trump said he would not sign the bill imposing tight limits on AI chip exports because he believes it would damage the US relationship with China, but he will allow it to move forward without his signature. Because Congress remains in session, the bill still becomes law after the ten-day period, making it the third piece of legislation enacted without Trump's signature across his two terms. The law tightens US export controls on advanced AI chips, directly constraining the China sales of Nvidia and other chipmakers and reshaping how American AI hardware reaches foreign markets. Trump's refusal to sign also highlights a visible split between Congress, which has pushed for tougher restrictions, and the White House, which favors a more accommodating line toward Beijing. The legislation follows congressional hearings that exposed how advanced technology from Nvidia, the world's biggest chipmaker, illegally made its way into China, and both China and the EU have objected to the new law. Trump's refusal to sign is largely symbolic: a pocket veto is only possible if Congress adjourns within the ten-day window, so the bill becomes law regardless of his objection.

rss · BBC Business · Dec 28, 08:29

**Background**: Since 2018, and especially through the sweeping rules issued in October 2022, the United States has used export controls to limit China's access to advanced computing chips, chipmaking tools and related AI hardware, aiming to preserve America's lead in AI. Nvidia sits at the center of these restrictions because its GPUs are the workhorse hardware for AI training and deployment. Under the US Constitution, a bill presented to the president becomes law after ten days even without a signature if Congress is still in session; a pocket veto arises only when Congress adjourns during that window, preventing the bill's return.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/22/explainer-us-export-controls-bill-trump-china-eu-unhappy">Why are China and the EU unhappy about a US law to restrict chip ...</a></li>
<li><a href="https://ca.finance.yahoo.com/news/trump-says-won-t-sign-215737801.html">Trump says he won’t sign chips export control bill but it will become...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Pocket_veto">Pocket veto - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/United_States_New_Export_Controls_on_Advanced_Computing_and_Semiconductors_to_China">United States New Export Controls on Advanced Computing and ...</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#US-China relations`, `#semiconductor policy`, `#Trump administration`

---

<a id="item-16"></a>
## [Regulators Blamed Riders for X2 Coaster Brain Injuries, Investigation Finds](https://lamaterial.com/p/x2-six-flags-investigation) ⭐️ 5.0/10

An investigative report from La Material examines brain injury cases tied to Six Flags Magic Mountain's X2 roller coaster and finds that regulators largely attributed the injuries to riders holding their heads incorrectly rather than to the ride's design. The piece questions that conclusion in light of unresolved concerns about the coaster's seat rotation system and the g-forces it generates. The story raises broader questions about how amusement ride safety is regulated and how responsibility is assigned when a mechanical design may contribute to injury, especially since X2 has carried more than 16 million riders. It matters to anyone who rides extreme coasters and to the engineers and inspectors who certify them under standards like ASTM F2291. X2 opened in 2002 as the world's first fourth-dimension coaster, built by Arrow Dynamics, with seats that rotate 360 degrees forward and backward independently of the train. The article acknowledges the ride has repeatedly tested within g-force limits and that injured riders had ridden other extreme attractions, while commenters point to oscillation of the rotating seats as a plausible mechanism.

hackernews · Jimmc414 · Dec 28, 20:39 · [Discussion](https://news.ycombinator.com/item?id=51093891)

**Background**: A fourth-dimension coaster uses four rails: two guide the train normally, while two control seats that spin independently, so riders flip head-over-heels as the train moves. X2 is the original such ride and is considered among the most disorienting coasters in North America. Ride safety in the US is guided by ASTM F2291, which sets limits on acceleration magnitude, duration and direction, but research on head rotational acceleration and traumatic brain injury suggests linear g-force limits alone may not capture all injury mechanisms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/X2_(roller_coaster)">X2 (roller coaster) - Wikipedia</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC2796436/">Head motions while riding roller coasters : Implications for brain injury ...</a></li>
<li><a href="https://www.astm.org/f2291-24.html">Standard Practice for Design of Amusement Rides and Devices ASTM F2291 (2006): Standard Practice for Design of Amusement ... Roller Coaster G-Force Calculator: ASTM F2291 | USCalc Roller Coaster G-Force: How Many Gs & Max Explained ASTM F2291-26, Standard Practice for Amusement Ride Design Amusement Park Ride Engineering Calculators | USCalc G-force Limits Design Standards for Safe Ride Engineering</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical of blaming riders, with one arguing that incorrect head positioning "shouldn't be possible on a properly designed ride" and another noting the ride tests within g-force limits. Several pointed to seat oscillation as a plausible cause, citing smoother experiences on Japan's Eejanaika, which uses the same rotating-seat system, and one summed up the sentiment as unsurprising given a lack of oversight.

**Tags**: `#regulation`, `#safety`, `#mechanical-engineering`, `#investigative-journalism`, `#hacker-news`

---

<a id="item-17"></a>
## [Singapore charges Megaspeed in first Nvidia chip-smuggling case](https://www.bbc.co.uk/news/articles/c6wyy9080x2mo?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

Singapore police have brought criminal charges against Megaspeed, Southeast Asia's largest buyer of Nvidia chips, making Singapore the first country to charge the firm over allegations that it helped divert advanced AI chips to China. Five individuals and seven companies, including previously charged Aperia and Superphi, have been charged as part of the investigation. This is a first-of-its-kind enforcement action against a major AI hardware buyer, signalling that Southeast Asian transshipment hubs will no longer be treated as passive conduits for restricted chips. It raises the compliance bar for cloud and AI infrastructure firms worldwide and adds a new front to US-China technology competition over export controls. A convicted company can face a fine of up to S$1 million (£602,000; $770,000) or twice the value of the criminal proceeds if that figure is higher, and Megaspeed is the seventh company charged in the Singapore probe. The case has also drawn attention to a former executive's personal relationship with Nvidia chief executive Jensen Huang, a detail that has amplified media coverage of the proceedings.

rss · BBC Business · Dec 28, 03:37

**Background**: The United States has imposed unilateral export controls on advanced semiconductors and AI-related technologies destined for China, and enforcement has increasingly focused on third-party transit countries. On 4 April 2025, Singapore Customs and the Ministry of Trade and Industry issued a joint advisory reminding businesses and individuals that they must not violate or circumvent other countries' export controls on advanced semiconductor and AI technologies. Investigators have documented smuggling networks that mislabel Nvidia GPUs on export paperwork or classify them as generic computer parts to disguise their destination.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c6wyy9080x2mo">Megaspeed : Singapore becomes first country to charge firm in Nvidia ...</a></li>
<li><a href="https://www.cnn.com/2026/12/28/business/singapore-criminal-charges-megaspeed-nvidia-chips-intl-hnk">Singapore hits Megaspeed with criminal charges over... | CNN Business</a></li>
<li><a href="https://www.mti.gov.sg/newsroom/joint-advisory--export-controls-on-advanced-semiconductor-and-artificial-intelligence--ai--technologies/">Joint Advisory: Export controls on advanced semiconductor and ...</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#Nvidia`, `#AI-hardware`, `#geopolitics`, `#semiconductor-supply-chain`

---