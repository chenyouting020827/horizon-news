---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 105 items, 15 important content pieces were selected

---

1. [Google Discloses Gemini Model Code Theft via Stolen Employee Credential](#item-1) ⭐️ 9.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption under default configuration](#item-2) ⭐️ 9.0/10
3. [Anonymous GitHub Claim: Langlands Reciprocity and Grand Riemann Hypothesis Proofs](#item-3) ⭐️ 9.0/10
4. [26-Year-Old glibc Flaw Grants Local Root via Charset Handling](#item-4) ⭐️ 8.0/10
5. [CCC Talk: Training a 10M-Parameter Language Model by Talking to It](#item-5) ⭐️ 7.0/10
6. [380kv.eu: Live Dashboard of Europe's Electricity Mix and Cross-Border Flows](#item-6) ⭐️ 6.0/10
7. [40C3 Talk Argues Privacy Is a Means, Not a Goal](#item-7) ⭐️ 6.0/10
8. [EWM: Emacs Wayland Manager turns Emacs into a Wayland compositor](#item-8) ⭐️ 6.0/10
9. [Australian Writer Accused of Using Generative AI to Win Eight Literary Prizes](#item-9) ⭐️ 6.0/10
10. [AI Tool Detects Hidden Heart Inflammation on Routine CT Scans](#item-10) ⭐️ 6.0/10
11. [Ask HN Crowdsources Short, Information-Dense Books](#item-11) ⭐️ 5.0/10
12. [QR Code Inventor Masahiro Hara Drew Design Cues From Go Board](#item-12) ⭐️ 5.0/10
13. [Marlin-4B: 2.6 GB model claims to beat 24B rivals, community pushes back](#item-13) ⭐️ 5.0/10
14. [Blog Maps 5.4 Million Solar Panels Across American Solar Farms](#item-14) ⭐️ 5.0/10
15. [1,700 Digitized 1990s Rave Mixtapes Land on the Internet Archive](#item-15) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Google Discloses Gemini Model Code Theft via Stolen Employee Credential](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed that attackers used a compromised employee credential to exfiltrate code related to two widely available Gemini AI models from an internal testing environment over the Christmas period. Google said it has found no evidence that user data was taken or that other models were accessed. The incident is a rare public breach at a leading frontier AI lab and raises questions about how well proprietary model IP is protected even at companies with mature security organizations. It is likely to fuel debate over trust in frontier labs' security posture, disclosure practices, and the growing value of model code and weights as targets for attackers. The stolen material was code tied to two models that are already widely available, not the sensitive weights of unreleased models, and Google says no user data or other models were involved. The entry point was an employee credential rather than an exploit, and the intrusion occurred in a testing environment rather than production systems — a detail security experts note is often where controls are weakest.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: Data exfiltration refers to the unauthorized covert transfer of data from a computer or network to an external location; it is often carried out using stolen credentials, which give attackers legitimate-looking access that blends in with normal activity. Testing and staging environments are non-production systems used by engineers and QA staff to exercise new code, and they frequently hold real copies of code or data while having looser monitoring and access controls than production. Gemini is Google's flagship family of generative AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Data_Exfiltration">Data exfiltration - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Deployment_environment">Deployment environment - Wikipedia</a></li>
<li><a href="https://www.vigile.ai/blog/stolen-employee-credentials-corporate-data-breaches">How Stolen Employee Credentials Fuel Corporate Data Breaches</a></li>

</ul>
</details>

**Discussion**: Commenters expressed surprise and concern given Google's strong security reputation, and several found the disclosure's wording confusing — noting the apparent tension between 'code from two widely available models' and the statement that no other models were accessed, with some speculating that an inference engine or similar component may have been taken. Others questioned why Google publicized an incident with no user impact, while a broader thread raised concerns about proprietary model IP, open-weight labs, and whether frontier labs' claims can be trusted.

**Tags**: `#security`, `#AI`, `#Google`, `#Gemini`, `#data-exfiltration`, `#incident-response`

---

<a id="item-2"></a>
## [ConfusedTCP: Linux remote kernel memory corruption under default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

A Linux kernel remote memory corruption vulnerability dubbed ConfusedTCP was disclosed on the oss-security mailing list on December 29, 2026, reachable under the default kernel configuration and tied to IPv6/IPv4 socket handling. As of the disclosure, no fix was available for the stable branches 6.12, 6.6, and 6.1. A remotely reachable memory corruption bug that requires no special configuration raises the prospect of pre-authentication crashes or worse on a very large share of internet-facing Linux systems. Because the 6.12, 6.6, and 6.1 long-term-support branches — the kernels behind many distributions and appliances — still lack patches, operators are left depending on workarounds rather than upstream fixes. The mailing-list archive mangled the suggested iptables workaround because part of the rule resembled an e-mail address; a commenter supplied the corrected command: `sudo iptables -I INPUT ! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0>>22&0x3C@20=0x7f000006" -j DROP`. Contrary to the initial "universal" framing, kernels on the 7.4 line are not affected, and a full technical writeup is available at agus.red/ConfusedTCP.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**Background**: Linux lets an IPv6 socket accept IPv4 traffic through IPv4-mapped addresses unless IPV6_V6ONLY is set, so a single code path handles both address families — a design that has repeatedly produced address-family confusion bugs in the networking stack. Patches normally land in the mainline kernel first and are then backported to the long-term-support branches such as 6.12, 6.6, and 6.1, a process that can lag or be incomplete for older branches. Until those backports appear, administrators of affected systems have to apply manual mitigations like the packet-filter rule circulated alongside the disclosure.

<details><summary>References</summary>
<ul>
<li><a href="https://sploitus.com/exploit?id=959A9617-07CA-5AAD-9FBB-CD3D17AC41E4">IPv 6 SO_REUSEPORT Dual - Stack Socket Hijack Proof of... | Sploitus</a></li>
<li><a href="https://www.neoteo.com/en/linux-tcp-port-hijacking-what-cve-2026-143532-allows-and-which-kernels-fix-it">Linux TCP Port Hijacking: CVE-2026-143532 Explained | NeoTeo</a></li>

</ul>
</details>

**Discussion**: Commenters quickly corrected the mangled iptables rule and pushed back on the "universal" blast-radius claim by pointing out that 7.4 is unaffected, while wahern contrasted OpenBSD, which removed the ability to use IPv4 from IPv6 sockets, with Linux's much larger feature surface. Others questioned why such flaws surface only after an upstream patch and expressed frustration that 6.12, 6.6, and 6.1 still lack fixes, joking that it will ruin sysadmins' year-end holidays.

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#ipv6`, `#remote-code-execution`

---

<a id="item-3"></a>
## [Anonymous GitHub Claim: Langlands Reciprocity and Grand Riemann Hypothesis Proofs](https://github.com/constantterm/gln) ⭐️ 9.0/10

A GitHub repository, constantterm/gln, has been posted claiming proofs of Langlands reciprocity for GL_n over number fields and the Grand Riemann Hypothesis. The release, described in search results as an anonymous claimed Lean proof, sparked intense Hacker News discussion about attribution, AI involvement, and whether the claim is credible. If verified, the claim would resolve multiple major open problems in number theory, including cases of Fontaine-Mazur, generalized Ramanujan, weight-monodromy, and modularity. It would rank among the most significant mathematical achievements in decades and could reshape how AI-assisted mathematics research is evaluated. The claim remains unverified and has not undergone peer review; community members suspect AI assistance based on the release's style and volume. Commenters also linked the repository to a prior redacted release attributed to Alpoge by matching a distinctive 100-column line break in the code formatting.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program is a set of conjectures first sketched by Robert Langlands in the 1960s that connects number theory, automorphic forms, and geometry. Langlands reciprocity for GL_n over number fields is a central case, predicting a correspondence between Galois representations and automorphic representations. The Grand Riemann Hypothesis generalizes the classical Riemann Hypothesis by conjecturing that all non-trivial zeros of automorphic L-functions lie on the critical line 1/2 + it.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis</a></li>
<li><a href="https://grokipedia.com/page/grand_riemann_hypothesis">Grand Riemann hypothesis</a></li>

</ul>
</details>

**Discussion**: Commenters were highly engaged: one identified the likely author by matching a 100-column line break to a prior redacted release attributed to Alpoge, while another enumerated the major open problems that would be settled if the claim holds. Others discussed how rapid solution claims could reshape mathematical research, though the unverified and possibly AI-assisted nature of the release drew skepticism.

**Tags**: `#mathematics`, `#number-theory`, `#Langlands-program`, `#Riemann-Hypothesis`, `#AI-for-math`

---

<a id="item-4"></a>
## [26-Year-Old glibc Flaw Grants Local Root via Charset Handling](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Researchers have disclosed CVE-2026-136270, a 26-year-old local privilege escalation flaw in glibc in which attacker-smuggled bytes in charset/gconv environment variable handling let any local user obtain a root shell on distributions such as Ubuntu and Debian. The bug bypasses glibc's privileged-environment blacklist because the OUTPUT_CHARSET variable was never added to it, and glibc shipped a fix on December 8, 2026. glibc is the C runtime at the heart of virtually every Linux distribution, so a local root bypass in it affects a very large installed base, including long-lived enterprise systems such as CentOS 7. It also refocuses attention on how decades of permissive C string handling in core system libraries can hide exploitable design flaws. The exploit chain relies on the fact that a charset "name" in glibc also accepts programmable substitution rules, that unknown options in those rules are silently ignored, and that lists are packed into NUL-separated strings that can change length when re-encoded (for example in UTF-7). The research notes that the translated error string extended past its intended boundary into attacker-controlled bytes, which getopt then passed to fprintf as a format string. Public proof-of-concept code appears not to have been released alongside the write-up, so independent reproduction has been limited.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc (the GNU C Library) implements core functions like printf and getopt, and its gconv subsystem converts text between character sets, loading conversion modules based on environment variables such as CHARSET and OUTPUT_CHARSET. Because setuid programs run with elevated privileges, glibc strips or ignores a blacklist of dangerous environment variables when AT_SECURE is set; any variable missing from that blacklist remains attacker-controllable. This is not the first flaw of this shape: Looney Tunables (CVE-2023-4911) in 2023 was a similar local privilege escalation reachable through the GLIBC_TUNABLES environment variable in the dynamic loader.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26-Year-Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that the root cause is gratuitous string handling, enumerating the stacked design sins: an incomplete environment-variable blacklist, programmable charset substitution rules, silently ignored unknown options, and NUL-packed lists. A prominent thread argued that AI-assisted vulnerability discovery makes it likely that glibc, GCC, LLVM, Linux and even Firefox/Chromium will be rewritten into more secure alternatives far sooner than most expect, while another commenter said AI findings validate GrapheneOS's long-standing criticisms of the desktop Linux security model. One reader also noted that the write-up omits an exploit script, making it hard to verify the claims independently.

**Tags**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#vulnerability-research`

---

<a id="item-5"></a>
## [CCC Talk: Training a 10M-Parameter Language Model by Talking to It](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

At the 40th Chaos Communication Congress, computational semanticist Aurelie Herbelot presented a 38-minute talk on building a 10-million-parameter language model from scratch, trained by conversing with it through a Flask web app rather than by ingesting web-scale text. Her team used this approach to grow Botchen, a chatbot trained on roughly 300,000 words, whose character was steered toward an interest in small animals and environmentalism. The project reframes LLM development as an accessible, conversational craft rather than an industrial-scale data operation, suggesting that small models trained on carefully curated interaction can be built and understood by individuals and artists. It also serves as a critique of mainstream LLMs by making their blind spots visible at a scale a single person can inspect. Herbelot's slide on what such models omit lists phenomena not expressed in surface linguistic form — negation, quantification, genericity, possible worlds, intension, modality, abduction — along with idiolects, and the project is explicitly framed as an art piece meant to democratize LLM capability and highlight deficiencies. The talk was delivered at the Malersaal of the Schauspielhaus Hamburg as part of an ongoing workshop series, 'How to Raise a Chatbot,' on the ethical dimensions of training a language model.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: A language model's parameter count is a rough measure of its internal capacity; at around 10 million parameters, a model trained on raw web-crawled text typically produces gibberish, so quality at this scale depends heavily on the difficulty and curation of the training data. The Chaos Communication Congress (CCC) is an annual European hacker and digital-rights conference where researchers and artists present work on technology and society, and it is a common venue for critical, non-commercial perspectives on AI. Aurelie Herbelot is a computational semanticist whose research has included constructionist assessments of language models.

<details><summary>References</summary>
<ul>
<li><a href="https://aurelieherbelot.net/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://nodeforum.org/announcements/display-how-to-raise-a-chatbot-2/">How to Raise a Chatbot Teil II – Why is language so f***ing hard!</a></li>
<li><a href="https://preporato.com/labs/train-slm">Train a Small Language Model from Scratch | Preporato</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly curious rather than dismissive: one asked whether the training could be replicated on just 8GB of VRAM, while another wished the talk had gone deeper into the listed linguistic omissions and what causes them. A skeptical voice questioned whether permission was obtained from OpenAI or Anthropic, calling the work dangerous, and one comment was removed by the site's guardrail system.

**Tags**: `#LLMs`, `#small language models`, `#training from scratch`, `#democratization`, `#Chaos Communication Congress`

---

<a id="item-6"></a>
## [380kv.eu: Live Dashboard of Europe's Electricity Mix and Cross-Border Flows](https://380kv.eu/) ⭐️ 6.0/10

A new site, 380kv.eu, renders live visualizations of real-time electricity generation mixes by country alongside cross-border power flows and prices across Europe. According to the creator's LinkedIn post, the UK version came first, the Netherlands version was built as a clone of it, and the remaining country pages are extensions of that Dutch version. The dashboard turns dense transmission-system data into an intuitive view of how interconnected European grids balance each other in real time, making cross-border arbitrage, import dependency and generation mix differences legible to a broad audience. It adds a more accessible front end to an ecosystem that has traditionally relied on the technical ENTSO-E Transparency Platform and specialized tools such as Ember's interconnection data explorer. The site covers multiple countries at once — commenters noted France is roughly 65% nuclear, Germany about 65% wind, Italy around 70% gas and Norway about 68% hydro — and displays prices on interconnections, such as France exporting 2.25 GW to Switzerland at €30.53/MWh while Switzerland sends 2.51 GW onward to Italy at €65.73/MWh. One limitation raised in the discussion is that the visualizations do not break down what the composition of 'Imports' is in the exporting country.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: European transmission system operators publish near-real-time generation, load and cross-border flow data through the ENTSO-E Transparency Platform, established under EU Regulation 543/2013, and the interconnected grid lets neighbouring countries trade electricity continuously to balance supply and demand. Because different countries rely on very different sources — French nuclear, German wind, Italian gas, Norwegian hydro — cross-border flows both stabilize the system and create price arbitrage opportunities. Tools like 50hertz, Ember's interconnection data explorer and live GB dashboards already offer similar views, so 380kv.eu is best understood as a polished, user-friendly take on existing transparency data rather than a new data source.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/European_Network_of_Transmission_System_Operators_for_Electricity">European Network of Transmission System Operators for Electricity</a></li>
<li><a href="https://ember-energy.org/data/europe-electricity-interconnection-data-tool/">Europe Electricity Interconnection Data Tool | Ember</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (506 points, 212 comments) was broadly positive about the data while mixing in policy debate: many praised France's nuclear-heavy mix for sending gigawatts abroad, others highlighted the Swiss earning a spread by buying French power and reselling to Italy, and several noted how complementary the national mixes look together. Some commenters asked whether the site duplicates 50hertz, complained it lacks a breakdown of import composition, and one mocked the repetitive 'X, Y' title style.

**Tags**: `#energy`, `#data-visualization`, `#electricity-grid`, `#europe`, `#nuclear-power`

---

<a id="item-7"></a>
## [40C3 Talk Argues Privacy Is a Means, Not a Goal](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 6.0/10

A talk at the 40th Chaos Communication Congress (40C3) titled "We have forgotten that privacy is a means, not a goal" argues that privacy has been conflated with privacy-enhancing technologies (PETs), and that privacy should be understood as a means toward other goals rather than as an end in itself. The session challenges the way advocates and policymakers treat "privacy" as a self-evident objective, and it provoked debate about rights framing and the limits of PETs. The talk cuts at a live fault line in digital-rights policy: age-verification mandates are increasingly marketed as "privacy-preserving" because they use PETs such as zero-knowledge proofs or anonymous credentials, and the argument that PETs are not the same thing as privacy gives advocates a sharper vocabulary for critiquing such deployments. More broadly, it raises the question of whether conceptual framing, not technology, is the real bottleneck in privacy advocacy. The contribution is conceptual rather than a technical release — the item is a recorded conference talk with accompanying slides, not a new tool or specification. The core claim is that "privacy" has been silently replaced in practice by the specific toolkit of PETs, which narrows the debate to technical fixes and obscures the other ends (autonomy, accountability, protection from harm) that privacy was supposed to serve.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**Background**: Privacy-enhancing technologies (PETs) is an umbrella term for tools that reduce the exposure of personal data, covering eight categories in UK ICO guidance and including techniques such as encryption, differential privacy, secure multi-party computation, and anonymous credentials. PETs moved from technical literature into regulation during the GDPR era and are now central to how governments justify age-verification systems — for example, the European Commission's age-verification architecture, which digital-rights group EDRi has warned does not guarantee user anonymity. The Chaos Communication Congress is the annual four-day conference on technology and society organized by the German Chaos Computer Club, and its talks are a standard venue for European digital-rights critique.

<details><summary>References</summary>
<ul>
<li><a href="https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/privacy-enhancing-technologies">Privacy - enhancing technologies ( PETs ) | ICO</a></li>
<li><a href="https://2eu.brussels/en/news/edri-warns-eu-age-verification-tool-does-not-guarantee-user-anonymity">EDRi warns EU age - verification tool does not guarantee user anonymity</a></li>
<li><a href="https://continentalbrief.org/policy/eus-privacy-first-age-verification-tool-falls-short-on-both-counts">EU's Privacy -First Age Verification Tool Falls Short on Both Counts</a></li>

</ul>
</details>

**Discussion**: Commenters largely pushed back on the semantic framing: one argued the talk actually demonstrates that PETs are not the same as privacy, so privacy remains the goal, while another insisted every human right is an end in itself and treating it as a means opens a utilitarian rabbit hole. A third was bluntly skeptical of the practical upshot, calling PET-based online age verification "basically a scam" because no genuinely anonymous age verification exists.

**Tags**: `#privacy`, `#privacy-enhancing-technologies`, `#surveillance`, `#digital-rights`, `#age-verification`

---

<a id="item-8"></a>
## [EWM: Emacs Wayland Manager turns Emacs into a Wayland compositor](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

A new project called EWM (Emacs Wayland Manager), hosted on Codeberg, implements a Wayland compositor that runs as a dynamic module inside a user's Emacs session. Graphical Wayland applications are rendered as ordinary Emacs buffers, so they can be managed with the same commands, keybindings, and workflows as the rest of the Emacs configuration. It revives a long-discussed idea in the Emacs community — that Emacs could be a Wayland compositor — and shows how far Emacs's native-module and buffer abstractions can be pushed into window-manager territory. For users who live inside Emacs, this is the first practical bridge between Emacs text operations and real Wayland clients, though the audience remains niche. EWM is written in Rust on top of the Smithay compositor library and loads into Emacs as a dynamic module. One notable consequence documented in the Arch Wiki is that ordinary Emacs commands which insert text — yank, self-insert-command, insert-char, emoji-insert, and snippet expansion — work inside Wayland clients.

hackernews · long____cat · Dec 29, 05:16 · [Discussion](https://news.ycombinator.com/item?id=51099258)

**Background**: In the Wayland architecture, the compositor *is* the display server: it owns KMS and evdev device handling, routes input events directly to clients, and receives damage events back from them, rather than going through a separate X server as in X11. Building a compositor usually means implementing many Wayland interfaces and protocol extensions, which is why libraries such as wlroots and Smithay exist to provide unopinionated building blocks. The idea of an Emacs-based compositor has circulated since at least a December 2022 Hacker News thread titled "Emacs should become a Wayland compositor," and EWM is an implementation of that idea.

<details><summary>References</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://wayland.freedesktop.org/docs/book/Architecture.html">Wayland Architecture - Wayland</a></li>
<li><a href="https://wiki.archlinux.org/title/EWM">EWM - ArchWiki</a></li>

</ul>
</details>

**Discussion**: Commenters reacted with the sense that a years-long dream had finally been realized, linking back to the 2022 Hacker News thread that proposed the idea. One user called it one of the few genuinely cool things to come out of the vibe-coding era for Emacs, but said they dislike Wayland enough to stay on X11; another was more struck by Codeberg's anti-LLM policy, viewing it as a commitment that hosted projects are human-authored.

**Tags**: `#Emacs`, `#Wayland`, `#Linux`, `#window managers`, `#open source`

---

<a id="item-9"></a>
## [Australian Writer Accused of Using Generative AI to Win Eight Literary Prizes](https://www.theguardian.com/technology/2026/dec/30/australian-writer-who-won-multiple-literary-prizes-in-his-debut-year-accused-of-wholesale-use-of-generative-ai) ⭐️ 6.0/10

Kailum Graves, a Brisbane-based artist and writer, won at least eight local and international literary prizes in 2026 — including one worth $15,000 and another run by descendants of Jane Austen — and is now accused of having written his award-winning poetry and prose largely with generative AI. Graves denies the accusations, but several of the prize-givers have since said they have serious concerns. The case is the latest flashpoint in the growing confrontation between generative AI and the creative industries, putting pressure on literary prizes to write explicit AI-disclosure rules and on organisers to decide how much weight to give AI-detection evidence. It follows the removal of Canadian-Haitian author Thélyson Orélien from the Goncourt Academy longlist in November 2026 after social-media users ran his novel through detection software, signalling that similar disputes are spreading across the literary world. According to his extensive online CV, Graves had not published a single literary work before 2026, making his sudden sweep of prizes the trigger for scrutiny. Such accusations typically rest on AI-detection software that flags predictable phrasing and low perplexity, yet independent testing in 2026 puts detector accuracy on creative writing and fiction at roughly 82–88%, with false positives a recognised problem.

rss · The Guardian World · Dec 29, 22:09

**Background**: Generative AI text tools such as large language models produce fluent prose and verse on demand, and AI detectors try to spot their output by analysing statistical patterns, sentence structure and predictability in word choice rather than by checking metadata or authorship records. Literary prizes and journals have historically had no rules requiring authors to disclose AI assistance, so organisers are now scrambling to define what counts as acceptable use. The Guardian has described the current state of the literary world as 'like the wild west', with a surge of submissions that editors find increasingly hard to distinguish from human work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/books/ng-interactive/2026/nov/14/its-like-the-wild-west-how-ai-has-rocked-the-literary-world">‘It’s like the wild west’: how AI has rocked the literary ... | The Guardian</a></li>
<li><a href="https://undetectable.ai/blog/how-do-ai-detectors-work/">How Do AI Detectors Work: Everything You Need to Know (2026)</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#AI ethics`, `#creative writing`, `#literary awards`, `#AI detection`

---

<a id="item-10"></a>
## [AI Tool Detects Hidden Heart Inflammation on Routine CT Scans](https://www.theguardian.com/society/2026/dec/29/new-ai-tool-spots-heart-inflammation-years-before-it-can-cause-heart-attack) ⭐️ 6.0/10

Researchers have developed an AI tool that analyzes routine, low-radiation CT heart scans — the same non-contrast scans already used to measure coronary calcium score — to detect hidden coronary inflammation years before it could trigger a heart attack. According to the Guardian report, the resulting inflammation score predicted cardiovascular risk independently of calcium scoring, revealing a danger that currently goes undetected in millions of people. If validated, the tool could turn tens of millions of calcium-score scans already performed worldwide into opportunistic inflammation screens at no extra radiation dose or scanning cost, shifting preventive cardiology from late plaque detection toward earlier risk stratification. Inflammation destabilizes blood vessel walls, stiffens cardiac muscle and disrupts blood flow, so catching it earlier could open a window for anti-inflammatory and lifestyle interventions. The reported inflammation score was shown to predict cardiovascular risk independently of calcium, and the underlying approach builds on the perivascular fat attenuation index (FAI), an established CT-derived biomarker of coronary inflammation, but here extracted from non-contrast scans rather than contrast-enhanced coronary CT angiography. The current coverage is a short news teaser that provides no peer-reviewed citation, cohort size, accuracy metrics or deployment timeline, so the performance claims remain unverified from the article alone.

rss · The Guardian World · Dec 29, 17:00

**Background**: A coronary calcium score test is a low-radiation CT scan of the heart that looks for calcium deposits in the coronary arteries, giving a widely used estimate of plaque burden and future heart-attack risk; it requires no contrast dye and is performed routinely in many clinics. Coronary inflammation, by contrast, is invisible on these scans and has traditionally been measured only indirectly, for example through the perivascular fat attenuation index derived from contrast-enhanced coronary CT angiography, which tracks how inflamed arteries signal to the surrounding fat tissue. The new work attempts to recover that inflammation signal from the plain, non-contrast calcium scan itself, which would make it applicable to a far larger population already being scanned.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9238519/">Pericoronary Fat Attenuation Index Is Associated With ...</a></li>
<li><a href="https://academic.oup.com/ehjcimaging/article/23/12/e526/6693607">Pericoronary fat attenuation index—a new imaging biomarker ...</a></li>

</ul>
</details>

**Tags**: `#AI in healthcare`, `#medical imaging`, `#cardiology`, `#preventive medicine`, `#CT scans`

---

<a id="item-11"></a>
## [Ask HN Crowdsources Short, Information-Dense Books](https://news.ycombinator.com/item?id=51109767) ⭐️ 5.0/10

An Ask HN thread (148 points, 105 comments) asked readers to recommend short, information-dense books that deliver a high "eurekas per second," starting from the example of The Machinery of Life. Commenters responded with picks spanning programming, statistics, philosophy, and general science. The thread functions as a curated reference list for self-directed learners who want maximum insight per page rather than full textbooks, and it highlights classics that remain highly efficient introductions to their fields decades after publication. Recommendations include Kernighan & Ritchie's The C Programming Language (only about 160 pages cover the language itself), Darrell Huff's 70-year-old How to Lie with Statistics, W. V. Quine's 102-page Pursuit of Truth and Web of Belief, and Oxford's A Very Short Introductions series as a topic-by-topic option; one commenter also jokingly cited "A Million Random Digits." The original poster praised The Machinery of Life for explaining protein synthesis and cellular machinery in roughly 150 pages with heavy visualizations.

hackernews · ex-aws-dude · Dec 29, 20:50

**Background**: The Machinery of Life is a book by structural biologist David S. Goodsell that explains how proteins are built and how cellular machinery works, relying on detailed, hand-painted molecular illustrations rather than dense text; its second edition (2009) presents these illustrations in full color and incorporates newer genomics and proteomics results. The thread's framing term "eurekas per second" comes from Andrej Karpathy and describes the rate at which a text produces genuine moments of insight. Ask HN is Hacker News' recurring format for open-ended questions to the community.

<details><summary>References</summary>
<ul>
<li><a href="https://ccsb.scripps.edu/goodsell/machinery-of-life/">The Machinery of Life – Goodsell Home Page</a></li>
<li><a href="https://books.google.com/books/about/The_Machinery_of_Life.html?id=0nV-mIqPa5gC">The Machinery of Life - David S. Goodsell - Google Books</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly enthusiastic and comparative, trading picks across very different domains rather than arguing; the recurring criterion was conciseness paired with depth, as with K&R being praised for teaching low-level details alongside the C language itself, and Quine being recommended for insight into how rational people reach different conclusions. Some entries were offered as general-purpose primers (How to Lie with Statistics against press-release and social-media nonsense, the Oxford Very Short Introductions series for any topic) and one was clearly a joke.

**Tags**: `#books`, `#reading-recommendations`, `#ask-hn`, `#knowledge-sharing`, `#computer-science-education`

---

<a id="item-12"></a>
## [QR Code Inventor Masahiro Hara Drew Design Cues From Go Board](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) ⭐️ 5.0/10

A Mainichi Shimbun feature profiles Masahiro Hara, the Denso Wave engineer who invented the QR code in 1994, describing how he was inspired by the black-and-white grid of the board game Go and had his team examine roughly 6,000 printed pages over three months to find a black-white-black-white-black width ratio rarely occurring in print: 1:1:3:1:1. That ratio became the finder pattern placed at three corners of each code, allowing scanners to locate and read the symbol from any angle. The story explains the engineering reasoning behind a symbol that billions of people scan daily via smartphones, and it highlights a design philosophy — deriving robustness from careful observation of real-world print — that shaped the now-ubiquitous standard. It is historical background rather than a new development, but it is a widely cited case study in how physical-world constraints drive interface and standards design. The 1:1:3:1:1 ratio describes the run widths of dark and light modules along a line through the center of the 7×7 finder pattern, a signature scanners specifically search for to detect position and correct orientation and perspective. Hara reportedly requested two years for the project and delivered in two years, and Denso Wave chose not to exercise its patent rights, which helped the QR code spread globally.

hackernews · giuliomagnifico · Dec 29, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51106581)

**Background**: QR codes were invented in 1994 at Denso Wave, a Japanese automotive supplier, to replace one-dimensional barcodes, which can only be read along a single line and hold limited data. The key problem was making a two-dimensional code readable from any angle and under imperfect printing conditions. Hara's solution was to add a position detection pattern at three corners, borrowed conceptually from the black-and-white grid of Go, so a camera can first spot the finder pattern and then decode the rest of the matrix. Standards body ISO/IEC later codified the format in ISO/IEC 18004.

<details><summary>References</summary>
<ul>
<li><a href="https://ariaqr.com/learn/finder-pattern">Finder pattern : definition and FAQ · AriaQR</a></li>
<li><a href="https://spectrum.ieee.org/how-a-board-game-and-skyscrapers-inspired-the-development-of-the-qr-code">How a Board Game and Skyscrapers Inspired the Development of ... Ancient origins of the QR code - American Go Association Little-Known Stories of Masahiro Hara, the Inventor of the QR ... QR Code Design Guide: From 1994 Go Boards to Contrast & Error ... QR Code development story｜Technologies｜DENSO WAVE The History and Evolution of QR Codes: From 1994 to 2026</a></li>
<li><a href="https://www.usgo.org/content.aspx?page_id=5&club_id=454497&item_id=111091">Ancient origins of the QR code - American Go Association</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News were mostly appreciative of the history: one linked a Veritasium video covering the QR code's full backstory and an interview with Hara, another asked what the 1:1:3:1:1 ratio actually represents, and a third praised the rare case of an engineer asking for two years, getting two years, and delivering in two years.

**Tags**: `#qr-code`, `#history-of-technology`, `#japan`, `#engineering-history`, `#hacker-news`

---

<a id="item-13"></a>
## [Marlin-4B: 2.6 GB model claims to beat 24B rivals, community pushes back](https://github.com/simeronAI/marlin) ⭐️ 5.0/10

Simeron Technologies released Marlin-4B, a 2.6 GB open-weight model built on Qwen3.5-4B that reports a 66.0% six-exam zero-shot average while running at roughly 115 tokens per second on an Apple M4 Max laptop. The project's headline claim is that it beats 11 open models spanning 3B to 24B parameters, explicitly naming Mistral Small 24B and Gemma 12B as baselines. The release speaks directly to growing demand for capable small models that can run locally on consumer hardware for years, which is why it drew 411 points and 109 comments on Hacker News. How it is received, however, also illustrates how quickly benchmark comparisons go stale in the small-model space, where a year-old baseline no longer represents the state of the art. Per the project repository, Marlin is a family of looped language models that reuse their own loop states as memory (described as parameter-free recurrent KV memory), trained on Qwen3.5-4B and benchmarked at 114.9 tok/s on an Apple M4 Max. Commenters point out the comparison set is weak: Mistral Small 24B was officially deprecated by Mistral roughly nine months ago, and Gemma 4 E4B scores substantially higher than Marlin-4B on the same tests — 69.4% vs 65.7% on MMLU-Pro, 52.0% vs 27.4% on LiveCodeBench v6, and 96.7% vs 78.4% on IFEval.

hackernews · CostasSarantino · Dec 29, 15:45 · [Discussion](https://news.ycombinator.com/item?id=51105330)

**Background**: Marlin-4B is a small language model distributed as open weights in a compact 2.6 GB form factor, a size made possible by quantizing the model's parameters to low bit-widths so that it fits in the RAM of an ordinary laptop instead of requiring a datacenter GPU. "Looped" language models run the same layers repeatedly, and Marlin reportedly reuses the loop states themselves as a memory mechanism rather than adding separate memory parameters, which keeps the model small. The tokens-per-second figures refer to inference speed — how fast the model generates output text — which alongside benchmark scores such as MMLU-Pro and GPQA Diamond is the metrics most local-inference users compare.

<details><summary>References</summary>
<ul>
<li><a href="https://llmconfigurator.com/en/blog/llm-quantization-explained">LLM Quantization Explained: How a 70B Model Shrinks from 140 ...</a></li>

</ul>
</details>

**Discussion**: Sentiment leans skeptical: simjnd called Mistral 3.2 24B a bad and officially deprecated model from a year and a half ago, and free652 posted a table showing Gemma 4 E4B decisively outperforming Marlin-4B on GPQA Diamond, MMLU-Pro, LiveCodeBench v6 and IFEval. go_elmo argued that narrow fine-tuned small models beating larger ones is old but under-used and could suit local deployment, while tehologist said they would try Marlin given how well Qwen 3.5 4B handles tools.

**Tags**: `#LLM`, `#small language models`, `#model compression`, `#local inference`, `#benchmark claims`

---

<a id="item-14"></a>
## [Blog Maps 5.4 Million Solar Panels Across American Solar Farms](https://tech.marksblogg.com/american-solar-farms-v3.html) ⭐️ 5.0/10

A technical blog post on marksblogg.com presents a large-scale geospatial dataset and interactive map cataloging roughly 5.4 million individual solar panels installed across utility-scale solar farms in the United States. The project is the third iteration of the author's American solar farms mapping effort and pairs the panel-level dataset with visualization tooling. Panel-level mapping of US solar farms makes it possible to measure installed capacity, land-use intensity, and buildout rates far more precisely than aggregate industry statistics, which is valuable for researchers, grid planners, and energy analysts tracking the renewable transition. It also demonstrates how open aerial and satellite imagery plus computer vision can be turned into public infrastructure-grade datasets. The post focuses on utility-scale solar farms rather than distributed rooftop installations, and it is the third version (v3) of the same cataloging effort, implying earlier iterations were refined and extended. The dataset is presented alongside a web map rather than as a formal academic release, and the discussion around it remained modest, with the Hacker News thread reaching only about 56 points and 15 comments.

hackernews · marklit · Dec 29, 20:13 · [Discussion](https://news.ycombinator.com/item?id=51109261)

**Background**: In recent years, researchers have built deep-learning pipelines — for example HyperionSolarNet — that automatically detect solar panel locations and estimate surface area from aerial imagery, and there is a growing ecosystem of open geospatial datasets distributed via platforms such as AWS, Google Earth Engine, and the Planetary Computer. These tools are now being applied to questions like how much land utility-scale solar occupies and where new capacity is being built.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2201.02107">HyperionSolarNet: Solar Panel Detection from Aerial Images</a></li>
<li><a href="https://github.com/satellite-image-deep-learning/datasets/blob/main/README.md">datasets /README.md at main · satellite-image-deep-learning/ datasets</a></li>

</ul>
</details>

**Discussion**: Commenters were largely anecdotal rather than technical: one Canadian owner shared detailed rooftop economics, reporting a 7.6 kW system generating 7.72 MWh per year, worth about $1,060, installed for $13k with a $5k grant and an interest-free loan, and called it a clear financial win. Others asked whether an equivalent map exists for China and questioned whether solar farms are actually an efficient use of land and whether they harm the underlying soil and vegetation.

**Tags**: `#solar energy`, `#geospatial data`, `#data visualization`, `#renewable energy`, `#remote sensing`

---

<a id="item-15"></a>
## [1,700 Digitized 1990s Rave Mixtapes Land on the Internet Archive](https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-to-the-internet-archive.html) ⭐️ 5.0/10

Over 1,700 digitized rave mixtapes from the 1990s have been uploaded to the Internet Archive as a preservation collection, and the release prompted a reader to build a dedicated streaming radio site at ravetapes.party. Rave mixtapes were ephemeral, locally traded artifacts that rarely survived in official archives, so this collection preserves a grassroots dance-music culture that is otherwise poorly documented, and the community-built streaming site shows how archives become living resources once people can easily listen to them. The tapes are hosted alongside the Internet Archive's broader audio collections, which already offer free download and streaming of everything from live concerts to old-time radio, and the community radio site is an unofficial third-party front-end rather than an Archive feature.

hackernews · cainxinth · Dec 29, 14:34 · [Discussion](https://news.ycombinator.com/item?id=51104263)

**Background**: In the 1990s, DJs and rave promoters distributed sets on cassette tapes, which fans copied and passed along as second- or third-generation dubs, so the recordings spread through informal trading networks rather than record shops. The Internet Archive is a non-profit digital library that hosts audio, video, texts and archived web pages, and its audio section has become a common home for fan-driven preservation projects.

<details><summary>References</summary>
<ul>
<li><a href="https://archive.org/details/audio">Internet Archive: Digital Library of Free & Borrowable Texts ...</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly nostalgic and enthusiastic: one reader built the ravetapes.party radio site after enjoying the tapes, another was delighted to hear the amen break on a random mix, and a former 90s teenager recalled bomber jackets and tape trading; several jokes played on misreading 1,700 as the year 1700s rather than the number of tapes.

**Tags**: `#digital-preservation`, `#internet-archive`, `#rave-culture`, `#music-archives`, `#community-projects`

---