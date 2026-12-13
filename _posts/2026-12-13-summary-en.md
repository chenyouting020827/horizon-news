---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 87 items, 12 important content pieces were selected

---

1. [OpenAI preprint claims abc conjecture proof with ~100k-line Lean formalization](#item-1) ⭐️ 9.0/10
2. [Casey Handmer builds GPU pipeline that found reused images in Alzheimer's papers](#item-2) ⭐️ 8.0/10
3. [MediaTek mt_wifi AP driver flaws allow WPA2/WPA3 bypass and pre-auth DoS](#item-3) ⭐️ 8.0/10
4. [TableTop-Beamer overlays projection mapping onto physical board games](#item-4) ⭐️ 7.0/10
5. [ZINC: A CPU That Executes OCaml Bytecode, Built on an FPGA](#item-5) ⭐️ 7.0/10
6. [Home Assistant 2026.12.2 patches critical orjson vulnerabilities](#item-6) ⭐️ 7.0/10
7. [Compile-time memory safety for C and C++ with incremental adoption](#item-7) ⭐️ 6.0/10
8. [Microsoft Edge pushes easier PWA installation via the HTML install element](#item-8) ⭐️ 6.0/10
9. [Ask HN: Favorite Niche Books Draws 415 Comments of Overlooked Reads](#item-9) ⭐️ 6.0/10
10. [S-Transistors Claims 99.86% Wafer Yield for Graphene Superconducting Transistors](#item-10) ⭐️ 5.0/10
11. [Ryanair and Jet2 Disclose Data Breach Affecting 575,000 Passengers](#item-11) ⭐️ 5.0/10
12. [Europe's Push for a Sovereign Rival to Elon Musk's Starlink](#item-12) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [OpenAI preprint claims abc conjecture proof with ~100k-line Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI has posted a preprint dated December 11, 2026 that claims proofs of the abc conjecture together with related results, reportedly including Vojta's conjecture, Schanuel's conjecture and the Extended Riemann Hypothesis, backed by roughly 100,000 lines of Lean formalization. According to commenters, the Lean development splits into about 27,000 lines for the abc result and 70,000 lines for the transcendence material, excluding the shared mathlib library. A proof of the abc conjecture would be a paradigm shift: it immediately implies a large family of famous Diophantine results, and proving the Extended Riemann Hypothesis outright would be even more consequential for number theory and cryptography-adjacent mathematics. The fact that the claims arrive with a machine-checkable Lean development also signals a shift in how AI labs are presenting mathematical breakthroughs — though these are unrefereed preprints that still require expert scrutiny. The paper reportedly highlights a connection between number theory and the "Euclidean geometry of tensors" as its central technical insight, and it explicitly notes that on December 7, 2026 Levent Alpöge announced he and a colleague had used Claude to obtain results on several of the same problems (families 383 and 384) by sharing Lean problem statements. A Lean proof only guarantees that the formal statements follow from the axioms and any admitted hypotheses, so the key open question is whether the formalized statements faithfully capture the classical conjectures and whether any axioms or `sorry`s remain.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, proposed independently by Joseph Oesterlé and David Masser in 1985, concerns coprime positive integers a, b, c with a + b = c and states roughly that the product of the distinct prime factors of abc cannot often be much smaller than c; Dorian Goldfeld called it "the most important unsolved problem in Diophantine analysis," and many famous theorems and conjectures follow from it. The Extended Riemann Hypothesis generalizes the classical Riemann Hypothesis from the Riemann zeta function to the Dedekind zeta functions of algebraic number fields. Lean is an interactive proof assistant in which a small trusted kernel checks every inference, so a completed Lean development provides far stronger assurance than a hand-written proof read by referees — provided the statement being formalized is the one people actually care about.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (roughly 538 points and ~500 comments) is fascinated but skeptical: one highly visible comment traces a common thread of "Euclidean geometry of tensors" running through a string of recent claimed breakthroughs, including the matrix multiplication exponent, integer multiplication, finite Fourier transforms, VP ≠ VNP and the Erdős–Rado sunflower conjecture. Others note that this drop appears to contain a second, presumably independent proof of the (Extended) Riemann Hypothesis arriving only about three weeks after Alpöge's, and several commenters press on why Alpöge pre-announced a solution without releasing it — a move some call sloppy and likely to spur competing labs to rush results out first.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Riemann-hypothesis`, `#Lean-proof-assistant`, `#formal-verification`

---

<a id="item-2"></a>
## [Casey Handmer builds GPU pipeline that found reused images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer describes building an automated, GPU-accelerated pipeline that compares every image region in a researcher's publications against every other image region in that same corpus, in order to flag figures that appear to have been improperly reused across papers. The tool allows for cropping, rescaling, rotation, mirroring, recoloring and contrast inversion, and Handmer reports finding re-used images in Alzheimer's research papers. The work turns all-vs-all image matching from a manual, per-paper chore into a cheap automated scan, which could make systematic integrity auditing of the literature practical at a scale never before possible. Because image duplication is one of the classic signatures of fabricated or recycled data, wider adoption could affect thousands of researchers and directly bears on the reproducibility crisis in biomedical science. The pipeline is scoped to a single researcher's corpus rather than the whole literature, and Handmer notes practical obstacles such as retracted papers losing their figure files and many NIH author manuscripts never having deposited them at all. Detection is based on matching the same pixel patterns under geometric and photometric transformations, which means it can surface suspicious similarity but not by itself prove misconduct.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Research-integrity sleuths have long looked for duplicated Western blots, microscopy panels and flow-cytometry plots, since reusing the same image to represent different experiments is a common way fabricated results enter the literature. Commercial tools such as ImageTwin and academic benchmarks now automate figure extraction and reuse detection, typically matching figures against a database or within a manuscript rather than exhaustively across one author's entire output. GPUs make exhaustive pairwise comparison tractable because the matching step is massively parallel, the same property that has driven GPU-accelerated forensics in other domains.

<details><summary>References</summary>
<ul>
<li><a href="https://imagetwin.ai/posts/figure-reuse-detection/">Figure Reuse Detection - Imagetwin</a></li>
<li><a href="https://ijafrc.org/multimodal-ai-for-detecting-reuse-across-text-figures-and-tables/">Multimodal AI for Detecting Text, Figure , and Table Reuse</a></li>
<li><a href="https://arxiv.org/html/2511.04683">AI-Powered Citation Auditing: A Zero-Assumption Protocol for ...</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion (471 points, 216 comments) was unusually substantive: a self-identified Alzheimer's researcher with an h-index of 35 pushed back on the popular narrative that a handful of fraudulent papers drove the field down a dead-end amyloid path, arguing that amyloid's role is among the most replicated findings in medicine. Others predicted that AI-driven auditing will eventually expose every low-integrity researcher, debated extending the method to all-vs-all comparison across the entire literature regardless of authorship, and criticized the post for apparently being AI-written and hard to read.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers-research`, `#ai-for-science`, `#reproducibility`

---

<a id="item-3"></a>
## [MediaTek mt_wifi AP driver flaws allow WPA2/WPA3 bypass and pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany published a disclosure on the oss-security mailing list describing a cluster of vulnerabilities in MediaTek's proprietary mt_wifi access-point driver, including WPA2/WPA3 authentication bypass, recovery of SAE (WPA3) key material, and a pre-auth denial-of-service condition. The findings were demonstrated over the air against a GL.iNet GL-MT6000 (Flint 2) router, and the author published a detailed technical write-up titled "SAEnguine". MediaTek SoCs power a very large share of consumer routers and access points worldwide, including many popular OpenWrt-compatible devices, so a flaw in the stock driver ships in the default firmware of gear from GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and others. Because the vulnerable driver runs authentication inside the kernel, a bypass can let an attacker join a protected network without the passphrase, undermining the WPA2/WPA3 protection that users assume secures their Wi-Fi. The bypass abuses a WPS-related code path that skips more than just the intended check: it also skips copying the two MAC addresses into the handshake state, and in the WPA3 case the master key is only written at the end of a genuine SAE exchange the attacker never performs. Note that the driver is proprietary closed-source software (not part of the open-source mt76 driver stack), and the public test coverage appears limited to a single router model, so the full scope across firmware versions and chipsets is not yet established.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are the Wi-Fi Alliance security certifications used to protect wireless traffic; WPA2-Personal derives keys from a pre-shared passphrase via the four-way handshake, while WPA3 introduces SAE (Simultaneous Authentication of Equals), a password-authenticated key exchange designed to resist offline dictionary attacks. WPS (Wi-Fi Protected Setup) is an older convenience feature that lets devices join a network with a PIN or push button, and it has a long history of vulnerabilities that remain exploitable even when the feature is turned off in the admin UI. In most routers the Wi-Fi authentication and key-derivation logic lives in the vendor's driver — here MediaTek's mt_wifi — rather than in the open-source hostapd stack, which means fixes must come from the chipset vendor and then propagate through each router maker's firmware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_ wifi AP driver ...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi-Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**Discussion**: Commenters treated the disclosure as serious, noting that MediaTek is close to the default supplier of AP/Router silicon worldwide and that OpenWrt relies heavily on its SoCs. Several readers added context: one recalled an older WPS authentication bypass that still worked on routers where WPS was configured as disabled, another reported unrelated exposure on the same GL.iNet MT-6000 model (SSH bound to all interfaces with password auth enabled), and others pointed to a comparable Broadcom Wi-Fi stack flaw that received no CVE because Broadcom considered one unnecessary.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability-disclosure`, `#routers`

---

<a id="item-4"></a>
## [TableTop-Beamer overlays projection mapping onto physical board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

A GitHub project called TableTop-Beamer, published by developer McFredward, uses a projector and a camera aimed at a table to add atmospheric projection mapping on top of physical tabletop board games. The repository drew a Hacker News discussion where commenters compared it to prior art such as Dynamicland/Realtalk and Tilt Five and debated alternatives like flat-screen tables. It shows that augmented tabletop play, once the domain of research labs and dedicated AR hardware, can now be assembled by hobbyists from commodity projectors and cameras. If such tools mature, they could lower the barrier for newcomers learning complex games and open a new niche for DIY hardware and HCI experimentation. The approach is essentially a projector-camera system: the camera observes the physical table and board state, and the projector draws light onto it, which means accurate calibration between the two devices and stable lighting are essential. Because it is a DIY project rather than a product, it assumes a fixed overhead mounting and a computer driving the display.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is the technique of projecting images onto real, non-flat surfaces so the light lines up with the physical object, typically requiring a camera or sensors for calibration and tracking. Dynamicland's Realtalk, a research space in Oakland, uses cameras, projectors and ordinary paper to turn a room into a programmable environment, while Tilt Five pursued a different route: AR glasses that render holograms over a retroreflective game board. Tabletop flat-screen tables have also been tried repeatedly over the years without becoming mainstream.

<details><summary>References</summary>
<ul>
<li><a href="https://dynamicland.org/2024/FAQ/">Dynamicland FAQ</a></li>
<li><a href="https://www.tiltfive.com/">Tilt Five | AR Made To Crowd Around</a></li>
<li><a href="https://github.com/McFredward">McFredward has 19 repositories available. Follow their code on GitHub .</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about the craft but split on direction: one argued such spectacle erodes "theatre of the mind" and piles hours of asset-building prep onto game masters, pushing casual players away from the role, while another said they would love exactly this kind of overlay to guide them through a first learning round. Others compared it to Dynamicland/Realtalk and Tilt Five, suggested adding LIDAR for an interactive exhibit, and asked why a large flat-screen TV table would not be simpler and cheaper.

**Tags**: `#projection-mapping`, `#board-games`, `#DIY-hardware`, `#computer-vision`, `#HCI`

---

<a id="item-5"></a>
## [ZINC: A CPU That Executes OCaml Bytecode, Built on an FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

Mark Elvers built ZINC, a CPU whose instruction set is OCaml bytecode, written in the OCaml-based Hardcaml HDL and running on a Digilent Nexys A7-100T FPGA; it boots the unmodified OCaml 5.5.2 toplevel with code and heap held in the board's DDR2 memory. The design was completed in about twelve days, uses 32-bit values (31-bit tagged integers, pointers as byte addresses), and validates itself with a lockstep checker that compares every step against the ocamlrund debug trace. It is an unusually clean demonstration of hardware/software co-design: instead of emulating a conventional ISA, the silicon-level machine directly implements a high-level language's abstract machine, which makes it a plausible building block for a language-level root of trust. It also shows how accessible FPGA CPU design has become, since an OCaml library (Hardcaml) was enough to go from idea to a working toplevel in under two weeks. The core passes 142 of 215 tests from OCaml's own test suite, and for fib 30 it runs roughly 40–60 times slower than ocamlrun on a Xeon (1.94 s versus a few tens of milliseconds), so it is a correctness-first proof of concept rather than a performance play. It also only implements the 32-bit value representation, mirroring 32-bit OCaml rather than the 64-bit default of current native builds.

hackernews · UncleOxidant · Dec 12, 21:13 · [Discussion](https://news.ycombinator.com/item?id=50869674)

**Background**: ZINC ("ZINC Is Not Caml") is the abstract machine invented for the original Caml and later used as the bytecode target of Caml Light; ocamlrun, the bytecode interpreter shipped with OCaml today, still implements a descendant of it. Hardcaml is an OCaml library for describing digital circuits, so writing a CPU in it means the hardware itself is generated by OCaml code. An FPGA is a reconfigurable chip whose logic can be defined in software, which makes it the usual playground for hobbyist and research CPU designs — and the reason a bytecode-level processor can be tried out on a sub-$500 board.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://github.com/mtelvers/zinc-fpga">GitHub - mtelvers/zinc-fpga: An OCaml bytecode (ZINC) CPU in ...</a></li>
<li><a href="https://csrc.nist.gov/Projects/Hardware-Roots-of-Trust">Roots of Trust | CSRC</a></li>

</ul>
</details>

**Discussion**: Commenters connected the project to bootstrapping and trust: one described using a minimal Haskell or OCaml-via-ZINC implementation as a GCC bootstrap that could in principle replace GNU's Scheme-based chain, and said it would be exciting for that process to start at the hardware level so it becomes a true root of trust. Another reported having implemented the Warren Abstract Machine for Prolog on an FPGA about a decade ago, generating WAM instructions with GNU Prolog, while others recalled the .NET IL bytecode and the JavaStation as earlier versions of the same idea.

**Tags**: `#FPGA`, `#OCaml`, `#bytecode`, `#hardware-design`, `#bootstrapping`

---

<a id="item-6"></a>
## [Home Assistant 2026.12.2 patches critical orjson vulnerabilities](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant released version 2026.12.2 on December 11, 2026 as a critical security update, replacing the vulnerable orjson library after Trail of Bits and OpenAI independently disclosed unpatched flaws on December 10. The patch also restores Nabu Casa remote access functionality that had been affected by the issue. orjson is widely used across the Python ecosystem for high-performance JSON handling, so the vulnerabilities potentially affect far more than Home Assistant users, especially any service that parses untrusted JSON. Because Home Assistant is often exposed to the internet through remote-access features, a patch advisory here has unusually direct real-world consequences for home automation deployments. According to Trail of Bits, the flaws allow arbitrary code execution when serializing untrusted data and let attackers alter what an application reads when parsing untrusted JSON, with both Trail of Bits and OpenAI demonstrating code execution in tests. Home Assistant users on HAOS, Docker or Core should verify their version and confirm the replacement JSON library loads correctly after upgrading.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: Home Assistant is an open-source home automation platform that emphasizes local control and privacy, and it relies on the third-party Python library orjson to serialize and parse JSON quickly. orjson is a Rust-backed drop-in replacement for Python's standard json module, which is why a flaw in it propagates to every downstream application. Trail of Bits is a well-known security research firm, and its disclosure, along with OpenAI's independent findings, prompted Home Assistant to ship an out-of-band patch rather than wait for the library's own fix.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised Home Assistant's upgrade experience, with one calling it perhaps the easiest software to upgrade thanks to one-click backups and linked release notes, while another noted being largely protected by only exposing the instance over WireGuard. The most pointed thread questioned whether Home Assistant's monolithic "million things in a trenchcoat" architecture still makes sense, with one user suggesting that AI-assisted tooling now makes assembling your own modules more feasible — though they conceded inertia will keep most people on the platform.

**Tags**: `#security`, `#home-assistant`, `#vulnerability`, `#orjson`, `#open-source`

---

<a id="item-7"></a>
## [Compile-time memory safety for C and C++ with incremental adoption](https://safe-c-project.github.io/) ⭐️ 6.0/10

A project hosted at safe-c-project.github.io is proposing compile-time memory-safety checking for C and C++, with a design that allows checked new code to be adopted incrementally alongside legacy unsafe code. If it works in practice, it could let large existing C/C++ codebases gain stronger memory-safety guarantees without a full rewrite to Rust or another language, which matters because memory-safety bugs remain a major source of security vulnerabilities. The key technical promise is coexistence between checked and unchecked code, which is essential for incremental migration, but the item provides no implementation details, version, performance data, or evidence of maturity, so the claims remain unverified.

hackernews · rurban · Dec 13, 05:21 · [Discussion](https://news.ycombinator.com/item?id=50873078)

**Background**: Memory safety refers to preventing classes of bugs such as buffer overflows, use-after-free, and invalid pointer dereferences that can corrupt data or enable exploits. C and C++ traditionally leave these checks largely to programmer discipline, static analysis, and runtime tools rather than enforcing them in the language. Rust popularized compile-time enforcement through ownership and borrowing rules, which catch many such errors before the program runs. The safe-c-project appears to explore similar compile-time checking for C/C++ while allowing legacy unsafe code to remain in the same codebase.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Memory_safety">Memory safety - Wikipedia</a></li>
<li><a href="https://verdagon.dev/blog/valen-group-borrowing">Valen's Memory Safety : A New Kind of Borrow Checking</a></li>

</ul>
</details>

**Discussion**: Commenters found the incremental mixing of unsafe legacy code with checked new code compelling, with one noting that maintaining C++/Rust bindings and two toolchains is a non-starter for many projects. Skepticism centered on whether LLM-assisted porting to Rust makes the effort moot and on the project's apparent LLM-generated origins and maturity.

**Tags**: `#memory safety`, `#C++`, `#C`, `#compile-time checking`, `#Rust`

---

<a id="item-8"></a>
## [Microsoft Edge pushes easier PWA installation via the HTML install element](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

A Microsoft Edge developer blog post published on December 10, 2026 argues for making Progressive Web Apps easier to discover and install, centering on the new declarative HTML <install> element that lets a page render a browser-controlled install button for a PWA. The post frames this as part of a broader effort to make the web a better place to find and install apps, rather than relying on hidden browser menus or custom JavaScript prompts. PWA installation has long been fragmented: users had to find an install icon in the address bar or a site had to build its own prompt around the beforeinstallprompt event. A standardized, browser-rendered install button could make web apps behave more like native apps to install, which matters for developers who want app-store-free distribution and for users on platforms where native apps are restricted. The element still depends on the existing PWA installability criteria — a valid web app manifest, a registered service worker, and HTTPS — and installation is always completed through browser-controlled consent UI, so sites cannot silently install anything. It has been shipping as an origin trial (the demo page's trial token expired on 2026-10-05), and browser support is contested: WebKit has filed a negative standards position on the proposal.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: A Progressive Web App is a website that meets certain browser requirements so it can be installed and run in its own window like a native app; the key ingredients are a JSON web app manifest describing the app's name and icons, a service worker enabling offline behaviour, and HTTPS. Historically, browsers decided when to show an install affordance, and developers could only trigger a prompt through the JavaScript beforeinstallprompt event. The new HTML <install> element (part of the Web Install API, alongside navigator.install()) replaces that with a single declarative tag that asks the browser to render its own trusted install button.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/install">HTML install element - HTML | MDN - MDN Web Docs</a></li>
<li><a href="https://developer.chrome.com/blog/install-element-ot">Install web apps with the new HTML install element</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were split: one developer said they were "torn" — excited as a PWA author but worried that letting the site decide when to prompt is "a great way to scam people." Others noted that the open-source demo linked from the post no longer implements the feature (its HTML still carries an expired origin-trial comment) and pointed readers to caniuse and WebKit's negative standards position, while several commenters drifted into tangents about private web apps on GrapheneOS and note-taking apps.

**Tags**: `#PWA`, `#web apps`, `#Microsoft Edge`, `#HTML install element`, `#web platform`

---

<a id="item-9"></a>
## [Ask HN: Favorite Niche Books Draws 415 Comments of Overlooked Reads](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

A Hacker News "Ask HN" thread asking users to share their favorite niche books reached 352 points and 415 comments, with the original poster defining the criteria as books that are "overlooked and extremely interesting" across learning, fiction, and philosophy. Commenters contributed a wide spread of titles, from Harold McGee's "On Food and Cooking" to Humberto Maturana and Francisco Varela's "The Tree of Knowledge" and Christopher Alexander's "A Pattern Language". The thread works as a community-curated reading list that crosses disciplinary boundaries, surfacing specialist texts that general recommendation algorithms and bestseller lists rarely produce. For engineers and researchers, several picks — such as the Oxford Handbook series for rapidly surveying academic consensus on a topic — are directly useful for self-directed learning outside one's primary field. The discussion is a general book-recommendation thread rather than a technical or product announcement, so its value lies in the curated list and personal anecdotes rather than any novelty or breakthrough. Recommendations span cooking science, biological accounts of cognition, urban design and architecture, academic handbook series, and classic fiction such as Knut Hamsun's "Pan" and Asimov's chemistry history.

hackernews · Rocka24 · Dec 12, 14:19

**Background**: "Ask HN" is a recurring format on Hacker News, the technology and startup forum run by Y Combinator, in which users pose open-ended questions and the community answers in threaded comments. Threads like this one are scored by points and comment volume, and are valued less for news value than for the collective expertise of the commenters. The books named span very different genres: "On Food and Cooking" is a widely cited reference on the science behind kitchen techniques, "The Tree of Knowledge" develops a biological theory of cognition and language, and "A Pattern Language" is a 1970s design classic that influenced both architecture and software design patterns.

**Discussion**: Commenters responded with enthusiastic, personal recommendations rather than debate, often explaining how a single book redirected their career or reading life. A chef described how "On Food and Cooking" helped him understand protein denaturation and fix flat soufflés, another user praised the Oxford Handbook series as a fast route to current academic understanding of a topic, and others credited "The Tree of Knowledge" with opening a path to hundreds of related books over 15 years.

**Tags**: `#books`, `#reading-recommendations`, `#hacker-news`, `#knowledge-sharing`, `#lifelong-learning`

---

<a id="item-10"></a>
## [S-Transistors Claims 99.86% Wafer Yield for Graphene Superconducting Transistors](https://quantumcomputingreport.com/s-transistors-reports-99-86-pilot-line-wafer-yield-for-graphene-based-superconducting-transistors/) ⭐️ 5.0/10

S-Transistors reported a 99.86% wafer yield on a pilot line producing graphene-based superconducting transistors with 150nm geometries. The figure refers to the share of functional devices across a pilot-line wafer rather than a high-volume production run. Yield is the single biggest lever on cost per working device in semiconductor manufacturing, so demonstrating high yield early is a prerequisite for any new materials technology to leave the lab. If graphene superconducting devices can be fabricated reliably at wafer scale, they could feed into superconducting integrated circuits and quantum-computing hardware, though the 150nm node and pilot-line status keep the practical impact modest for now. The reported 99.86% figure applies to a pilot line at a relatively mature 150nm geometry, which is far looser than the nodes used in leading-edge logic and therefore makes high yield considerably easier to achieve. The announcement concerns device fabrication yield alone, with no public data yet on uniformity of critical parameters such as gate controllability, superconducting critical current, or reproducibility across lots.

hackernews · gmays · Dec 13, 01:03 · [Discussion](https://news.ycombinator.com/item?id=50871717)

**Background**: Graphene is a single atomic layer of carbon whose charge carriers behave unusually, giving it very high carrier mobility and making graphene field-effect transistors (GFETs) an active research topic. In a graphene Josephson field-effect transistor (JoFET), a graphene channel sits between superconducting contacts so that a gate voltage can switch a zero-resistance supercurrent on and off, a building block proposed for superconducting integrated circuits and scalable quantum-computing control electronics. In semiconductor manufacturing, yield is the proportion of fabricated chips or devices that meet specification; since a wafer costs roughly the same regardless of how many devices work, yield directly sets the cost of each good device.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Yield_(metric)">Yield (metric) - Wikipedia</a></li>
<li><a href="https://ieeexplore.ieee.org/document/11409831">Wafer-scale graphene Josephson field-effect transistors and ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9229232/">Superconducting- and Graphene-Based Devices - PMC</a></li>

</ul>
</details>

**Discussion**: The brief discussion was skeptical rather than technical: one commenter argued that 150nm is the graphene equivalent of "the stone and chisel," so high yield should be expected rather than celebrated, while another asked whether graphene or quantum computing is the bigger grift.

**Tags**: `#graphene`, `#semiconductors`, `#superconducting transistors`, `#manufacturing yield`, `#hardware`

---

<a id="item-11"></a>
## [Ryanair and Jet2 Disclose Data Breach Affecting 575,000 Passengers](https://www.bbc.co.uk/news/articles/cwgkl47djn35o?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

Ryanair and Jet2 both disclosed data breaches that together exposed the personal data of roughly 575,000 passengers, with Ryanair reporting about 500,000 affected passengers and Jet2 reporting 75,000 customers whose "limited personal data" was impacted. The incident affects more than half a million travellers across two major European low-cost airlines, underscoring how consistently the aviation sector — which holds passports, contact details and payment data — is targeted and how a single breach can ripple across booking and travel-partner ecosystems. Both carriers characterised the exposure as limited, and neither disclosed the root cause, the attack vector, or whether credentials, passport numbers or payment data were among the records taken; no technical remediation timeline or regulatory notification details were provided in the initial disclosure.

rss · BBC Business · Dec 12, 11:14

**Background**: A data breach is an incident in which unauthorised parties gain access to stored personal information, typically through phishing, compromised credentials, vulnerable third-party systems or insider misuse. Airlines are attractive targets because their reservation and loyalty systems aggregate identity documents, contact details and payment records for millions of customers, and because they often share that data with partners such as booking platforms and ground handlers. Under regulations like the GDPR, companies in the EU are generally required to notify regulators and affected individuals within 72 hours of becoming aware of a breach likely to pose a risk to their rights.

**Tags**: `#data-breach`, `#cybersecurity`, `#privacy`, `#aviation`, `#security-incident`

---

<a id="item-12"></a>
## [Europe's Push for a Sovereign Rival to Elon Musk's Starlink](https://www.theguardian.com/business/2026/dec/13/can-europe-create-satellite-rival-to-elon-musk-starlink) ⭐️ 5.0/10

The Guardian reports that Europe is taking its first concrete steps toward a sovereign alternative to Starlink, pointing to Vodafone's first-ever satellite video call made with a standard smartphone and the European Commission's May proposal to ringfence part of the direct-to-device spectrum band for European operators. The article stresses that these are early moves and that Brussels still faces substantial technical, financial and political obstacles. Spectrum is a scarce, internationally coordinated resource, so an EU decision to reserve direct-to-device frequencies for European players could shape which companies can offer satellite-to-phone service across the bloc and reduce reliance on SpaceX's Starlink and other US operators. It matters for telecom carriers, satellite startups and governments weighing how much of their critical communications infrastructure they are comfortable outsourcing to a foreign private company. Vodafone's demonstration was made from a remote spot in the Welsh mountains where no terrestrial signal was available, using ordinary 4G/5G handsets connected to satellites rather than specialized hardware. However, the excerpt gives no figures on constellation size, orbital architecture, launch costs or timelines, and the EU proposal is only a proposal at this stage.

rss · The Guardian World · Dec 13, 06:00

**Background**: Direct-to-device (D2D) satellite connectivity lets everyday smartphones link to satellites in low Earth orbit when no cell tower is in range, extending coverage into remote areas, at sea or during disasters. Because the link budget is so tight — a handset's antenna is tiny compared with a satellite hundreds of kilometres away — operators rely on large satellite arrays, beamforming and careful Doppler correction. Starlink, built by SpaceX, has established a dominant position in satellite broadband with thousands of LEO satellites, and rivals such as AST SpaceMobile are pursuing similar space-based cellular networks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vodafone.com/news/newsroom/technology/vodafone-makes-historic-satellite-video-call-from-a-smartphone">Vodafone makes world’s first space video call from an area of ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/AST_SpaceMobile">AST SpaceMobile - Wikipedia</a></li>
<li><a href="https://ieeexplore.ieee.org/abstract/document/11222397">Direct-to-Device Satellite Communications in the European ...</a></li>

</ul>
</details>

**Tags**: `#satellite-internet`, `#eu-policy`, `#telecom`, `#spectrum-allocation`, `#starlink`

---