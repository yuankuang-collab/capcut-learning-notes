# GitHub 四款 Skill 学习笔记

> 整理日期：2026-11-30
> 来源：四个 GitHub 仓库的 README 原文（本次实际读取核实），元数据（star／许可证／更新时间）为 2026-11-30 API 快照。
> 说明：本笔记是**学习笔记**，不是安装操作记录——本次只读取了 README，没有实际安装、运行这四个 skill。所有「怎么用」均来自仓库自述，未逐条实测。

---

## 0. 四款一览（先给结论）

| Skill | 仓库 | Star | 许可证 | 最近更新 | 一句话定位 |
| -- | -- | -- | -- | -- | -- |
| **hyperframes** | `heygen-com/hyperframes` | 93,109 | Apache-2.0 | 2026-11-30 | 写 HTML，渲染成 MP4——HeyGen 开源的 AI 视频编辑器，人和 agent 都能用 |
| **career-ops** | `career-ops-hq/career-ops` | 85,681 | MIT | 2026-11-30 | 开源 AI 求职 agent：筛选岗位、评分、定制简历、面试准备，本地运行，人不离环 |
| **nuwa-skill** | `alchaincyf/nuwa-skill` | 39,391 | MIT | 2026-11-21 | 蒸馏任何人的思维方式（心智模型/决策启发式/表达DNA）成可运行的视角 Skill |
| **huashu-design** | `alchaincyf/huashu-design` | 31,305 | MIT | 2026-11-23 | 一句话产出可交付的设计：网页/App原型/PPTX/动画/信息图/小红书图文 |

四款都基于开放的 **Agent Skills 协议**，跨 runtime（Claude Code、Codex、Cursor、WorkBuddy 等）。后两款同为作者「花叔 alchaincyf」的作品。

> 用户问「GitHub 上没有的话哪有」——**四个都在 GitHub 上**，不需要去别处找。下面是逐款学习要点。

---

## 1. hyperframes：写 HTML 出视频

**地址**：<https://github.com/heygen-com/hyperframes>　**文档**：<https://hyperframes.heygen.com>

### 它解决什么

传统视频要时间线软件；它把视频定义成 HTML 文件——用 `data-start`、`data-duration`、`data-track-index` 标注时间和轨道，用 GSAP／CSS／Lottie／Three.js 做可逐帧寻址的动画，再由无头 Chrome 逐帧截图 + FFmpeg 编码成 MP4。**同一份输入产出同一份视频**（确定性），适合 CI 和批量渲染。不需要 React。

### 三种用法

| 方式 | 适合谁 | 入口 |
| -- | -- | -- |
| Studio 桌面应用（Mac/Win/Linux，免费档） | 不写代码的人；描述视频或丢素材，打字/指哪改哪 | 官网下载 |
| 编码 agent（Claude Code/Codex/Cursor/Gemini CLI） | 有 agent 的人 | `npx skills add heygen-com/hyperframes` |
| 聊天里用（Claude/ChatGPT/Grok，beta） | 什么都不想装 | MCP connector |

### 9 个 Skill（核心 6 + 按需 3）

核心集：`/hyperframes`（**先读它**，渲染契约与工作流）、`/hyperframes-cli`（脚手架/预览/渲染/分享/排错）、`/hyperframes-registry`（约 450 个现成块：转场/字幕/图表/地图/3D）、`/media-use`（找或生成音乐/音效/图/配音/抠像/调色）、`/reverse-any-video`（把任意视频逆向成可编辑工程）、`/style-sampling`（5 种已验证系列风格）。
按需：`/figma`、`/slideshow`、`/remotion-to-hyperframes`。

### 核心机制（HTML 片段示意）

```html
<div id="stage" data-composition-id="launch" data-start="0" data-width="1920" data-height="1080">
  <video class="clip" data-start="0" data-duration="6" data-track-index="0" src="intro.mp4" muted playsinline></video>
  <h1 id="title" class="clip" data-start="1" data-duration="4" data-track-index="1">Launch day</h1>
  <audio data-start="0" data-duration="6" data-track-index="2" data-volume="0.5" src="music.wav"></audio>
  <script>
    const tl = gsap.timeline({ paused: true });
    tl.from("#title", { opacity: 0, y: 40, duration: 0.8 }, 1);
    window.__timelines = window.__timelines || {};
    window.__timelines.launch = tl;
  </script>
</div>
```

命令：`npx hyperframes init my-video` / `preview`（浏览器实时预览）/ `render`（渲染 MP4）/ `cloud render`（云渲染）/ `share`（分享审片）。要求 Node.js 22.19+ 与 FFmpeg。

### 值得借鉴的点

- **「描述→可编辑工程→逐处修改」**的迭代模型：不是一键出不可改的视频，而是能说「标题再大点」「这个镜头切快点」只改那一处。这正补上我目前「能生成 5 秒片段、不能合成成片」的短板——它是一条可能的技术路径。
- **确定性渲染**：同输入同输出，便于回归测试和批量生产。
- **frame.md**：把品牌的设计系统 `design.md` 反转成面向镜头的 `DESIGN.md`——同一套 token，重写给 agent 用来合成视频。这个「设计系统→视频设计系统」的翻译层值得单独研究。
- 与 Remotion 的取舍：Remotion 用 React 组件、需打包；它用纯 HTML、无构建步骤、agent 好写。License 也从 Source-available 换成 Apache-2.0。

---

## 2. career-ops：开源 AI 求职 agent

**地址**：<https://github.com/career-ops-hq/career-ops>　**官网**：<https://career-ops.org>

### 它解决什么

作者投了几百份简历没回音，自己做筛选器：**740 个岗位评估 → 68 投递 → 12 面试 → 1 offer**，然后开源。流程是「贴一个岗位 → 检查是否还挂着 → 按你的真实简历打分（1–5）→ 弱匹配劝退 → 值得的才定制简历/求职信/答案草稿 → 你按 Submit」。

### 六条原则（manifesto）

> Apply better to fewer. Signal over volume. Evidence over keywords. A human decides. Local-first. Dignity on both sides of the table.
> （更少但更准地投；信号胜过数量；证据胜过关键词；人来决策；本地优先；桌子两端都有尊严。）

### 关键设计（最值得学的部分）

- **人在环内是硬保证**：代码层面 `prepare-application.mjs` 从不 POST，不自动投递、不发邮件、不回传遥测——AI 只评估、排序、起草，人审查后自己点提交。低于 4.0/5 的岗位它会劝你别投（你可以覆盖）。
- **反幻觉机制**：代码会拦截「数字或事实在你简历/材料里都找不到」的 PDF，除非显式 `--skip-fact-check`；职位名不一致会警告让你确认。README 明说「重构可以，编造不行」，但仍要求发送前逐份读。
- **评估分项**：A–H 评估含岗位摘要、逐条要求匹配（权重来自 JD 用词还是结构都标注，估算值不能进最高档）、级别策略、薪资调研、个性化、面试准备（STAR+R），外加 G 块「岗位真实性检查」和工作授权信号（明确不担保的 JD 视为硬阻断）。
- **模块化命令**：贴 URL 自动跑全流程；另有 `scan`/`pipeline`/`oferta`/`deep`/`pdf`/`cover`/`contacto`/`apply`/`interview-prep`/`tracker`/`followup` 等按阶段划分的模式，统一由 `SKILL.md` 路由。
- **本地优先**：数据留在你机器上，只发给你选的 AI 提供商；可接免费/本地模型（OpenRouter 免费档、Ollama），也有 Windows 专门说明。
- **可自我改造**：系统被设计成让 agent 自己改——「把 archetype 改成后端岗位」「把 mode 翻成英文」，它读的就是自己用的文件。

### 值得借鉴的点

「AI 做判断与草稿、人做决定与动作」这条边界，以及**用代码而非提示词来保证边界**（不 POST、不发邮件、事实拦截）。这比我目前「写方案靠自觉」更可靠。

---

## 3. nuwa-skill：蒸馏任何人的思维方式

**地址**：<https://github.com/alchaincyf/nuwa-skill>　作者：花叔

### 它解决什么

「你想蒸馏的下一个员工，何必是同事。」输入一个名字，自动调研、提炼、验证，产出这个人**怎么想**的可运行 Skill——不是角色扮演复读语录，而是用其认知框架分析新问题。官方示例：Naval 用「欲望即合同」回「精力不够」，马斯克用「渐近极限法」回「获客成本高」，乔布斯用「聚焦即说不」和「端到端控制」回「OpenAI vs Anthropic」。

### 蒸馏五层

1. 怎么说话——表达 DNA（语气、节奏、用词）
2. 怎么想——心智模型、认知框架
3. 怎么判断——决策启发式
4. 什么不做——反模式、价值观底线
5. 知道局限——诚实边界

> 「一个不告诉你局限在哪的 Skill，不值得信任。」

每个 Skill 都明说做不到什么：蒸馏不了直觉、捕捉不了突变（截止调研时间的快照）、公开表达≠真实想法。

### 五步工作流

1. **先写先验快照**——调研前先记下模型不查资料就知道的内容；之后调研只找三类：推翻它的、比它深的、它没有的。模型本来就会的不占 Skill 篇幅。
2. **采集与封存**——著作/播客访谈/社媒/批评者视角/决策记录/人生时间线分别存档；同时**封存一批真实决策和完整回答，不给提炼环节看**，留到最后当考题。
3. **提炼**——5–8 个招式、3–7 个心智模型、决策启发式、带出处案例卡、至少 2 条常见误读、声音、张力与边界。心智模型过三重验证：跨 2+ 领域出现、能推断新问题立场、不是所有聪明人都会这么想。
4. **成形**——三层产物：≤350 行 `SKILL.md` + 案例库 `references/casebook.md` + 原话库 `references/voice.md`；自带七条运行纪律（如「材料里没有≠他没说过」「原话和推演分开说」）。
5. **验证**——独立 agent 盲测：同组题带 Skill/不带 Skill 各答一遍，评审不知哪份是哪份，再加封存题和边界题，结果写进 `FIDELITY.md`，输了也照写。

官方 15 个 Skill 全过双 agent 盲测且全员 A 级（≥85 分）：MrBeast/纳瓦尔/塔勒布/乔布斯/Karpathy/Paul Graham/张雪峰 97，芒格/费曼/X导师 96，特朗普 95，Ilya 94，张一鸣 93，孙宇晨 91，马斯克 89。

### 值得借鉴的点

- **「先验快照 + 只找三类信息」**是非常省 context 的调研法，可直接用于我任何「学习某主题」的任务。
- **封存考题做盲测**：把真实答案扣留到验证阶段，避免「提炼时自我印证」。
- **诚实边界作为必备章节**：与我给自己做能力评估时的原则一致。
- 配套「达尔文.skill」让 Skill 进化：8 维度评估、棘轮机制（只保留改进，自动回滚退步）、独立子 agent 评分。

---

## 4. huashu-design：一句话产出可交付设计

**地址**：<https://github.com/alchaincyf/huashu-design>　作者：花叔（与 nuwa 同作者）

### 它解决什么

「打字。回车。一份能交付的设计。」3–30 分钟产出产品发布动画、可点击 App 原型、可编辑 PPTX、印刷级信息图、小红书图文。 README 里每一页设计都是它自己做的。3.4 版覆盖网页/App原型/App Store宣传图/可编辑PPTX/动画/信息图；3.5 版新增微信小程序模块（按 2026 年 11 月规格，任务完成可交给 WorkBuddy 做成原生小程序）。

能力对照：交互原型（单文件 HTML、真 iPhone bezel、可点击、Playwright 验证）、幻灯片（HTML deck + 真文本框可编辑 PPTX）、动画（MP4 25/60fps + GIF + BGM）、小红书图文（3:4 一组≤18张、8 种范式）、App Store 宣传图（1320×2868）、六维度专家评审。

### 三大核心机制

**① 品牌资产协议（最硬规则）**：涉及具体品牌时强制五步——问（有无 brand guidelines）→ 搜（`<brand>.com/brand` 等）→ 下载资产（SVG→官网 HTML→产品截图取色，三条兜底）→ grep 提取所有 `#xxxxxx` 按频率排序、过滤黑白灰 → 写 `brand-spec.md` + CSS 变量。**绝不从记忆猜品牌色**。A/B 测试显示 v2 稳定性方差比 v1 低 5 倍。

**② 设计方向顾问（需求模糊时）**：三套逻辑各出两个候选，共六个——最佳设计师（两位气质不同的设计师）、现实参照（两件**同媒介**获奖作品，`ref_board.py` 先截图亲眼看再拆网格/字号比/色彩比例）、秒数轮盘（`date +%S` 取秒从风格库随机抽，打破惯性）；六个候选中挑三版做成**真实视觉**让你看着选，另三个备选。底层 92 种 HTML 原生风格库（网页20/PPT20/信息图20/App12/中文东亚12/小红书8），每种有样张。
改版经验很有意思：第一轮强制套大隐喻 → 4 题只赢 1；第二轮堆禁令躲 AI 默认外观 → 2 题全输（太规整太无聊）；第三轮改成**加选项、不加禁令** → 两题都赢。

**③ 越用越懂你**：`learn.py` 记品味原话、「外观账本」记每次交付长什么样（下个项目主动避开雷同）、`polish.py` 逐屏截图看图改一轮、`design_lint.py` 只量能核对的事实（图裂/字小/对比度/报错），好不好看归人判断、它不打分。记录只存本机 `~/.huashu-design/`，不上传。

### 反 AI slop 规则

避免一眼 AI 的最大公约数：紫渐变、emoji 图标、圆角+左 border accent、SVG 画人脸、Inter 做 display，以及新一代模板装饰（标题上一行全大写小标签、「A·B·C」中点连接、按钮尾巴「→」、标题只给一个词换色）。不编造数据、评价和 logo 墙。

### 值得借鉴的点

- **「先摆出真实视觉让人选，不让盲选」**——把决策权交回用户，且候选彼此必须真的不一样。
- **「借一层，不借一身」**：参照作品先截图量数字，只借一层结构/色彩，不整盘照搬。
- **Junior Designer 工作流**：先写 assumptions/placeholders/reasoning，尽早 show（哪怕灰块），理解错了早改比晚改便宜 100 倍。
- **本地 core 零网络零 key**，云能力隔离在 `scripts/cloud/` 且需 `--yes` 显式确认——安全边界做得干净。
- 已知边界：完全空白品牌从零设计会掉到 60–65 分；不支持图层级可编辑 PPTX→Figma；Framer Motion 级复杂动画超出范围。作者自称「80 分的 skill，不是 100 分的产品」。

---

## 5. 对我自己能力的启发（横向对比）

| 我的现状 | 这四款给出的方向 |
| -- | -- |
| 能生成 5 秒 AI 片段，不能合成带字幕/配音/配乐的成片 | hyperframes 的「HTML→MP4 确定性渲染」是一条可执行的自动化合成路径；huashu-design 也有 `render-video.js` |
| 做能力自评时容易高估/低估 | nuwa 的「先验快照 + 封存考题盲测」提供了更可靠的验证方法 |
| 写方案/文档时靠自觉标注来源 | career-ops 用代码保证边界；huashu-design 用 lint 只量可核对事实——「机器能查的别靠人记」 |
| 给设计/方案时常一次给一个版本 | huashu-design 的「六候选→三版真实视觉→人选」更尊重用户判断 |

---

## 6. 已知限制

- 本次只**读取了四个仓库的 README**（GitHub API 实际下载，SHA 已返回），未安装、未运行、未验证任何命令或产物。所有功能描述来自仓库自述。
- Star 数、许可证、更新时间为 2026-11-30 API 快照，会变化。
- 未逐文件审查 `SKILL.md` 与 `references/` 子文档；这四款都是大型 skill（如 huashu-design 有 430+ 被引用文件），README 无法覆盖全部细节。想深入某个再按仓库结构定向读取。
- 「对我能力的启发」是本次归纳，不是实测结论——尤其 hyperframes 是否适配当前 WorkBuddy 环境，需实际安装运行才知道。
