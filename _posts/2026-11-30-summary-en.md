---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 33 items, 9 important content pieces were selected

---

**Technology News**
1. [CDN77 post traces hidden TCP throttling to cgroup memory pressure](#item-tech-news-1) ⭐️ 8.0/10
2. [QuixiAI&\#x27;s nvdriver: a clean-room Rust NVIDIA driver for Linux](#item-tech-news-2) ⭐️ 7.0/10
3. [Roc reaches 0.1.0 after eight years of development](#item-tech-news-3) ⭐️ 7.0/10
4. [AlexNot Symbolic ARC-AGI Solver Scores 13.33% on Public Eval](#item-tech-news-4) ⭐️ 7.0/10
5. [ASML and TSMC Plan Larger EUV Photomasks to Double Exposure Throughput](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic sets 14-day frontier-model limit, delays next pretraining](#item-tech-news-6) ⭐️ 7.0/10
7. [Apple signs AP, BBC, CNN and others to ground Siri AI news answers](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Amazon reportedly plans to sell self-developed AI chips to other companies](#item-finance-news-1) ⭐️ 7.0/10
2. [China Imposes Export Controls on Some Legged Robots](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [CDN77 post traces hidden TCP throttling to cgroup memory pressure](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A CDN77 engineering blog post documents a hidden TCP throttling behavior in the Linux kernel that is triggered by cgroup memory pressure rather than by network conditions. As quoted in the discussion, memory reclaim records how many pages it scanned and freed per cgroup; once roughly two megabytes&\#x27; worth of pages have been scanned, the kernel converts that into a ratio, and if less than about 40% of the walked pages were freed, every socket in that cgroup is throttled for one second — a calculation that does not consider how much free memory the machine actually has. The post traces the issue through an nginx deployment, where systemd places each service into its own cgroup and enables default controllers. It is a debugging write-up rather than a kernel change; the mitigation raised in the thread is the \`cgroup.memory=nosocket\` boot parameter, which a commenter describes as acceptable when socket memory counting toward the cgroup limit is negligible.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「How cgroup memory pressure reaches TCP」** The Linux memory controller has accounted socket buffer memory against a cgroup&\#x27;s limit since kernel 4.5, so socket allocations count as part of the group&\#x27;s memory usage. When reclaim inside a cgroup falls short, the kernel sets a pressure flag on the memcg that shrinks every socket buffer in that cgroup, collapsing throughput until pressure clears. Because of that accounting path, the kernel&\#x27;s \`cgroup.memory=nosocket\` boot parameter, which disables socket memory accounting, is directly relevant to this failure mode.

**「What it means in practice」** For teams running nginx or other latency-sensitive services under systemd&\#x27;s per-service cgroups, the throttling means throughput drops can appear even though nothing is wrong with nginx or with the well-known tcp\_rmem, tcp\_wmem, or tcp\_mem settings — the cause sits in cgroup memory reclaim instead. The mitigation discussed is the cgroup.memory=nosocket boot parameter, which disables socket memory accounting; kernel documentation notes it saves per-node memory but &quot;will impact performance,&quot; so it swaps one behavioral change for another rather than restoring default behavior.

**「Community discussion」** Commenters valued the concrete translation of networking concepts into Linux internals, with one highlighting the detail that systemd assigns each service its own cgroup and enables default controllers. A recurring objection was whether the design is unnecessarily complex: one reader asked why memory pressure is detected without reference to the machine&\#x27;s actual free memory, and another questioned whether systemd and cgroups are needed for this setup at all, calling the issue avoidable despite praising the root-cause work.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://www.kernel.org/doc/html/v5.15/admin-guide/kernel-parameters.html">The kernel ’s command-line... — The Linux Kernel documentation</a></li>
<li><a href="https://kernelnewbies.org/Linux_4.5">Linux _4.5 - Linux Kernel Newbies</a></li>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://www.kernel.org/doc/html/v5.2/admin-guide/kernel-parameters.html">The kernel ’s command-line... — The Linux Kernel documentation</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP throttling`, `#cgroups`, `#nginx`, `#performance debugging`

---

<a id="item-tech-news-2"></a>
### [QuixiAI&\#x27;s nvdriver: a clean-room Rust NVIDIA driver for Linux](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

QuixiAI&\#x27;s nvdriver is presented as a clean-room, open-source Rust driver for Nvidia GPUs in the Linux kernel, published on GitHub and discussed on Hacker News. The available material establishes the project&\#x27;s claim and the author&\#x27;s participation in the thread, but not a shipped, feature-complete driver: it does not document supported GPU models, kernel versions, performance, or compatibility. Readers should therefore treat it as an early-stage or unverified implementation rather than a drop-in replacement for Nvidia&\#x27;s driver stack.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Background」** Nvidia already publishes open GPU kernel modules, and a commenter in the thread asked how nvdriver differs, noting that the remaining proprietary parts may be in userland rather than the kernel driver. A clean-room driver is meant to be written without copying the vendor&\#x27;s proprietary source, which makes undocumented hardware behavior the central obstacle.

**「Community Discussion」** Commenters questioned feasibility, with one former AMD GPU-driver developer describing undocumented register settings and “chicken bits” as hard to reproduce without vendor documentation; another asked how nvdriver differs from Nvidia&\#x27;s existing open GPU kernel modules. The author, Eric Hartford of QuixiAI, joined the thread to answer questions.

**Tags**: `#Nvidia`, `#Linux kernel`, `#Rust`, `#open-source drivers`, `#GPU`

---

<a id="item-tech-news-3"></a>
### [Roc reaches 0.1.0 after eight years of development](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc, a functional programming language that has been in development for eight years, has reached version 0.1.0, according to the release post discussed on Hacker News. The supplied material does not include the post&\#x27;s technical details, but commenters report using Roc for the past two years and highlight compilation speed, hot reloading, and error handling.

hackernews · DrDeadCrash · Nov 30, 12:15 · [Discussion](https://news.ycombinator.com/item?id=50698834)

**「Background」** Roc is a functional programming language that spent about eight years in development before reaching this 0.1.0 release. A 0.1.0 version number conventionally marks an early public milestone rather than a stable 1.0 API, so the tag gives outside users a fixed version to evaluate while the language continues to evolve.

**「Impact」** Because 0.1.0 signals an early-stage language, developers considering adoption face the question one commenter raised: whether Roc can yet support sophisticated software such as web servers or GUI applications. The comments offer partial evidence that it can—a screenwriting application and a full-stack web framework are both built on Roc—but no independent compatibility or stability data is provided.

**「Community discussion」** The most substantive disagreement was less about Roc than about the value of language experimentation: one commenter said the rise of LLMs made their years spent on type systems and functional-programming abstractions feel suddenly worthless, while others described concrete, ongoing productivity using Roc. niclas-ahden reported two years of use with fast compilation, hot reloading, and satisfying error handling, and oDot said Roc&\#x27;s design let them keep their screenwriting software stable without fighting the language for speed.

**Tags**: `#Roc`, `#programming languages`, `#functional programming`, `#compilers`, `#open source`

---

<a id="item-tech-news-4"></a>
### [AlexNot Symbolic ARC-AGI Solver Scores 13.33% on Public Eval](https://ncase.me/alexnot-paper/AlexNot2026.pdf) ⭐️ 7.0/10

AlexNot, a pure-symbolic solver for ARC-AGI-1 and ARC-AGI-2, reports a 13.33% score on the ARC-AGI-2 Public Eval in the authors&\#x27; paper. The work also presents a position argument for neuro-symbolic AI, emphasizing symbolic methods&\#x27; logical rigor, interpretability, and ability to run on standard hardware. The 13.33% figure is a public-evaluation result reported by the authors, not an independently verified private-evaluation score.

hackernews · Eamarvac · Nov 30, 12:41 · [Discussion](https://news.ycombinator.com/item?id=50699057)

**「Benchmark context」** ARC-AGI-1 and ARC-AGI-2 are ARC Prize benchmarks of grid-transformation puzzles designed so that solutions cannot simply be memorized from training data; each is scored on a public evaluation set kept separate from a held-out private set, so public and private figures are not directly comparable — a gap commenters raised about the paper&\#x27;s headline comparison. Neural systems have posted much higher public numbers: ARC Prize&\#x27;s writeup of OpenAI&\#x27;s o3 credited it with 75.7% on the ARC-AGI public leaderboard, and a commenter in the current Hacker News thread says the ARC-AGI-2 2026 public leader sits near 88%.

**「Score comparability」** ARC-AGI-2 reports results across separate public, semi-private, and private task sets, and ARC Prize Verified leaderboard entries are evaluated on the semi-private set. That makes AlexNot&\#x27;s 13.33% public-eval score unsuitable for a like-for-like comparison with the private-eval numbers it cites; a semi-private submission would be needed for a directly verified ranking.

**「Community Discussion」** Commenters debated the result&\#x27;s framing: jrflo called the headline misleading for comparing AlexNot&\#x27;s public-eval score with top private-eval scores from 2025 and argued that symbolic solvers still struggle with ARC puzzle types absent from training data, while Lichtso praised the work as evidence that efficient approaches outside neural networks remain to be found.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50699057">AlexNot is a pure - symbolic ARC - AGI -1/ 2 solver | Hacker News</a></li>
<li><a href="https://arcprize.org/blog/oai-o3-pub-breakthrough">OpenAI o3 scores 75.7% on ARC - AGI public leaderboard. | ARC Prize</a></li>
<li><a href="https://arxiv.org/html/2606.31543v1">Modality-Driven Search with Holistic Trace Judging for ARC - AGI - 2</a></li>

</ul>
</details>

**Tags**: `#ARC-AGI`, `#symbolic AI`, `#neuro-symbolic AI`, `#AI benchmarks`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [ASML and TSMC Plan Larger EUV Photomasks to Double Exposure Throughput](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 7.0/10

ASML and TSMC are pushing to enlarge the photomasks used in extreme-ultraviolet \(EUV\) lithography from 6 inches square to 6 inches by 12 inches, a change that by simple area arithmetic could double the productivity of the exposure step. It would be the first update to photomask size specifications in more than 30 years, and the new format is expected to be used for process nodes beyond 2nm. The two companies plan to set up a pilot line for large photomasks by 2031 and to put the new exposure equipment into practical use by 2033. These are early-stage targets rather than demonstrated capabilities, and the report provides no technical detail on how the larger masks would be handled or exposed.

telegram · zaihuapd · Nov 30, 06:42

**「Background」** An EUV photomask carries the circuit pattern that the scanner projects onto a wafer. The industry&\#x27;s existing mask standard is a 6-inch square, a specification unchanged for more than 30 years, and mask blanks, writers, inspection, handling and scanner optics are built around it. Enlarging the mask to 6 inches by 12 inches would double its area, the basis for the reported potential twofold exposure-throughput gain, but it would require coordinated changes across that toolchain.

**「Impact」** If adopted, the 6 × 12-inch reticle would let High-NA EUV scanners print large dies in a single pass rather than stitching multiple exposures, which is the mechanism behind the reported roughly 2x throughput gain. The practical consequence is an ecosystem-wide change: fabs moving to post-2nm nodes would need new exposure tools, larger mask blanks and handling equipment, with a pilot mask line targeted for 2031 and production readiness in 2033, so the shift remains a planning-stage commitment rather than a shipping capability.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.shellcodex.com/articles/12-inch-photomask-supply-chain-shakeup">12 ‑ inch photomasks : how ASML ‑ TSMC will reshape chip supply</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/tsmc-samsung-and-intel-shore-up-support-with-asml-to-deploy-larger-high-na-euv-photomasks-6-12-inch-photomask-transition-may-take-years-despite-unified-effort">TSMC , Samsung, and Intel shore up support with ASML to deploy...</a></li>

</ul>
</details>

**Tags**: `#EUV lithography`, `#semiconductor manufacturing`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-6"></a>
### [Anthropic sets 14-day frontier-model limit, delays next pretraining](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Anthropic CEO Dario Amodei said in a Monday blog post that each model that advances the frontier will not be used for research on developing successor models during its first 14 days, a limit he framed as a speed limit on recursive self-improvement. He said next-generation pretraining has been moved from November to January, a delay of at least six weeks, to strengthen safety protections. Amodei said the delay was not prompted by a safety incident but was a proactive tightening, and that it would be extended if progress by January remains unsatisfactory. The summary also says Anthropic delayed full internal deployment of a frontier model and recently paused public release of a new frontier model.

telegram · zaihuapd · Nov 30, 15:15

**「Earlier “pacing” argument」** Amodei’s post is a sequel—titled “Part 2”—to an earlier “We Must Pace the Frontier” essay that, according to ZeroHedge’s account, argued AI progress should slow enough for safety measures to keep up. The new 14-day restriction applies that logic to “recursive self-improvement,” the feedback loop in which one model’s improved capabilities are used to build the next.

**「What it means」** Teams and customers waiting on Anthropic&\#x27;s next frontier model should plan for later availability: pretraining now starts in January at the earliest, and Amodei said the company may extend the delay if it is not satisfied with safety and security progress by then. Inside the company, the 14-day rule also barred researchers from using each newly trained frontier model in successor-model work during that window, and Anthropic has additionally paused public releases of new frontier models.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.zerohedge.com/ai/singularity-watch-anthropic-halts-next-model-until-january-wants-everyone-leashed-ai-builds">&quot;Skynet With A Press Office&quot;: Backlash Erupts After Anthropic Halts...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1046511/anthropic-ceo-dario-amodei-ai-slowdown">Anthropic ’s CEO is still calling for someone to put the brakes on AI</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI safety`, `#frontier models`, `#recursive self-improvement`, `#AI governance`

---

<a id="item-tech-news-7"></a>
### [Apple signs AP, BBC, CNN and others to ground Siri AI news answers](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 7.0/10

Apple announced on Nov. 30 that it has signed commercial agreements with the Associated Press, BBC, CNN, The Guardian, ABC \(Australia\), Chosun Ilbo and The Globe and Mail to let Siri AI use their past reporting and breaking news to answer current-events questions with links to the original articles. Apple said it plans to add more partners, including regional news organizations, as Siri AI becomes available to more users. The announcement did not disclose financial terms or a launch date, and it describes a planned capability rather than a demonstrated Siri feature.

telegram · zaihuapd · Nov 30, 16:15

**「Background」** AI assistants answering current-events questions need timely source material and a way to attribute it; licensing news archives and feeds is one way to supply that material without treating publisher content as free input. Apple’s partners are providing both past reporting and breaking news for retrieval-style answers.

**「Impact」** For publishers, the agreements create a licensed route into Siri answers and outbound links, but Apple disclosed no financial terms, revenue split, or how often Siri will surface a given outlet, so the commercial effect is not yet measurable.

**Tags**: `#Apple`, `#Siri`, `#AI news licensing`, `#media partnerships`, `#generative AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Amazon reportedly plans to sell self-developed AI chips to other companies](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

Amazon reportedly plans to sell its self-developed AI chips to other companies, with CEO Andy Jassy saying direct sales could support a $50 billion annual business, according to Bloomberg. Executives said the chip unit grew more than 100% year over year and could double to $100 billion by late 2027 at that pace, while Jeff Bezos called it a possible fourth major pillar after Prime, the online store and AWS.

telegram · zaihuapd · Nov 30, 05:55

**「Background」** Amazon had previously mainly rented out access to its self-designed chips rather than selling them, so the reported plan marks a shift from a usage-based model to direct hardware sales.

**Tags**: `#Amazon`, `#AI chips`, `#semiconductors`, `#business strategy`

---

<a id="item-finance-news-2"></a>
### [China Imposes Export Controls on Some Legged Robots](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry said on Monday, Nov. 30, that it will impose export controls on some advanced legged robots and related components and software, citing national security. Under the new rules, exporters must first obtain a license to sell such products overseas; the ministry said the controls cover items usable for military purposes such as reconnaissance and bomb disposal, as well as products with civilian and military uses.

telegram · zaihuapd · Nov 30, 15:45

**「Background」** Legged robots are machines that walk on legs rather than wheels, and the Commerce Ministry says some advanced models and their parts and software have military uses such as reconnaissance and bomb disposal, alongside civilian ones — the &quot;dual-use&quot; characteristic that export licensing rules are meant to cover.

**「Impact」** Chinese exporters of advanced legged robots and their parts and software must now obtain a licence before any overseas sale, and foreign buyers using such machines for civilian tasks — inspection, logistics or research — face added delay and uncertainty because the controls also cover items classed as dual-use, meaning usable for both civilian and military purposes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dual-use_technology">Dual - use technology - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#robotics`, `#China trade policy`, `#dual-use technology`, `#national security`

---