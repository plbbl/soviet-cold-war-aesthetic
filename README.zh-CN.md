<div align="center">

# 苏联冷战海报美学

### Soviet Cold War Aesthetic Direction for Codex

<p>
  <img src="https://img.shields.io/badge/Codex%20Skill-soviet--cold--war--aesthetic-163B72?style=flat-square" alt="Codex Skill">
  <img src="https://img.shields.io/badge/period-1957%E2%80%931980s-163B72?style=flat-square" alt="Period">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT License">
  <img src="https://img.shields.io/badge/status-public%20preview-D9342B?style=flat-square" alt="Public preview">
</p>

<p><a href="README.md"><strong>English</strong></a> · <strong>中文</strong></p>

<p><strong>不是“加一点红色和火箭”，而是把一个社会对未来的想象，组织成可以远读的公共系统。</strong></p>

<img src="examples/showcase/19-lakeside-future-city.png" alt="湖畔未来城市：苏联冷战结构化公共系统海报样张" width="540">

</div>

> [!IMPORTANT]
> 这是一个**美学指导 skill**。它负责历史分支、构图、比例、色彩、印刷材质、文字交接、动效逻辑、视觉批评和下游 prompt；在需要成图时，可把它输出的视觉合同交给 GPT Image 或其他执行工具。

English: this is an art-direction layer for Codex. It produces visual contracts and downstream prompts that can be handed to GPT Image or another design workflow for rendering.

## 它解决什么问题

很多“苏联风”最后只剩下红色、锤镰、火箭、俄文假字和复古颗粒。本 skill 把风格拆成可以执行、可以检查的关系：

- 先判断大致年代和传播分支，再决定视觉语气；
- 先确定社会承诺和主结构，再放人物、工具、地标或火箭；
- 用主体占比、文字区比例、平台层数、连接线数量和色彩角色约束画面；
- 把中文、俄文、英文、Logo、日期和二维码交给后期排版；
- 允许“没有图片”的任务直接得到一份完整的视觉合同；
- 需要生成图片时，输出可直接交给下游图像工具的 `IMAGE-DIRECTION` prompt。

## 四个冷战分支

| Branch | 大致时期 | 社会承诺 | 视觉主语法 |
|---|---:|---|---|
| `SPACE-SCIENCE` | 1957–1965 | 科学、劳动和共同未来 | 火箭、轨道、地球、卫星、上升线、深蓝场 |
| `BUILDING-SYSTEM` | 1965–1982 | 教育、生产、制度和公共建设 | 工厂、学校、桥、地铁、平台剖面、微型劳动者 |
| `PEACE-NUCLEAR` | 冷战中后期 | 和平、风险意识和核威胁 | 黑/深蓝空间、单一白线或符号、少量警示红 |
| `TOURISM-Intourist` | 1950s–1980s | 文化交流和现代化国家形象 | 地标、地图、交通、海岸、湖面、对外可读性 |

旅游海报可以明亮、优雅、图形化，但不自动等于马克思主义意识形态宣传；航天海报也不能被简化成普通 NASA 科幻。

## 三种版式模式

| Mode | 什么时候用 | 默认比例关系 |
|---|---|---|
| `GOLDEN-SYSTEM` | 用户明确要求复刻本项目的结构化参考 | 左侧功能文字区 35–50%，右侧平台系统 45–55% |
| `FOCUS-SYSTEM` | 封面、宣传图、单一主体或强钩子 | 主体/系统 55–70%，文字区只占真实文案需要的 15–30% |
| `QUOTE-SYSTEM` | 马克思主义经典引文、长标题、问题意识 | 真实文字块 35–55%，主体/系统 30–50% |

留白是**功能区**，不是审美目标。没有真实标题、引文或字幕时，不预留一整块空白；缩略图下主体轮廓必须一秒可辨。

## 核心工作流

```text
用户 brief / 参考图
        ↓
判断年代、分支和社会承诺
        ↓
选择 GOLDEN / FOCUS / QUOTE
        ↓
输出视觉合同：画布、分区、主体、色板、材质、禁区
        ↓
可选：把合同交给独立图像工具或设计师执行
        ↓
按三眼测试和时代边界做视觉批评
```

### 最低交付字段

每次 `NO-IMAGE-DIRECTION` 至少包含：

1. branch / period / audience / social promise；
2. 版式模式和内容优先级；
3. 一句话 visual thesis；
4. 画布、比例和安全区；
5. zone map 及主体/文字比例；
6. 主轮廓、支撑层和连接关系；
7. 形状语法、密度上限和色彩角色；
8. 字体与准确文案的后期交接；
9. 材质/套印处理；
10. prohibited drift；
11. thumbnail / three-glance test；
12. handoff checklist。

## 快速开始

### 安装为 Codex skill

```bash
git clone https://github.com/plbbl/soviet-cold-war-aesthetic.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/soviet-cold-war-aesthetic"
```

然后在 Codex 中使用：

```text
Use $soviet-cold-war-aesthetic.
Delivery: NO-IMAGE-DIRECTION.
Topic: “人的发展不应被工作耗尽”，面向年轻人，做一张 1965–1982 BUILDING-SYSTEM 视觉合同。
不要生成图片，给出画布、版式、主体、色板、材质、禁区和后期排字方案。
```

如果需要实际成图，再把它输出的 `IMAGE-DIRECTION` prompt 交给你选择的独立图像工具：

```text
Use $soviet-cold-war-aesthetic to write the visual contract and downstream image prompt.
Do not call an image tool in this step. Keep all accurate Chinese copy for post-production.
```

## 样张画廊

下面的图片是本项目最近一轮测试中生成的原创样张，用来展示指导系统的不同分支和版式，不是历史原作的复制品。准确标题均应后期排版。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="examples/showcase/01-structured-learning-center.png" alt="结构化学习中心" width="100%"><br>
      <sub><strong>FOCUS-SYSTEM</strong> · 学习中心结构系统</sub>
    </td>
    <td width="50%" align="center">
      <img src="examples/showcase/05-industrial-education-system.png" alt="工业教育系统" width="100%"><br>
      <sub><strong>BUILDING-SYSTEM</strong> · 工业、桥梁与技术教育</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="examples/showcase/06-space-science-rocket.png" alt="航天科学海报" width="100%"><br>
      <sub><strong>SPACE-SCIENCE</strong> · 红手、火箭、地球与轨道</sub>
    </td>
    <td align="center">
      <img src="examples/showcase/09-book-to-reality.png" alt="从书页到现实" width="100%"><br>
      <sub><strong>QUOTE-SYSTEM</strong> · 从书页到桥梁、工厂和公共空间</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="examples/showcase/11-public-library-section.png" alt="公共图书馆截面" width="100%"><br>
      <sub><strong>STRUCTURED-SYSTEM</strong> · 图书馆、实验室与公共教育</sub>
    </td>
    <td align="center">
      <img src="examples/showcase/20-print-workshop.png" alt="海报印刷工作台" width="100%"><br>
      <sub><strong>PROCESS POSTER</strong> · 印刷、设计与集体制作</sub>
    </td>
  </tr>
</table>

更多样张见 [`examples/showcase/`](examples/showcase/)，其中还包括湖畔未来城市、黄金参考结构和两轮验证样张。

## GPT Image 重绘示例：风景照 → 海报

这组示例展示真实照片如何经过本 skill 的 `TOURISM-Intourist` 视觉合同，再交给 GPT Image 重绘。输入图仍保留雷峰塔在右侧、山体在左侧、湖面和游船在下方的空间关系；输出图将照片压成奶油纸、深蓝、橄榄绿、蓝灰和赭黄的有限套色海报，并保留一个真正有功能的底部标题带。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="examples/gpt-image-redraw/input-leifeng-pagoda.jpg" alt="雷峰塔原始风景照片" width="100%"><br>
      <sub><strong>INPUT</strong> · 普通风景照片</sub>
    </td>
    <td width="50%" align="center">
      <img src="examples/gpt-image-redraw/output-leifeng-pagoda-gpt-image.png" alt="GPT Image 重绘的苏联冷战旅游海报" width="100%"><br>
      <sub><strong>OUTPUT</strong> · GPT Image + TOURISM-Intourist</sub>
    </td>
  </tr>
</table>

对应的视觉合同和提示词见 [`examples/gpt-image-redraw/prompt.md`](examples/gpt-image-redraw/prompt.md)。准确的中文、英文或俄文标题建议在后期排版阶段加入；照片来源与许可记录见 [`examples/gpt-image-redraw/attribution.md`](examples/gpt-image-redraw/attribution.md)。

## 黄金参考：结构化建设系统

![结构化建设系统黄金参考](assets/golden-reference-structured-system.png)

这张图只提供构图和印刷语法，不要求每张图都复制同样的留白：

- 奶油色旧纸和薄边框；
- 右侧向上延伸的多层平台/公共系统；
- 平台上的微型人物、桌面、工具和学习/生产关系；
- 下方蓝灰远山、水面、道路、树木或台地作为现实基座；
- 深海军蓝、蓝灰、橄榄绿、赭黄为主，红色只作行动标记；
- 硬边平涂、有限套色、细纸纤维、网点和轻微套印偏差；
- `GOLDEN-SYSTEM` 才使用大文字区；主体不突出时切换 `FOCUS-SYSTEM`。

## 仓库结构

```text
soviet-cold-war-aesthetic/
├── SKILL.md                         # Codex 读取的核心艺术指导规则
├── agents/openai.yaml                # 技能列表展示元数据
├── assets/                           # 黄金参考资源
├── examples/
│   ├── showcase/                     # 本轮原创示例图
│   ├── generated/                    # 两轮验证样张
│   ├── gpt-image-redraw/              # 风景照 → GPT Image 海报重绘
│   ├── structured-system-reference.md
│   ├── reference-study.md
│   ├── prompt-v1.md / prompt-v2.md
│   └── iteration-log.md
├── LICENSE
├── README.md                          # English default landing page
└── README.zh-CN.md                    # 中文版本
```

仓库不包含用户提供的未核版权历史参考图；这些图片只在原任务中用于研究分类。GPT Image 重绘示例中的输入照片有独立署名与许可记录；其他公开示例是原创生成样张，使用时仍应自行确认下游模型、字体和素材的授权边界。

## License

MIT © 2026 plbbl
