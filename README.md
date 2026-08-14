# Map Life Multiverse

> Evidence-driven life strategy research for discovering overlooked risks and designing testable parallel futures.

用个人证据、外部趋势与低成本实验，重新盘点过去，发现未被意识到的可能性与风险，并设计多个可验证的平行人生。

## 它是什么

Map Life Multiverse 是一个可复用的 Codex Skill，用于进行证据驱动的人生战略研究。

它不是人格测试、算命或一次性的职业建议。它会帮助使用者：

- 从真实经历、行为、选择和产出中重建个人证据；
- 识别反复出现的优势、限制、价值观、矛盾与盲区；
- 区分事实、解释、假设和未知；
- 结合外部变化，设计多个逻辑自洽的平行未来；
- 识别容易被乐观、惯性或熟悉感掩盖的风险；
- 把重大不确定性转化为低成本、可逆、可验证的实验。

## 可能产出的内容

一次完整探索可以形成：

- 人生证据清单与关键选择时间线；
- 能力、动机、资源和约束地图；
- 反复模式、矛盾与盲区分析；
- 被忽略的机会和尾部风险；
- 多个平行人生场景；
- 场景比较、决策标准与预警指标；
- 30/90/365 天实验组合；
- 多元宇宙路线图与证据账本。

## 核心原则

1. **证据先于叙事**：重要结论应能追溯到经历、行为、产出或可靠的外部信息。
2. **探索多个未来**：不把任何一条路线描述成命中注定的未来。
3. **实验先于重注**：不确定性高时，优先设计可逆实验，而不是立即作出不可逆承诺。
4. **风险属于战略本身**：每条路线都包含隐性成本、依赖风险、机会成本和预警信号。
5. **隐私最小化**：使用者可以跳过敏感问题，只提供对分析真正必要的信息。

## 虚构示例

[![人生多元宇宙虚构示例报告预览](examples/demo-report-preview.png)](examples/demo-report.html)

仓库提供了一份[完整的交互式 HTML 示例报告](examples/demo-report.html)，用 2186 年火星穹顶生态维护员这一科幻案例，展示证据摘要、平行人生地图、可调路线比较、风险架构和可逆实验。示例中的世界、人物、制度、经历、评分、路线和数字均为虚构构造，不对应现实中的任何个人或组织。

下载 `examples/demo-report.html` 后，可直接使用浏览器打开；文件不依赖外部服务，也不会上传数据。

## 安装

### 仓库级使用

克隆本仓库后，Skill 位于：

```text
.agents/skills/map-life-multiverse/
```

在本仓库中启动 Codex，即可将它作为仓库级 Skill 使用。

### 个人级安装

将 Skill 目录复制到：

```text
$HOME/.agents/skills/map-life-multiverse/
```

也可以让 Codex 的 Skill Installer 从本 GitHub 仓库安装该目录。

## 使用示例

显式调用：

```text
$map-life-multiverse
```

示例提示：

```text
使用 $map-life-multiverse 帮我盘点人生证据、研究外部变化，并设计多个可验证的平行未来。
```

```text
我正在考虑一次重大转型。请使用 $map-life-multiverse 比较不同路线、隐藏风险和可逆实验。
```

```text
请使用 $map-life-multiverse，但从隐私最小化访谈开始，并允许我跳过敏感问题。
```

## 隐私与安全

本仓库不包含任何真实使用者的个人案例或个人数据。

使用时请注意：

- 不要提交你不愿披露的信息；
- 尽可能移除姓名、组织和其他可识别细节；
- 不要在 Issue、Pull Request、截图或示例报告中提交真实隐私数据；
- 心理、医学、法律和财务问题应由相应专业人士判断；
- 所有未来场景都是用于思考和实验的假设，不是确定性预测。

详细说明见 [SECURITY.md](SECURITY.md)。

## 它不是什么

它不是：

- 心理治疗或心理诊断；
- 医疗、法律或财务建议；
- 对未来的确定性预测；
- 对某一种人生的价值排名；
- 对真实行动和现实反馈的替代。

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── .agents/
    └── skills/
        └── map-life-multiverse/
            ├── SKILL.md
            ├── agents/
            │   └── openai.yaml
            └── references/
                ├── intake.md
                ├── evidence-and-analysis.md
                ├── research-and-scenarios.md
                └── report-template.md
```

## 参与贡献

欢迎改进访谈问题、证据分级、盲区识别、场景设计、风险分类、实验设计和可视化模板。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 项目状态

当前为早期方法论版本。后续应通过匿名反馈、真实实验和失败案例持续验证与迭代。

## License

[MIT License](LICENSE)
