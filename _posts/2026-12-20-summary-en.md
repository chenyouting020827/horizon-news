---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 91 items, 14 important content pieces were selected

---

1. [TypeScript's Content Mapper API Is a Big Deal](#item-1) ⭐️ 8.0/10
2. [Gemini Bug Leaked Other Users' Chat Titles, Earns $31,337 Bounty](#item-2) ⭐️ 7.0/10
3. [A 17-Year-Old macOS Compression Flag Bug Dissected](#item-3) ⭐️ 7.0/10
4. [Luxir: C++ Search Engine from Solr's Original Author](#item-4) ⭐️ 7.0/10
5. [GitHub project blocks Anthropic's crawler traffic, sparking HN debate](#item-5) ⭐️ 7.0/10
6. [Kenya’s Ogiek people accuse scientists of ‘robbery’ over study on self-medicating elephants](#item-6) ⭐️ 7.0/10
7. [DeepSeek's 3FS Distributed Filesystem Serves 100 PiB Production KV Cache](#item-7) ⭐️ 6.0/10
8. [Ask HN: Hacker News Users Share Their Predictions for 2027](#item-8) ⭐️ 6.0/10
9. [Karl Friston's 2010 'Free-Energy Principle' Paper Resurfaces on Hacker News](#item-9) ⭐️ 6.0/10
10. [AI 'Slop Reports' Flood Bug Bounty Programs, Straining Maintainers](#item-10) ⭐️ 6.0/10
11. [40C3 Fahrplan: Chaos Communication Congress 2026 Schedule Goes Live](#item-11) ⭐️ 5.0/10
12. [Kansas trial links daily blueberry powder to increased cerebral blood flow](#item-12) ⭐️ 5.0/10
13. [Millions of AI bots are now placing phone calls for people](#item-13) ⭐️ 5.0/10
14. [Australia's Home Affairs Department Offline as AI-Fuelled Cyber-Attacks Hit Kmart, Aldi](#item-14) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [TypeScript's Content Mapper API Is a Big Deal](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 8.0/10

Colin Hacks' new essay argues that TypeScript 7.1's Content Mapper API, a first-party plugin system built into tsc, lets developers import non-TypeScript sources such as SQL, CSS Modules, GraphQL, XML, and JSON Schema as type-safe TypeScript values. Content mappers communicate with TypeScript over JSON-RPC on STDIO, making the mapping part of the compiler's type-checking pipeline. It could reduce reliance on ORMs and code-generation tools by letting tsc natively understand external schemas, which would strengthen end-to-end type safety across database, API, and markup layers. The discussion also highlights TypeScript's potential advantage in AI-assisted development, where strict types provide a built-in verification loop for generated code. Implementations use JSON-RPC over STDIO, and a community SDK notes that content mappers currently require TypeScript 7.1 nightly or newer plus the --runExternalCode flag. The upstream API is new and may still change, so production adoption should be cautious.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**Background**: TypeScript is a typed superset of JavaScript whose compiler, tsc, normally understands TypeScript and JavaScript source files plus declaration files. To use types from external systems such as SQL databases or GraphQL schemas, teams typically rely on code generators, ORMs, or runtime validation libraries. Content Mappers extend tsc with a plugin mechanism for synthesizing TypeScript types directly from those external file formats, so they can participate in normal type checking.

<details><summary>References</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript 's new Content Mapper API is a big deal</a></li>

</ul>
</details>

**Discussion**: Commenters are broadly enthusiastic: one points to Java's Manifold as a similar type-safe API, another argues SQL mappers could make many ORMs unnecessary, and others see TypeScript's strict types as a strong verification loop for AI-generated code. Skeptics caution that globally shared types can become an anti-pattern when different contexts need different shapes, and one commenter reflects that AI may increasingly wield these tools while humans focus on the product rather than the craft.

**Tags**: `#typescript`, `#content-mapper-api`, `#orm`, `#type-safety`, `#developer-tools`

---

<a id="item-2"></a>
## [Gemini Bug Leaked Other Users' Chat Titles, Earns $31,337 Bounty](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

A security researcher published a writeup documenting a flaw in Google Gemini that exposed a live feed of other users' chat titles, i.e., the auto-generated names of their conversations. Google awarded a $31,337 bounty for the report, though the researcher notes the fix took roughly a month to roll out. Chat titles are auto-generated summaries of what a user asked, so leaking them is effectively leaking conversation topics — a privacy leak in a product used by hundreds of millions of people. The case also highlights how LLM-era features (auto-naming, cross-user surfaces) create new classes of privacy bugs that traditional review processes may not anticipate. The reporter received one of Google's stylized bounty amounts ($31,337), but commenters argue that figure is now low relative to the severity of a cross-user privacy leak that could have been a PR disaster. The writeup also raises questions about why such an obvious cross-tenant exposure survived internal review, and why remediation stretched past a month.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**Background**: Google runs a Vulnerability Reward Program (VRP) that pays researchers for reporting security and privacy bugs in its products, with tiers of rewards that can reach tens of thousands of dollars for high-impact findings. Gemini is Google's family of large language models and its consumer chatbot; it automatically titles each conversation by summarizing the user's prompt, which is stored and displayed across the product's UI. Broader research in 2025, such as the Whisper Leak side-channel attack, has shown that metadata around LLM conversations can reveal user topics even without access to the underlying text.

<details><summary>References</summary>
<ul>
<li><a href="https://bughunters.google.com/about/rules/google-friends/google-and-alphabet-vulnerability-reward-program-vrp-rules">Google and Alphabet Vulnerability Reward Program (VRP) Rules</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2025/11/07/whisper-leak-a-novel-side-channel-cyberattack-on-remote-language-models/">Whisper Leak: A novel side-channel attack on remote language ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical: one argued that $31,337 is an outdated figure for an issue that could have been a PR nightmare and should be scaled up, while others expressed disbelief that the fix took over a month and that such a critical cross-user leak escaped any review process in an era of AI-assisted penetration testing.

**Tags**: `#security`, `#privacy`, `#LLM`, `#bug-bounty`, `#Google Gemini`

---

<a id="item-3"></a>
## [A 17-Year-Old macOS Compression Flag Bug Dissected](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A new blog post on yossarian.net documents a 17-year-old macOS bug in which the compressed file flag can be cleared without actually decompressing the file's data. The analysis traces the behavior through install(1) and the internals of HFS+/APFS transparent compression. It highlights a long-standing filesystem semantic issue that can leave files in an inconsistent state and affects how macOS's transparent compression interacts with standard Unix tools. The analysis is useful to systems programmers and anyone relying on file copying, backup, or packaging behavior on macOS. The bug involves install(1), which tries to set the compressed flag on an unmodified file, and the filesystem's willingness to clear that flag without decompressing; commenters argue the fault lies more in the filesystem than in install(1). Related discussion covers resource forks surviving into APFS and interactions with clonefile.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**Background**: HFS+ transparent compression was introduced in Mac OS X 10.6 and later carried into APFS; it lets the filesystem compress file data transparently, with metadata stored in the com.apple.decmpfs extended attribute and the UF_COMPRESSED flag visible in tools like ls -lO. macOS also still supports resource forks alongside data forks, a legacy from classic Mac OS filesystems. install(1) is the Unix utility used to copy files and set attributes, so its interaction with these filesystem-specific compression flags is where the bug surfaces.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AebkVcVYoHZsayhDdAFlU7OxqQ9-TI4a_n1vM5vrgaXr7EBl-EFbpQr5M9DkNdzMpGLrnfS6aca7b9O1RdD9fo_wG5Ht37ktDF5SbID1DnlypPLfbn0Rt0mL-x8vihw_YIn_VWKy7DGekaa02_1kJ-8iyvakZFfWB7-B8rwquNbYAoP3mMZhvxNHf5Lw0204jqkg4UMtng71bkGJvbme7EjIotlSTgkWgFBqeNt8Ago">A 17 year old macOS bug</a></li>
<li><a href="/go/v1/AebkVcVYoHZsayhDdAFlU7OxqQ9-TI4a_n1vM5vrgmm5xyghiJ_n_l6Q6cjBYa8zOUYJcq72UncJ_1WXls2kr2JeVVrEukH-KMxYxKGDO8ZhhNmNwSmFbWMuFrwzsrWz4u1oqSYQoQfGri3igyg8sD8X1ULnU18MVkaLg9m0gwnG-SFS4VDwT4juJnIiwiEFIWKDlj_RwDrRJe3U5gSMaw7qfl-F8oSbz6J479FoLXRyjUWaiGV3jIn4aNPVrLMVJXo8y6dN5m4vXAafaIgajN-oNw7-N0MzflT7D7kINsCbYtKcXn06yo7VFu3rznDMAA">macOS Files, Folders, Binaries & Memory - HackTricks</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that the root cause is the filesystem permitting the compressed flag to be cleared without decompressing, rather than install(1) touching an unmodified file. Several expressed surprise that resource forks still exist and criticized Apple for keeping HFS-style compression intact in APFS while adding clonefile behavior that plays poorly with inline compression.

**Tags**: `#macos`, `#filesystem`, `#hfs-compression`, `#apfs`, `#systems-internals`

---

<a id="item-4"></a>
## [Luxir: C++ Search Engine from Solr's Original Author](https://luxir.org/) ⭐️ 7.0/10

Yonik Seeley, the original author of Apache Solr and a longtime Lucene/Solr committer, has launched Luxir, a new open-source search engine written from scratch in C++ rather than on the Java-based Lucene stack. It combines full-text, vector, and faceted search with an analytics engine, and supports hybrid BM25 plus filtered vector search with parallel indexing, merging, and search. The project bets that a single well-engineered native-code node can outperform a cluster spread across many machines, a notable argument in an era when cloud costs scale roughly linearly with instance size and most search engines — Solr, Elasticsearch, and OpenSearch — still inherit Lucene's Java architecture. Seeley's pedigree gives the project credibility that most new search engines do not have. The landing page pitches the engine as "designed for the most search per core, per gigabyte, and per dollar," arguing that in the cloud "you pay for inefficiency forever," but no published benchmarks comparing it against Typesense, Algolia, or other rivals have appeared yet. It is positioned explicitly as a single-node-first design rather than a distributed system.

hackernews · kordlessagain · Dec 20, 17:54 · [Discussion](https://news.ycombinator.com/item?id=50979538)

**Background**: Apache Solr is an open-source enterprise search platform, and alongside Elasticsearch and OpenSearch it is built on Apache Lucene, a Java library for indexing and searching text. Vector search stores data such as text or images as high-dimensional numerical arrays so that semantically similar items can be retrieved, while faceted search lets users narrow results by categories or attributes — both now standard requirements for modern retrieval and RAG pipelines. Writing a new engine in native C++ instead of running on the JVM is a deliberate attempt to reduce memory overhead and increase throughput.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/luxir-search/luxir">GitHub - luxir - search / luxir : search at the speed of light · GitHub</a></li>
<li><a href="https://maven.com/p/2762dc">Introducing Luxir : Can we build the fastest search engine ?</a></li>
<li><a href="https://www.linkedin.com/pulse/luxir-rethinking-search-architecture-modern-hybrid-rag-srivastava-ljlye">Luxir : Rethinking Search Architecture for Modern Hybrid Retrieval and...</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical about differentiation: one asked how Luxir differs from Manticore (the open-source fork lineage of Sphinx Search), which has a similar feature set, is also written in C++, and is already production-ready, while another pointed out the big performance claims come with no published comparison to Typesense or Algolia. Others questioned why not just use Postgres, though several noted that Seeley's track record with Solr is what elevates the project's significance.

**Tags**: `#search engine`, `#open source`, `#C++`, `#vector search`, `#information retrieval`

---

<a id="item-5"></a>
## [GitHub project blocks Anthropic's crawler traffic, sparking HN debate](https://github.com/LEXUGE/robotic) ⭐️ 7.0/10

A GitHub project called "robotic" (by LEXUGE) offers configuration and proxy rules that site owners can use to block Anthropic's crawler traffic from reaching their websites. The post reached the Hacker News front page with 1,269 points and 537 comments, turning a small plumbing-style repo into a referendum on AI scraping. It captures a widening fight between publishers, independent writers, and AI vendors over who gets to consume web content and on what terms, as robots.txt remains a voluntary honor-system signal that many AI companies may ignore. Low-cost blocking tactics like this are effectively the only practical lever for small sites that lack licensing deals or legal budgets. Anthropic has separated its web activity into training crawlers (ClaudeBot), user-triggered fetches, and search indexing, and its official guidance points site owners to a robots.txt rule ("User-agent: ClaudeBot / Disallow: /") applied to the top-level directory and each subdomain. Because that is only a request for compliance, enforcement typically requires request-level blocking such as Cloudflare's AI Crawl Control or proxy and firewall rules like the ones this project and the similarly named ai-drop tool provide.

hackernews · ashbreaker · Dec 20, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50976255)

**Background**: Web crawlers have long followed robots.txt, a plain-text file at a site's root that tells bots which paths they may fetch; AI companies generally honor it as a preference rather than a technical block. AI crawlers such as GPTBot, ClaudeBot, CCBot and Google-Extended feed model training and increasingly AI-powered search answers, which ties scraping directly to whether a site appears in those answers. Commercial pressure has been building for years, with AI firms committing roughly $2.92 billion in publisher content licensing deals as of early 2025, while Anthropic has reportedly stayed out of publisher licensing almost entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/">robots.txt setting · Cloudflare bot solutions docs</a></li>
<li><a href="https://robotstxtstudio.com/block-ai-crawlers">How to Block AI Crawlers in robots.txt (GPTBot, ClaudeBot ...</a></li>
<li><a href="https://datadome.co/bot-management-protection/blocking-with-robots-txt/">Using Robots.txt to Disallow or Allow Bot Crawlers</a></li>

</ul>
</details>

**Discussion**: Opinions split sharply: business owners argued that "you can't afford to be ignored by AI" since exclusion from AI answers is a commercial liability, while frustrated writers described the scraping as "stealing my content for profit" and said they are considering paywalled "I'm human" buttons, hidden honeypot links, and fail2ban rules to block clients that hammer 404s. The project's author also plugged a similar GPL tool, ai-drop, for blocking misbehaving crawlers, and one commenter questioned why the post was removed after reaching the front page.

**Tags**: `#AI crawling`, `#web scraping`, `#content licensing`, `#robots.txt`, `#publisher rights`

---

<a id="item-6"></a>
## [Kenya’s Ogiek people accuse scientists of ‘robbery’ over study on self-medicating elephants](https://www.theguardian.com/environment/2026/dec/20/indigenous-ogiek-minority-kenya-selfmedicating-elephants-research) ⭐️ 7.0/10

Kenya’s Ogiek people have accused researchers of publishing traditional knowledge about elephants’ use of medicinal plants without collective consent, raising concerns about biopiracy and research ethics.

rss · The Guardian World · Dec 20, 06:00

**Tags**: `#research-ethics`, `#indigenous-knowledge`, `#ethnobiology`, `#scientific-publishing`, `#conservation`

---

<a id="item-7"></a>
## [DeepSeek's 3FS Distributed Filesystem Serves 100 PiB Production KV Cache](https://github.com/deepseek-ai/3fs) ⭐️ 6.0/10

A Hacker News re-share of DeepSeek's open-source 3FS repository highlighted the project's production numbers: a dedicated 300-node 3FS instance stores roughly 100 PiB of KVCache and sustains an average aggregate read bandwidth of 6.3 TiB/s (peaking at 10.8 TiB/s), an average write bandwidth of 530 GiB/s (peaking at 858 GiB/s), and a 14.7 ms median read latency per request. Nothing in the repository itself changed — the item resurfaced an existing project and its benchmark claims. It is a rare, concrete data point on how large-scale LLM serving is pushed off GPU memory: externalizing KV cache to a dedicated distributed filesystem at petabyte scale lets inference clusters reuse prefixes across queries and engines instead of recomputing attention. The scale of the deployment also shows that storage infrastructure, not just accelerators, is becoming a first-class part of the LLM serving stack. The numbers come from a dedicated 300-node cluster in DeepSeek's own production LLM serving deployment, and the repo's benchmark configuration lists two 200 Gbps InfiniBand NICs plus 16 × 14 TiB PCIe 4.0 x4 SSDs per storage node, with 180 storage nodes reported to reach about 75% of ideal read throughput. Architecturally, 3FS trades traditional FUSE for an asynchronous zero-copy API (USRBIO) and keeps metadata stateless behind FoundationDB, which is what makes the low-latency, high-throughput read path possible.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**Background**: KV cache是 transformer 类模型在自回归解码时缓存的注意力键值张量，用于避免对已处理 token 的重复计算；它传统上放在 GPU 显存里，但随着上下文变长、以及需要在不同查询和不同推理引擎之间复用缓存，业界越来越多地把它搬到 GPU 之外的存储层。3FS 即 Fire-Flyer File System，是 DeepSeek 面向 AI 训练与推理场景设计的开源分布式文件系统，采用管理节点、元数据服务、存储服务和客户端分离的架构，并以高带宽网络加本地 NVMe SSD 的组合来榨取吞吐。

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AUp9tA7uWrIqayhDsAG-1hrASdozjGQGWkii_IjtgTdaOgDldA2FoVpilb6kcRS_eXKusRnBAYjZQW71Fi4l0KSsbjqNgmkLmjoHAPPeWmQq1gFcpJEcZXZ3btzzqnGqb7k0_MgEo2KLRlclZLfnN_soX7YZ0iUIdhyJXdDxn1WXLPZ43mw5PtGkF00aJcoaHyIJL4VuJZAMnjkqWC48Sl2ZBcJgvaGOPo61212iCg">System Architecture | deepseek-ai/3FS | DeepWiki</a></li>
<li><a href="/go/v1/AUp9tA7uWrIqayhDsAG-1hrASdozjGQGWkii_Ijtg1HFL5XmA0fqOlx1ruvve586UQuC60bc9xVbQNGs-bNM_aMnuEmhA7KVkhgMu8dqqvgRFe2ee2Z3BonUTizFH8UQoYTFH8jo2UOjD1RkCLkBD5O0wOlVPKHoM-ngbGrSqny1NCUkGoiBQ1W1sHqXAFzIfyyEtjGU7tt6UVpy8V1bL5sC">Fire-Flyer File System (3FS)</a></li>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>

</ul>
</details>

**Discussion**: The tone was a mix of skepticism and awe: one commenter noted the project was published years ago, linked the earlier HN thread, and questioned why the commit history was cleared, while another argued the 6.3 TiB/s figure looks low relative to the theoretical throughput of the underlying storage. Others raised SSD wear-out concerns (partly offset by RAM being far more expensive per GB) and one commenter posted what looks like a self-promotional plug for a competing filesystem, but the most common reaction was surprise that a production KV cache alone could reach 100 PiB.

**Tags**: `#distributed-filesystems`, `#DeepSeek`, `#LLM-infrastructure`, `#storage-systems`, `#open-source`

---

<a id="item-8"></a>
## [Ask HN: Hacker News Users Share Their Predictions for 2027](https://news.ycombinator.com/item?id=50977627) ⭐️ 6.0/10

An "Ask HN" thread inviting Hacker News readers to post their predictions for 2027 accumulated 195 points and roughly 440 comments, with the submitter linking back to the same annual thread for every year from 2010 through 2026. The responses cluster around AI reshaping or displacing software engineering roles, increasingly convincing AI-driven scams, national internet splintering, and AI-assisted progress in mathematics and physics. Although purely speculative, the thread is a useful pulse-check on what technically literate practitioners currently expect: senior developers being moved off product work into model-training support roles, AI-enabled fraud becoming indistinguishable from legitimate communication, and the open internet fragmenting along national lines. These expectations influence hiring plans, security budgeting, and infrastructure decisions across the tech industry over the coming year. The thread is explicitly formatted as one prediction per list item and serves as an annual archive stretching back to 2010 (with 2013 and 2017 noted as missing), so the value lies in comparing forecasts year over year rather than in any single claim. Individual predictions range from specific career anecdotes about Big Tech engineers being reassigned to build example apps for internal model training, to the prediction of a first major "AI worm."

hackernews · csomar · Dec 20, 15:06

**Background**: Hacker News is a tech-focused link-sharing and discussion site run by Y Combinator, and "Ask HN" is its tag for open-ended questions posed to the community. Each year around the turn of the calendar, users post a thread soliciting predictions for the year ahead, making the series an informal record of what the developer community expected. Many of the terms used in the discussion are domain shorthand: SDE means software development engineer, and RLHF (reinforcement learning from human feedback) refers to the technique of having people label or rank model outputs to improve a model's behavior.

**Discussion**: Commenters were broadly pessimistic about near-term AI labor effects: one developer reported that Big Tech SDEs and adjacent roles are being reassigned into model-training groups building example apps, describing an "industrialized assembly line of thousands of engineers" acting as the "HF of RLHF." Others predicted waves of scams so convincing that cautious individuals and Western companies will lose billions without even noticing, an internet increasingly isolated along national borders alongside a push to tie real identity to online activity, superhuman AI in mathematics with early inroads into materials science and theoretical physics, and the first major "AI worm."

**Tags**: `#AI/ML`, `#community discussion`, `#future predictions`, `#software engineering careers`, `#tech industry trends`

---

<a id="item-9"></a>
## [Karl Friston's 2010 'Free-Energy Principle' Paper Resurfaces on Hacker News](https://www.uab.edu/medicine/cinl/images/KFriston_FreeEnergy_BrainTheory.pdf) ⭐️ 6.0/10

A PDF of Karl Friston's 2010 Nature Reviews Neuroscience paper "The free-energy principle: a unified brain theory?" was reposted to Hacker News, where the submission drew 68 points and 29 comments. The item contains no new research — it is a fresh discussion of a 15-year-old foundational paper. The paper is one of the most widely cited frameworks in computational neuroscience and has increasingly spilled over into machine learning through energy-based models and active inference. Its resurfacing shows that the debate over whether the principle is a genuine unifying theory of brain function or merely a restatement of Bayesian inference and entropy minimization is still unresolved. Friston argues the brain minimizes variational free energy — a tractable upper bound on surprise — because computing surprise itself requires intractable integrals over hidden states. The review places neural Darwinism, optimal control theory, and information theory under that single framework, and commenters note the free energy decomposes into a Kullback-Leibler divergence between the agent's guess distribution and the true distribution plus an entropy term.

hackernews · wallflower · Dec 20, 15:23 · [Discussion](https://news.ycombinator.com/item?id=50977830)

**Background**: Karl Friston is a neuroscientist at University College London whose free-energy principle proposes that living systems must resist disorder, and therefore act to minimize prediction error by maintaining and updating generative models of their environment. Under this view, perception is Bayesian inference and the perception-action cycle becomes active inference, with sensory feedback continually refining prediction-guided actions. Because true Bayesian surprise is computationally intractable for neural circuits, the brain is said to approximate it by minimizing variational free energy, which is equivalent to maximizing model evidence. The principle is celebrated as a grand unification but has also drawn criticism for being difficult to falsify and for overlapping with older ideas.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Free_energy_principle">Free energy principle - Wikipedia</a></li>
<li><a href="https://www.nature.com/articles/nrn2787">The free-energy principle: a unified brain theory? - Nature Free energy principle - Wikipedia The free-energy principle: a unified brain theory? A free energy principle for the brain - ScienceDirect The free-energy principle: a rough guide to the brain ... A free energy principle for the brain Karl Friston *, James ... The free-energy principle: a unified brain theory? - PubMed</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical of the paper's novelty, arguing that minimizing surprise is simply a restatement of decades-old ideas about entropy, perplexity, compression, and accurate prediction, even if the paper correctly states how to train model weights. Several asked what the theory is practically good for, with one recommending Esther Thelen's dynamic systems approach to infant development as a better-grounded account of cognition. Others linked work on energy-based reasoners claiming 385x more efficient inference than autoregressive models, and one commenter praised the clean KL-divergence-plus-entropy derivation of Helmholtz free energy.

**Tags**: `#computational-neuroscience`, `#free-energy-principle`, `#bayesian-inference`, `#AI-foundations`, `#machine-learning`

---

<a id="item-10"></a>
## [AI 'Slop Reports' Flood Bug Bounty Programs, Straining Maintainers](https://www.theguardian.com/us-news/2026/dec/20/ai-cybersecurity-bug-bounty-hunters) ⭐️ 6.0/10

The Guardian reports that AI-generated vulnerability submissions — dubbed 'slop reports' — are flooding bug bounty programs, a trend curl maintainer Daniel Stenberg began publicly documenting in a 2025 blog post about 'death by a thousand slops.' These reports are technically plausible enough to demand review but ultimately describe nonexistent flaws, wasting maintainers' time even as AI lowers the barrier to both finding and reporting bugs. Bug bounty programs are a core defense for open-source and commercial software, and if triage capacity is consumed by hallucinated findings, genuine vulnerabilities risk being missed and maintainers burn out. Stenberg's case shows the problem has real consequences: curl has since shut down its bug bounty program and even paused vulnerability reports for an entire month, signaling a structural strain across the open-source ecosystem. Stenberg noted that AI slop reports can reference real code paths and cite plausible attack vectors while being entirely fictional, forcing maintainers to spend hours debunking them. curl's six-year bug bounty program was terminated after AI-generated slop reportedly reached roughly 20% of incoming reports, and the project announced it would accept no vulnerability reports during July 2026.

rss · The Guardian Business · Dec 20, 14:00

**Background**: Bug bounty programs pay independent security researchers cash rewards for reporting vulnerabilities, and open-source maintainers like Stenberg volunteer or are thinly funded to review those reports and patch real bugs. curl is a widely used open-source data transfer tool and library embedded in countless systems, making it a high-value target for vulnerability research. AI large language models are now good enough to generate convincing-looking security reports quickly, which has inverted the bottleneck: finding and writing reports is cheap, but verifying them still requires scarce human expertise.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/curl-bug-bounty-ai-security-reports-daniel-stenberg/">Curl creator who called Mythos a “PR stunt” says AI is ...</a></li>
<li><a href="https://pulse.adyog.com/insights/curl-refuses-vulnerability-reports-ai-slop-killed-bug-bounty">curl Will Refuse All Vulnerability Reports for the Entire... — adyog</a></li>
<li><a href="https://opensourcesecurity.io/2025/2025-05-curl_vs_ai_with_daniel_stenberg/">Curl vs AI with Daniel Stenberg | Open Source Security</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#bug-bounty`, `#AI-generated-content`, `#open-source-maintenance`, `#vulnerability-management`

---

<a id="item-11"></a>
## [40C3 Fahrplan: Chaos Communication Congress 2026 Schedule Goes Live](https://fahrplan.events.ccc.de/congress/2026/fahrplan/) ⭐️ 5.0/10

The official Fahrplan (schedule) for the 40th Chaos Communication Congress (40C3) has been published at fahrplan.events.ccc.de, and the link quickly rose to 175 points on Hacker News. The page lists the full programme of talks and events for the December 2026 gathering in Germany. For Europe's hacker and infosec community the Fahrplan is the practical backbone of the Congress: it is the artefact people use to plan their trip, pick talks, and build third-party schedule apps. Its release also signals that the conference programme has been finalised and the event is imminent, making it an annual milestone for the community. The Fahrplan is published online with a machine-readable JSON feed that has historically powered tools such as the F-Droid 'Congress Schedule' Android app and CLI readers like pyfahrplan and fahrplan-reader. Commenters note the HTML page is hard to scan, so an easier-to-read tabular version of the schedule was shared alongside the official one.

hackernews · qwertox · Dec 20, 10:20 · [Discussion](https://news.ycombinator.com/item?id=50975293)

**Background**: The Chaos Computer Club (CCC) is Europe's largest association of hackers, founded in 1981 and registered in Germany with around 7,700 members. Its annual Chaos Communication Congress, held in late December, is one of the largest and most influential hacker gatherings in the world; the '40C3' name follows the numbering scheme that counts congresses in this series. The Fahrplan (German for 'timetable') is the official schedule of talks and workshops, and in recent years the CCC has noted that the Congress has outgrown its long-time venue, the CCH in Hamburg, prompting a move.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club">Chaos Computer Club - Wikipedia</a></li>
<li><a href="https://events.ccc.de/en/2026/07/02/were-moving/">40 C 3 is moving. Just around the corner. Come and help pack up</a></li>
<li><a href="https://f-droid.org/packages/info.metadude.android.congress.schedule/">39C3 Schedule | F-Droid - Free and Open Source Android App...</a></li>

</ul>
</details>

**Discussion**: Sentiment is overwhelmingly enthusiastic — one commenter calls it 'the best computing event of the year' — but tempered by frustration about ticket scarcity, with one long-time attendee reporting failure across all three presales. Others contributed practical value by linking the official events.ccc.de page and a more readable tabular version of the schedule.

**Tags**: `#chaos-communication-congress`, `#conference`, `#security`, `#hacker-culture`, `#event-schedule`

---

<a id="item-12"></a>
## [Kansas trial links daily blueberry powder to increased cerebral blood flow](https://www.kumc.edu/about/news/news-archive/blueberries-brain-health.html) ⭐️ 5.0/10

A University of Kansas Medical Center clinical trial reported that daily blueberry powder supplementation increased blood flow to brain regions associated with cognition. Sixty-three participants were randomized, 60 completed the intervention, 56 contributed to the regional blood flow analysis, and 51 to the whole-brain analysis, with only one of 12 comparisons reaching statistical significance. The study adds to a growing body of work linking dietary flavonoids and other plant compounds to brain health and cognitive aging, a space where consumers often receive confident advice well ahead of the evidence. It also illustrates the standard of scrutiny nutrition trials face, since a modest, industry-funded study with a single statistically significant comparison is a signal for more research rather than a basis for dietary guidance. Commenters highlighted that the placebo was poorly matched on fiber, with 100 g of blueberry powder containing 22.2 g fiber and 58.4 g sugar versus just 1.14 g fiber and 60 g sugar in the placebo powder, potentially confounding any effect via blood sugar and inflammation. The study was funded by the U.S. Highbush Blueberry Council, and the primary statistical concern is that only 1 of 12 comparisons reached significance without an apparent correction for multiple testing.

hackernews · giuliomagnifico · Dec 20, 16:57 · [Discussion](https://news.ycombinator.com/item?id=50978800)

**Background**: Cerebral blood flow (CBF) is commonly used in cognitive neuroscience as an indirect index of brain activity and vascular health, and it can be estimated through several approaches such as the Fick principle, the central volume principle, Doppler or autocorrelation methods, and newer fiber-based speckle contrast optical spectroscopy. Supplement trials, like pharmaceutical trials, generally rely on randomized controlled designs with a matched placebo to isolate the effect of the active ingredient, and the value of those controls depends heavily on how closely the placebo resembles the treatment. When a study tests many outcomes without adjusting for multiple comparisons, the chance of a spurious significant result rises accordingly.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4914489/">Cerebral blood flow and autoregulation: current measurement ...</a></li>
<li><a href="https://www.nature.com/articles/s42003-023-05211-4">Measuring human cerebral blood flow and brain function with ...</a></li>
<li><a href="https://blog.nutrasmarts.com/blog/types-of-clinical-trial-designs-for-supplements">Clinical Trial Designs for Supplements : A Researcher's Guide</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was broadly skeptical, with commenters filing the result under "further study required" and dissecting the fiber-imbalanced placebo, the shrinking analysis subgroups, the multiple-comparisons problem, and the blueberry industry funding. Others raised open questions, including whether increased flow could also raise hemorrhage risk in those regions, whether frozen, freeze-dried, juiced, or baked forms behave similarly, and whether related species such as the Northwest huckleberry would show comparable effects.

**Tags**: `#nutrition`, `#clinical-trials`, `#brain-health`, `#study-critique`, `#methodology`

---

<a id="item-13"></a>
## [Millions of AI bots are now placing phone calls for people](https://www.bbc.co.uk/news/articles/cm0eve81dlxro?at_medium=RSS&at_campaign=rss) ⭐️ 5.0/10

A BBC Business report documents that AI bots are now making phone calls on behalf of humans "in their millions," and the piece carries an explicit warning about the trend. The coverage is consumer-oriented journalism illustrating how mainstream delegating phone calls to voice AI has become. Handing calls to AI agents moves a large slice of everyday commerce — appointments, reservations, customer service — onto automated voices, affecting the businesses that receive those calls, telecom carriers, and regulators. It also strains consent and disclosure rules as it becomes harder to tell whether a caller is a person or a machine. The BBC item is brief and does not break down which platforms, markets, or failure cases are involved, noting only the scale of adoption and the accompanying caution. The underlying capability — voice agents that can hold real-time conversations — is the same one that powers AI robocalls and voice-cloning scams, so consumer call assistants and fraud look technically similar.

rss · BBC Business · Dec 20, 00:40

**Background**: AI voice agents are software that can understand spoken requests and carry out a phone conversation, often booking appointments or chasing customer service on the user's behalf. Consumer examples now include Google's agentic calling, Meta's Muse agent for US businesses, and smaller services such as Instinct Concierge, typically sold as premium subscriptions. In the United States, the FCC has clarified that AI-generated voices fall under the same rules as traditional prerecorded messages, so businesses generally need prior express written consent for marketing calls, and the Telephone Consumer Protection Act (TCPA) carries steep penalties for violations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.layer3labs.io/comparisons/ai-assistants-that-make-phone-calls">Three AI Assistants That Make Phone Calls for You</a></li>
<li><a href="https://www.famulor.io/blog/fcc-ai-voice-call-consent-rules-what-changes-nov-2026">FCC AI Voice Call Consent Rules: What Changes Nov 2026</a></li>
<li><a href="https://www.pcmag.com/news/metas-muse-ai-agent-now-handles-your-phone-call-chores-for-20-a-month">Meta's Muse AI Agent Now Handles Your Phone Call ... - PCMag</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#voice AI`, `#automation`, `#consumer tech`, `#telecom`

---

<a id="item-14"></a>
## [Australia's Home Affairs Department Offline as AI-Fuelled Cyber-Attacks Hit Kmart, Aldi](https://www.theguardian.com/australia-news/2026/dec/20/home-affairs-aldi-kmart-among-latest-affected-by-cyber-attacks-as-australia-braces-for-more) ⭐️ 5.0/10

Australia's Department of Home Affairs posted a notice on Sunday morning saying it was "responding to a cyber incident affecting a limited number of non-core online services", and took some online forms and portals offline. The disclosure came as hackers continued to hit Australian organisations, with retailers Kmart and Aldi named among the latest victims in a wave of attacks described as AI-fuelled. The fact that the very department responsible for cyber and critical infrastructure resilience was itself forced to take services offline underscores how stretched Australian incident response is amid a multi-week campaign against retailers, banks, logistics and government. With Woolworths, Coles, Kmart, Aldi, Australia Post and National Australia Bank all reporting breaches, consumers face rising fraud and data-exposure risk, and pressure is mounting on regulators and the government to respond. Home Affairs said only a limited number of non-core online services were affected and apologised for the inconvenience, but did not disclose the nature of the intrusion, who was behind it, or how many citizens' records were involved. The BBC and Sky News reported the same wave has also touched Australia Post, National Australia Bank and federal and state government departments, and none of the affected organisations has published a root-cause analysis or technical indicators of compromise.

rss · The Guardian World · Dec 20, 19:07

**Background**: AI-fuelled cyber-attacks refer to attacks that use artificial intelligence or machine learning to automate and accelerate phases of an intrusion — for example generative tools speeding up phishing and social engineering, voice cloning and deepfake video calls used for fraud, and automated scanning for vulnerabilities. Australia's Department of Home Affairs is the federal portfolio responsible for national security, migration and citizenship, border enforcement, and cyber and critical infrastructure resilience, which is why an incident there is treated as especially sensitive. The Australian wave follows similar pressure abroad: in early December 2026, malicious groups hit unemployment systems in at least 17 US states, forcing seven of them to shut down services.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cqp8686d0k52o">Australia : Home Affairs department hacked in wave of cyberattacks</a></li>
<li><a href="https://news.sky.com/story/australias-department-for-national-security-hit-by-cyber-attack-13625974">Australia 's department for national security hit by cyber attack</a></li>
<li><a href="https://theconversation.com/ai-cyberattacks-have-quickly-become-the-norm-how-they-work-and-what-can-be-done-about-them-297585">AI cyberattacks have quickly become the norm – how they work ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#cyber-attacks`, `#Australia`, `#government`, `#retail`

---