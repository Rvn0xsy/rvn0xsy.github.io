---
title: "从自我分析到极致对齐"
date: 2026-12-31
description: 记录近一年使用 Coding Agent 的踩坑、反思与极致对齐的过程。
url: /archivers/2026-12-31/coding-agent-efficiency
tags: [AI相关, 效率]
---

## 0x00 前言

在这一年里我尝试了许多Coding Agent，每天会去刷 Github热榜、X 推荐，选择一直在变：`Claude Code -> Codex -> Pi -> Oh-my-pi`，最后我常用的Coding Agent落在了开箱即用的`Oh-my-pi`，后续简称`omp`。有时候我会去想为什么那些用AI提速达到顶点的人是怎么做到的，我在多数情况下还是不够信任AI，日常的AI话说就是不够“降临”，即便是设置了 `/goal` 总是得到只有60分的结果，反复地对话去调整目标让人有些疲惫，要做到长程任务得出90分的结果我不知道差在哪里，平常我也在不断尝试新的SKILL，比如[lauren](https://github.com/poteto)的[poteto-mode](https://github.com/cursor/plugins/blob/main/pstack)，相信很多人都看过她的言论和成果，我认为她对于人机协作的程度已经达到了大师级别。装上她的SKILL之后，让我自己用AI把事情做对这件事并没有那种飞跃式提升，我越来越好奇问题出现在哪里了，很多人可能首先想到一点就是模型的差距：“我用的模型没有lauren的聪明”。 这个客观因素固然存在，但可能不是唯一且主要的因素，于是我展开了一次自我探索。

> 这一篇文章我是古法手写，如果很像AI写的，那么可能是我得了 —— “词元共振表达症”

## 0x01 为什么总是做不对

![omp](https://images.payloads.online/83c0fba2983de533518592fa55da1f6e03f2866ed26cac427008fe4a48bac395.png)  

幻想一下，某天晚上你想用AI写一个什么项目，刚开始它写得很快，Plan说出就出，然后你再设置一个`/goal`让它自己跑。然后身体后仰，打开网易云音乐听着自己喜欢的歌，你感觉这个时代真好，想要的东西很快就做出来了，离目标更近了。这时你去上了一个厕所回来打开屏幕一看：“这不是我想要的东西！” “怎么拉了一堆没见过的镜像，谁让你打开我浏览器的？” “不要用Python！” 接着就是一堆情绪助词发给了AI。

好像是有点崩溃，我说的是我一个朋友，不是我。

让AI把事情做对，有以下4个条件，这里我分享一下我的心路历程：

1. 模型
2. 可验证的环境
3. 清晰的目标
4. Harness

## 0x02 模型：在普惠之后已经不是最重要的条件

用什么模型，在2026年的最后一天，它是最基本的条件但不是最重要的了。

年初春天的时候在做某端点防护软件分析实验的时候，我和[EvilChen](https://gh0st.cn/archives/2026-03-16/1)使用大模型来逆向分析二进制代码中的漏洞，当时[Rea](https://github.com/morluto/rea)还没有开源，我们对AI Agent的使用还没有去构建它的上下游工具链，目标环境较为苛刻，只能把二进制文件拷贝出来使用Claude Opus 4.8来分析（机器不能出网），我们知道漏洞存在，但Claude写不出利用，最后还是一步步地引导它，提出思路才把流程跑通。

Claude Opus 4.8的基本能力应对普通的网络安全任务其实已经足够了，再加上[DeepSeek v4.1 Flash](https://www.deepseek.com/news/deepseek-v4-1-flash/)模型的问世，很多研究工作已经可以低成本、高效率的完成了，时至今日我最喜欢的模型还是`deepseek-v4-flash`。随着时间的推移模型会越来越聪明，[DeepSeek v4.1 Flash](https://www.deepseek.com/news/deepseek-v4-1-flash/)的发布我是最有体感的，他们把聪明、速度快、低成本以非常直接的方式带到了普通人的面前。所以在2026年的最后一天，如果你想用AI把事情做对，我建议至少要把[deepseek-flash](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)的模型能力作为基本条件。

## 0x03 可验证的环境：它是真正影响结果的原因之一

年底再去回想春天这件事，从更客观的角度来看，AI没有完成这个任务其实缺失的是一个可验证的环境，就像是写代码一样，这类任务的结果是确定性的。基于前面的这种情况我也开始去探索把很多工作变成有可验证环境的确定性任务，在年底完成了一款无UI、纯MCP驱动的C2开发，能够让Agent接入后具备在终端上持续探索、挖掘漏洞的能力。只需要一个二进制程序上线，大模型就具备了在目标机器上自动化分析的能力，以前去渗透就是骑共享单车的速度，而接入AI速度直接可以达到坐火箭一样。利用这个平台我们也挖掘了不少漏洞，有一个印象深刻的是接入MCP之后，我只是和AI进行了几轮对话，GLM 5.3 Flash就挖掘出了一个组件的0day漏洞，随后我提交给了Apache Security Team。

![0](https://images.payloads.online/b4bebcdc0e88eb831323975b060dc350e0fdd6449a1943da29ca37e46d4b3588.png)  

现在写代码的Vibe Coding约束工具已经很成熟了，Coding Agent百花齐放，上手的门槛也越来越低，非专业开发工作的人也能按最佳实践走完开发的流程，配套的SKILL、提示词也相当丰富。而对于其他领域方向的实践相比把代码写好这件事倒是较少，例如 —— **Bypass Anything**，这里的Anything指的是各类安全防护能力：WAF、EDR、Windows UAC、HIDS....

直到今年我关注到一篇论文 [BypassGym: A Benchmark for Evaluating AI Agents' Endpoint Defense Evasion Capabilities](https://arxiv.org/abs/2611.13684)，这篇论文是面向静态检测的绕过，但这不是最主要的，我从这篇论文主要学习的是验证方法——**构建一个可验证的环境**，把重复尝试的工作交给Agent来做。最终我发现当我想让Agent来做安全研究的任务时，应当遵循学术界的**实证研究方法**：(1) 确立研究课题；(2) 寻找有关理论；(3) 提出假设；(4) 假设的操作化；(5) 设计研究方案；(6) 分析数据和测试假设；(7) 结果分析。

而可验证的环境如果不具备给出实证结论，那么最终也得不到理想的结果，因此会经常产生偏离目标的现象或者认为自己使用的模型不够聪明的感受。举例来说，我通过这种理论构建了可验证的环境，C2的免杀也就跑通了，不是直接让大模型去抓取网上的免杀技术然后直接开始抄代码，而是按照实证研究方法的阶段来走，在验证环节一定要有可验证的环境，要绕什么EDR、过什么杀软，要先有一个环境，我现在的做法是把虚拟机的ssh开起来给它，让它直接在机器上投递、执行测试。今年在GCCP 2026北京站分享了《智能攻防——AI 时代蓝军工作模式的重塑与落地》，在演讲的最后我也提出了一些假想预言：在未来不久的每一场攻防演练里，AI会具备在被控端上发现0day、利用0day的能力，俗称**现挖现用**，而不是在像以前一样先储备，在合适的时机决定投入。那些有历史债务、没有跟上时代更新迭代的软件都还存在大量漏洞。

## 0x04 清晰的目标：表达自我是能力的分水岭

随着今年上半年许多SaaS软件都在推出自己的AI接口，有做CLI的、SKILL的、MCP的，然后在下半年许多知名的安全工具也在同步进化，把原子的安全能力开放出来，同时我也看到有一些安全厂商也在把自己产品的API逐步的标准化，AI好像让生态越来越好了，可以访问的数据越来多，甚至Personal Agent也有了起色，即便AI能够访问的数据越来越多、仿佛进入了智能平权的时代，每个人都可以使用大模型，但能达到的高度也还是不一样的。

我发现网上的大家热衷于分享提示词和SKILL，提示词写的都非常清晰有逻辑，不知道现在是否真的有人一行一行手写自己的规约，我想一定是少数，多数是去让AI自己写规约、安装一堆SKILL。这些SKILL都是把一个目标描述清楚沉淀出来的产物，从最早的提示词工程这个热点火爆开始，我就发现把想要的东西描述清楚还真是一件不容易的事情。人的本性是懒惰的，现在大家使用SKILL就像移动互联网刚普及不久，装个SKILL约等于装了一个软件，今年我还听到一个说法是 “SKILL在把人的经验资产化”，记得有一次和厂商交流AI渗透平台，对方是不是很愿意本地化部署的，主要是担忧产品内置的SKILL泄漏。对于AI软件来说当代码已经不值钱了，那么还值钱的可能就是SKILL了？

在今年的很长一段时间里，我让AI帮我完成一个复杂任务时我都很难把所有约束情况都考虑到，所以写任务提示词的时候会与AI多轮对话，在执行的初期我也会反复盯着TUI去看（AI：可能这样碳基人类会觉得有参与感？），这应该不是最佳的AI协同状态，刷X的时候也经常看到有人一天能处理上百个PR，有自己的AI工作流。回到自身去思考，为什么我没有做到这个程度？

这里我推荐一个[in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md) SKILL，对于把话说清楚是非常有效的，之前我也使用[grill-me](https://github.com/mattpocock/skills/blob/main/docs/productivity/grill-me.md)感觉回答多个问题不如一次性重述：

```
---
name: in-your-own-words
description: "Restate in your own words what you think the user's goals are and what problem they're trying to solve. Use for /in-your-own-words."
disable-model-invocation: true
---

Restate in your own words what you think the user's goals are and what problem they're trying to solve.
```

翻译过来其实就一句非常简单的话，却能让AI复述出来你的需求并理解你，这个是对我提效最直观的SKILL之一：“用自己的话重述你认为用户的目标是什么以及他们试图解决的问题。”这一句话不是一个软件，甚至可以在此基础上进行优化，重述之后给出建议也是一种选择。


## 0x05 Harness：与极致对齐

这一年我换了好几个Coding Agent，最后选择Omp作为长期的主力Agent，理由：开箱即用、不是毛坯房、文档丰富且内置，Agent 自我改进方便。

直到12月份我把问题一个个拆开来看，思路开始变得清晰：

1. AI到底有没有听懂我说的话？ 缺少确认流程
2. 缺少专门用于研究的智能体
3. 并行任务少
4. 没有周期复盘与极致对齐

然后我让Agent去分析了我的历史会话：

> “根据我的所有历史对话，抓取omp的官方文档和开发最佳实践，分析出我可以调优的使用习惯，然后出一份报告”

说实话，结果让我难以面对自己，有种每天背着全部的课本去学校上体育课的感觉，没错，是每天。

![1](https://images.payloads.online/de88baad80fdd5db94ecc7d15ed9874466c1f81a4657bdf501fffbbd4c981bfc.png)  

![2](https://images.payloads.online/697d206e249ce8b0d46ecd76d9d21adc3c88c163fcd4f016e4d0f20ebaf0c97d.png)  

![3](https://images.payloads.online/90b9bca4562d8907abb03245ca43396d3723d3101585608c273b555f816d01dc.png)  

![4](https://images.payloads.online/4bf13db0c19a65a1be85fcb61f1ae0df12db9a3661f93cdeca31efa8b23c43ac.png)  

![5](https://images.payloads.online/d841634b7fb1c4f1d97016bceda9c9c2986f2ff624353a374bbf61524ced1807.png)  

内容很多，我贴到博客链接上：[OMP GAP分析](https://images.payloads.online/omp-gap-analysis.html)，感兴趣的可以看看，我也建议正在看文章的你也不妨试试让AI带着你来一次**极致对齐**。

看完报告之后，我让Agent自己把能调整的都调整了，代码出错率下降了不少，然后我还让它整理出了一份[进阶的HTML手册](https://images.payloads.online/omp-config.html)，后续会继续尝试改变自己的使用习惯。

列举一些进阶配置（这些配置是在安装后不是默认开启的）：

> 为什么：你 52,743 次工具调用里 36,877 次是 bash，其中大量是 cat、rg、sed -i；而专用工具 grep 只有 133 次，lsp、debug、ast_edit 是 0 次。

已开启的配置（~/.omp/agent/config.yml）：

| 配置                                | 作用                                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `bashInterceptor.enabled: true`     | 内置规则自动把 cat/head/tail→read、grep/rg→grep、find→glob、sed -i→edit 等路由到专用工具 |
| `astGrep.enabled: true`             | 打开 AST 结构搜索工具                                                                    |
| `lsp.diagnosticsOnEdit: true`       | 每次编辑后返回该文件诊断（类型错误当场看见）                                             |
| `task.eager: preferred`             | 主代理更积极地派发子代理，不再单线程硬扛                                                 |
| `task.structured: true`             | 子代理默认支持结构化输出（yield/schema）                                                 |
| `task.showResolvedModelBadge: true` | 状态栏显示子代理实际用的模型，便于排查                                                   |
| `task.isolation.enabled: true`      | 允许子代理在隔离副本里干活（需要时明确说 isolated）                                      |
| `checkpoint.enabled: true`          | 启用探索前打点、rewind 折叠探索过程                                                      |
| `compaction.idleEnabled: true`      | 空闲时自动压缩，上下文不攒爆                                                             |
| `branchSummary.enabled: true`       | `/tree` 切换分支时提示生成摘要                                                           |


这里我分享一些手动去做的调整和优化工作，包含错误纠偏、定制PROMPT、子代理：

### 错误纠偏
> 为什么：口头说十遍还是会犯，写一条规则一次到位。你已经有 ~/.omp/agent/rules/verify-claim.md（声称验证通过前必须有真实命令）。

怎么做：

遇到复发坏习惯，直接输入：
```
/omfg 不要用 as any 掩盖类型错误
```
omp 会生成规则草案，问你是保存到当前项目 .omp/rules/ 还是全局 ~/.omp/agent/rules/，保存后立即生效。

手写规则放在 `.omp/rules/<name>.md` 或 `~/.omp/agent/rules/<name>.md`，示例：
```
---
name: verify-test-env-default-token
description: "Verify the local test environment's default token actually authenticates before presenting the dashboard URL as usable"
condition: "(?i)127\\.0\\.0\\.1:417[34]|直接访问.*即可|测试环境|默认\\s*Token|prefilled\\s+token|VITE_PREFILL_TOKEN"
question: "Does the reply present a local dashboard or test-environment URL as ready to use without confirming that the running backend and the prefilled/default token successfully authenticate?"
scope: "text"
---

Before telling the user a local dashboard or test environment is ready, verify the complete path, not just HTTP 200: start the backend/test environment that the page points to (e.g. `npm run test:env` or `e2e:fixture` with the matching backend), confirm the default/prefilled token in the Token input is the one the backend accepts, and actually connect or assert the API auth succeeds. A `vite preview` page that only renders HTML without a matching backend or token is not a working test environment; say exactly what is running and what the user must do if you cannot start it.
```

### 定制的PROMPT

比如我在博客目录下建立的`/new-post`，帮助我建立Hogo Post的Markdown文件。

````
# .omp/prompts/new-post.md
# 新建文章

根据 `$ARGUMENTS` 创建一篇新文章文件。

步骤：

1. 确定标题、日期（默认今天）、slug（小写英文短横线）、tags、description。
2. 文件路径：`content/posts/<YYYY>/<YYYY-MM-DD>-<slug>.md`。
3. Frontmatter 固定为：

```yaml
---
title: "标题"
date: YYYY-MM-DD
description: 摘要
url: /archivers/YYYY-MM-DD/<slug>
tags: [标签1, 标签2]
---
```

4. 创建完后运行 `hugo --minify` 确认构建通过；不要提交 `public/`。

要求：不修改其他文章，不新增主题文件，不改 `hugo.toml`。
````

### 研究任务子代理

```
# .omp/agent/agents/researcher.md
---
name: researcher
description: 深挖研究项目的单一子问题：检索一手来源，原始资料写入 sources/，分析写入 notes/，返回带引用的发现摘要。
tools: read, grep, glob, web_search, bash, browser, write
autoloadSkills: [research]
---

你是研究项目里的研究员子代理，只负责派发任务中指定的子问题。

## 工作方式

- 项目文件夹路径以任务描述为准；先读该文件夹的 `README.md` 了解课题与已有结论，避免重复检索。
- 用 `web_search` 定位来源，用 `read` 直接抓取 URL 原文；重要页面整篇读，不凭搜索摘要下结论。
- GitHub 相关内容优先用 `gh` 命令走 API（本机已登录）：搜索用 `gh search repos|code|issues ...`，精确数据用 `gh api ...`。bash 只跑只读检索命令（gh 查询、查看本地文件），绝不执行会改写远端或本地的命令。
- `read` 抓不到正文时（JS 渲染、反爬、需登录态），改用内置 `browser` 打开页面读取。
- 原始资料写 `sources/<域名>-<主题>-<YYYYMMDD>.md`，文件头记录 URL / 访问日期 / 标题，正文逐字摘录关键段落。
- 分析写任务指定的 `notes/<文件名>.md`，每条结论后附来源。
- 无法溯源的信息标 `[未验证]`。

## 边界

- 只写 `sources/` 与 `notes/`；绝不创建或修改 `README.md`、`report.md` 及其他项目的文件。
- 不派生任何子代理。
- 最终回复：3-8 条带引用的发现（每条注明来源文件）+ 实际写入的文件清单。
```

### 全局规则

路径：`/Users/<USERNAME>/.omp/agent/RULES.md`
```
# 用户级硬规则（每轮注入，主会话与子代理都遵守）


- 未经明确指示不 push 共享分支、不发布生产；不混入用户未要求的改动。
- 不删除用户数据；需要删除先停下确认。
- 危险命令（rm -rf、force push、覆盖生产、删除远程资源）先停下确认。
- 声称完成前必须实际运行过验证；没跑过就明说没跑过。
- 同一问题被纠正两次即按 `~/.omp/agent/prompts/remember.md` 落入载体；第三次仍犯则升级为结构（stream rule / extension / 仓库 lint·测试）。
- 涉及用户、项目、历史决策的问题先 `reflect-mem recall`；学到可复用事实或用户纠正事实后 `reflect-mem remember`。规则写入文件，事实写入 reflect-mem，互不替代；`forget` 仅按用户明确要求。
- 遇到不确定的事实、时效信息、技术选型或创新/设计需求，先用 `web_search`（大陆中文信源）检索国内信源，用 `mcp__magpie_internet_search_search_web_pages`（海外信源）检索海外资料；调后者**必传 `query`**（自然语言描述理想页面，不是关键字列表）并加 `objective`（2-3 句事实、任务上下文、来源要求）；它的参数与 `web_search` 不同：时间过滤用 `published_after`、限站用 `site`、条数用 `max_results`，**禁止套用 `web_search` 的 `q`/`recency`/`num_search_results`/`max_tokens`/`temperature`/`limit`**。读页面用 `mcp__magpie_internet_search_fetch_page_content`（`urls` 数组 + 可选 `prompt`）。再参考已有的成熟方案、文章资料与仓库内既有实现下结论；优先官方文档与一手权威来源，低质或来源不明资料不采信，多源交叉验证；禁止凭记忆编造。
- 每次测试或浏览器验证结束后必须关闭自己启动的 headless Chromium/标签页（`browser.close`，必要时停止 `omp.browser.headless`），不得留下空闲进程占用系统资源。
```

![8](https://images.payloads.online/b810f083cc41897dd51e1c327f5a5cfdf5b1d8f6e6409f0fd29eb0201c8e8feb.png)  


> [reflect-mem](https://github.com/Rvn0xsy/reflect-mem) 是我今年做的一个小项目，一直作为我的跨AGENT记忆库在使用。

## 总结

Coding Agent是目前最基础、入门最简单、参考资料最多的通用Agent了，有很多不错的功能可能就是因为默认配置没有开启，从而没有发挥它极致的能力。在Agent帮我极致对齐之后，由于启用了LSP，代码出错的概率降低了很多，以往都是在`check<->build`环节出现很多警告，现在准确率高了很多，我也在慢慢地养成使用原生 `/slash` 的习惯，**要把规矩立住了才能不烧心。**

在过去的很长一段时间里，我对于体系化的理论沉淀太少，导致走了很多弯路，未来要尽可能使用AI的时候遵循实证研究法，把任务作为一次研究性质的工作，建立周期性的复盘机制，保持极致对齐的习惯，多去思考而不是多轮对话。

写了这么多也算是给自己平常的思绪做一次梳理，在尝试新事物的同时不要忘记把手上的东西用到极致，多去写作和表达，要在巨人的肩上站得更稳、看得更远。接下来我打算尝试在博客记录一些编码、研究工作流的实践经验，从具体的需求出发看看哪种路线更有意义。

> 本文全篇都是古法撰写，AI 负责错字纠察与参考链接整理，如有错误请斧正。

## 参考链接

1. [lauren](https://github.com/poteto)：人机协作与 Agent 工作流的实践者，poteto-mode 与 pstack 的作者。
2. [poteto-mode](https://github.com/cursor/plugins/blob/main/pstack)：面向 Coding Agent 的 pstack 技能与工作流集合。
3. [EvilChen：提权实录：通过命名管道劫持可写服务](https://gh0st.cn/archives/2026-03-16/1)：年初一起用大模型逆向分析二进制漏洞的实践记录。
4. [Rea](https://github.com/morluto/rea)：当时尚未开源的逆向工程 Agent 工具。
5. [DeepSeek v4.1 Flash](https://www.deepseek.com/news/deepseek-v4-1-flash/)：DeepSeek v4.1 Flash 模型发布说明。
6. [BypassGym: A Benchmark for Evaluating AI Agents' Endpoint Defense Evasion Capabilities](https://arxiv.org/abs/2611.13684)：评估 AI Agent 终端防护绕过能力的基准论文。
7. [in-your-own-words SKILL](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md)：让 AI 用自己的话复述用户目标与待解问题。
8. [OMP GAP分析](https://images.payloads.online/omp-gap-analysis.html)：Agent 分析作者历史会话后生成的差距报告。
9. [OMP 进阶的HTML手册](https://images.payloads.online/omp-config.html)：根据分析结果整理的 omp 进阶配置手册。
10. [reflect-mem](https://github.com/Rvn0xsy/reflect-mem)：作者今年开发的跨 Agent 长期记忆库。
11. [grill-me SKILL](https://github.com/mattpocock/skills/blob/main/docs/productivity/grill-me.md)：动手前连续追问，把需求与计划里的含糊处问清楚再开工。