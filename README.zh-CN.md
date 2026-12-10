# Awesome MiniMax M4

[English](README.md) | 中文

MiniMax 于 2026 年 12 月 3 日发布的 **MiniMax-M4** 资源清单：2.74 万亿参数、原生多模态的开放权重 MoE 模型，以及随它一起交付的推理栈（MSA2 稀疏注意力、MFlashKV 把 KV 缓存放到 SSD）。

最后检查：2026 年 12 月 11 日。M4 发布才两周，权重仍未放出，这份清单会持续增补；下列条目在检查日均可访问。

## 目录

- [M4 是什么](#m4-是什么)
- [模型信息](#模型信息)
- [官方资源](#官方资源)
- [架构与推理](#架构与推理)
- [API、SDK 与工具](#apisks-与工具)
- [基准与评测](#基准与评测)
- [上手与部署](#上手与部署)
- [分析与评测文章](#分析与评测文章)
- [前代模型](#前代模型)
- [已知问题](#已知问题)
- [贡献](#贡献)
- [许可证](#许可证)

## M4 是什么

M4 是 MiniMax 的旗舰模型：稀疏 MoE，总参数 2.74 万亿，单 Token 激活 660 亿，100 万 Token 上下文，原生支持文本与图像输入。技术报告围绕一个约束展开——HBM 带宽和容量不够用——给出的答案是架构层面的：重写稀疏注意力（MSA2），把每 Token 的 KV 缓存压到原来的约四分之一；以及 MFlashKV，把绝大部分 KV 缓存放在 NVMe SSD 上，HBM 只留热点块和索引。

除了参数量，还有两点值得关注。第一，它在一个异构集群上训练和推理，包括华为昇腾 950DT 和阿里平头哥真武 M890，报告给出了对标英伟达的单芯吞吐数据。第二，MFlashKV 在发布五天后（12 月 5 日）就以 MIT 许可开源，所以即使权重还没放出来，推理路径已经可以读、可以复现。

## 模型信息

| 项目 | 数值 |
|---|---|
| 发布时间 | 2026 年 12 月 3 日（API、M Plan 订阅、MiniMax Code 同日上线） |
| 总参数 / 激活参数 | 2.74T / 单 Token 66B |
| 架构 | 68 层，前 4 层 dense，其余 MoE；每层 384 个路由专家 + 1 个共享专家，Top-4 路由 |
| 上下文 | 输入 100 万 Token；部分网关支持最多 512K 输出 |
| 模态 | 原生多模态：文本与图像输入，文本输出 |
| 推理 | 始终开启；五档强度（low / medium / high / xhigh / max），默认 max |
| 注意力 | 全部 68 个注意力层使用 MSA2 |
| KV 卸载 | MFlashKV：KV 块放 NVMe SSD，热点块与索引留 HBM |
| 训练硬件 | 异构：华为昇腾 950DT、平头哥真武 M890 |
| RL 方案 | 先 scale-out 再 scale-in，用多教师同策略蒸馏（MOPD）合并；RL 算力约为预训练的 20% |
| 价格（海外） | 输入 $0.80 / 百万 Token，输出 $3.10，缓存输入 $0.05 |
| 价格（国内） | 输入 ¥5 / 百万 Token，输出 ¥20，缓存读取 ¥0.3 |
| 权重 | 官方称开放权重；截至 2026 年 12 月 11 日尚未发布 |

## 官方资源

- [MiniMax M4 发布文（英文）](https://www.minimax.io/blog/m4) - 定位、基准图、定价，以及“安全评测后开放权重”的表述。
- [MiniMax M4 发布文（中文）](https://www.minimax.cn/blog/m4) - 中文原文，图表相同，国产算力适配部分更详细。
- [MiniMax-M4 技术报告](https://arxiv.org/abs/2612.11484) - 78 页报告：MSA2、MFlashKV、RL 的 scale-out/scale-in，以及昇腾 950DT 对 GB300 的单芯吞吐。
- [MiniMax-AI/MiniMax-M4（GitHub）](https://github.com/MiniMax-AI/MiniMax-M4) - 官方仓库；目前只有报告和基准图，没有权重。
- [MiniMax API 文档](https://platform.minimax.io/docs) - 托管 API 入口，含兼容 OpenAI 与 Anthropic 协议的端点。
- [Chat completions 接口文档](https://platform.minimax.io/docs/api-reference/text-chat) - 请求结构、推理强度控制、流式返回。
- [MiniMax 定价页](https://www.minimax.io/price) - 现行价目，含缓存输入价格——长上下文经济性主要靠它。
- [MiniMax Code](https://code.minimax.io) - 与 M4 同日上线的 Agent 产品，也是官方自己的参考客户端。
- [OpenRouter：minimax/minimax-m4](https://openrouter.ai/minimax/minimax-m4) - 第三方网关页面，可看实时价格、上下文上限与供应商路由。

## 架构与推理

- [MFlashKV 论文](https://arxiv.org/abs/2612.09588) - 面向稀疏注意力的模型—存储协同设计，在 HBM–SSD 层级上服务 3T 级生产模型。
- [MiniMax-AI/MFlashKV（GitHub）](https://github.com/MiniMax-AI/MFlashKV) - MIT 许可的 NVMe I/O 引擎，含 CUDA 与昇腾两条路径；需要 Hopper 及以上配 RoCEv2，或昇腾 950，并配专用 SSD。
- [StorageReview：MFlashKV 用 SSD 服务 KV 缓存，延迟等同全 HBM](https://www.storagereview.com/news/minimax-mflashkv-open-source-kv-cache-nvme-ssd) - 第三方解读 14.2 ms 中位单 Token 时延与每 GB 成本对比。
- [Pandaily：MFlashKV 开源，支持昇腾 950DT](https://pandaily.com/minimax-mflashkv-opensource-ssd-kv-cache) - 指出这是推理基础设施而非新模型，并说明热块/冷块的划分方式。
- [Habr（Selectel）：MFlashKV 如何把 KV 缓存搬到 SSD](https://habr.com/ru/companies/selectel/articles/1117970/) - 目前最细的第三方技术拆解，讲清 4 KiB 块协议和内核模块。
- [搜狐：深度拆解 M4 技术报告](https://m.sohu.com/a/1110459183_115128/) - 逐项讲 MSA2、MOPD，以及昇腾与 GB300 的硬件对比数字。
- [环球网：3T 级模型在国产芯片上高效推理](https://quality.huanqiu.com/article/4UHv4qSy43H) - 给出预填充 4.48 倍、解码 8 倍，以及 RL 占预训练 20% 算力的说法。

## API、SDK 与工具

- [OpenRouter 模型页](https://openrouter.ai/minimax/minimax-m4) - 原生支持 M4；无需 MiniMax 账号即可与其他供应商做 A/B 对比。
- [SandBase 的 M4 卡片与发布解读](https://blog.sandbase.ai/minimax-m4-official-launch/) - 原生支持 M4；把 12 月 4 日“已确认”和“仍未发布”的部分分开列。
- [MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - 前代工具：面向 MiniMax 语音与视频 API 的 MCP 服务，不提供 M4 文本能力。
- [MiniMax 开放平台控制台](https://www.minimax.io/platform) - 前代界面，用于密钥与用量管理，M4 发布未改动。

## 基准与评测

- [Terminal-Bench 榜单](https://www.tbench.ai/leaderboard) - 56.6 分那条 Terminal Bench 4.1 的公开榜，可核对 M4 是否标注为自报成绩。
- [AI Tools Review：M4 是不是最强开源模型](https://aitoolsreview.co.uk/insights/minimax-m4) - 把 46.7 的 Artificial Analysis 智能指数与单任务成本并列，并指出权重仍写着“coming soon”。
- [VEGA：M4 基准交叉核对](https://vega.chat/blog/minimax-m4) - 把 FrontierCode、Terminal Bench、SWE-Marathon、SWE-bench Multimodal、OSWorld 与闭源模型并列，并说明这些数字来自不同配置。
- [东方财富：M4 27 项开源评测登顶](https://pdf.dfcfw.com/pdf/H3_AP202612101832582115_1.pdf) - 券商研报，汇总 30 项基准、五档推理强度与被弱化的 Cyber 版本。
- [CLAW 期刊：M4 技术摘要](https://da-claw-journal.sea-lion.ai/research/minimax-m4-2-74t-moe-msa2-mflashkv-open-weight-1m-context-scale-out-scale-in-rl-2026-12-04) - 简明工程解读，讲清 MSA2 的四项改动与 KV 占用降为四分之一。

## 上手与部署

- [DEV：权重还没放出来时怎么“本地跑”M4](https://dev.to/alanwest/how-to-run-minimax-m4-locally-no-weights-yet-and-4-bit-needs-14-tb-1e5c) - 算清 2.74T 模型 4 bit 约需 1.4 TB 显存，并说明这周实际该跑什么。
- [Authon：M4 本地运行与显存测算](https://blog.authon.dev/minimax-m4-run-locally-memory-benchmarks) - 给出今天可用的 vLLM、SGLang 命令（针对 M3），以及调用托管 API 前要注意的隐私问题。
- [DEV：Qwen 4 能下载，M4 还只是承诺](https://dev.to/ibrahim_moustafa_0b93eaa8/qwen-4-is-downloadable-minimax-m4-is-a-promise-hc0) - 用五个问题区分“真开源”和“发布会”，并以 12 月 4 日的 M4 仓库为例。

## 分析与评测文章

- [Hacker News 讨论摘要](https://hn-tldr.com/posts/50747624) - 决定社区观感的那条讨论：对 M2/M3 跑分过拟合的质疑、对价格的认可，以及提示词隐私问题。
- [AFeng：靠硬盘省显存，真能少用英伟达吗](https://afengblog.com/blog/minimax-m4-mflashkv-ascend-inference-inflection) - 认为 SSD 分层才是重点，但权重未放出限制了当下影响。
- [Core i10：国产芯片上的 2.74T，$0.80 定价](https://corei10.com/2026/12/05/minimax-m4-price-huawei-chips-open-weights/) - 紧凑的架构与定价拆解，含五档推理强度。
- [GIGAZINE：来自中国的 2.74T 模型](https://gigazine.net/gsc_news/en/20261204-minimax-m4/) - 日文报道，附官方对 Claude 各档的单 Token 成本对比。
- [开源中国：M4 发布](https://www.oschina.net/news/504057) - 中文开发者社区综述，含安全能力披露与 Cyber 版本。
- [财新 GPT 周报](https://www.caixin.com/2026-12-04/102511890.html) - 把 M4 与同周 DeepSeek 昇腾推理代码开源、Anthropic 暂停训练放在一起看。

## 前代模型

以下不是 M4 原生，但 M4 权重未放出，且这条产品线能解释它的架构选择。

- [MiniMax-M3 模型卡](https://huggingface.co/MiniMaxAI/MiniMax-M3) - 428B，今天就能下载并用 vLLM 或 SGLang 跑起来的那一代。
- [MiniMax-AI/MiniMax-M2](https://github.com/MiniMax-AI/MiniMax-M2) - 上一代，仓库内附部署指南。
- [MiniMax-AI/MiniMax-M1](https://github.com/MiniMax-AI/MiniMax-M1) - 该系列第一个开放权重的混合注意力推理模型。
- [MiniMax-AI/MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - 前 M4 时代的语音、视频工具，别指望这里有 M4 文本端点。

## 已知问题

- **权重尚未发布。** 截至 2026 年 12 月 11 日，GitHub 仓库只有技术报告和基准图。官方称需先完成内部与第三方安全评测，将在“数周内”释放。
- **基准为厂商自报。** “30 项中 27 项第一”来自 MiniMax 自己的评测表。Hacker News 上有用户指出 M2、M3 存在跑分过拟合，独立复测出来前不宜当作定论。
- **能力被有意削弱。** 官方称内部测试发现较强的攻击性安全能力，因此弱化了公开版本的网安能力，另设需审核的 Cyber 版本。
- **数据处理问题未闭环。** 2026 年 11 月 OpenRouter 的一则通知（在发布讨论中被反复引用）称，发往 MiniMax 端点的提示词里嵌入的测试 URL 在 40 至 130 小时后被第三方访问；MiniMax 表示自 10 月 22 日起已启用零数据留存。
- **MFlashKV 对硬件有硬要求。** 需 Hopper 及以上配 RoCEv2，或昇腾 950，另加专用 NVMe 盘，普通工作站跑不了。

## 贡献

提 PR，一行一条：`- [标题](链接) - 一句话说明它是什么、为什么该收。` 要求：链接可访问；内容与 M4 或其推理栈相关（前代材料需明确标注）；描述要补充标题之外的信息。厂商营销页、通稿转载、链接农场不收。请注明所属分类，以及是否 M4 原生。

## 许可证

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。清单本身进入公有领域，所链资源各自遵循其原有许可。

## 推广

bestapi.fugue.pro 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

本段为推广内容，不影响清单的收录标准。

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。
