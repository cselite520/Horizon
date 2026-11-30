---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 33 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Linux 内核隐藏 TCP 限速的调试记录](#item-tech-news-1) ⭐️ 8.0/10
2. [QuixiAI 发布净室开源 Rust Nvidia 内核驱动 nvdriver](#item-tech-news-2) ⭐️ 7.0/10
3. [Roc 发布 0.1.0，八年开发迎来新版本](#item-tech-news-3) ⭐️ 7.0/10
4. [AlexNot 纯符号 ARC-AGI 求解器公开评测得分 13.33%](#item-tech-news-4) ⭐️ 7.0/10
5. [阿斯麦与台积电拟扩大 EUV 光掩模尺寸](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 设 14 天限制并推迟下一代模型预训练](#item-tech-news-6) ⭐️ 7.0/10
7. [苹果签约多家媒体，Siri AI 将引用报道答时事](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [亚马逊拟对外出售自研 AI 芯片，贝索斯称或成第四大业务支柱](#item-finance-news-1) ⭐️ 7.0/10
2. [中国对部分腿式机器人相关物项实施出口管制](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 内核隐藏 TCP 限速的调试记录](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

一篇调试长文记录了 nginx 服务在 Linux 上遇到的隐藏 TCP 限速，并将根因指向 cgroup 内存压力：内存回收按 cgroup 统计扫描页数和回收页数，当扫描量达到约 2MB 且回收比例低于约 40% 时，该 cgroup 内所有套接字会被限速约一秒。评论引述的原文还指出，这一判断不参考机器实际空闲内存，因此即使系统内存充足也可能触发。文中场景是 nginx 由 systemd 作为服务启动，systemd 将其放入独立 cgroup 并启用默认控制器。该记录描述的是对既有内核行为的排查，而非新版本发布或官方修复。

hackernews · josefinaspidlen · 11月30日 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**「背景」** Linux 的 cgroup 内存控制器会将套接字内存计入对应 cgroup；Linux 4.5 的内核更新中已包含对内存控制器中套接字内存使用的更完善控制。文章所调试的机制是：当 cgroup 内内存回收不足并触发 memcg 压力标志时，内核会收缩该 cgroup 中所有套接字缓冲区，从而造成吞吐量骤降。

**「影响与规避」** 对在 systemd cgroup 下运行 nginx 等服务的团队，内存回收扫描约 2MB 后若释放比例低于约 40%，该 cgroup 内所有 socket 会被限流 1 秒，即使机器仍有空闲内存；排查时不应只检查 tcp\_rmem、tcp\_wmem 或 nginx 缓冲配置。评论中提出的临时规避是启动参数 cgroup.memory=nosocket，但它会关闭 socket 内存记账，使这部分内存不再计入 cgroup 限额，内核文档还提示可能影响性能，采用前需权衡。

**「社区讨论」** 有读者称目前可用启动参数 \`cgroup.memory=nosocket\` 绕过，让套接字内存不计入 cgroup 限额，并认为这部分通常可忽略；也有人质疑为何内存压力判断不看空闲内存，以及是否真的需要 systemd/cgroups 带来的复杂度。另有评论肯定这类把网络概念落到 Linux 实现细节的调试文章很有价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://kernelnewbies.org/Linux_4.5">Linux _4.5 - Linux Kernel Newbies</a></li>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://www.kernel.org/doc/html/v5.2/admin-guide/kernel-parameters.html">The kernel ’s command-line... — The Linux Kernel documentation</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#TCP throttling`, `#cgroups`, `#nginx`, `#performance debugging`

---

<a id="item-tech-news-2"></a>
### [QuixiAI 发布净室开源 Rust Nvidia 内核驱动 nvdriver](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

QuixiAI 在 GitHub 上线 nvdriver，称其为面向 Nvidia GPU 的净室、开源 Rust Linux 内核驱动；作者 Eric Hartford 也在 Hacker News 讨论中出面答疑。在提供的材料中，尚无代码完成度、支持的 GPU 型号、性能数据，以及净室流程或许可证的独立说明。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**「背景」** 净室开发指在不复制厂商专有源码的前提下重写实现，以降低版权和商业秘密风险；对 Linux 内核驱动来说，还要满足内核的许可证与合入规则。GPU 驱动尤其依赖厂商未公开的硬件初始化序列和寄存器配置，这也是判断此类项目难度的关键背景。

**「影响」** 对使用 GV100 等多卡旧世代 Nvidia 硬件的用户，评论显示他们对替代内核驱动有实际兴趣；但在支持列表、构建说明和许可证明确前，不应据此安排生产迁移。

**「社区讨论」** 评论区的核心争议是可行性：一位曾参与 AMD GPU 驱动工作的用户指出，驱动中包含大量未公开、只在特定操作序列后才暴露问题的寄存器细节，净室重写很难覆盖；也有人追问 Nvidia 已有官方 open-gpu-kernel-modules，nvdriver 的差异究竟何在。另有 GV100 多卡用户表达兴趣，显示旧卡支持是实际诉求之一。

**标签**: `#Nvidia`, `#Linux kernel`, `#Rust`, `#open-source drivers`, `#GPU`

---

<a id="item-tech-news-3"></a>
### [Roc 发布 0.1.0，八年开发迎来新版本](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

函数式编程语言 Roc 发布 0.1.0，发布文章称该项目已开发八年。现有信息未列明此次版本的具体语言特性、平台支持或升级兼容性；社区反馈主要集中在编译速度、热重载和错误处理等开发体验上。

hackernews · DrDeadCrash · 11月30日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=50698834)

**「背景」** Roc 是一个函数式编程语言，开发已持续八年。此次 0.1.0 发布使它从长期处于早期开发阶段的项目，进入带有正式 0.1 版本号的阶段，因此引起编程语言和编译器社区的关注。

**「影响」** 对考虑采用的开发者来说，Roc 0.1.0 的可参考证据主要是早期使用者的项目经验；在缺乏正式兼容性说明的情况下，现有代码能否作为稳定生产基础仍需自行验证。

**「社区讨论」** 评论者对 Roc 的体验多为正面：一位使用两年的开发者称编译速度快、热重载体验好、错误处理令人满意，并用它开发了 Joy Web 框架；另一位开发者称其编剧软件 Bliss Writer 因 Roc 更容易获得性能而保持稳定。也有评论者表示，LLM 的兴起让他对编程语言研究的意义产生动摇，另有人对试用尚处婴儿期的语言能否支撑 Web 服务器或 GUI 等复杂软件持保留态度。

**标签**: `#Roc`, `#programming languages`, `#functional programming`, `#compilers`, `#open source`

---

<a id="item-tech-news-4"></a>
### [AlexNot 纯符号 ARC-AGI 求解器公开评测得分 13.33%](https://ncase.me/alexnot-paper/AlexNot2026.pdf) ⭐️ 7.0/10

论文作者提出 AlexNot，一个面向 ARC-AGI-1 和 ARC-AGI-2 的纯符号求解器，并以此支持从纯神经模型转向神经符号 AI 的主张。论文报告 AlexNot 在 ARC-AGI-2 公开评测集上得分 13.33%，这是公开评测成绩，不是私有评测结果。社区评论批评该对比把这一公开分数与 2025 年其他系统排名前三的私有评测分数并列，容易造成误导，并指出符号求解器仍难处理完全未见过的题型。

hackernews · Eamarvac · 11月30日 12:41 · [社区讨论](https://news.ycombinator.com/item?id=50699057)

**「背景」** ARC-AGI 是一个用来测试程序能否解决此前未见的抽象推理题目的基准，其中公开评测集包含 400 道题；组织方另有一套不公开的私有评测集，所以两者的分数不能直接互换（tool-2-2）。AlexNot 论文给出的 13.33% 是公开评测成绩，但论文把它与 2025 年私有评测的前三名成绩并列比较；Hacker News 上的评论因此指出，这种比较并不对等（tool-2-1）。另外，这里所称的“纯符号”路线，是指求解器依靠显式规则与搜索处理题目，并不依赖训练大规模神经网络权重；这与当前主流的神经模型方法形成对照。

**「评测口径影响可比性」** 对打算据此评估符号方法进展的开发者而言，关键限制在于 13.33% 取自 ARC-AGI-2 的公开评测集，而 ARC Prize 认证榜的成绩按官方验证流程在半私有集上报告，公开集分数不能直接与他人半私有或私有集的成绩并列比较；公开集规模更大，半私有集则专门用于检验过拟合。若要主张与前沿方案同级，应先在半私有集上完成官方验证再作对比。

**「社区讨论」** 评论者 Lichtso 称赞这项工作，认为它和 Gaussian splatting 一样说明神经网络与深度学习之外仍有更高效的解法；jrflo 则质疑公开评测与私有评测并列的比较方式，并强调 ARC 的难点是全新题型。另有开发者 hun-nemethpeter 表示自己也在用符号编程语言构建 ARC-AGI 求解器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50699057">AlexNot is a pure - symbolic ARC - AGI -1/ 2 solver | Hacker News</a></li>
<li><a href="https://arcprize.org/blog/oai-o3-pub-breakthrough">OpenAI o3 scores 75.7% on ARC - AGI public leaderboard. | ARC Prize</a></li>
<li><a href="https://arcprize.org/blog/oai-o3-pub-breakthrough">OpenAI o3 scores 75.7% on ARC - AGI public leaderboard . | ARC Prize</a></li>
<li><a href="https://arxiv.org/html/2606.31543v1">Modality-Driven Search with Holistic Trace Judging for ARC - AGI - 2</a></li>

</ul>
</details>

**标签**: `#ARC-AGI`, `#symbolic AI`, `#neuro-symbolic AI`, `#AI benchmarks`, `#AI safety`

---

<a id="item-tech-news-5"></a>
### [阿斯麦与台积电拟扩大 EUV 光掩模尺寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 7.0/10

据日经中文网报道，阿斯麦与台积电正推动将 EUV 光刻设备所用光掩模从 6 英寸见方扩大至 6 英寸×12 英寸，这将是该规格 30 多年来的首次更新。报道按尺寸简单推算，曝光工序的生产效率可达原来的 2 倍，新规格预计用于 2 纳米之后的制程。两家公司计划在 2031 年前设立大型光掩模试制线，并在 2033 年前实现新型曝光设备实用化；这些仍属早期规划，并非已经量产的能力。

telegram · zaihuapd · 11月30日 06:42

**「背景」** 光掩模是 EUV 光刻中承载电路图案的母版，其尺寸决定单次曝光可覆盖的图形范围。现行 6 英寸见方规格已沿用 30 多年，此次讨论的 6 英寸 × 12 英寸方案正是对这一基础尺寸的首次调整。

**「影响：掩模生态需整体改造」** 若 6 英寸 × 12 英寸掩模（业内常称“12 英寸掩模”）落地，受影响的不只是曝光机：掩模写入、缺陷检测、薄膜（pellicle）以及厂内搬运与存储设备都要适配更大尺寸。Tom&\#x27;s Hardware 指出，即便 ASML、台积电、三星、英特尔等厂商联手推动，这一转换仍可能耗时数年，与报道中 2031 年前建试制线、2033 年前实用化的节奏相符。对芯片设计方而言，更大的曝光场意味着有望一次曝光打印更大芯片，从而减少拼接（stitching）带来的设计与良率约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/tsmc-samsung-and-intel-shore-up-support-with-asml-to-deploy-larger-high-na-euv-photomasks-6-12-inch-photomask-transition-may-take-years-despite-unified-effort">TSMC , Samsung, and Intel shore up support with ASML to deploy...</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductor manufacturing`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-6"></a>
### [Anthropic 设 14 天限制并推迟下一代模型预训练](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Anthropic 首席执行官 Dario Amodei 在博客文章中表示，公司每训练出一个推进前沿的模型，头 14 天内不会把它用于开发后续模型的研究，以限制“递归自我改进”的速度。他还称，下一代模型的预训练已从 11 月推迟到 1 月，至少延后六周，用于加强安全防护；这不是因为发生了安全事件，而是公司主动提高标准，若到 1 月进展仍不理想还可能继续推迟。公司同时推迟了一款前沿模型的全面内部部署，并在近期暂停了新前沿模型的公开发布。上述内容来自 Amodei 博文的二手摘要，属于公司宣布的政策安排，尚缺独立验证的执行细节。

telegram · zaihuapd · 11月30日 15:15

**「背景」** 阿莫迪的这篇文章是《We Must Pace the Frontier》的续篇；据 ZeroHedge 的评论，他在 9 月的前文中已主张，AI 进展应放慢到安全措施能跟上的程度。所谓递归自我改进，是指模型提升自身能力后，再用这些能力继续改进下一代模型，这正是 14 天限制所针对的环节。

**「影响」** 对计划接入 Anthropic 新前沿模型的外部开发者和企业而言，近期公开发布已暂停，一款前沿模型的全面内部部署也被推迟，相关集成与上线时间需相应顺延。由于下一代模型预训练至少推迟六周，且若 1 月安全进展不达标还可能继续延期，采购、评测和部署计划不应假定届时即可恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/singularity-watch-anthropic-halts-next-model-until-january-wants-everyone-leashed-ai-builds">&quot;Skynet With A Press Office&quot;: Backlash Erupts After Anthropic Halts...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1046511/anthropic-ceo-dario-amodei-ai-slowdown">Anthropic ’s CEO is still calling for someone to put the brakes on AI</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html">Anthropic delays pretraining of next AI model until January: Amodei</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI safety`, `#frontier models`, `#recursive self-improvement`, `#AI governance`

---

<a id="item-tech-news-7"></a>
### [苹果签约多家媒体，Siri AI 将引用报道答时事](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 7.0/10

苹果 11 月 30 日宣布与美联社、BBC、CNN、《卫报》、澳大利亚广播公司、韩国《朝鲜日报》和加拿大《环球邮报》等新闻机构达成商业协议。Siri AI 将可参考这些媒体的过往报道和突发新闻回答时事问题，并在答案中附上原文链接。苹果称，随着 Siri AI 向更多用户开放，计划增加合作媒体，包括地区性新闻机构。现有信息未包含协议金额、Siri AI 的具体上线时间或覆盖范围，因此这仍是已宣布的合作计划，而非已全面上线的功能。

telegram · zaihuapd · 11月30日 16:15

**「背景」** Siri 是苹果的语音助手；要让 AI 回答时事问题，需要接入可授权的新闻内容，并处理来源标注与链接回原文的问题。苹果此次通过与多家媒体逐一签约来获得这类内容。

**「影响」** 对合作媒体而言，其报道会成为 Siri AI 的引用来源并附带原文链接；对用户而言，时事答案可跳转到原文核对。由于苹果尚未公布上线时间和覆盖范围，非合作媒体及部分地区用户何时能获得这类答案仍不确定。

**标签**: `#Apple`, `#Siri`, `#AI news licensing`, `#media partnerships`, `#generative AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [亚马逊拟对外出售自研 AI 芯片，贝索斯称或成第四大业务支柱](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

据彭博社报道，亚马逊计划向其他企业出售自研 AI 芯片；CEO 贾西称，若改为直接销售，该芯片部门可能对应年规模 500 亿美元的业务。贝索斯认为，这项业务有望成为继 Prime 会员、在线商城和 AWS 之后的第四大支柱。

telegram · zaihuapd · 11月30日 05:55

**「背景」** 亚马逊此前主要通过旗下云服务 AWS 出租自研 AI 芯片的使用权，而非直接售卖芯片；若改为对外销售，意味着其芯片业务从提供云端算力转向出售硬件。

**「潜在影响」** 若该计划落实，采购 AI 芯片的云服务商与 AI 开发企业将多一个英伟达、AMD、谷歌之外的供应商选项；不过“有能力挑战”这一说法来自亚马逊高管，目前尚无外部客户或订单披露。

**标签**: `#Amazon`, `#AI chips`, `#semiconductors`, `#business strategy`

---

<a id="item-finance-news-2"></a>
### [中国对部分腿式机器人相关物项实施出口管制](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

中国商务部 11 月 30 日宣布，以国家安全为由对部分先进腿式机器人及相关零部件和软件实施出口管制，出口商向海外销售这类产品前须申请许可证。新规涵盖可用于侦察、排爆等军事用途以及具有军民两用特性的产品。

telegram · zaihuapd · 11月30日 15:45

**「背景」** 出口管制是指国家对列入管制清单的物项实行出口许可管理，企业须先取得许可证才能对外销售；此次被列管的是可用于侦察、排爆等军事用途，或同时具备民用与军用价值的“军民两用”腿式机器人及其零部件和软件。

**「影响」** 新规直接影响向海外销售先进腿式机器人的中国出口商：此类军民两用产品须先取得许可证才能出货，对军事侦察、排爆等用途的限制尤为明确，相关订单和交付节奏可能因此受阻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dual-use_technology">Dual - use technology - Wikipedia</a></li>

</ul>
</details>

**标签**: `#export controls`, `#robotics`, `#China trade policy`, `#dual-use technology`, `#national security`

---