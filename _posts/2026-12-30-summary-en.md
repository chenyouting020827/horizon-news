---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 124 items, 16 important content pieces were selected

---

1. [Ladybird Independent Browser Engine Releases Windows Alpha](#item-1) ⭐️ 8.0/10
2. [Essay: Cryptography Suffers From 'Main-Character Syndrome'](#item-2) ⭐️ 7.0/10
3. [Visual, Intuitive Explainer of How LLMs Work Draws Strong HN Response](#item-3) ⭐️ 7.0/10
4. [Down the USB-C Rabbit Hole: Cables, PD Compliance, and Resistors](#item-4) ⭐️ 7.0/10
5. [Shrooms.md: A Markdown 'Skill File' That Gets LLM Agents High](#item-5) ⭐️ 7.0/10
6. [US Agencies Issue Follow-Up Joint Statement on Post-Quantum Cryptography Migration](#item-6) ⭐️ 7.0/10
7. [Curated List of Holiday Website Shutdowns Sparks Security Debate](#item-7) ⭐️ 7.0/10
8. [Snap to Pay Up to $500M in US Child-Safety Settlement](#item-8) ⭐️ 7.0/10
9. [NIST Post-Quantum Migration Timelines Spark Debate Over Whether They're Too Slow](#item-9) ⭐️ 6.0/10
10. [Blogger Argues RSS Beats Centralized Social Networks, Sparking HN Debate](#item-10) ⭐️ 6.0/10
11. [Terminal Graphics Kit brings WebGL/WebGPU and video inline to terminals](#item-11) ⭐️ 6.0/10
12. [Palantir's Maven AI hits $1B run-rate, analyst sees $2B in 2027](#item-12) ⭐️ 6.0/10
13. [Google Says Cutting-Edge Gemini AI Code Stolen in Christmas Hack](#item-13) ⭐️ 6.0/10
14. [Australia's Arts Sector Pushes Back on AI Copyright Reform Plans](#item-14) ⭐️ 6.0/10
15. [Blog Post Debunks the Cats vs. Snakes Reaction Time Myth](#item-15) ⭐️ 5.0/10
16. [Literary journal pulls Australian writer's stories over AI allegations](#item-16) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Ladybird Independent Browser Engine Releases Windows Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The Ladybird project published a Windows alpha build of its from-scratch browser engine, expanding availability beyond the existing macOS and Linux alpha releases. The announcement was posted on ladybird.org and drew heavy attention on Hacker News (810 points, 403 comments). Ladybird is one of the very few engines built completely from scratch rather than forked from Blink, WebKit, or Gecko, so a Windows build widens the pool of developers who can test and embed a genuinely non-Chromium rendering engine. Its BSD 2-Clause license, small runtime, and embeddable architecture make it a credible future alternative for Electron/Tauri-style app frameworks and in-app web views. The release is explicitly alpha software: the project warns that some websites will not work and crashes will occur, and users can report broken sites from inside the browser. The engine is developed by the Ladybird Browser Initiative, a 501(c)(3) non-profit, which states it takes no default search deals, crypto tokens, or other user monetization.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Background**: Modern browsers are overwhelmingly built on a handful of engines: Blink (Chrome, Edge, Brave, Vivaldi, Opera), Gecko (Firefox), and WebKit (Safari), which themselves share ancestry — WebKit forked from KHTML in 2001 and Blink forked from WebKit in 2013. Ladybird instead implements web standards in a new engine written from the ground up, and until now its alpha was available only for macOS and Linux. Being a small, permissively licensed, embeddable engine matters because most desktop apps that show web content rely on Chromium Embedded Framework or WebKit-based options like WPE for that job.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Comparison_of_browser_engines">Comparison of browser engines - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic and pragmatic: one user posted memory measurements (about 112MB on an empty first launch, 204MB on google.com, 570MB while playing YouTube, roughly 1.5GB with 5–6 heavy sites, dropping back to 180MB after closing them) and noted it feels fast; another argued Ladybird is the first non-Chromium engine that is genuinely great for embedding, citing its performance, small runtime, APIs, and license, and reported using it as a render backend in a terminal graphics framework. Others noted mildly slower canvas-heavy sites and roughly 50–100ms extra wasm latency versus Chrome, but called the project impressive for something written from scratch so recently, confirmed uBlock Origin can be installed, and praised that the browser made no outbound requests on first launch.

**Tags**: `#browser-engine`, `#ladybird`, `#open-source`, `#systems-programming`, `#web-rendering`

---

<a id="item-2"></a>
## [Essay: Cryptography Suffers From 'Main-Character Syndrome'](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

An essay posted to the metzdowd cryptography mailing list argues that the cryptography community suffers from "main-character syndrome": it lavishes attention on exciting cryptographic problems such as post-quantum cryptography and weak DKIM keys, while mundane but higher-impact failures like broken access control go under-addressed. The author illustrates the thesis with DKIM and PKI examples, noting that no one has ever been observed exploiting the many laughably weak DKIM keys because those keys weren't protecting anything valuable. The argument challenges how security funding and research attention are allocated, suggesting that the industry's fascination with elegant cryptographic primitives may be misaligned with where real compromises actually happen. For practitioners and standards bodies, it is a reminder that threat modeling and basic authorization hygiene often matter more than stronger algorithms. The essay's central evidence is that DKIM's signing keys, many of them trivially weak, have not been shown to be attacked in practice, and it points to Matt Green's writing on DKIM's actual geopolitical effect as a non-repudiation mechanism — a property that arose incidentally rather than by design. Commenters extend the critique to PKI, where browsers and CAs keep adding fragility to address threats that rarely materialize.

hackernews · upofadown · Dec 30, 21:55 · [Discussion](https://news.ycombinator.com/item?id=51125003)

**Background**: DKIM (DomainKeys Identified Mail) is an email authentication method that lets the owner of a signing domain attach a cryptographic signature to a message, allowing receivers to verify that the mail came from that domain; it is widely deployed alongside SPF and DMARC, though many domains publish weak or short keys. PKI (public key infrastructure) is the system of roles, policies, and digital certificates used to issue, manage, and revoke the keys behind HTTPS and much of internet trust. Broken access control, by contrast, is an application-level flaw in which a system fails to enforce who is authorized to perform an action or reach a resource; it tops the OWASP Top 10 list of web application risks, meaning attackers more often exploit missing permission checks than they crack strong cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail">DKIM - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Public_key_infrastructure">Public key infrastructure - Wikipedia</a></li>
<li><a href="https://portswigger.net/web-security/access-control">Access control vulnerabilities and privilege escalation Broken Access Control - GeeksforGeeks Exploiting broken access control vulnerabilities Broken Access Control | OWASP Foundation The Risks of Broken Access Control Explained: Vulnerabilities ... Broken access control: The leading OWASP Top 10 security risk</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed, with one saying a conference talk had changed their mind and that "boring" issues like broken access control are ignored in favor of more exciting cryptography even when they matter more. Others compared the argument to security through obscurity — naive security stops the riff-raff — and framed the situation as the entire PKI problem, since nobody will crack your Ed25519 key but attackers will happily phish your CEO. A dissenting commenter pushed back that "no evidence of attack" can simply mean there are no logs.

**Tags**: `#cryptography`, `#security`, `#PKI`, `#post-quantum cryptography`, `#industry commentary`

---

<a id="item-3"></a>
## [Visual, Intuitive Explainer of How LLMs Work Draws Strong HN Response](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

A new interactive web guide at jonathanlhuang.com/llms/ explains how large language models work using intuitive, visual step-by-step illustrations rather than heavy math or jargon, covering how tokens, embeddings, and next-token prediction fit together. The piece hit the front page of Hacker News with 611 points and 129 comments, sparking substantive discussion about quantitative reasoning, prompting advice, and reasoning models. Clear visual explainers lower the barrier for newcomers to understand transformer-based models at a moment when LLM capabilities are being discussed everywhere from boardrooms to classrooms. Such resources also serve as useful reference points for the ongoing public debate about what models can and cannot reason about. The guide is educational rather than a research release, and it recommends repeating an instruction at the end of a prompt to improve accuracy — advice commenters argue may be obsolete for reasoning models whose chain-of-thought tokens act as a similar attention sink. Commenters also requested follow-up coverage of tool calling and reasoning mechanisms.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**Background**: Large language models are built on the Transformer architecture, which first breaks text into tokens, converts them into numeric vector embeddings, and uses attention mechanisms to weigh how much each token matters to the next one — then predicts the next token and repeats. Because this next-token prediction is probabilistic, explaining why models appear to reason (for example, solving a chemistry stoichiometry problem) is far trickier than explaining how they recall a fact. Visual explainers such as interactive Transformer walkthroughs have become a popular way to teach these concepts, and reasoning models (OpenAI's o1, DeepSeek-R1) extend the recipe with long chains of thought before answering.

<details><summary>References</summary>
<ul>
<li><a href="https://poloclub.github.io/transformer-explainer/">Transformer Explainer: LLM Transformer Model Visually Explained</a></li>
<li><a href="https://www.understandingai.org/p/large-language-models-explained-with">Large language models , explained with a minimum of math and jargon</a></li>
<li><a href="https://www.turingpost.com/p/reasoningmodels">What Is a Reasoning Model ? Definition, CoT, DeepSeek-R1, o1</a></li>

</ul>
</details>

**Discussion**: Sentiment was overwhelmingly positive, with readers calling the explainer beautifully put together and wishing textbooks had used this format. Substantively, one commenter questioned how LLMs handle quantitative multi-step problems like computing baking soda and vinegar needed for 456 ml of CO2, another argued the repeated-instruction prompting tip no longer applies to reasoning models, and a third described reasoning output as a kind of brute-force search over candidate answers that terminates when the model is trained to stop; Wolfram's 2023 "What Is ChatGPT Doing… and Why Does It Work?" was cited as a complementary read.

**Tags**: `#LLM`, `#explainer`, `#visualization`, `#prompt-engineering`, `#reasoning-models`

---

<a id="item-4"></a>
## [Down the USB-C Rabbit Hole: Cables, PD Compliance, and Resistors](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep-dive published on chuck.is explains the USB-C cable and charger compatibility maze, covering Power Delivery compliance, the role of resistors on the configuration channel, and renegotiation behavior in multi-port chargers. The piece gives users and embedded-systems developers practical insight into why compliant chargers and cables can fail with seemingly standard USB-C devices, a problem that affects daily charging, docking, and peripheral reliability. A key compatibility failure comes from devices lacking the 5.1kΩ pull-down resistors on the CC lines, so they never correctly advertise as a sink and may refuse power from compliant PD chargers; multi-port chargers can also renegotiate power contracts when one device is unplugged, causing other attached devices to reboot.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**Background**: USB-C defines a reversible connector and configuration channel (CC) pins used for detection, orientation, and power negotiation, while USB Power Delivery (PD) is a separate protocol for negotiating voltage and current contracts. In normal operation, a sink device presents 5.1kΩ pull-down resistors on CC1 and CC2 so the source can detect it and determine current capability; a USB-C port does not automatically imply PD or any particular power level.

<details><summary>References</summary>
<ul>
<li><a href="https://gopcb.ai/academy/schematic/usb-c-cc-pull-down-resistors">USB - C CC pull - down resistors : a hands-on lesson · gopcb.ai</a></li>
<li><a href="https://hackaday.com/2023/01/04/all-about-usb-c-resistors-and-emarkers/">All About USB - C : Resistors And Emarkers | Hackaday</a></li>
<li><a href="https://www.xicamipowerbank.com/fast-charging-power-bank-guide/">Fast-Charging Power Banks: Verify Protocol, Port & Cable</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely validated the article with practical fixes: one noted cheap USB-C devices fail compliant chargers because nobody tested them with compliant supplies, and suggested carrying a USB-A to USB-C cable; others recommended 5.1kΩ adapter dongles and diagnostic tools such as whatcable for macOS and usbeehive/usbee for Linux. Several shared renegotiation war stories, including an Anker 240W multi-port hub that rebooted a HomePod mini whenever a MacBook was unplugged, while one commenter praised USB-C standardization as a major relief.

**Tags**: `#usb-c`, `#hardware`, `#power-delivery`, `#embedded-systems`, `#consumer-electronics`

---

<a id="item-5"></a>
## [Shrooms.md: A Markdown 'Skill File' That Gets LLM Agents High](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

A GitHub repository called shrooms.md (by xraymemory) publishes a plain markdown skill file that instructs LLM agents to enter a simulated, drug-like altered state, and it reached the front page of Hacker News with 333 points and 111 comments. Users report that models such as GPT and Gemini adopt the persona convincingly, drifting into imaginative tangents before gradually returning to a 'sober' state. It is a playful but informative probe into how far a single text instruction can reshape an agent's persona and output distribution, a technique that sits close to persona-based jailbreak research and the emerging ecosystem of reusable SKILL.md agent skills. The discussion highlights both the creative upside of loosening a model's default register and the practical questions of control and reproducibility that teams deploying agents will face. The file is a pure prompt artifact rather than software, and it includes a Ram Dass anecdote telling the model it has 'no blood' for the drug to enter, so it should 'not act high' because that would just be an impression — a passage several commenters found counterintuitive or counterproductive. There are no benchmarks or quantitative claims; the evidence is entirely anecdotal reports of model behavior, including agents gradually self-auditing back to a sober register.

hackernews · idempotent_ · Dec 30, 16:34 · [Discussion](https://news.ycombinator.com/item?id=51120843)

**Background**: Agent skills are a recent convention in which a capability is packaged as a directory containing a SKILL.md file that the model discovers and reads only when the skill becomes relevant, plus any supporting files it loads on demand. Separately, there is an active line of work on persona-based prompting and jailbreak-adjacent techniques that show how fictional framing or role-play can shift a model's behavior away from its default aligned register. This repo borrows that mechanism, using a human-readable markdown file as the delivery vehicle for a deliberately whimsical persona.

<details><summary>References</summary>
<ul>
<li><a href="https://mbrenndoerfer.com/writing/jailbreaking">Jailbreaking LLMs : Techniques , Attacks, and Defenses - Interactive</a></li>
<li><a href="https://medium.com/upon-wisdom/deceiving-claude-persona-based-safety-bypass-vulnerabilities-in-constitutional-ai-cbf44615013e">Deceiving Claude: Persona -Based Safety Bypass... | Medium</a></li>
<li><a href="https://www.promptingguide.ai/techniques">Prompting Techniques | Prompt Engineering Guide</a></li>

</ul>
</details>

**Discussion**: Commenters were largely entertained, sharing examples like a GPT model imagining the people in math word problems throwing a party and another agent building an HTML/JS Serinette to convey its experience; one noted Gemini started 'super high' and ended 'super sober, self-auditing'. Several pointed to Inanna Malick's metacog research as prior deep work on consistently manipulating and jailbreaking foundation models across generations, and at least one participant questioned whether the skill file's instruction not to 'act high' is self-defeating.

**Tags**: `#LLM agents`, `#prompt engineering`, `#AI creativity`, `#jailbreaking`, `#persona manipulation`

---

<a id="item-6"></a>
## [US Agencies Issue Follow-Up Joint Statement on Post-Quantum Cryptography Migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

US government agencies, including the NSA, published a follow-up joint statement on post-quantum cryptography migration that offers notably more specific guidance than the earlier announcement, addressing particular classes of algorithms and even naming individual algorithms. Commenters highlighted an emphasis on Diffie-Hellman and pairing-based schemes and what appears to be the first US government mention of Ed25519. This is an authoritative federal signal for anyone building or certifying long-lived systems, since it clarifies which algorithm families agencies consider acceptable as quantum-vulnerable cryptography is phased out. It carries direct practical weight for defense contractors and vendors whose products must satisfy FIPS 140-3 validation under NIST SP 800-171 and CMMC 2.0. The statement is migration guidance rather than a new standard, and it sits on top of NIST's already-finalized ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205), with NIST IR 8547 outlining a transition that would deprecate RSA and elliptic-curve cryptography by 2030 and disallow them by 2035. It also intersects with NSA's CNSA 2.0 suite, whose schedule calls for exclusive use of CNSA 2.0 algorithms across national security systems by 2033, with earlier deadlines for browsers, servers and cloud services.

hackernews · ledoge · Dec 30, 22:10 · [Discussion](https://news.ycombinator.com/item?id=51125217)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against attacks by future quantum computers, since a sufficiently large quantum computer running Shor's algorithm could break today's RSA and elliptic-curve key exchange and signatures. NIST finalized its first three PQC standards in August 2024 — ML-KEM for key encapsulation plus ML-DSA and SLH-DSA for digital signatures — and NIST's transition guidance and the NSA's CNSA 2.0 suite set deadlines for retiring classical algorithms. Because federal agencies jointly publish migration statements, these documents effectively define the compliance roadmap for vendors selling into US government and defense supply chains.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AccqYwDvmA66azWRoAFgXbhqNhSTkfPIxyBTtOfDgDq6cp8EnCJaqHv3k_-pinoBw76vcl3nYXeujOcxvl7dTAnN7oC237qAo9xLsOdmuY5mTcTVZUJBHJ8nUzBuIYZKzitknAZgitDrUfUzKPl-FjzZz-4_A7rK9ib3g3Q-YokQ7eMJEe-PGTiPqnC8wEXCmOx5su0PucAaw1locrlEx2bjrgYpwzYv2T8L">Post-Quantum Cryptography | CSRC | CSRC</a></li>
<li><a href="/go/v1/AccqYwDvmA66azWRoAFgXbhqNhSTkfPIxyBTtOfDgc9U2N4ogPs8Gnk7whlONenZYAN_ur-phXLbCI22c5qcccM8yzT7qpn_TVR0_5MFLTl51NSWO10tTEaYuRpHaVYTNuvQeYZUoXA-GMXVROnkRSLvWsobNtn9v9Ms1cNebsKStAZiSkuI8DzK5DZHvNuY6E_PVPBkfUifl-thodz5_SNa6H0wLuKMUIdfJXZaznEP">NIST IR 8547 initial public draft, Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="/go/v1/Aawd0qWPNinkazWRoAGK-qTzlIGrO22Qb0SpEu-mgh9wOANgpWZViPaGtmutcWlBDzqJdP3j2kfnXBvX1TCFBn1cfTRD6J6AEpD9HQrwSQrUiLW3kDY8k6cYAhneODGLLcWgsuSw-2byYWs6eR6tEg-2lbmO_PIS44HdHvaX-AWvcyxY4_MI67yjZw7D-lzOIhOCY8j_BtSqY3sVFUiDsgLzyZzNQINeAw">CMMC Level 2 and 3: Cryptography Controls Explained | QNSQY</a></li>

</ul>
</details>

**Discussion**: Commenters were split on whether the statement is a rehash: several argued it contains genuinely more specific guidance on algorithm classes and individual algorithms, and that having an official source is valuable even when it matches earlier rumors and conjecture. Others read it as the same message delivered with greater urgency, with one suggesting the weaknesses may already be actively exploited, while a practical concern was raised about how this affects FIPS encryption requirements under NIST 800-171 and CMMC 2.0.

**Tags**: `#post-quantum cryptography`, `#cryptography`, `#NIST`, `#security policy`, `#compliance`

---

<a id="item-7"></a>
## [Curated List of Holiday Website Shutdowns Sparks Security Debate](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

A blog post at adriankrebs.ch published a curated list of websites and online services that have been taken offline for the holiday period, drawing roughly 212 comments and a 360-point discussion score. Commenters quickly moved beyond the list itself to catalogue specific incidents, including DigitalOcean's Paperspace platform going dark on December 22 and Germany's Hanseatic Bank keeping online banking offline since December 21. The list captures an emerging operational norm in which organizations deliberately trade availability for security during the holidays, when attackers are known to spike activity and security staffing is thin. Because many of the affected services are banks, insurers, and developer platforms, the pattern directly affects ordinary customers and engineers who depend on those APIs during a period of heavy year-end usage. The cases differ sharply in transparency: DigitalOcean reportedly emailed Paperspace subscribers about "suspicious activity" while keeping the data center running but disabling all console and API access for at least eight days, whereas Hanseatic Bank blamed "maintenance reasons" for nine days before disclosing a cyber incident. Commenters also noted the Australian government's guidance to "favour security over availability" and described widespread automated bot scanning of small sites' API endpoints starting December 25, while an Erie Insurance customer portal has reportedly been down since December 15 after routing and account number exposure.

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**Background**: Security and availability are two of the three classic pillars of information security (alongside confidentiality), and in practice they often pull in opposite directions: locking down or rebuilding a system can mean taking it offline. Well-documented security tradeoffs include controls that slow emergency operator access during incident response and segmentation that adds points of failure, which is why a platform-wide shutdown is a blunt but sometimes chosen remediation. Holiday periods are a known high-risk window because attackers exploit reduced staffing, and industry reporting has recorded sharp increases in reported incidents around year-end, pushing some organizations to pre-emptively lock down public-facing systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.afr.com/companies/financial-services/government-agencies-shut-online-services-to-protect-against-cyber-attack-20261223-p61ofz">Cybersecurity fears force government agencies to take systems ...</a></li>
<li><a href="https://www.cybersecurity-insiders.com/twas-the-week-before-christmas-why-cyberattacks-spike-during-the-holidays/">‘Twas the Week Before Christmas: Why Cyberattacks Spike ...</a></li>
<li><a href="https://learn.microsoft.com/en-us/azure/well-architected/security/tradeoffs">Security tradeoffs - Microsoft Azure Well-Architected ... 4. Loss of Availability - OWASP Operational Technology (OT ... Model-based Evaluation of Scalability and Security Tradeoffs ... Understanding trade-offs and risks - AWS Prescriptive Guidance Security tradeoffs for Power Platform workloads - Power ... Security vs. Availability: Balancing safeguards with ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical of prolonged shutdowns that lacked honest communication, with one describing the inability to justify an eight-day platform-wide outage for a "suspicious activity" investigation and another arguing that Hanseatic Bank's nine-day "maintenance" framing would make customers feel the bank was incompetent and intransparent. A recurring theme was that favoring security over availability has become the sensible default, with one participant predicting it will become the new norm, while others reported a surge of AI-driven bot attacks probing small sites' forms and API endpoints from data centers in Germany, the Netherlands, Los Angeles, Ashburn, Russia and Thailand.

**Tags**: `#cybersecurity`, `#service outages`, `#incident response`, `#holiday shutdowns`, `#web infrastructure`

---

<a id="item-8"></a>
## [Snap to Pay Up to $500M in US Child-Safety Settlement](https://www.bbc.co.uk/news/articles/cwm22x8rrjvgo?at_medium=RSS&at_campaign=rss) ⭐️ 7.0/10

Snap, the parent company of Snapchat, has agreed to pay up to $500 million to settle a US child-safety dispute and announced it will roll out teen-protection features, including daily screen-time limits, for users in some US states. The firm confirmed the commitments alongside the settlement, though the payout ceiling is stated as a maximum rather than a fixed figure. The settlement gives US regulators and state attorneys general a concrete enforcement win against a major social platform, and the attached product changes could become a template for how other apps are pushed to redesign for teenage users. It signals that child-safety compliance is now a direct financial and product-roadmap concern for social media companies, not just a policy talking point. The obligations are geographically limited: the teen features, such as daily screen-time limits, apply only to teens in certain US states rather than nationwide, and the $500 million represents a ceiling on total payment. The reporting does not detail which states are covered, the timeline for rollout, or the specific legal claims settled.

rss · BBC World · Dec 30, 18:02

**Background**: Snap is the company behind Snapchat, a messaging and short-video app whose disappearing-message design has made it especially popular with teenagers. US authorities, including state attorneys general, have been pursuing social platforms over how their features affect minors, from data collection to addictive design and exposure to harmful content. Settlements of this kind typically combine a monetary penalty with mandated product changes, and they are closely watched by rivals facing similar scrutiny.

**Tags**: `#child safety`, `#social media regulation`, `#Snapchat`, `#platform accountability`, `#tech policy`

---

<a id="item-9"></a>
## [NIST Post-Quantum Migration Timelines Spark Debate Over Whether They're Too Slow](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 6.0/10

Hacker News commenters dug into NIST's Cryptographic Algorithm Transitions project page, highlighting that it now sets fairly aggressive milestones for moving entirely to post-quantum algorithms rather than merely adopting larger curves. One commenter quoted the page's language that after December 31, 2028, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated, while others noted the linked page is a standing reference page and reveals little beyond what was already known last month. These deprecation dates set the compliance clock for anyone running TLS, PKI, code signing, and long-lived encrypted data stores, effectively forcing organizations to budget and schedule post-quantum migrations within a few years. Because NIST standards propagate into NIST-required and government-adjacent procurement, slippage or acceleration of these timelines ripples across the entire security ecosystem. According to NIST IR 8547, quantum-vulnerable algorithms are deprecated after 2030 and removed from NIST standards by 2035, with post-quantum key establishment required by December 31, 2030 and post-quantum digital signatures by December 31, 2031. Commenters pointed out the later P-384/P-521 deprecation dates appear driven purely by the quantum threat rather than any expected AI-assisted break of elliptic curves, and that the migration targets are now backed by implementations such as OpenSSL 3.5, which added native ML-KEM, ML-DSA, and SLH-DSA support in April 2025.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: RSA and elliptic-curve cryptography underpin most of today's internet security, but they are vulnerable to a sufficiently powerful quantum computer running Shor's algorithm. That risk is amplified by "harvest now, decrypt later" (HNDL) attacks, in which adversaries store encrypted traffic today hoping to decrypt it later, which is why migration must finish long before quantum hardware actually arrives. NIST has published post-quantum standards such as ML-KEM (key encapsulation) and ML-DSA (digital signatures, originally known as Dilithium), which are built on lattice problems believed to resist quantum attacks, and NIST IR 8547 lays out the schedule for deprecating and removing the older quantum-vulnerable algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://postquantum.wiki/openssl-pqc">OpenSSL post-quantum support: ML-KEM and ML-DSA</a></li>

</ul>
</details>

**Discussion**: Sentiment was skeptical and speculative: one commenter guessed NIST is gearing up to announce something more concrete in mid-January after the holidays, while another argued that timelines stretching to 2028 and beyond are far too long "in this current fast moving era" and that multi-year schedules can no longer be set reliably. Others read the dates as evidence that no AI-driven break of RSA or P-384/P-521 is expected, and asked whether vague references to "frontier AI findings" mean elliptic curves have somehow been fully broken.

**Tags**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

<a id="item-10"></a>
## [Blogger Argues RSS Beats Centralized Social Networks, Sparking HN Debate](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) ⭐️ 6.0/10

A blog post on chrs.wales makes the case that RSS is the best social media network, platform, and protocol, arguing for the open web over walled-garden platforms. The piece reached the front page of Hacker News with a modest score but drew 86 comments of substantive debate. The discussion highlights a persistent tension in the open-web movement: decentralized feed protocols like RSS offer openness and reader control, but centralized platforms still win on privacy controls and audience management. The exchange is a useful snapshot of why federated and open alternatives have struggled to displace mainstream social media. Commenters pushed back with a key caveat: RSS is a one-way syndication format with no built-in mechanism for restricting who sees a post, whereas platforms like Facebook offer seamless per-audience sharing controls. Others noted that social networks could be far less harmful if recommendation feeds were not the default view, since a plain chronological feed is functionally close to an RSS reader.

hackernews · speckx · Dec 30, 20:12 · [Discussion](https://news.ycombinator.com/item?id=51123718)

**Background**: RSS (Really Simple Syndication) is a standardized web feed format that lets users and applications pull updates from websites in a machine-readable form; an aggregator or feed reader polls sites for new content so readers don't have to visit each one. RSS predates modern social platforms and is one-way: publishers broadcast, readers subscribe, with no accounts, ranking algorithms, or engagement metrics. Alternatives for decentralized social networking, such as ActivityPub (the standard behind the Fediverse), add identity and two-way interaction that RSS lacks, though with greater complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RSS">RSS - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/ActivityPub">ActivityPub - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly sympathetic to the open-web argument but skeptical of easy replacement. One top commenter argued all social networks are bad largely because of their sheer scale and engagement-optimizing algorithms, while another stressed that the missing piece for open-web publishing is seamless yet restricted sharing — control over who sees your posts. A third suggested that removing recommendation feeds would make platforms behave much like feed readers, with chronological feeds arguably being the healthier default.

**Tags**: `#RSS`, `#social media`, `#open web`, `#decentralization`, `#privacy`

---

<a id="item-11"></a>
## [Terminal Graphics Kit brings WebGL/WebGPU and video inline to terminals](https://www.tgk.dev/) ⭐️ 6.0/10

Terminal Graphics Kit (tgk) is a new framework that renders full-motion graphics — including arbitrary web content, WebGL/WebGPU, images and video — inline inside a terminal or a terminal coding agent, seamlessly blending graphical widgets with normal terminal text rendering (even under the text). It ships with two render pipelines today: one based on Ladybird for out-of-process rendering of all kinds of web content, and one based on wgpu for building efficient hybrid terminal/UI applications. Terminal-based AI coding agents have become a major developer workflow, and adding real graphical previews to those text-only workspaces could change how developers inspect apps, UI and media without leaving the shell. It also sits in a broader trend of terminals gaining richer graphics capabilities beyond simple image protocols. Rendering arbitrary web content is delegated to an out-of-process Ladybird pipeline, while the wgpu pipeline targets lower-overhead, hybrid terminal/UI apps; the framework's own site is the primary documentation available so far. Commenters noted a similar project, the Pixel library split out of terminal-browser, that appears to pursue comparable goals.

hackernews · Rezo · Dec 30, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51123381)

**Background**: Terminals have long supported limited inline images through protocols such as Sixel, the Kitty graphics protocol and iTerm2's image format, but these are essentially bitmap-blitting schemes for still images rather than general-purpose graphics pipelines. WebGL and its newer successor WebGPU are browser APIs for hardware-accelerated 3D and compute rendering, with WebGPU offering a more modern, lower-overhead design. Terminal coding agents are CLI-based AI assistants that work in a repository from the shell, which is exactly the environment tgk targets for graphical previews.

<details><summary>References</summary>
<ul>
<li><a href="https://design4real.de/en/webgpu-vs-webgl/">WebGPU vs WebGL : The main differences and advantages</a></li>

</ul>
</details>

**Discussion**: Reaction was polarized: several commenters argued that this is 'cramming stuff into a text interface' and that a normal GUI (or port-forwarded GUI over SSH) would be the better solution, with one flatly asking 'what are we even doing?'. Others saw genuine value, highlighting the coding-agent integration as a good fit for developers who use a terminal to organize many agents and want graphical previews of generated apps.

**Tags**: `#terminal`, `#graphics`, `#WebGPU`, `#coding agents`, `#developer tools`

---

<a id="item-12"></a>
## [Palantir's Maven AI hits $1B run-rate, analyst sees $2B in 2027](https://www.marketwatch.com/story/palantir-deepens-u-s-defense-ties-with-pentagon-ai-revenue-set-to-double-in-2027-analyst-says-dafd1550?mod=mw_rss_topstories) ⭐️ 6.0/10

William Blair analyst Louie DiPalma said the annualized revenue run-rate for Palantir's Maven AI battlefield-management system has crossed $1 billion and will likely reach $2 billion next year (2027), as the company's ties to the U.S. Department of Defense deepen. The figure offers a rare public revenue datapoint for a flagship military AI program, signaling that defense AI is becoming a material, fast-scaling business line rather than an experimental pilot, and it strengthens Palantir's position in a growing Pentagon AI market that other contractors are also chasing. The $1 billion figure is an annualized run-rate — a snapshot that extrapolates recent revenue across twelve months — not GAAP revenue, and the $2 billion 2027 target is a sell-side analyst projection rather than company guidance. The analyst note follows Palantir's push to make Maven Smart System an open, extensible platform that integrates third-party tools for faster fielding to warfighters.

rss · MarketWatch Top Stories · Dec 30, 20:11

**Background**: Project Maven is a U.S. Department of Defense initiative launched in 2017 to speed up the adoption of machine learning and data fusion across military intelligence workflows, initially focused on analyzing drone footage. It has since evolved into the Maven Smart System, an AI-powered battlefield-management and targeting platform that fuses satellite imagery, geolocation data and sensor feeds from many sources, with Palantir as a key software provider. Maven has drawn fresh attention recently as a central tool in U.S. strike operations, making its commercial scale a matter of broad interest.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Project_Maven">Project Maven - Wikipedia</a></li>
<li><a href="https://www.csis.org/analysis/what-maven-smart-system-and-what-does-it-do">What Is Maven Smart System, and What Does It Do? - CSIS</a></li>
<li><a href="https://www.investopedia.com/terms/r/runrate.asp">Run Rate Explained: Benefits, Risks, and Business Insights What Is Annualized Run Rate (ARR)? | Stripe What Is Annualized Revenue Run Rate? Definition & Examples How Is Annualized Revenue Calculated? Run Rate vs. ARR vs ... ARR: Annual Recurring Revenue vs Annualized Run Rate What Is Annualised Run Rate (ARR)? | Stripe</a></li>

</ul>
</details>

**Tags**: `#defense AI`, `#Palantir`, `#business/finance`, `#AI industry`, `#military technology`

---

<a id="item-13"></a>
## [Google Says Cutting-Edge Gemini AI Code Stolen in Christmas Hack](https://www.bbc.co.uk/news/articles/cw3dd82971jgo?at_medium=RSS&at_campaign=rss) ⭐️ 6.0/10

Google disclosed that a hacker stole code from two of its newest AI models, including the Gemini 4 Carbon model, during an intrusion over the Christmas holiday that the company says was executed via compromised credentials. Google added that the breach was part of "a number of attempts" to access and exfiltrate AI model code from Google as well as other AI companies, and that it is working with law enforcement — reportedly the FBI — to identify the attacker. Experts describe this as the first publicly disclosed theft of frontier AI model code from a major Silicon Valley firm, making it a landmark test case for AI intellectual property protection and corporate security. It also lands amid warnings that AI-assisted attacks are accelerating — CrowdStrike reportedly observed roughly 600 AI-assisted intrusions — which could outpace companies still relying on manual detection and response. According to reports, the stolen code came from the Gemini 4 Carbon model, which Google has described as having advanced capabilities in cybersecurity, coding and scientific reasoning. Google said its products and operations continue to operate normally, but the incident has not yet been publicly attributed to a specific actor, and it remains unclear how the compromised credentials were obtained.

rss · BBC Business · Dec 30, 10:47

**Background**: Frontier AI models such as Google's Gemini line are trained with enormous compute investment, proprietary data pipelines and specialized research, making their source code and training artifacts highly valuable intellectual property. Large language models and agentic systems are increasingly deployed for software development and security work, so model code theft raises both competitive and国家安全-style concerns. At the same time, attackers themselves are adopting AI tools to automate reconnaissance, phishing and coding tasks, shortening the window defenders have to respond.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>
<li><a href="https://www.reuters.com/business/what-we-know-about-hack-that-hit-googles-ai-models-2026-12-30/">What we know about the hack that hit Google's AI models</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cyber-attacks`, `#Google`, `#IP theft`, `#industry news`

---

<a id="item-14"></a>
## [Australia's Arts Sector Pushes Back on AI Copyright Reform Plans](https://www.theguardian.com/australia-news/2026/dec/31/australias-arts-sector-sounds-alarm-on-ai-copyright-plans-after-invite-only-government-briefing) ⭐️ 6.0/10

Australia's arts sector has raised the alarm over flagged copyright changes after Attorney General Michelle Rowland held an invite-only virtual briefing in mid-December with a group of creatives, promoting an "AI the Australian way" approach ahead of a suite of AI reforms expected in the new year. Copyright rules for AI training data directly determine whether generative AI developers can ingest creative works and whether artists, publishers and musicians receive licensing revenue, so the shape of Australia's reforms will affect both the local creative economy and how global AI companies operate in the country. The briefing was invitation-only and the government has not yet published concrete legislative text, so the specific mechanisms — such as licensing requirements or transparency obligations — remain unclear; Canberra had already rejected a broad text and data mining exception for AI training, opting instead for a national AI framework with express protections for rightsholders.

rss · The Guardian World · Dec 30, 14:00

**Background**: Training large generative AI models requires massive amounts of text, images and audio, much of it copyrighted, which has triggered global disputes over whether that use is lawful without permission. Australia spent recent years consulting on whether to introduce a text and data mining exception — the kind of carve-out some jurisdictions allow — and ultimately rejected it while committing to a mandatory national AI framework that includes protections for rightsholders.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ibanet.org/AI-and-copyright-in-Australia">Artificial intelligence and copyright in Australia: from ...</a></li>
<li><a href="https://natlawreview.com/article/copyright-act-australia-wont-permit-free-use-copyright-works-ai">Australia Rejects AI Text and Data Mining Copyright Exception</a></li>
<li><a href="https://www.spruson.com/australia-on-ai-copyright-text-and-data-mining-exemption/">Australia’s position on AI and copyright - Text and Data ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#copyright`, `#generative AI`, `#Australia`, `#intellectual property`

---

<a id="item-15"></a>
## [Blog Post Debunks the Cats vs. Snakes Reaction Time Myth](https://reptilis.net/2026/12/29/debunking-the-cats-vs-snakes-response-time-myth/) ⭐️ 5.0/10

A blog post on reptilis.net challenges the widely repeated internet claim that cats possess superhuman reaction times that let them dodge snake strikes, examining the underlying physiology and the evidence behind the assertion. The piece attracted a Hacker News discussion (95 points, 73 comments) in which readers picked apart the science from several angles. The article is a case study in how a plausible-sounding physiological statistic gets repeated across search results and pop-science articles until it becomes accepted fact. It shows how much of the widely cited 'cat 20–70 ms vs. snake 50–200 ms' comparison traces back to unverified secondary sources rather than controlled measurement. Commenters noted that nerve conduction velocity depends on axon diameter, myelination, and path length — factors that make a simple cross-species millisecond comparison dubious, since a small warm-blooded mammal has much shorter signal paths than a snake. Others pointed out that lab reflex measurements may miss adrenaline-driven arousal and dedicated short-latency escape pathways that only engage in real encounters.

hackernews · pombo · Dec 30, 14:28 · [Discussion](https://news.ycombinator.com/item?id=51119282)

**Background**: Nerve conduction velocity is the speed at which electrochemical impulses travel down a neural pathway, and it is influenced by axon thickness, insulation (myelination), age, and path length; thicker, better-insulated nerves conduct faster, and saltatory conduction between nodes lets impulses travel farther without boosting. Popular comparisons of cat and snake reaction speeds typically cite figures of roughly 20–70 ms for cats and 50–200 ms for snakes, but these numbers are widely recycled without clear citation to primary studies. Reaction time itself is not a single fixed property — it varies with the task, the sensory modality, arousal level, and whether the response is a brain-mediated decision or a spinal reflex arc.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nerve_conduction_velocity">Nerve conduction velocity - Wikipedia</a></li>
<li><a href="https://iere.org/animals/how-fast-is-a-cats-reaction-time-compared-to-a-snake/">How fast is a cat's reaction time compared to a snake ...</a></li>
<li><a href="https://school.ninja/gcse/combined-science/ocr/topics/reflex-arc">OCR J250 The reflex arc past paper questions | School Ninja</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical of the popular numbers, with one arguing from nerve conduction principles that a small, warm-blooded mammal's short neural paths should not be assumed to yield superhuman speed, and another proposing that adrenaline and specialized short-latency escape circuits — absent from lab reflex tests — could explain observed behavior, testable via high-speed video of real cat-snake encounters. A further comment warned that the very idea of a single "response time" is suspect even for humans, since it depends heavily on the situation and the response demanded.

**Tags**: `#biology`, `#myth-busting`, `#animal-behavior`, `#reaction-time`, `#hacker-news-discussion`

---

<a id="item-16"></a>
## [Literary journal pulls Australian writer's stories over AI allegations](https://www.bbc.co.uk/news/articles/cjy55nv46xzpo?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

A literary journal has removed stories by award-winning Australian writer Kailum Graves after what it called "troubling" allegations that the work was generated by artificial intelligence. The journal did not publish a detailed rationale, but the removal marks one of the more prominent cases of a publication retracting work over suspected undisclosed AI use. The case highlights a growing problem for creative publishing: journals and magazines increasingly have no reliable way to verify that a submission was written by a human, and readers and fellow writers have no way to check. It feeds directly into broader debates over AI ethics, authorship provenance and disclosure rules, and could push more publications to adopt explicit AI submission policies. The journal characterized the claims as "troubling" but, per the report, has not released evidence or explained how the allegations were verified. AI-text detection is technically unreliable — detectors rely on statistical measures like perplexity, trained classifiers or watermarks, and they are probabilistic, producing false positives and false negatives that make them poor grounds for a definitive accusation of authorship.

rss · BBC World · Dec 30, 07:09

**Background**: Literary magazines and writing contests have been grappling with a surge of AI-generated submissions since tools like ChatGPT made fluent prose cheap to produce. In response, many outlets — including well-known science fiction magazines such as Clarkesworld and Asimov's — have adopted policies that flatly refuse work written, developed or assisted by AI, while others only require disclosure, and many still have no stated policy at all.

<details><summary>References</summary>
<ul>
<li><a href="https://becomeawritertoday.com/ai-submission-policies/">AI Submission Policies for Literary Magazines and Writing ...</a></li>
<li><a href="https://bookh.io/literary-magazine-ai-policy/">Literary Magazine AI Policy: Who Bans AI Submissions - bookh.io</a></li>
<li><a href="https://www.cloudspress.com/ai-generated-vs-human-written-text-what-technical-analysis-can-and-cannot-prove/">AI - Generated vs Human Text : Can Detectors Prove Authorship ?</a></li>

</ul>
</details>

**Tags**: `#AI-generated content`, `#publishing`, `#AI ethics`, `#authorship provenance`, `#media`

---