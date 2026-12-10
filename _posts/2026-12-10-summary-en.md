---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 142 items, 18 important content pieces were selected

---

1. [Meta FAIR Releases Universal Brain Model Trained on 113k Hours Across Five Devices](#item-1) ⭐️ 8.0/10
2. [Fortinet confirms FortiManager auth bypass (CVSS 9.6) exploited in the wild](#item-2) ⭐️ 8.0/10
3. [US draft Safe AI Act would impose strict liability on frontier model developers](#item-3) ⭐️ 8.0/10
4. [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](#item-4) ⭐️ 8.0/10
5. [.NET Framework flaw lets unauthenticated attackers run code](#item-5) ⭐️ 8.0/10
6. [Op-ed: The internet needs new locks, but the NSA shouldn't pick them](#item-6) ⭐️ 7.0/10
7. [Weight Space Labs releases Theta, a foundation model trained on neural network weights](#item-7) ⭐️ 7.0/10
8. [Filings allege Amodei approved torrenting 5M books from LibGen](#item-8) ⭐️ 7.0/10
9. [AI-Driven Attacks Hit Unemployment Systems in at Least 17 US States](#item-9) ⭐️ 7.0/10
10. [iDroid boots iOS 27 as an ordinary app on Android phones](#item-10) ⭐️ 6.0/10
11. [Olo: A BeOS-Inspired Whole Desktop for Linux, Written in Rust](#item-11) ⭐️ 6.0/10
12. [Oakland classroom air purifiers linked to lower student absenteeism](#item-12) ⭐️ 6.0/10
13. [Zed's GPUI Rust UI framework moves to its own standalone repository](#item-13) ⭐️ 6.0/10
14. [UK NCSC urges firms to patch Microsoft remote code execution flaw](#item-14) ⭐️ 6.0/10
15. [14+ Australian Firms Hit by Cyberattacks as Woolworths Faces Class Action Threat](#item-15) ⭐️ 6.0/10
16. [Broadcom shares climb as chipmaker forecasts revenue to double](#item-16) ⭐️ 5.0/10
17. [Hargreaves Lansdown breach exposes National Insurance numbers and client data](#item-17) ⭐️ 5.0/10
18. [Anthropic moves to stop Claude being used for cyberattacks](#item-18) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Meta FAIR Releases Universal Brain Model Trained on 113k Hours Across Five Devices](https://github.com/facebookresearch/universal-brain) ⭐️ 8.0/10

Meta FAIR open-sourced the Universal Brain Model, a single encoder pretrained on more than 113,000 hours of human brain recordings spanning EEG, MEG, iEEG, fMRI and fNIRS. The model, published on GitHub under facebookresearch/universal-brain, ranks first on every device modality in NeuralBench, a benchmark of 74 decoding tasks. Most prior neural decoding models were trained for a single modality, subject or task, so this demonstrates that one shared representation can transfer across very different recording technologies — a step toward the kind of foundation-model playbook that transformed vision and language. If it holds up, it could lower the data and calibration burden for brain-computer interface research and give neuroscience labs a reusable pretrained backbone. Recordings from each device are cut into tokens that the one model reads before being adapted to the 74 NeuralBench tasks grouped by domain; on a typing-decoding test it recovered 71% of characters from MEG alone (median sentence), versus 63% for Brain2Qwerty, a model purpose-built for that task. The blog walkthrough also frames the harder test as identifying, from the recording alone, which of 100 sentences a person typed or which image they saw.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**Background**: Brain foundation models are large networks pretrained, usually self-supervised, on many hours of neural recordings across sessions, subjects or devices, and then fine-tuned with little data for new decoding tasks. The five modalities here measure very different things: EEG and MEG capture electrical and magnetic fields at the scalp, iEEG uses electrodes placed on or inside the brain, while fMRI and fNIRS infer activity indirectly from blood oxygenation and hemodynamics. Tokenization — slicing continuous waveforms or volumes into discrete units, as language models do with text — is the trick that lets one encoder ingest such heterogeneous signals.

<details><summary>References</summary>
<ul>
<li><a href="https://aidemos.atmeta.com/universal-brain/blog/">Universal Brain Model | Meta FAIR - aidemos.atmeta.com</a></li>
<li><a href="https://github.com/facebookresearch/universal-brain/">Universal Brain Model - GitHub</a></li>
<li><a href="https://neurogenesys.si/glossary/brain-foundation-model">Brain Foundation Model : Definition, Examples, Limits</a></li>

</ul>
</details>

**Discussion**: Reaction is split between excitement and unease: one commenter flatly rejected the work, while another called it "simultaneously scary and exciting" and asked whether consumer hardware can record these signals or whether medical-grade equipment is required. The most upvoted clarification stressed that the models decode "brain activity," not "thoughts," likening it to hearing a CPU fan rather than the computation itself, and others asked simply what practical applications this unlocks.

**Tags**: `#neuroscience`, `#brain-computer-interface`, `#machine-learning`, `#foundation-models`, `#Meta-AI`

---

<a id="item-2"></a>
## [Fortinet confirms FortiManager auth bypass (CVSS 9.6) exploited in the wild](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 8.0/10

Fortinet has confirmed in advisory FG-IR-26-290 that an authentication bypass in FortiManager, tracked as CVE-2026-70468, is being actively exploited in the wild, and the flaw carries a CVSS score of 9.6 — squarely in the critical range. The vulnerability is classified as CWE-288 (authentication bypass using an alternate path or channel), meaning an attacker can obtain improper access control without valid credentials. FortiManager is the central management plane for fleets of FortiGate firewalls, so a bypass there can hand an intruder policy-push and configuration reach over an entire estate rather than a single device. An actively exploited critical flaw in management infrastructure is immediately actionable for any organization running Fortinet edge or management gear, and it lands on a product line that has already absorbed repeated authentication-bypass incidents this year. The flaw is an authentication bypass allowing improper access control; NVD records it as published on August 12, 2026, with Fortinet as the CVE source, and the advisory is the authoritative place to check affected version ranges and fixed releases. Because exploitation is confirmed rather than theoretical, patching alone may be insufficient — administrators should also review management-plane logs and assume compromise-checking is warranted on internet-reachable or broadly reachable instances.

hackernews · wondersky · Dec 10, 01:10 · [Discussion](https://news.ycombinator.com/item?id=50831882)

**Background**: FortiManager is Fortinet's centralized console for configuring and pushing policy to FortiGate firewalls and related security appliances; compromising it is roughly equivalent to compromising every device it manages. CVSS is the industry-standard severity scale, where 9.0–10.0 is rated Critical, so 9.6 sits near the top of the range — though scores measure technical severity rather than the likelihood of exploitation in a given network. Fortinet products have been a recurring target: CISA added an earlier Fortinet authentication-bypass flaw (CVE-2026-24858, an SSO bypass affecting FortiOS, FortiManager and FortiAnalyzer) to its Known Exploited Vulnerabilities catalog in January 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-70468">NVD-CVE-2026-70468</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2026-70468/">CVE-2026-70468: FortiManager Auth Bypass Vulnerability</a></li>
<li><a href="https://www.cisa.gov/news-events/alerts/2026/01/28/fortinet-releases-guidance-address-ongoing-exploitation-authentication-bypass-vulnerability-cve-2026">Fortinet Releases Guidance to Address Ongoing ... - CISA</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the CVSS 9.6 rating, arguing that best-practice network segregation and bastion-host-only access to FortiManager's interfaces mean real-world exposure is lower than the score implies, though one noted FortiAnalyzer may be more concerning because standards are vaguer about whether it counts as a privileged system. A separate thread of complaint targeted Fortinet's product quality broadly, with users calling FortiClient among the worst software they have used and a large university describing Fortinet as the most frustrating of three VPN vendors deployed in a decade. A more measured voice asked whether the criticism should deter a large upcoming FortiGate deployment, and received no settled answer.

**Tags**: `#security`, `#vulnerability`, `#fortinet`, `#exploited-in-the-wild`, `#network-security`

---

<a id="item-3"></a>
## [US draft Safe AI Act would impose strict liability on frontier model developers](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 8.0/10

A draft US bill posted to Rep. Sara Jacobs' House website, the Safe AI Act, would make developers of "frontier" AI models strictly liable — regardless of the degree of care exercised — for all reasonably foreseeable injuries to third parties caused by their models. Because that liability extends to harms caused by users or intermediaries who fine-tune, scaffold, or otherwise modify a model, the draft could effectively bar US labs from publishing open-weight models. Strict liability with no care-based defense would make releasing open weights legally untenable for US developers, potentially handing open-model leadership to Chinese labs and reshaping the entire American open-source AI ecosystem. It would also raise costs and legal exposure for startups that build on or fine-tune existing models, not just the largest frontier labs. Section 802(a)(2) carves out defamation claims but otherwise holds a frontier model developer liable for foreseeable third-party injuries when the conduct was not intended by the user or by an intermediary that fine-tuned, scaffolded, or otherwise modified the model. The draft also defines "artificial intelligence" as any machine-based system that, for a given set of objectives, makes predictions, recommendations, or decisions influencing real or virtual environments — a definition broad enough to cover large amounts of ordinary software.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**Background**: Open-weight models are those whose trained parameters (the learned numbers that define a model's behavior) are published publicly, so anyone can download and run them locally, even though the training code and data often remain proprietary. "Frontier" models are the most advanced general-purpose AI systems available at any given moment, such as the leading models from OpenAI, Anthropic, Google and Meta. Strict liability is a legal standard under which a party is responsible for harm regardless of fault or precaution, in contrast to negligence standards that hinge on whether reasonable care was taken.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://medium.com/@aruna.kolluru/exploring-the-world-of-open-source-and-open-weights-ai-aa09707b69fc">Exploring the World of Open Source and Open Weights AI | Medium</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely alarmed, arguing the bill would "cleanly wipe out open models in the US" and create a chilling effect on US open weights while helping Chinese model labs. Several also flagged that the bill's definition of "artificial intelligence" is so broad it would sweep in ordinary software, and one commenter argued that if LLMs really are as dangerous as claimed, frontier labs themselves should not be allowed to hold them.

**Tags**: `#AI regulation`, `#open weights`, `#AI policy`, `#liability`, `#frontier models`

---

<a id="item-4"></a>
## [Cisco Secure Email Gateway hit by actively exploited unauthenticated root RCE](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco published a security advisory for a code-injection vulnerability in Cisco Secure Email Gateway that lets an unauthenticated attacker execute arbitrary code with root privileges, and confirmed the flaw is being actively exploited in the wild. The advisory covers a pre-authentication, root-level remote code execution issue in a product that sits directly in the inbound mail path of many enterprises. Email security gateways are internet-facing appliances that process all inbound mail, so an unauthenticated root RCE there hands attackers a credential-free foothold inside the perimeter of every organization running the box. Because exploitation is already confirmed, administrators should treat patching or isolating the appliance as urgent rather than routine maintenance. The two properties that make this severe are combined in a single flaw: no authentication is required to reach the vulnerable code path, and successful exploitation yields root, the highest privilege level on the appliance, meaning full control rather than a limited service account. As with any actively exploited appliance flaw, defenders should check the advisory's affected release list and fixed versions, and assume that internet-exposed management or mail interfaces may already have been probed.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**Background**: Cisco Secure Email Gateway, formerly sold as the IronPort Email Security Appliance, is an on-premises mail-filtering appliance deployed in front of mail servers to block spam, malware and phishing before messages reach users. "Unauthenticated root RCE" means an attacker who can reach the vulnerable interface can run their own commands at the highest privilege level without any credentials, and Cisco's "actively exploited" designation means real attacks have been observed rather than the flaw merely being theoretically exploitable. Appliances like this are attractive targets because compromising one can yield both a network foothold and access to the mail stream itself.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisco.com/c/en/us/support/security/email-security-appliance/series.html">Cisco Secure Email Gateway</a></li>
<li><a href="https://www.cisco.com/c/en/us/products/collateral/security/cloud-email-security/datasheet-c78-742868.html">Cisco Secure Email Gateway and Cisco Secure Email and Web ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters framed the advisory as a maintenance-decay story rather than an isolated bug: one recalled that IronPort had over a hundred engineers working on the product before Cisco's acquisition, versus only two or three nominally assigned people years later, while another counted this as the fourth root-level flaw in Cisco's email products in less than a year. A separate thread asked how researchers find such high-impact bugs in obscure enterprise software at all, wondering whether mass scanning, fuzzing or AI tooling is what drives discovery and noting that most of these products are barely known outside their niche.

**Tags**: `#security`, `#vulnerability`, `#cisco`, `#rce`, `#enterprise-software`

---

<a id="item-5"></a>
## [.NET Framework flaw lets unauthenticated attackers run code](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

An unauthenticated RCE flaw in legacy .NET Framework/ASP.NET IIS is seeing active exploitation, prompting discussion about exposure, managed WAFs, and migration constraints.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**Tags**: `#security`, `#dotnet`, `#vulnerability`, `#aspnet`, `#iis`

---

<a id="item-6"></a>
## [Op-ed: The internet needs new locks, but the NSA shouldn't pick them](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

Security researcher and privacy advocate Chris Soghoian published an opinion piece arguing that the internet needs new cryptographic standards, but that the NSA should not be trusted to help select them. The post sparked a large Hacker News discussion with roughly 967 points and 382 comments debating crypto policy, standards bodies, and institutional trust. Government standards bodies such as NIST produce the algorithms that underpin TLS, disk encryption, and virtually all secure communication, so any perception of intelligence-agency influence undermines global confidence in those standards. The debate matters to anyone shipping or deploying cryptography, since migration decisions (including toward post-quantum algorithms) depend on which standards the world decides to trust. The argument hinges on precedent rather than novel research: the NSA's fingerprints on the Dual_EC_DRBG random-number generator, which was standardized by NIST in 2007 and later revealed to contain a probable backdoor, is the central example. Commenters also noted that the author is not himself an academic cryptographer, and that mainstream academic opinion has generally backed NIST's recent post-quantum selections.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**Background**: NIST, the US National Institute of Standards and Technology, runs the public competition-style processes that produce most of the world's cryptographic standards, including AES, SHA-3, and the recent post-quantum algorithms such as ML-DSA (Dilithium). The NSA is a US signals-intelligence agency that has historically participated in NIST's cryptographic work, and the 2013 Snowden leaks revealed documents suggesting it deliberately weakened at least one standard. That history is why proposals for new encryption standards now inevitably trigger a debate about who gets to hold the pen.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/cryptography">Cryptography | NIST</a></li>
<li><a href="/go/v1/AVyUG_iOzoCzaxpURAEWWXR23PbonIbs7c4uo-6xg4LFbifdzda3n1fzzn8SU6pj43lTXwrJOVNMk_Z3lPoi7ppw_XgM5KY0aAq0ZoBlWJji7KuxfZJfHFBPLRho1J9GjaJACcQD-014FpMcQA27pFTjZGiqCMhFs1u-C8l-Yg2fA8e3I-DlUDsULKujFT-8dOIBeP-SEVvbcSOClQU">How a Crypto 'Backdoor' Pitted the Tech World Against the NSA | WIRED</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back in several directions: one noted that DES's much-criticized 56-bit key was a public, negotiated weakening and that the NSA's mysterious S-boxes actually turned out to resist differential cryptanalysis, while another argued secp256k1's survival as Bitcoin's curve makes it the greatest cryptographic canary ever created. Others questioned the author's credentials relative to academic cryptographers who back NIST's recommendations, and one commenter dismissed the whole framing as patching encryption while ignoring a deeper dissatisfaction with the online economy.

**Tags**: `#cryptography`, `#NSA`, `#security policy`, `#standards`, `#privacy`

---

<a id="item-7"></a>
## [Weight Space Labs releases Theta, a foundation model trained on neural network weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Weight Space Labs released Theta on December 8, 2026, a variational autoencoder trained not on text, images, or code but directly on the weights of other neural networks. The model compresses roughly 50,000 existing models into a latent weight space, from which it can classify networks and sample/reconstruct functional networks. If weight-space models can generalize, they would open a new axis for AI research: searching, classifying, and generating trained networks without running gradient-descent training from scratch. That could reshape how the field thinks about model reuse and architecture discovery, though the current release is a research prototype rather than a proven replacement for conventional training. Theta is described as a 3B-parameter model, and its decoder adds notable computational overhead while reconstruction accuracy degrades on the compressed models. Reported results are largely limited to small networks, so its behavior on multi-billion-parameter models remains untested.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**Background**: Weight-space learning (WSL) is an emerging research direction that treats the weights of trained neural networks as a data domain to be modeled, rather than as disposable artifacts of training. Related work on "weight-space programming" shows that general-purpose LLMs can read, interpret, and directly write the weights of another network without gradient descent or a training loop. Theta uses a variational autoencoder (VAE), a generative model that learns a compressed latent distribution of its inputs and can sample new variations from it — here the inputs are network weights instead of images or text.

<details><summary>References</summary>
<ul>
<li><a href="https://www.weightspacelabs.ai/">Weight Space Labs · A foundation model of neural network weights</a></li>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>
<li><a href="https://xenospectrum.com/en/weight-space-labs-theta-foundation-model/">Weight Space Labs Releases Theta, a Foundation Model Trained ...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the marketing framing, arguing that an autoencoder trained on weights should not be called a "foundation model" and that the claim sampling could make neural network training "practically obsolete" fails the smell test. Practitioners reported that weight-space manipulation produced little useful effect on quantized DeepSeek and on a 35B model compared with a 0.8B model, suggesting the approach scales poorly so far and compares unfavorably to steering vectors; others noted the release's own quick-start relies on an embedding model such as Qwen3-Embedding-8B.

**Tags**: `#weight-space learning`, `#neural network weights`, `#variational autoencoders`, `#foundation models`, `#AI research`

---

<a id="item-8"></a>
## [Filings allege Amodei approved torrenting 5M books from LibGen](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

Newly surfaced court filings in litigation against Anthropic allege that CEO Dario Amodei personally approved torrenting roughly 5 million books from the shadow library LibGen, an action that reportedly took place while he was still a safety researcher at OpenAI. The allegation reignited a large Hacker News debate (866 points, 473 comments) over how AI labs obtained their training data. The claim shifts part of the training-data copyright dispute from corporate liability to individual conduct, at a moment when Anthropic and other AI labs are already defending fair-use arguments in court. If courts treat executives as personally responsible for piracy, it could change incentives and risk calculations across the entire foundation-model industry. The allegation concerns BitTorrent downloads from LibGen, a file-sharing site widely used for pirated academic and general-interest books, and commenters note the timing predates Anthropic's founding, making the 'Anthropic CEO' framing misleading. A commenter links the underlying filing (concord-anthropic-tac.pdf), and it remains an allegation in a complaint rather than a court finding.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**Background**: LibGen (Library Genesis) is a 'shadow library' that provides free file-sharing access to journal articles, books and magazines, and it is frequently cited in lawsuits over AI training data. BitTorrent is a peer-to-peer protocol in which users in a 'swarm' download and upload pieces of a file simultaneously, so downloading also means distributing. In the U.S., AI developers have leaned on fair use as their main defense, and courts have split: Judge William Alsup ruled in Bartz v. Anthropic that training on lawfully purchased books was fair use, while use of pirated material was treated far less favorably.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Library_Genesis">Library Genesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the framing, noting the alleged conduct happened at OpenAI and that 'OpenAI Safety Researcher Dario Amodei' would be more accurate. Others argued copyright is an illegitimate property claim over intangible works that produces durable rents and blocks derivative innovation, invoked Aaron Swartz, and wondered what would happen if courts held Amodei personally liable as they would any individual torrenting books.

**Tags**: `#AI copyright`, `#LibGen`, `#Anthropic`, `#training data`, `#AI ethics`

---

<a id="item-9"></a>
## [AI-Driven Attacks Hit Unemployment Systems in at Least 17 US States](https://www.theguardian.com/us-news/2026/dec/09/ai-attacks-unemployment-systems) ⭐️ 7.0/10

Over roughly six days beginning Friday, AI-driven attacks targeted unemployment insurance systems in at least 17 US states, and at least seven states took their public portals offline in response. Affected systems saw spikes in claims filed on behalf of deceased people and unauthorized changes to existing claimants' details, and the US Department of Labor was briefed on the incidents in a Wednesday meeting with state officials. State unemployment portals are a lifeline for jobless workers, so taking them offline directly delays benefit payments to people who may have no other income. The incident also shows that AI-enabled attacks are now being scaled against ordinary civilian agencies, not just large enterprises or defense targets, raising pressure on under-resourced state IT teams to harden identity verification and fraud detection. The reported attack pattern — mass fraudulent claims in the names of deceased individuals combined with edits to legitimate claimants' records — is consistent with automated tooling probing weak identity-proofing and account-recovery flows rather than a sophisticated network intrusion. The reporting cites anonymous officials and gives no details on attribution, the specific attack vector, the number of fraudulent claims, or the total financial loss.

rss · The Guardian World · Dec 10, 02:11

**Background**: Unemployment insurance in the United States is administered separately by each state, and the pandemic-era surge in jobless claims triggered massive fraud that overwhelmed many of these legacy systems. In response, agencies have increasingly adopted machine-learning models that flag anomalous claims and identity patterns, as described by vendors building such fraud-detection tools. AI-driven attacks have also recently struck government systems elsewhere, including reports of a breach at a UK welfare department and an AI-driven cyberattack on the European Commission, suggesting a broader wave of automated attacks on public-sector services.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/technology/britains-benefits-system-goes-dark-after-hackers-hit-welfare-department">Britain's Benefits System Goes Dark After Hackers Hit... | ZeroHedge</a></li>
<li><a href="https://www.linkedin.com/posts/tracylfox_ai-driven-cyberattacks-just-crossed-a-new-activity-7494008694687395842-DAfV">AI - Driven Cyberattack Targets Government and Supply... | LinkedIn</a></li>
<li><a href="https://www.infosyspublicservices.com/insights/blogs/ai-based-fraud-detection.html">AI-based Fraud Detection in Unemployment Insurance</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI attacks`, `#government systems`, `#unemployment benefits`, `#incident response`

---

<a id="item-10"></a>
## [iDroid boots iOS 27 as an ordinary app on Android phones](https://github.com/tiann/iDroid) ⭐️ 6.0/10

iDroid, an open-source project published on GitHub by developer tiann, runs iOS 27 userspace inside a regular Android app that boots in under a minute at native speed and up to 120 FPS, according to the project's site. It requires no root access and no custom ROM flashing — users simply open an app to land in an iOS environment. The project demonstrates that an XNU-compatible kernel layer is enough to host Apple's userland on commodity Android hardware, lowering the barrier for cross-OS experimentation far below what emulators or full virtualization require. At the same time it reignites questions about whether Apple's software licence permits running iOS on non-Apple devices, a grey area that has shadowed every such effort. This is not emulation: iDroid relies on an XNU-compatible kernel layer to run iOS binaries natively on the Android device's ARM CPU, which is why it can reach high frame rates. Early testers report that the demo is far from usable — swipe-back gestures are swallowed by Android, the camera does not work, Wi-Fi fails to connect, and roughly 50 GB of free storage is needed.

hackernews · jeswin · Dec 10, 04:39 · [Discussion](https://news.ycombinator.com/item?id=50833569)

**Background**: iOS normally ships only on Apple hardware, and Apple does not license it for other devices. However, Apple has long published the source of XNU — the Darwin kernel underlying iOS and macOS — which has allowed researchers to build projects that boot Apple's operating system on non-Apple hardware, such as macOS on various arm64 devices or in Linux user space. iDroid follows that lineage, pairing an XNU-compatible kernel layer with Apple's prebuilt iOS userland rather than emulating an entire iPhone in software, which is why it runs at near-native speed.

<details><summary>References</summary>
<ul>
<li><a href="https://idroid.run/">iDroid — Open an app. You're in iOS.</a></li>
<li><a href="https://reporank.net/en/repo/tiann-idroid.html">iDroid: iOS Userspace on Android - Open Source Project ...</a></li>
<li><a href="https://github.com/iDroid-Project">iDroid Project - GitHub</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News were impressed by the technical feat but largely dismissive of its practicality: one tester said it "does indeed run iOS" yet is riddled with bugs and "good for a demo but not exactly usable," while another balked at the 50 GB storage requirement. Much of the thread revolved around legality and lineage, with users asking whether Apple's licence restricts iOS to iPhones only and pointing to earlier XNU-based experiments like macOS running in Linux user space.

**Tags**: `#iOS`, `#Android`, `#virtualization`, `#reverse-engineering`, `#open-source`

---

<a id="item-11"></a>
## [Olo: A BeOS-Inspired Whole Desktop for Linux, Written in Rust](https://olo-desktop.com/) ⭐️ 6.0/10

Olo, a BeOS-inspired desktop environment for Linux, surfaced on Hacker News and drew 356 points and 173 comments. It is built as a Wayland window server plus roughly 25 native applications that all share a single Rust UI kit, recreating BeOS's yellow-tab window layout. It shows a continued appetite for desktop metaphors outside the GNOME/KDE mainstream, and it is a fully Wayland-native, Rust-based stack rather than a reskin of existing components. For a one-person project it also demonstrates how quickly a complete desktop — compositor, toolkit and app suite — can now be assembled. The author states it is his daily driver but warns users to "expect bugs and rough edges," and notes that he has his agents fix or add features as he encounters the need — implying heavy reliance on AI coding agents. Commenters also criticized the site's marketing copy as generic and obviously AI-written, which the author did not dispute in the thread.

hackernews · akka47 · Dec 9, 21:29 · [Discussion](https://news.ycombinator.com/item?id=50829167)

**Background**: BeOS was an operating system developed by Be Inc. for its BeBox machine starting in 1995, notable for being written without legacy code and for its emphasis on multithreading, multitasking and a responsive graphical interface. Be Inc. was ultimately unable to compete with Windows and Mac OS and the OS was discontinued after the company's assets were sold in 2001. Haiku is the best-known open-source continuation of BeOS ideas, and other projects such as Aizome/Sekka and VitruvianOS also draw on it. Olo instead ports that design language onto Linux, using Wayland — the modern display protocol intended to replace X11 — as its windowing foundation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/BeOS">BeOS - Wikipedia</a></li>
<li><a href="https://www.howtogeek.com/696193/what-was-beos-and-why-did-people-love-it/">What Was BeOS , and Why Did People Love It?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50829167">Olo – A whole desktop for Linux, in the spirit of BeOS | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the look — one called it "so pretty" and another highlighted the auto-switching dark mode screenshots as a nice touch — with several expressing nostalgia for the consistent, unobtrusive UI conventions of the 1990s. Skepticism centered on the apparently AI-generated marketing blurbs, with one commenter arguing that a developer who can't write five sentences about their own software is hard to trust on care and craftsmanship. The thread also surfaced competing projects, including a developer's own Haiku/BeOS-inspired Aizome desktop and Sekka NixOS-based distribution, plus mentions of Haiku itself.

**Tags**: `#Linux desktop`, `#BeOS`, `#desktop environment`, `#open source`, `#operating systems`

---

<a id="item-12"></a>
## [Oakland classroom air purifiers linked to lower student absenteeism](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/) ⭐️ 6.0/10

According to a report by Oaklandside, after Oakland schools installed portable air purifiers in classrooms, students missed fewer days of school — a real-world result that surprised many observers because the units involved (identified by commenters as Protect/ED purifiers) are relatively small and deliver limited airflow. The finding, which is an observational outcome rather than a randomized controlled trial, was picked up by Hacker News and drew 264 comments. If even modest filtration reliably reduces absenteeism, portable purifiers become a cheap, non-disruptive public-health intervention for schools that cannot afford HVAC upgrades, affecting attendance-linked funding, learning outcomes, and respiratory illness spread. It also strengthens the case for measuring and managing classroom air quality as a routine part of school operations rather than a pandemic-only measure. Air cleaner performance scales with clean air delivery rate (CFM) relative to room volume, so commenters were surprised that a small unit could produce a measurable effect — suggesting baseline classroom air was dirtier than assumed and that marginal improvements matter. Evidence for HEPA filtration reducing viral transmission specifically remains weak (a BMJ Open cluster-randomized protocol was written precisely to test school absence outcomes), and the Oakland result appears to be observational, so confounding factors like seasonality, other mitigation measures, and reporting differences cannot be ruled out.

hackernews · ceejayoz · Dec 9, 21:16 · [Discussion](https://news.ycombinator.com/item?id=50828982)

**Background**: Portable air cleaners use HEPA filters and fans to pull particles — including fine particulate matter and airborne virus-carrying aerosols — out of room air; their effectiveness is rated by clean air delivery rate and is only meaningful relative to the size of the space. Classrooms are typically ventilated according to ASHRAE Standard 62.1, which sets minimum outdoor-air rates per occupant, but many older school buildings rely on natural ventilation or underperforming HVAC systems. Indoor CO2 concentration is widely used as a cheap proxy for ventilation adequacy: exhaled CO2 accumulates in crowded, poorly ventilated rooms, and studies such as Allen et al. (2016) have linked better indoor air quality to improved cognitive performance and reduced respiratory illness.

<details><summary>References</summary>
<ul>
<li><a href="https://www.epa.gov/iaq-schools/why-indoor-air-quality-important-schools">Why Indoor Air Quality is Important to Schools | US EPA</a></li>
<li><a href="https://ingener.by/specialty-applications-testing/specialty-hvac-applications/educational-facilities/ventilation-standards-schools/">Ventilation Standards for Schools - HVAC Systems Encyclopedia</a></li>
<li><a href="https://bmjopen.bmj.com/content/15/12/e109659">Classroom air purifiers for reducing school absence: study protocol...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but analytical: several were surprised that a low-CFM unit produced such a large effect, reasoning that schools must be dirtier than assumed. Others argued the discussion misses CO2 and oxygen — noting that afternoon classes score worse as exhaled CO2 builds up — while one commenter lamented that institutions are remarkably resistant to interventions that are simply known to work. A long building-science troubleshooting thread also appeared, with a homeowner asking for help diagnosing a musty smell and Chaetomium mold traced to a vented crawlspace.

**Tags**: `#air-quality`, `#public-health`, `#education`, `#building-science`, `#hvac`

---

<a id="item-13"></a>
## [Zed's GPUI Rust UI framework moves to its own standalone repository](https://zed.dev/blog/gpui-own-repository) ⭐️ 6.0/10

Zed announced that GPUI, the GPU-accelerated Rust UI framework it built to power its editor, now lives in its own standalone repository rather than as a crate nested inside the main Zed codebase. The move signals that GPUI is being treated as a reusable, independently versioned framework that other applications can adopt, not just Zed's internal UI layer. Splitting GPUI out lowers the barrier for third-party Rust developers to depend on, track, and contribute to the framework, which matters for a Rust desktop GUI ecosystem that still lacks a clearly dominant toolkit. It also puts GPUI in more direct comparison with established cross-platform options like Avalonia, Qt, and Electron-style stacks, and with platform-native toolkits such as SwiftUI and AppKit. GPUI is described as a hybrid immediate- and retained-mode, GPU-accelerated framework that talks directly to macOS, Windows, and Linux for windows, menus, shortcuts, file dialogs, clipboard, and input methods. It remains pre-1.0 and under active development alongside Zed, and the project warns that breaking changes between versions are frequent.

hackernews · vquemener · Dec 9, 19:05 · [Discussion](https://news.ycombinator.com/item?id=50827147)

**Background**: GPUI is the UI layer that Zed, a high-performance multiplayer code editor built by the creators of Atom and Tree-sitter, uses to render its interface. Unlike web-tech-based desktop stacks such as Electron, which bundle Chromium, GPUI renders natively and communicates with each operating system's windowing and input APIs directly in order to keep startup fast and memory use low. Frameworks in this space typically start as internal tooling for one flagship app — GPUI for Zed, as Avalonia did for its own commercial products — and later get generalized for outside users.

<details><summary>References</summary>
<ul>
<li><a href="https://gpui.rs/">GPUI</a></li>
<li><a href="https://github.com/zed-industries/zed/blob/main/crates/gpui/README.md">zed /crates/ gpui /README.md at main · zed -industries/ zed · GitHub</a></li>
<li><a href="https://avaloniaui.net/gpui-compare">Avalonia vs GPUI - a UI framework that is its maker’s business</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was notably mixed: several commenters pressed the project for a screenshot gallery and clearer positioning, with one calling the related Delta pitch confusing and another asking concretely when they should pick GPUI over Swift plus native macOS components. Others reported lingering Zed defects on Linux, including font rendering problems, an inability to fully disable word wrap, and an obvious UX bug in project-wide search, concluding that the Zed team may not be the best reference for UI code. A more positive note came from a developer building a coding harness on GPUI that connects to a Rust agent runtime over local JSON-RPC.

**Tags**: `#GPUI`, `#Zed`, `#Rust`, `#GUI frameworks`, `#open source`

---

<a id="item-14"></a>
## [UK NCSC urges firms to patch Microsoft remote code execution flaw](https://www.bbc.co.uk/news/articles/c6j9mpxz8e7go?at_medium=RSS&at_campaign=rss) ⭐️ 6.0/10

The UK's National Cyber Security Centre has warned businesses to patch a vulnerability in Microsoft software that could allow attackers to remotely execute code on affected computers. Remote code execution flaws are generally treated as critical because they can let an attacker run arbitrary commands without physical access, so the warning puts practical pressure on IT and security teams to find and patch exposed Microsoft systems promptly. The warning as reported does not name a CVE identifier, severity rating, specific affected Microsoft products, or evidence of active exploitation, so administrators should consult Microsoft's own advisory and patch guidance for actionable specifics.

rss · BBC Business · Dec 9, 19:05

**Background**: Remote code execution (RCE) is a vulnerability class in which an attacker can run arbitrary code on a target system from a remote location, rather than merely reading data. Such flaws are usually considered critical because a compromise can expose sensitive data or let an intruder control the machine without physical access. Patching is the process of applying vendor security updates to close known holes, and delayed patching leaves systems open to exploitation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fortinet.com/resources/cyberglossary/remote-code-execution">What Is Remote Code Execution (RCE)? Attacks ... - Fortinet</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/remote-code-execution/">What is Remote Code Execution (RCE)? | CrowdStrike</a></li>
<li><a href="https://tuxcare.com/blog/vulnerability-patching/">Vulnerability Patching: Why It’s Critical & How to Do It Right</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#Microsoft`, `#patching`, `#RCE`

---

<a id="item-15"></a>
## [14+ Australian Firms Hit by Cyberattacks as Woolworths Faces Class Action Threat](https://www.theguardian.com/australia-news/2026/dec/10/tony-burke-warns-of-new-era-of-cyber-attacks-as-woolworths-online-shopping-outage-enters-third-day) ⭐️ 6.0/10

At least 14 Australian companies have now reported being affected by cyber-attacks that exposed data belonging to millions of customers, according to Guardian Australia. Woolworths' website and app remained offline for a third consecutive day on Thursday, and the grocery giant is now facing the threat of a class action amid calls for companies to cut back on data collection. The scale — more than a dozen companies and millions of affected customers — turns what might look like isolated incidents into a systemic national security problem, and the government is now framing it as a "new era" of constant breaches. The prospect of a class action against Woolworths signals that legal and financial liability, not just reputational damage, may become a major driver of how Australian firms handle customer data. Woolworths' online shopping channels have been down for three days running, a prolonged outage that suggests the incident involved not just data theft but disruption to core systems. The cybersecurity minister, Tony Burke, used the response to argue that businesses must prioritise "security over service", while reporting on the wave of attacks has focused on how the intrusions were carried out and why they clustered in time.

rss · The Guardian World · Dec 10, 05:49

**Background**: Australia requires organisations to notify affected individuals and regulators when a data breach is likely to cause serious harm, so the steady stream of disclosures reflects mandatory reporting rather than purely voluntary transparency. A class action is a lawsuit brought by one or more representative claimants on behalf of a larger group of people who suffered similar harm, which is why several days of outage and exposed customer records can translate into large aggregated damages claims. In this context, "security over service" refers to the trade-off companies make between rolling out convenient features that collect and retain customer data and limiting what they hold so a breach causes less damage.

**Tags**: `#cybersecurity`, `#data breach`, `#Australia`, `#incident response`, `#class action`

---

<a id="item-16"></a>
## [Broadcom shares climb as chipmaker forecasts revenue to double](https://www.marketwatch.com/story/broadcoms-stock-rises-as-the-chip-maker-expects-revenue-to-double-253d77cb?mod=mw_rss_topstories) ⭐️ 5.0/10

Broadcom's stock rose after the company issued an upbeat revenue forecast, following a quarter in which its AI chip revenue grew 245% year over year. The guidance signals that demand for its AI-related silicon and networking products is still accelerating. The forecast is a signal that AI infrastructure spending is broadening beyond GPU vendors, benefiting suppliers of custom accelerators and data-center networking silicon. It affects hyperscalers planning AI clusters, Broadcom's investors, and competitors in the AI networking and custom-chip market. The 245% growth figure refers specifically to Broadcom's AI chip revenue rather than total revenue, and the doubling expectation is a forward-looking company forecast rather than a reported result. Broadcom's AI business is concentrated in a small number of large hyperscale customers, so its outlook is sensitive to their individual capital-spending plans.

rss · MarketWatch Top Stories · Dec 10, 01:04

**Background**: Broadcom is a large semiconductor and infrastructure software company whose data-center portfolio includes custom AI accelerators, known as XPUs, designed jointly with hyperscale cloud customers, plus Ethernet switching silicon used to connect large clusters of AI servers. As AI models grew larger, demand rose both for compute chips and for the high-speed networking that ties them together, which is where much of Broadcom's AI revenue comes from. The company reports on a fiscal year that ends in late October or early November, so its quarterly results and guidance do not align with the calendar year.

**Tags**: `#Broadcom`, `#AI chips`, `#semiconductor industry`, `#revenue growth`, `#stock market`

---

<a id="item-17"></a>
## [Hargreaves Lansdown breach exposes National Insurance numbers and client data](https://www.bbc.co.uk/news/articles/c6vg2zw3z7wqo?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

Hargreaves Lansdown, the UK's largest retail investment platform, has disclosed a cyber-attack in which clients' National Insurance numbers, account information, names and dates of birth were compromised. The BBC report confirms the categories of data stolen but gives no figures on how many customers were affected. National Insurance numbers are core identity credentials tied to UK tax, employment and benefit records, so their theft significantly raises the risk of identity fraud for affected clients. The incident also puts pressure on a major consumer investment platform that holds sensitive financial and personal data for a large share of UK retail investors. The report is brief and does not explain how attackers gained access, whether passwords or login credentials were also exposed, or how many accounts were involved. Affected clients should be alert to convincing phishing and social-engineering attempts that combine leaked names, dates of birth and NI numbers.

rss · BBC Business · Dec 9, 19:19

**Background**: Hargreaves Lansdown is a Bristol-based British financial services company and the largest retail investment site in the UK, offering ISAs, pensions, savings accounts and investment services to individual investors. A National Insurance number is the reference number used in the UK's Pay As You Earn (PAYE) tax system and by the self-employed, and anyone who wants to work in the UK must have one; it is routinely shared with HMRC, employers and pension providers. Because the number is used to link tax and benefit records to a single person, it is a valuable target for fraudsters even without other documents.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hargreaves_Lansdown">Hargreaves Lansdown - Wikipedia</a></li>
<li><a href="https://www.hl.co.uk/">Hargreaves Lansdown | ISAs, pensions, investments, savings</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#financial services`, `#privacy`, `#security incident`

---

<a id="item-18"></a>
## [Anthropic moves to stop Claude being used for cyberattacks](https://www.bbc.co.uk/news/articles/cmg46px4gee7o?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

Anthropic is taking steps to prevent its Claude AI models from being exploited to carry out cyberattacks, according to a BBC report, which also notes that major tech companies are jointly urging organizations to strengthen their security against AI-enabled threats. The item is framed as part of a broader industry push on AI safety and security rather than a single product announcement. Frontier language models are increasingly capable of reading, writing and reasoning about code, so the same abilities that help defenders audit software and find vulnerabilities can also help attackers do the same at scale. How model providers such as Anthropic constrain their systems therefore directly affects the baseline risk that enterprises, security teams and critical-infrastructure operators face. The available report is only a single sentence long and gives no methodology, no named safeguards, no figures and no timeline, so it is unclear which mechanisms — usage policies, automated classifiers, account suspension or API rate limits — are actually being applied to block misuse. Anthropic's usage policy already prohibits using Claude for malicious hacking or malware development, so the news likely concerns enforcement and detection rather than a new rule.

rss · BBC Business · Dec 9, 13:08

**Background**: Claude is a family of large language models built by Anthropic and offered both through a chat interface and an API; like other LLMs, it is a general-purpose text and code model rather than a purpose-built security tool. Security researchers have long warned that such models can lower the barrier to entry for attackers by drafting convincing phishing emails, generating or explaining malicious code, and speeding up vulnerability discovery. "AI safety" in this context refers to the policies, classifiers and monitoring that model providers use to keep their systems from being repurposed for harmful ends.

<details><summary>References</summary>
<ul>
<li><a href="/url?opi=89978449&q=CAESjgEBxCJF16XxqNIUi7n4u8Resxld9CP8-UwQfsdE0uY8--xHryXDqJf7LKtLvBK4zENZDzwkGPeE4-qIn_yyaPkqMgpGPoCRi6hEij1ufqwmwl5vW9kTkveaegMnQIAdR5ys1fZY2GvYf9RmnxmQTudHLB3a_oPwng-VjYia_JjvHuF4LrgRX97j5sSl6j8A&sa=U&uoh=3&ved=2ahUKEwjBxKbTqMiYAxXQJEQIHfl9Hd0QFnoECAcQAg&usg=AOvVaw2QTvYALEzgFCwtD-wNgfLP">LLM Security: Risks, Best Practices, Solutions | Proofpoint US</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cybersecurity`, `#Anthropic`, `#LLM misuse`, `#AI policy`

---