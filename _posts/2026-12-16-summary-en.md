---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 141 items, 22 important content pieces were selected

---

1. [Anna's Archive appears to shut down after server lockout](#item-1) ⭐️ 8.0/10
2. [iOS camera permission bypass CVE-2026-86990 let apps capture after 'Don't Allow'](#item-2) ⭐️ 8.0/10
3. [Fast.ai essay: AI's rush to answers undercuts decades of problem-finding research](#item-3) ⭐️ 8.0/10
4. [Google to Pay Record $1bn Settlement Over Pushing AI Tools on Schools](#item-4) ⭐️ 8.0/10
5. [US States Sue OpenAI, Anthropic and Google Over 'Ultrahazardous' AI](#item-5) ⭐️ 8.0/10
6. [Own Your Phone Initiative Demands Unconditional Bootloader Unlocking](#item-6) ⭐️ 7.0/10
7. [Google Ships Gemini Live 1 and Gemini Live Duplex 1 Voice Models](#item-7) ⭐️ 7.0/10
8. [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](#item-8) ⭐️ 7.0/10
9. [Xorg-Server 26.1.0 Released, Breaking Old NVIDIA Driver Compatibility](#item-9) ⭐️ 7.0/10
10. [Further AI-generated theorems follow the Alpöge–Anon–Claude 41 Lean statements](#item-10) ⭐️ 7.0/10
11. [Opensky: Open-source clone of OpenAI's Skydive in two days](#item-11) ⭐️ 7.0/10
12. [Developer Traces iOS 'System Data' Bloat to Hidden, Undeletable Caches](#item-12) ⭐️ 7.0/10
13. [Google Unveils Gemini Titanium, a Gated Frontier Model for Cyber Defense](#item-13) ⭐️ 7.0/10
14. [Allstate Discloses Near-Continuous AI-Driven Attacks on Its Systems](#item-14) ⭐️ 7.0/10
15. [US AI Datacenters' Planned Gas Plants Could Rival Germany's Emissions](#item-15) ⭐️ 7.0/10
16. [New Zealand Issues First Cyber-Threat Advisory, Urges Citizens to Stockpile Essentials](#item-16) ⭐️ 7.0/10
17. [Micron and Apple to Build First US-Made LPDDR5X Memory for Modems](#item-17) ⭐️ 6.0/10
18. [First Chromosome-Level Genomes of 'Penis Worms' Reveal 500m-Year Ancestral Blueprint](#item-18) ⭐️ 6.0/10
19. [Europe's Datacentre Boom Sparks Backlash Over Environmental Costs](#item-19) ⭐️ 6.0/10
20. [Meta's Muse Ember 1.1 Draws Hacker News Attention for Cost-Efficient Small-Model Performance](#item-20) ⭐️ 5.0/10
21. [Seeking Alpha Analysis: Anthropic's Growth Is Now a Survival Imperative](#item-21) ⭐️ 5.0/10
22. [Australia cyber-attacks hit 30+ organisations as government urges normal shopping](#item-22) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Anna's Archive appears to shut down after server lockout](https://annas-archive.gl/) ⭐️ 8.0/10

Anna's Archive, the shadow library search engine launched in 2022, posted a notice saying its team has been locked out of its servers in what appears to be an enforcement action, making continued operation impossible and "likely the end" of the project. The message stressed that the volunteer team is fine, but without server access or the data itself, operations cannot continue. Anna's Archive had become the de facto central index for millions of pirated books, academic papers, comics and magazines, so its disappearance removes a key entry point for researchers, students and readers who lack institutional access. The event also highlights how fragile community-run digital preservation is when the underlying data lives on centralized infrastructure that can be seized or cut off. The site's notice says the lockout is "due to what appears to be an enforcement action" and that no data or server access remains, leaving mirrors and existing torrent swarms as the only survival path for the collection. Commenters noted that even before the shutdown, torrent seeding participation was thin, partly because Anna's Archive's torrent categorization lumped undesirable material in with everything else.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Background**: Anna's Archive was an open-source search engine for shadow libraries, launched by a pseudonymous operator called Anna shortly after law enforcement efforts shut down Z-Library in 2022. It indexed records from Z-Library, Sci-Hub and Library Genesis and linked users to third-party sources rather than hosting the files itself, while also publishing statistics on humanity's progress toward making all books digitally available. Such shadow libraries rely heavily on BitTorrent, where a file stays downloadable only as long as enough "seeders" — peers holding a complete copy — keep sharing it within the swarm.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>
<li><a href="https://flixed.io/what-are-seeders-leechers-peers">What Are Seeders , Leechers and Peers in Torrenting?</a></li>

</ul>
</details>

**Discussion**: Commenters expressed sadness and framed the loss around David Graeber's argument that informal, sometimes illegal systems inevitably emerge when official institutions under-serve or exclude ordinary people. Several criticized Anna's Archive's own design choices, especially coarse torrent categorization that discouraged would-be seeders, while one user described spending roughly €11,000 on a used Dell server with 18×22TB drives plus about €100 a month in electricity to mirror Sci-Hub, Z-Library and LibGen content. Others pointed readers toward alternatives such as Z-Library, LibGen, open-slum.org and WeLib, and warned that remaining copies still need people willing to host them.

**Tags**: `#digital preservation`, `#shadow libraries`, `#open access`, `#copyright`, `#data archival`

---

<a id="item-2"></a>
## [iOS camera permission bypass CVE-2026-86990 let apps capture after 'Don't Allow'](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A detailed writeup was published for CVE-2026-86990, an Apple platform flaw that allowed a malicious app to capture camera data even after the user explicitly tapped "Don't Allow" on the camera permission prompt. Apple fixed the issue on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The camera permission prompt is one of the most visible trust boundaries on Apple devices, so a bypass undermines the assumption that a denial actually blocks sensor access. Because the fix spans iOS, iPadOS, macOS and visionOS, the bug lived in shared code, meaning the exposure was not limited to phones. Apple's advisory describes the issue only as "a malicious app may access the camera without user permission," and detection guidance focuses on apps invoking camera capture APIs without authorization on OS builds prior to the patched versions. The writeup's slug references "cmcapture," indicating the bypass sat in the capture path itself rather than in the permission UI, and the patch had to be backported across five separate OS version branches.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**Background**: On iOS and other Apple systems, apps must ask for camera access through a system-generated prompt backed by the AVCaptureDevice/AVFoundation APIs, and the operating system — not the app — is supposed to enforce the answer. To make this visible, iOS displays an orange dot for microphone use and a green dot when the camera is active, which users and reviewers treat as an audit trail of sensor access. CVE-2026-86990 matters because it shows that this software-enforced model can fail, which is why attention shifted to hardware-backed indicators available only on the newest devices.

<details><summary>References</summary>
<ul>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://www.tomsguide.com/phones/iphones/that-mysterious-black-dot-on-your-iphone-screen-is-actually-protecting-your-privacy-heres-how">Your iPhone secretly tracks apps spying on you — here's how</a></li>

</ul>
</details>

**Discussion**: An ex-Apple FaceTime engineer said the privilege needed to display the green dot was controlled by the very process using the camera, so a process with sufficient access could use the camera regardless of the indicator. Commenters were surprised that hardware-enforced indicators apparently ship only on the newest hardware, and others pointed to apps that inferred their location without any location permission as evidence that denial is not a hard boundary. Several also complained that the list of fixed OS versions should have been placed more prominently in the article.

**Tags**: `#security`, `#iOS`, `#privacy`, `#vulnerability-disclosure`, `#Apple`

---

<a id="item-3"></a>
## [Fast.ai essay: AI's rush to answers undercuts decades of problem-finding research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 8.0/10

A fast.ai post published on December 9, 2026 argues that AI systems' tendency to jump quickly toward solutions conflicts with decades of research showing that effective problem solving depends on prolonged exploration and on "problem finding" — deciding what the problem actually is before solving it. The essay drew about 150 Hacker News comments debating automation versus collaboration and the proper division of labor between humans and AI. The piece challenges the assumption that faster answer generation is automatically better, and it matters for anyone deploying AI in creative, research, or educational work where framing the problem is the bulk of the value. It also sharpens the debate between fully automating tasks and using AI as a partner that supports human exploration. The essay anchors its argument in a study in which students were given one hour to sketch using a choice of 27 objects: about half quickly picked objects and began drawing, while the other half spent far longer exploring arrangements, swapping objects and materials, erasing, and starting over — some using up to 50 minutes on exploration alone. Commenters noted that the headline can be read backwards, since the essay's real claim is that current AI ignores this research rather than that AI refutes it.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**Background**: Problem finding is a concept from cognitive psychology: Jacob Getzels and Mihaly Csikszentmihalyi showed in the 1970s that expert artists and scientists are better at discovering and shaping problems, not just at solving them, yet research has overwhelmingly focused on problem solving instead. The tradeoff between exploring many options and exploiting the most promising one is also a foundational idea in decision theory and AI, formalized as the exploration-exploitation dilemma used in bandit algorithms and search. Closely related is the distinction between automation, where the human delegates a task and supervises, and augmentation, where human and machine split the work differently.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0364021379800300">Problem finding: A theoretical note - ScienceDirect</a></li>
<li><a href="https://dictionary.apa.org/problem-finding">problem finding – APA Dictionary of Psychology</a></li>
<li><a href="https://en.wikipedia.org/wiki/Exploration–exploitation_dilemma">Exploration – exploitation dilemma - Wikipedia</a></li>
<li><a href="https://inquiringlines.com/notes/raisch-and-krakowski-argue-automation-and-augmentation-are-contradictory-and-int/">Are automation and augmentation really a simple trade-off?</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the underlying research but pushed back on the framing: one argued the title is backwards, since the essay actually shows AI neglects problem-finding research rather than eroding it. Others said AI remains a powerful tool if the human retains responsibility for identifying the right problem, and one drew an analogy to autonomous driving, contrasting Tesla's automation-first FSD supervision model with Rivian's more collaborative point-to-point approach.

**Tags**: `#AI`, `#problem-solving`, `#human-AI collaboration`, `#education`, `#automation`

---

<a id="item-4"></a>
## [Google to Pay Record $1bn Settlement Over Pushing AI Tools on Schools](https://www.bbc.co.uk/news/articles/cr782p8756ggo?at_medium=RSS&at_campaign=rss) ⭐️ 8.0/10

Google has agreed to a record $1 billion settlement over allegations that it pushed its AI tools on children and schools, and it has also reversed its November policy so that schools can keep using Google Search even if they disable AI features. The record penalty signals that regulators and courts are willing to treat the aggressive bundling and marketing of AI products in education as a serious consumer-protection and child-privacy issue, which could reshape how edtech vendors design consent flows and product defaults for minors. Under the reversed policy, schools that turn off Gemini will no longer lose access to Google Search, a concession that follows an outcry from schools, parents and even Google employees after the original November announcement. The settlement amount itself is a record in this category, though the reporting does not yet detail which regulator or court oversaw it.

rss · BBC Business · Dec 16, 21:15

**Background**: Schools increasingly rely on tools like Google Workspace for Education, Google Classroom and Gemini for Education for lesson planning and study assistance, meaning student data flows through AI systems that must comply with laws such as FERPA and COPPA in the United States. In November, Google announced an option letting schools disable Gemini but said districts that did so would lose access to its search engine, which many saw as a coercive choice between privacy and core infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cr782p8756ggo">Google to pay record $1bn over 'pushing' AI tools on children and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_Gemini">Google Gemini - Wikipedia</a></li>
<li><a href="https://www.ailawsbystate.com/blog/ai-in-schools-student-privacy-guide-2026">AI in Schools: Student Privacy and AI Laws for K-12 (2026 Guide)</a></li>

</ul>
</details>

**Tags**: `#Google`, `#AI regulation`, `#education technology`, `#child privacy`, `#policy reversal`

---

<a id="item-5"></a>
## [US States Sue OpenAI, Anthropic and Google Over 'Ultrahazardous' AI](https://www.bbc.co.uk/news/articles/c3pw4glkp202o?at_medium=RSS&at_campaign=rss) ⭐️ 8.0/10

A group of US states has filed suit against OpenAI, Anthropic and Google, seeking court-ordered safety requirements and asking that the AI labs be held liable for harms caused by their models. The suits argue that frontier AI should be treated as an "ultrahazardous" activity, a category that triggers liability even without proof of negligence. The case tests whether state attorneys general can impose safety mandates and strict liability on frontier AI developers in the absence of comprehensive federal AI legislation. A ruling against the labs could force costly safety, evaluation and disclosure regimes and reshape risk exposure for the entire model-development industry. The doctrine of strict liability for "ultrahazardous" or abnormally dangerous activities normally applies to things like blasting or hazardous chemicals, where risk cannot be eliminated by reasonable care — a legal template that is novel when applied to software models. The suits also target a wide range of mandated safety practices rather than seeking damages for a single specific incident.

rss · BBC Business · Dec 16, 19:05

**Background**: Under US tort law, strict liability means a party can be held responsible for harm even without fault or intent, but it is reserved for narrowly defined abnormally dangerous activities. AI liability in the US is otherwise governed by a patchwork of state laws — California, Colorado, Texas, New York and Illinois have the most comprehensive frameworks — with no overarching federal statute, which is why state attorneys general are testing these theories in court.

<details><summary>References</summary>
<ul>
<li><a href="https://gulisanolaw.com/strict-liability/">Strict Liability for Ultrahazardous or Abnormally Dangerous Activities</a></li>
<li><a href="https://www.rand.org/content/dam/rand/pubs/research_reports/RRA3000/RRA3084-1/RAND_RRA3084-1.pdf">U.S. Tort Liability for Large-Scale Artificial Intelligence ...</a></li>
<li><a href="https://astraea.law/insights/state-ai-law-patchwork-2025">State AI Laws: 50-State Compliance Map (2026) - astraea.law</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI policy`, `#AI liability`, `#OpenAI`, `#Anthropic`

---

<a id="item-6"></a>
## [Own Your Phone Initiative Demands Unconditional Bootloader Unlocking](https://www.ownyourphone.org/) ⭐️ 7.0/10

The Own Your Phone Initiative launched as a public advocacy campaign asserting that device owners should have equal or greater control over post-sale code execution than manufacturers. Its core demands include unconditional bootloader unlocking and relocking with custom keys on all hardware, plus protection from service-level discrimination when users exercise that control. The campaign pushes back against tightening manufacturer restrictions on custom operating systems and sideloading, framing the issue around two principles: power symmetry and non-discrimination. It lands as state and EU right-to-repair laws expand, giving the open-source, digital-rights, and repair communities a shared policy platform. The text explicitly calls for bootloader unlocking and relocking with custom keys on all hardware without manufacturer permission or warranty loss, and for protection from discrimination by apps and services. Critics note that truly unconditional unlocking shifts risk onto manufacturers if a malicious bootloader bricks hardware, an issue right-to-repair laws generally do not cover.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**Background**: Bootloader unlocking disables the security that enforces secure boot, allowing owners to flash custom ROMs and alternative operating systems such as GrapheneOS. Android technically still supports sideloading and custom operating systems, but bootloader policies, anti-rollback protections, Play Integrity checks, and app-level rules increasingly make that freedom conditional. Right-to-repair legislation in the US and EU has so far focused on parts, tools, and documentation rather than software control.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bootloader_unlocking">Bootloader unlocking - Wikipedia</a></li>
<li><a href="https://www.cloudspress.com/android-freedom-lost-how-google-and-manufacturers-are-locking-devices/">Android Bootloader Locks, Play Integrity and Sideloading Explained</a></li>
<li><a href="https://circuitrywired.com/right-to-repair-by-state-2026">Right to Repair by State in 2026: The Full Map</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly supportive, praising the campaign's framing around power symmetry and non-discrimination and calling it urgently needed as LLMs lower the barrier to building new things. One dissenter, legitster, supported the premise but objected to the word “unconditional,” arguing manufacturers shouldn't bear the loss if a malicious bootloader destroys hardware and that mandating the option with clear disclosure would be better. Others noted a pleasant surprise: the site's analytics link points to a public self-hosted Rybbit dashboard rather than a tracker.

**Tags**: `#digital-rights`, `#mobile`, `#open-source`, `#right-to-repair`, `#bootloader-unlocking`

---

<a id="item-7"></a>
## [Google Ships Gemini Live 1 and Gemini Live Duplex 1 Voice Models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced two production-ready real-time voice models: Gemini Live 1 (available via AI Studio and the Gemini API as gemini-live-1) for upgrading existing voice agents, and Gemini Live Duplex 1 (gemini-live-duplex-1), Google's first full-duplex model that can see, listen, and speak simultaneously. Both are exposed through Google AI Studio and the Live Interactions API over WebRTC and WebSocket, with asynchronous tool calling and Google Search grounding. Full-duplex voice is a key step toward conversational AI agents that can be interrupted, overlap naturally, and react to live screen or camera input, a capability most voice assistants still lack. By shipping it as a production API with async tool calling and Search grounding, Google is positioning Gemini as a platform for real-time agent developers rather than a demo. Gemini Live Duplex 1 is primarily optimized for English and supports more than 2,000 voices, generating low-latency responses with natural overlap, active listening cues, seamless barge-ins, and real-time visual understanding. Duplex 1 is aimed at interactive uses such as pressure-testing a pitch, debating an idea out loud, or sharing a screen for live feedback, while Live 1 is the general-purpose upgrade path for production voice agents.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**Background**: In traditional turn-based voice pipelines, the model waits for the user to finish speaking, transcribes the audio, generates a reply, and then speaks, which produces awkward pauses and makes interruption difficult. Full-duplex models instead process continuous streams of incoming audio and video while speaking at the same time, closer to how humans converse. Models like these are still difficult to build because they must separate their own output from the incoming audio, handle echoes, and coordinate tool calls and search lookups without stalling the conversation.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Discussion**: Commenters reported hands-on testing in AI Studio: one noted that after a couple of minutes the audio lagged behind the on-screen transcript, making it feel odd to respond to text ahead of the audio, while another found the echo problem funny, letting Gemini talk to itself through speakers and a microphone — it recognized the issue but could not isolate its own voice. Others found Gemini Live 1 "seems good" after a quick try and framed the release as Google's "sleeping giant waking up."

**Tags**: `#Google Gemini`, `#voice AI`, `#real-time audio`, `#LLM APIs`, `#AI agents`

---

<a id="item-8"></a>
## [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis published an incident post-mortem confirming that attackers breached its development systems and exfiltrated roughly 8.4 MB of backup data belonging to 26 customer databases. The company disclosed the incident directly on its blog, framing it as a transparency-first account of what happened and what it is changing. Redis is a foundational data store for caching, session state, and real-time workloads across a huge number of production systems, so any compromise of a vendor's development environment raises supply-chain and credential-exposure questions for its customers. The disclosure also sets a reference point for how vendors should communicate security incidents, and the discussion it sparked about limiting how much data a single token can pull points to a gap in current access-control models. The exfiltration was limited in scope — 8.4 MB drawn from backups of 26 customer databases, a volume small enough that some commenters initially assumed the unit was a typo. Notably, the breach occurred in Redis development systems rather than the production customer-facing service, and the company chose full public disclosure via a written post-mortem.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**Background**: Redis is an in-memory key-value data store widely used for caching, session management, message brokering, and real-time analytics, and its commercial arm offers managed and enterprise distributions. In a typical cloud API model, access tokens carry scopes that define which data an application may read or write — as documented by platforms such as Shopify, Autodesk Platform Services, and LoopBack — but these scopes generally govern categories of access rather than the volume of data returned. A security incident post-mortem is a public write-up explaining the root cause, timeline, and remediation of a breach, and how candidly a vendor writes one is often judged as a signal of its security culture.

<details><summary>References</summary>
<ul>
<li><a href="https://shopify.dev/docs/api/usage/access-scopes">Shopify API access scopes</a></li>
<li><a href="https://aps.autodesk.com/blog/scoped-tokens-are-here">Scoped Tokens are Here ! | Autodesk Platform Services</a></li>
<li><a href="https://loopback.io/doc/en/lb3/Controlling-data-access">Controlling data access | LoopBack Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters overwhelmingly praised the clarity and transparency of the write-up, with one explicitly telling HashiCorp (and by extension IBM) to take note. A widely-upvoted comment proposed adding a "quantity" dimension to access-token permissions — alongside read/write and time limits — so a short-lived token issued to fetch a small subset could not download entire histories, limiting the blast radius of an exfiltration. Others noted that 8.4 MB seemed surprisingly small (some initially thought it was a typo) and asked why customers would not simply self-host Redis.

**Tags**: `#security incident`, `#Redis`, `#data breach`, `#access control`, `#vendor transparency`

---

<a id="item-9"></a>
## [Xorg-Server 26.1.0 Released, Breaking Old NVIDIA Driver Compatibility](https://lists.x.org/archives/xorg-announce/2026-December/003775.html) ⭐️ 7.0/10

The X.Org Foundation announced Xorg-Server 26.1.0, a new major release whose version numbering jumps to the 26.x series. The most notable practical consequence reported by users is a break in binary compatibility with older proprietary NVIDIA drivers, including the 470xx and 390xx branches. Users running older NVIDIA GPUs that depend on legacy driver branches (Kepler and earlier) may find their X session no longer works after upgrading, which could push them toward alternative X servers or to staying on older packages. It also sharpens the debate over the future of X11 and the XLibre fork as an alternative development path. The release is part of the 26.1 branch, which commenters note is also being adopted by XQuartz, the macOS X11 implementation, in both a 2.8.7 dot-release and a 2.9.0_beta1. Affected users are advised to consider the XLibre fork, which is described as a configuration-compatible drop-in replacement for xorg-server.

hackernews · marmight · Dec 16, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50925118)

**Background**: Xorg-server is the reference implementation of the X11 display server, the long-standing windowing and graphics layer on most Linux and BSD desktops. XLibre is a community fork of the X.Org Server created in June 2025 that continues development of the codebase while aiming to retain backward compatibility with existing X11 applications and Xorg configurations. NVIDIA's legacy driver branches such as 470xx no longer receive new feature work, and distributions have already been retiring them, so changes in the X server ABI can leave those drivers unable to load.

<details><summary>References</summary>
<ul>
<li><a href="https://wiki.archlinux.org/title/Xlibre">XLibre - ArchWiki</a></li>
<li><a href="https://www.xlibre.net/">XLibre</a></li>
<li><a href="https://discourse.ubuntu.com/t/action-required-ubuntu-to-retire-legacy-nvidia-graphics-drivers-470/77725">Action Required: Ubuntu to retire Legacy NVIDIA Graphics ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly pragmatic: one warned explicitly that Kepler-and-older hardware owners should look at XLibre, while another predicted XLibre will eventually take over though xorg-server still works for most people today. Sentiment was tinged with nostalgia for the XFree86-to-Xorg transition 22 years ago and for X11 theming, alongside praise for long-time maintainer Alan Coopersmith and a wish for better transparency and debug-friendliness in X server logging.

**Tags**: `#xorg`, `#x11`, `#linux-desktop`, `#graphics-drivers`, `#release`

---

<a id="item-10"></a>
## [Further AI-generated theorems follow the Alpöge–Anon–Claude 41 Lean statements](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) ⭐️ 7.0/10

A new follow-up page hosted by Andrew Sutherland at MIT (math.mit.edu/~drew/alpoge-anon-claude/further/) presents further computer-/AI-generated theorems that extend beyond the 41 statements previously announced by Alpöge–Anon–Claude. The page builds directly on the earlier drop, for which independent Lean verification of 15 submitted projects was completed against the 41 statements published on 7 December. The follow-up shows that AI-assisted theorem generation is becoming a continuing pipeline rather than a one-off demo, which sharpens the question of how such claims should be checked and credited. It also fuels the broader debate over whether large language models can produce genuinely novel mathematics and how Lean-based verification fits into the research ecosystem. The original archive, statements_only.tar.gz, contained forty-one Lean files that each state a theorem with the proof omitted, three of them concerning zeta and L-functions, and the verification page confirms the submitted projects were built in a sandbox and their theorems compared against those statements. The claims can be unusually strong: one example, EllipticTorsionPolyBound, bounds the torsion points of an elliptic curve over a number field K by T_4(64^300) · [K:ℚ]^1080, a number whose tower-of-twos notation dwarfs most published bounds.

hackernews · throwway262515 · Dec 16, 19:15 · [Discussion](https://news.ycombinator.com/item?id=50924467)

**Background**: Lean is an interactive theorem prover and programming language in which a proof is a formal object that a machine can check step by step, so a verified theorem is guaranteed to follow from its assumptions — though checking does not by itself confirm that the statement is the interesting one the author intended. Automated theorem proving has a long history, but pairing it with large language models is newer: an LLM proposes a formal statement and proof, and the Lean kernel either accepts it or not. Levent Alpöge is a number theorist who joined Anthropic in 2024, and the '41 theorems' release attributed to Alpöge, an anonymous co-author, and Claude was followed by third-party verification efforts by mathematicians such as Andrew Sutherland at MIT.

<details><summary>References</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge–Anonymous–Claude Lean proofs</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/">Alpöge's 41 Lean files described - math.uwaterloo.ca</a></li>
<li><a href="https://lean-lang.org/doc/reference/latest/ValidatingProofs/">Validating a Lean Proof</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on both the novelty and the framing: one reported that a model (Neon, xhigh) had predicted several of these theorems the day before from the HISTORY.md file, suggesting extrapolation rather than discovery, while another asked whether such systems ever produce new conjectures rather than only solving existing problems. A prominent skeptical line questioned why 'verification pages' are repeatedly posted and upvoted when few doubt that the Lean proofs check out and frontier labs verify their own proofs, whereas others argued the loop works precisely because computation can verify the output.

**Tags**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#large language models`, `#formal verification`

---

<a id="item-11"></a>
## [Opensky: Open-source clone of OpenAI's Skydive in two days](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

A developer released Opensky (github.com/saadkamal/opensky), an open-source desktop assistant positioned as an alternative to OpenAI's Skydive, and it drew roughly 356 non-trivial commits from multiple contributors in about two days along with 405 upvotes and 106 comments on Hacker News. Like Skydive, it lets users control their computer by voice or text, but it works with ChatGPT or Gemini Live and can also run offline using Ollama and Whisper on macOS, Windows, and Linux. Skydive requires handing a big-tech LLM provider real-time access to everything on your screen, so an open-source option that supports local models offers a privacy-preserving path to the same capability. The speed of replication is also a signal of how quickly the open-source community can now respond to commercial AI agent launches. Commenters caution that the demo appears sped up (the docs cite 73 seconds while the video runs 33 seconds, with AI voice dubbed in later), and that the widely quoted millisecond-range latency only covers transcription because the pipeline steps remain sequential rather than consuming raw audio and video streams end to end. The project is described as experimental, and key parts depend on third-party models such as Whisper for speech recognition and Ollama for local inference.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**Background**: Skydive is OpenAI's new feature for the ChatGPT desktop app on macOS 26 and later that lets the model see your screen, hear your microphone in real time, and click, type, or scroll while you are still talking; OpenAI claims it operates over 10× faster than its earlier computer-use capabilities. Reproducing that requires chaining several components — screen capture, speech recognition, a reasoning model, and input automation — each of which adds latency. Whisper is OpenAI's open-source speech recognition model, and Ollama is a popular runtime for running LLMs locally on consumer hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/saadkamal/opensky">GitHub - saadkamal/opensky: The best open-source alternative ...</a></li>
<li><a href="https://learn.chatgpt.com/docs/features/skydive">Skydive | ChatGPT Learn</a></li>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>

</ul>
</details>

**Discussion**: The discussion is genuinely enthusiastic but tempered: commenters are impressed that hundreds of substantive commits landed in two days from multiple contributors, and several stress the need for local inference so that device data never leaves the machine. Skepticism centers on the sped-up demo, the sequential pipeline behind the headline latency numbers, and whether such a system can compete with a model that natively consumes audio and video streams.

**Tags**: `#open-source`, `#AI`, `#speech-recognition`, `#multimodal`, `#latency`

---

<a id="item-12"></a>
## [Developer Traces iOS 'System Data' Bloat to Hidden, Undeletable Caches](https://sebastian.io/blog/tracking-ios-storage-system-data) ⭐️ 7.0/10

A developer published an investigation into why the iOS 'System Data' category can balloon to tens of gigabytes, using analysis of device backup contents to attribute the space to hidden cache and log files. Among the findings was 435 copies of Google Photos' deleted cache consuming 34GB of storage, and the author found no way to remove these files other than a full factory reset and restore from backup. This is a widely felt but poorly documented problem affecting everyday iPhone users, and the post gives a reproducible debugging methodology that turns vague 'my storage is full' complaints into attributable culprits. With no user-facing way to clear this data, affected users are pushed toward a full device wipe or buying a higher-capacity phone. The methodology relies on parsing the contents of an iOS backup to map storage consumption back to specific hidden directories, caches, and logs rather than trusting the Settings summary. The key caveat is that the author offers no fix short of an erase-and-restore, and commenters report the space refills over time; by comparison, System Data normally should not grow much beyond roughly 20GB.

hackernews · skimberk1 · Dec 16, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50921498)

**Background**: On iOS, Settings > General > iPhone Storage separates usage into categories such as Apps, Photos, iOS, and System Data, the last of which covers operating system resources, caches, logs, and other files the system uses to run smoothly. Apple's design intent is that iOS automatically reclaims space by clearing caches and removing items that can be re-downloaded when storage runs low, which is why there is no manual cache-clearing control. When that automatic reclamation fails or the files are not eligible for re-downloading, the storage is effectively stranded until the device is wiped.

<details><summary>References</summary>
<ul>
<li><a href="https://www.howtogeek.com/how-to-clear-system-data-on-iphone/">How to clear system data on iPhone (the only way that works)</a></li>
<li><a href="https://www.engadget.com/2306455/what-is-iphone-storage-system-data/">What is System Data on an iPhone's storage, and ... - Engadget</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters largely echoed the author's experience, with one 128GB iPhone 15 Pro owner reporting roughly 64GB consumed by 'System Data' and 'iOS' and another noting that a full wipe and restore only freed space temporarily before it filled back up. A developer added a related tip that Xcode users should regularly purge old simulators, archives, and derived data on the Mac, which once reclaimed over 100GB, and one commenter reacted with disbelief at the 435 copies of Google Photos' deleted cache.

**Tags**: `#iOS`, `#storage`, `#debugging`, `#Apple`, `#mobile`

---

<a id="item-13"></a>
## [Google Unveils Gemini Titanium, a Gated Frontier Model for Cyber Defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google introduced Gemini Titanium, which it describes as a frontier cybersecurity model with state-of-the-art performance for cyber defense, built to surface critical vulnerabilities, validate exploits, and help automate fixes. Access is limited to approved partners, with capabilities delivered to customers through Wiz, the cybersecurity firm Google acquired. A major AI lab shipping a dedicated frontier model for defense signals that cyber capability is becoming a core AI product category, and it follows a broader shift among OpenAI, Google, and Anthropic toward releasing their most cyber-capable models to vetted defenders first. Because access is gated, the release also raises questions about who actually gets the defensive capability and whether smaller teams are left out. Google frames the model as a response to a surge in AI-assisted cyberattacks, and points to vulnerability discovery, exploit validation, and automated remediation as its main use cases. Distribution runs through Wiz and a small set of approved partners rather than general availability, so there is no public API or self-serve tier for individual developers at launch.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**Background**: Frontier models are the most capable AI systems a lab has produced, and several labs now treat cybersecurity as a use case where capability is dual-use: the same skills that help defenders find and fix flaws can help attackers find and exploit them. In 2026 this led to a pattern of gated or vetted access, where cyber-focused models are released first to approved enterprises and government defenders rather than the general public. Google's delivery through Wiz reflects that model, since Wiz is a cloud security platform that can embed the model directly into customer security workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://www.innovaiden.com/insights/gated-cyber-models-vetted-defender-access-becomes-the-norm">Gated Is Now the Default for Cyber Models. The Gap Is Not.</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical of the access policy: one argued it is odd to treat reverse engineering as more dangerous than penetration testing, since quickly decoding malicious scripts is essential for defenders, and others worried that the gated, application-and-vetting model excludes small startups and individual developers who also need to secure their systems. Several noted that even non-Google labs such as Z.ai with its GLM line are moving toward similar gating, leaving ordinary developers unsure how to keep up.

**Tags**: `#AI security`, `#cybersecurity`, `#Google Gemini`, `#model access policy`, `#LLM releases`

---

<a id="item-14"></a>
## [Allstate Discloses Near-Continuous AI-Driven Attacks on Its Systems](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate publicly stated on its service update page that its systems have been attacked almost continuously by AI-driven tools, an unusually candid disclosure for an enterprise incident. The notice also said the company reversed late fees and reinstated policies that had expired so customers would not be financially harmed or left unprotected. Security practitioners argue this is not an Allstate-specific problem but a universal one: LLM-driven agents are automating vulnerability discovery and exploitation at a scale and speed that signature- and rule-based edge defenses such as web application firewalls were never designed to handle. If that holds, enterprises will be pushed toward AI-based runtime defense embedded inside applications rather than perimeter filtering alone. The disclosure itself contains no technical details of the attack vector, so much of the analysis is coming from practitioners describing their own environments, including claims that bots are now routinely getting past Cloudflare's enterprise edge protections and that open-source multi-agent frameworks such as ARTEX let attackers discover vulnerabilities dynamically rather than following fixed scripts. Commenters also flagged that Allstate's customer remediation pledge — reversing late fees and reinstating lapsed policies — goes beyond what is legally required in most jurisdictions.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**Background**: LLM agents are autonomous programs that use a large language model to plan and execute multi-step tasks; in offensive security they can probe a target, reason about errors, and adapt in ways that traditional scanners cannot. ARTEX, referenced in the discussion, is an open-source multi-agent attack framework studied in research on agents that find and exploit web vulnerabilities without being told what to look for. A web application firewall (WAF) filters traffic at the network edge using signatures, rules, and IP reputation — useful against known exploits like SQL injection, but poorly suited to distinguishing increasingly human-like bot behavior, which is why vendors now pair it with dedicated bot management. Runtime application self-protection (RASP) instead instruments the application from the inside to detect and block attacks in real time, including zero-day behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2611.07611">A Gingerbread House for LLM Agents : Source-Planned...</a></li>
<li><a href="https://datadome.co/bot-management-protection/waf-vs-bot-detection/">WAF Bot Detection: Why a WAF Is Not Enough to Stop Bots</a></li>
<li><a href="https://trendinfra.com/impending-cyberattacks-orchestrated-by-ai-agents/">Impending Cyberattacks Orchestrated By AI Agents - TrendInfra</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment is that Allstate is merely the first to say out loud what every large company is experiencing, with several commenters crediting its transparency while describing identical bot pressure at their own employers. A vocal counterpoint argues that public-facing systems have been continuously attacked for decades — the classic "new Linux box, watch fail2ban logs flood" experience — so the AI label may be more about framing than about a genuinely new threat level. Others predict a 2027 shift to dynamic AI defense at runtime, while a minority warn more apocalyptic scenarios about the open internet.

**Tags**: `#AI security`, `#bot attacks`, `#cybersecurity`, `#LLM agents`, `#web security`

---

<a id="item-15"></a>
## [US AI Datacenters' Planned Gas Plants Could Rival Germany's Emissions](https://www.theguardian.com/environment/2026/dec/16/us-datacenters-emissions-canada-germany) ⭐️ 7.0/10

A new analysis by the Environmental Integrity Project (EIP), published December 16, 2026, counts at least 130 gas-fired power plants proposed or planned in the US specifically to serve AI datacenters, requiring up to 191 gigawatts of new generation capacity. Those plants could release roughly 864 million tons of greenhouse gases per year — comparable to the total annual emissions of Canada or Germany — and the count of proposed datacenter-dedicated plants has grown 76% since April. The finding turns the abstract debate over AI's energy footprint into a concrete, policy-relevant number: the buildout is shifting the US power sector toward fossil fuels precisely when utilities and regulators are trying to decarbonize, and it locks in decades of emissions from plants that operate outside traditional grid planning. It also puts local air pollution and public health on the table, since these dedicated plants are often sited near communities and schools. The EIP tally covers dedicated, often behind-the-meter gas plants that developers are proposing to build quickly rather than wait for grid interconnection, with demand estimates inflated by the fact that Gartner projects worldwide datacenter electricity consumption will reach 132 GW in 2026 and 290 GW by 2030. The Guardian writeup is a short excerpt of the underlying report, and the 864 million tons figure reflects potential annual emissions if all the planned plants are built and run as anticipated.

rss · The Guardian Business · Dec 16, 11:01

**Background**: US datacenters are increasingly being sited and powered by developers who build their own off-grid natural gas turbine plants on or near the site, so-called 'behind-the-meter' generation, because grid connections can take years to obtain. Major midstream companies such as Williams have committed billions to such fast-deploying gas plants, and analysts view natural gas as the backbone fuel for AI infrastructure through 2030 before zero-carbon sources displace it. The Environmental Integrity Project is a nonprofit research and advocacy group that tracks proposed power plants and their environmental and health impacts; its earlier July 2026 analysis found 74 datacenter-dedicated gas plants that together could emit as much as Australia, with at least 188 schools within three miles of proposed sites.

<details><summary>References</summary>
<ul>
<li><a href="https://environmentalintegrity.org/wp-content/uploads/2026/12/EIP_Data_Center_Power_Plants_Update-12.16.26.pdf">Proposed Power Plants Dedicated to Data Centers Increase 76% ...</a></li>
<li><a href="https://environmentalintegrity.org/news/74-gas-power-plants-proposed-for-u-s-data-centers-could-release-as-much-climate-pollution-as-australia/">74 Gas Power Plants Proposed for U.S. Data Centers Could ...</a></li>
<li><a href="https://www.technologyreview.com/2026/11/24/1149622/data-centers-natural-gas/">Data centers are getting their own natural gas power plants</a></li>
<li><a href="https://www.gartner.com/en/newsroom/press-releases/2026-06-10-gartner-says-data-center-electricity-demand-to-grow-26-percent-in-2026">Gartner Says Data Center Electricity Consumption to Grow 26% ...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#datacenters`, `#climate emissions`, `#energy policy`, `#environmental impact`

---

<a id="item-16"></a>
## [New Zealand Issues First Cyber-Threat Advisory, Urges Citizens to Stockpile Essentials](https://www.theguardian.com/world/2026/dec/16/new-zealanders-advised-to-stockpile-essentials-amid-wave-of-cyber-attacks) ⭐️ 7.0/10

New Zealand's government released its first-ever public advisory on cyber threats, advising citizens to keep three days' worth of food, toilet paper and cash on hand in case of a significant cyber-attack, while the Reserve Bank urged people to open a second account at a different bank. The advisory follows a surge in cyber-attacks on businesses and services in New Zealand and internationally, and comes days after the national cybersecurity agency published an updated plan for public- and private-sector response, including stronger review procedures and cross-sector collaboration. This is the first time Wellington has told the general public to prepare for cyber-driven disruption rather than treating it as an institutional IT problem, signaling that officials now consider outages of banking, payments and supply chains a realistic civilian scenario. It could set a precedent other governments follow, and it puts pressure on banks, utilities and retailers to demonstrate resilience rather than merely promise it. The guidance is deliberately low-tech and household-level: three days of food, toilet paper and cash, plus a backup bank account at a separate institution in case an attack takes a financial institution offline. It is a preparedness advisory rather than a response to a specific ongoing incident, and mirrors similar three-day stockpile recommendations issued in the UK, Germany and Sweden for cyber, weather and conflict risks.

rss · The Guardian World · Dec 16, 01:50

**Background**: Ransomware and other cyber-attacks increasingly target critical infrastructure such as payment networks, hospitals and utilities, and when those systems go down, card terminals and ATMs can stop working even though the money in accounts is still there. That is why preparedness advice commonly centers on cash and shelf-stable supplies: they cover the gap between an outage and restored service. Several European governments have already issued similar 'three days of essentials' guidance, framing it as general household resilience rather than a response to a single threat.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/16/new-zealanders-advised-to-stockpile-essentials-amid-wave-of-cyber-attacks">Food, toilet paper and cash: New Zealanders advised ... | The Guardian</a></li>
<li><a href="https://www.gbnews.com/money/nationwide-emergency-cash-stockpile-threat-cyber-attack">Nationwide Building Society reveals how much emergency cash to...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#critical infrastructure`, `#national security`, `#resilience`, `#New Zealand`

---

<a id="item-17"></a>
## [Micron and Apple to Build First US-Made LPDDR5X Memory for Modems](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 6.0/10

Micron and Apple announced an expanded partnership under which Micron will produce LPDDR5X memory for Apple's cellular modems in the United States starting in 2028. The memory will be built on Micron's 1-alpha (1α) process technology, which the companies describe as the first production of LPDDR5X in the United States and the most advanced low-power DRAM ever manufactured domestically. If it holds to schedule, this would bring a leading-edge low-power DRAM process onshore and marks a symbolic step toward localizing part of Apple's silicon supply chain in the US. It also aligns with a broader policy push for domestic semiconductor manufacturing seen as a national security matter, though the scope covers only modem memory rather than the bulk of Apple's memory needs. The deal is narrowly scoped to memory for cellular modems, with production expected to begin in 2028 and continue beyond 2030, so it will not affect Apple's main device memory for years. Commenters also note that Micron does not appear to make LPDDR5X today, and that by the time 2028 arrives Apple may already be moving to the next generation of low-power DRAM.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**Background**: LPDDR5X is an enhanced version of the low-power DDR5 memory standard that mobile devices use for compact, power-efficient DRAM, and cellular modems are the chips that handle wireless broadband connectivity, which also require their own local memory. Advanced DRAM manufacturing has been concentrated in Asia, leaving the United States with very little leading-edge memory production, so announcements about domestic low-power DRAM are watched closely as supply-chain and security signals.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LPDDR">LPDDR - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mobile_broadband_modem">Mobile broadband modem - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly supportive of more domestic memory fabs and of decentralizing supply chains, with several arguing the shift was overdue since COVID and urging Europe to follow suit. The strongest criticism was skepticism about Apple's framing: some said Apple is claiming credit for Micron's investment and that an "end-to-end silicon supply chain in America" sounds absurd when the deal covers only modem memory, while others pointed out the 2028 date is far off and may be overtaken by LPDDR6.

**Tags**: `#semiconductors`, `#supply-chain`, `#Apple`, `#Micron`, `#DRAM`

---

<a id="item-18"></a>
## [First Chromosome-Level Genomes of 'Penis Worms' Reveal 500m-Year Ancestral Blueprint](https://www.theguardian.com/science/2026/dec/16/what-the-500m-year-old-penis-worm-reveals-about-tree-of-life-research) ⭐️ 6.0/10

Researchers produced the first complete chromosome-level genome assemblies for two priapulid species, including Priapulus caudatus, a 10–12 cm worm collected from mud at the bottom of a 60-metre-deep fjord off the west coast of Sweden. The genomes reveal remarkable continuity, retaining their ancestral genomic architecture largely unchanged since the Cambrian explosion roughly 500 million years ago. Priapulids are early-diverging members of Ecdysozoa, the group that includes arthropods and nematodes, so a chromosome-level reference helps polarise which genomic features are ancestral versus later innovations in animal evolution. The findings offer a rare anchor point for reconstructing the animal tree of life and for comparative genomics across non-model invertebrates. Compared with other animals, the priapulid genomes show fewer signs of chromosomal rearrangement and gene loss, and they retain groups of physically linked genes (conserved synteny) corresponding to ancient chromosomes also found in sponges, jellyfish and molluscs. The work is reported in a popular-science write-up with limited technical detail, and the underlying assemblies and annotation metrics are not discussed in the coverage.

rss · The Guardian World · Dec 16, 19:11

**Background**: Priapulids are marine, unsegmented, burrowing worms named by Carl Linnaeus after Priapus, the Greek god of fertility, because of their distinctive shape; they are sometimes called cactus worms. 'Chromosome-level' means the genome is assembled into full chromosomes rather than short, fragmented contigs or scaffolds, which is what makes it possible to study how genes are arranged along chromosomes and how that arrangement changes over evolution. The Cambrian explosion, beginning about 538.8 million years ago, was the rapid diversification of complex animal life seen in the fossil record, and priapulids are among the few animal lineages that survived from that era largely unchanged in body plan.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/science/2026/dec/16/what-the-500m-year-old-penis-worm-reveals-about-tree-of-life-research">What the 500m-year-old ‘ penis worm ’ reveals about... | The Guardian</a></li>
<li><a href="https://en.wikipedia.org/wiki/Priapulus_caudatus">Priapulus caudatus - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cambrian_explosion">Cambrian explosion - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#evolutionary genomics`, `#comparative genomics`, `#genome assembly`, `#invertebrate biology`, `#science communication`

---

<a id="item-19"></a>
## [Europe's Datacentre Boom Sparks Backlash Over Environmental Costs](https://www.theguardian.com/world/2026/dec/16/the-environmental-impact-of-the-proposed-datacentre-boom-is-creating-a-fierce-backlash) ⭐️ 6.0/10

A Guardian column published on 16 December 2026 reports on a cross-border investigation — carried out with Investigate Europe, Le Monde, El País, Die Zeit and other European outlets — that built the first public map of Europe's datacentre pipeline and estimated the environmental toll of the proposed buildout. The piece argues that record expansion pushed by governments and tech companies, driven by AI demand, is now meeting fierce local opposition from citizens demanding a say in siting and approval decisions. Datacentres are the physical backbone of the AI boom, and their demand for electricity, water and land is increasingly colliding with climate targets and local communities. How governments handle permitting and siting will shape whether the AI buildout can be delivered at all, and at what cost to the grid and to residents near new facilities. The investigation's headline finding is that Europe's planned datacentre pipeline could multiply electricity use several-fold, potentially erasing recent gains from renewable energy deployment. The article is framed as a personal column opening with an anecdote about being stuck with an unhelpful AI customer-service chatbot, and it offers a policy and social lens rather than technical detail on efficiency metrics such as PUE or power procurement arrangements.

rss · The Guardian World · Dec 16, 15:25

**Background**: Datacentres are large facilities housing racks of servers that must be powered continuously and cooled, which is why they consume both electricity and water; analyses of AI's footprint stress that the carbon impact depends heavily on how that electricity is generated. A widely used industry metric for efficiency is Power Usage Effectiveness (PUE), the ratio of total facility energy to the energy used by IT equipment, with lower values indicating less overhead spent on cooling and distribution losses. Some operators also pursue 'behind-the-meter' power — generation sited on or dedicated to the datacentre rather than drawn from the shared grid — which affects cost, timing, siting and how the burden is shared with other electricity users.

<details><summary>References</summary>
<ul>
<li><a href="https://ourworldindata.org/how-much-energy-do-data-centers-and-artificial-intelligence-use">How much energy do data centers and artificial intelligence use?</a></li>
<li><a href="https://openai.com/index/how-much-water-and-electricity-does-ai-use/">How much water and electricity does AI use? - OpenAI</a></li>
<li><a href="https://ihos.eu/glossary/behind-the-meter/">Behind - the - meter : ihos glossary</a></li>

</ul>
</details>

**Tags**: `#datacentres`, `#AI infrastructure`, `#energy consumption`, `#environmental impact`, `#policy`

---

<a id="item-20"></a>
## [Meta's Muse Ember 1.1 Draws Hacker News Attention for Cost-Efficient Small-Model Performance](https://dev.meta.ai/models/muse-ember) ⭐️ 5.0/10

Meta's Muse Ember 1.1, an incremental update to what listings describe as the company's smallest and most cost-efficient model, surfaced on the Hacker News front page about a week after launch. Commenters noted the timing was likely driven by a promotion offering unlimited free token usage during that first week, and several shared independent benchmarks and security evaluations comparing it against small-model rivals like Anthropic's Haiku tiers and DeepSeek Flash. Cheap, low-parameter models are becoming the workhorses of agentic workloads — tool calls, coding subtasks, routing, extraction and long-document parsing — where per-token cost matters more than peak capability. Independent evaluations suggesting Haiku-class quality at a fraction of the price add competitive pressure to pricing across the entire small-model tier, and reinforce Meta's position as a serious model lab. One tester reports that Ember 1.1 is roughly half the cost of Ember 1.0 without being noticeably smarter, and warns that, as with many small models, raising reasoning effort can make its solutions worse; the same tester places it as about as smart as Haiku/high at roughly 30x cheaper, but well behind Haiku/xhigh or /max, and comparable to DeepSeek Flash 1017/high at a quarter of the price. Directory listings peg Muse Ember at a 1.05M-token context window and position it to pair with larger planners such as Muse Wonder or Muse Spark.

hackernews · nthypes · Dec 16, 20:31 · [Discussion](https://news.ycombinator.com/item?id=50925648)

**Background**: Small language models (SLMs) share the architecture of large language models but use far fewer parameters — the working definition in 2026 is generally under 7 billion — which makes them cheaper and faster to serve, at the cost of raw reasoning depth. They are typically optimized through distillation, pruning and quantization, and are best suited to narrow, repetitive tasks such as text classification, information extraction, summarization and agent tool calls. Meta's Muse family spans several sizes, with Ember as the lightweight tier meant to handle the grunt work while larger models plan.

<details><summary>References</summary>
<ul>
<li><a href="https://llmdir.com/models/meta/14152-muse-ember">Muse Ember by Meta - LLM Pricing, Context Window, and Model Specs</a></li>
<li><a href="https://developer.puter.com/ai/models/">AI Models - Puter Developer</a></li>
<li><a href="https://en.wikipedia.org/wiki/Small_language_model">Small language model - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly positive on cost-efficiency: commenters call it impressive for the price, cite independent defensive and offensive security evaluations of version 1.0, and say it is highly capable despite the low parameter count. Skepticism centers on why the post hit the front page a week late (attributed to the free-token promotion) and on an unanswered question about why enterprises like Box would publicly quote such a small model. Several comparisons remain anecdotal and self-reported rather than rigorously benchmarked.

**Tags**: `#LLM`, `#Meta`, `#AI benchmarks`, `#model release`, `#cost efficiency`

---

<a id="item-21"></a>
## [Seeking Alpha Analysis: Anthropic's Growth Is Now a Survival Imperative](https://seekingalpha.com/article/4978431-anthropic-when-growth-becomes-a-matter-of-survival?source=feed_all_articles) ⭐️ 5.0/10

A Seeking Alpha investor-oriented analysis, titled "Anthropic: When Growth Becomes A Matter Of Survival," argues that Anthropic's rapid revenue growth is no longer merely an ambition but a necessary condition for the company to survive amid intensifying competition among frontier AI labs. The piece frames Anthropic's scaling trajectory as a strategic imperative rather than a purely financial metric. The commentary reflects a broader investor question about whether frontier AI labs can sustain the enormous compute and talent spending required to stay competitive without explosive revenue growth. Because Anthropic competes directly with OpenAI, Google and other well-capitalized labs, its commercial performance is increasingly treated as a proxy for the durability of the entire frontier-model business model. The item is a financial commentary piece from Seeking Alpha, a crowdsourced investment research platform, rather than a primary announcement or technical deep-dive, and it appears to be at least partially paywalled, limiting the available substance. No specific revenue figures, valuation numbers or dates were provided in the excerpt, so the claims should be treated as one analyst's opinion rather than verified company data.

rss · Seeking Alpha · Dec 16, 22:29

**Background**: Anthropic is a public benefit corporation that develops the Claude family of large language models and sells access primarily on a per-token basis, either directly via API or through cloud marketplaces, plus a smaller share from consumer and team subscriptions to Claude apps. It is one of a small group of frontier labs — alongside OpenAI, Google and others — whose competition drives relentless pressure on pricing, safety practices and capital spending on compute and research talent. Seeking Alpha, founded in 2005 and based in New York, publishes contributor-written investment research and quantitative ratings for retail and institutional investors, which means its articles typically blend financial modeling with opinion.

<details><summary>References</summary>
<ul>
<li><a href="https://fourweekmba.com/anthropic-business-model/">Anthropic Business Model: How Anthropic Makes Money (2026)</a></li>
<li><a href="https://businessmodelanalyst.com/anthropic-business-model/">Anthropic Business Model: How Claude Makes Money on a Product ...</a></li>
<li><a href="https://akta.pro/company-profiles/0004u74/seeking-alpha">Seeking Alpha company profile: firmographics, business... | akta.pro</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI industry`, `#business strategy`, `#investment analysis`, `#LLM market`

---

<a id="item-22"></a>
## [Australia cyber-attacks hit 30+ organisations as government urges normal shopping](https://www.theguardian.com/business/live/2026/dec/17/australian-cyber-attacks-woolworths-online-shopping-ntwnfb) ⭐️ 5.0/10

A wave of cyber-attacks has struck more than 30 Australian organisations, government departments and agencies in recent weeks, with Woolworths' online shopping expected to stay offline until 2027. The Albanese government is telling Australians to "shop normally" and is explicitly not recommending a UK-style stockpile of food and essentials, while a parliamentary inquiry examines the country's civil preparedness and resilience. The incident demonstrates how a sustained campaign against retailers and government agencies can directly disrupt everyday consumer services for months, forcing a national conversation about supply-chain concentration in supermarkets, telecommunications and banking. How the government calibrates its public messaging — reassurance versus stockpiling advice — will shape consumer behaviour and test confidence in critical infrastructure. Liberal senator Dave Sharma, deputy chair of the parliamentary inquiry into civil preparedness and resilience, pointed to Australia's "relatively concentrated market structure" in supermarkets, telecommunications and banking as a key area of scrutiny, and described the three-day supply and contact-plan advice as "enduring advice" shared with New Zealand. The live coverage provides no technical detail on the attackers, the breach mechanism, or the data affected.

rss · The Guardian World · Dec 16, 23:01

**Background**: Woolworths is one of Australia's largest supermarket chains, so taking its online ordering system offline means a major channel for household groceries is unavailable. Critical-infrastructure resilience refers to the ability of essential sectors — food retail, telecoms, banking, energy — to keep functioning when a shock hits, and "cascading effects" describes how failure in one system can pull down dependent services. Because Australia's retail, banking and telecom markets are dominated by a handful of players, disruption at one company can ripple across the whole economy, which is why a parliamentary committee is looking at market concentration alongside emergency preparedness.

**Tags**: `#cybersecurity`, `#critical-infrastructure`, `#incident-response`, `#australia`, `#supply-chain`

---