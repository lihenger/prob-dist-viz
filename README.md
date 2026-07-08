# 概率分布可视化 Skill（prob-dist-viz）

将用户**多种格式**的概率分布输入（名称+参数、密度/分布函数表达式、口头描述、自定义公式），
统一解析为标准分布描述，输出核心知识点，并生成**自包含交互式 HTML 动画**
（密度/质量曲线动态绘制、分布函数动态演示、参数滑块实时变形 + 可手动输入参数值；公式由 KaTeX 排版）。

## 目录结构

```
skills/
├── README.md                          # 本文档（项目说明 + 接口文档）
├── data.md                            # 修改记录（时间/位置/原因/内容）
├── .gitignore                         # 排除个人 memory 等
├── 标准正态分布.html                   # 生成示例：标准正态
├── 卡方分布.html                       # 生成示例：卡方
├── F分布(1,2).html                     # 生成示例：F 分布
├── prob-demo-3.html                   # 自由测试样例 3
├── prob-demo-N01.html                 # 自由测试样例：N(0,1)
├── prob-demo-fxxexpx2.html            # 自由测试样例：f(x)=x*exp(-x/2)
├── dist.json                          # 标准分布描述（生成中间产物）
├── chi_dist.json / f_dist.json        # 样例分布描述
└── .workbuddy/
    └── skills/
        └── prob-dist-viz/             # ★ Skill 包本体
            ├── SKILL.md               # Skill 元数据与工作流
            ├── scripts/
            │   ├── parse_input.py           # 多格式输入 → 标准 JSON
            │   ├── generate_visualization.py# 标准 JSON → 自包含 HTML 动画
            │   └── distributions_catalog.py # 分布目录（单一数据源）
            └── references/
                └── distributions_knowledge.md # 各分布知识点详解
```

## 三步工作流

1. **解析标准化（Parse）** — 任意输入 → 标准分布描述 JSON
2. **知识点输出（Knowledge）** — 按类型输出均值、方差、特征函数、应用等
3. **可视化生成（Visualize）** — 标准 JSON → 自包含 HTML 动画

## 安装方式

### 用户级（对所有项目可用，推荐）
将 `prob-dist-viz/` 整个目录复制到：
```
~/.workbuddy/skills/prob-dist-viz/
```

### 项目级
放到当前项目：
```
<项目根>/.workbuddy/skills/prob-dist-viz/
```

> 本仓库已同时安装到用户级目录 `C:\Users\lyh\.workbuddy\skills\prob-dist-viz\`。

## 接口文档（CLI）

> 运行需 Python 3.10+。脚本内已内置 JS 数学辅助（gamma/lgamma/beta/comb），生成 HTML 为单文件。

### 1. parse_input.py — 输入解析

将任意分布输入解析为统一的「标准分布描述 JSON」。

| 参数 | 必填 | 说明 |
|---|---|---|
| `--input` | 否 | 用户输入文本；省略则从 stdin 读取 |
| `--type` | 否 | 直接指定分布类型，跳过自动识别（如 `normal`、`exponential`） |
| `--params-json` | 否 | 直接提供参数 JSON，如 `'{"lam":3}'` |
| `--out` | 否 | 将标准 JSON 写入该文件 |

**示例**
```bash
python .workbuddy/skills/prob-dist-viz/scripts/parse_input.py \
  --input "正态分布 N(0,1)" --out dist.json
```

输出 JSON 结构：
```json
{"distribution_type":"normal","display_name":"正态分布","is_discrete":false,
 "params":{"mu":0,"sigma":1},"domain":[-4,4],"mode":"catalog","raw_formula":null,
 "source_input":"N(0,1)"}
```

### 2. generate_visualization.py — 可视化生成

将标准分布描述 JSON 生成自包含 HTML 动画。

| 参数 | 必填 | 说明 |
|---|---|---|
| `desc` | 否 | 标准分布描述 JSON 文件路径或 JSON 字符串；省略则从 stdin 读取 |
| `--out` | 否 | 输出 HTML 路径（默认 `./<type>_viz.html`） |

**示例**
```bash
python .workbuddy/skills/prob-dist-viz/scripts/generate_visualization.py \
  dist.json --out 正态分布.html
```

### 内置分布（约 15 种）
- 连续：normal、uniform、exponential、gamma、beta、chi_square、student_t、weibull、laplace、lognormal
- 离散：bernoulli、binomial、poisson、geometric、negative_binomial

不在目录内的分布进入 `formula` 模式仅做可视化（需归一化），知识点可走 IMA 知识库补充。

## 技术说明
- 公式渲染使用 **KaTeX（CDN 引入）**，离线或加载失败时自动回退为纯文本。
- 参数初始值取用户输入取值；超出滑块默认范围时自动扩展。
- HTML 为单文件，便于分享到课件/文档。
