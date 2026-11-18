# cn-gyoseishoshi

面向**在日中国人**的行政书士业务 AI skill（中文版）。
用中文说明日本的签证（在留资格）、永住、归化、开公司、营业许可等手续，并以**日本法令原文**和**出入国在留管理厅的指南・公开事例、公开判例**作为依据回答。

日文版：[jp-gyoseishoshi](../jp-gyoseishoshi)。两个版本相互对应，可以同时安装。

> 本 skill 的输出是一般性的法律信息，不能代替专家的个别咨询。作为依据的条文・判例以实际获取到的原文为准，获取不到时会明确标注"需确认"。签证审查有很大裁量，任何结论都不代表一定获批。

## 能做什么

- **工作签证**：留学转技人国、换工作后的签证和 14 日内申报、就劳资格证明书、特定技能
- **打工**：留学生・家族滞在的资格外活动和时间上限
- **家人**：家族滞在、日本人配偶签证、接父母来日的现实情况
- **经营管理签证 + 开公司**：资本金来源、事务所、事业计划、现行基准的确认
- **永住**：依据永住许可指南和公开事例判断前景，重点检查年金・住民税・医保的缴纳
- **归化**：日本国籍法的条件，中国国籍的自动丧失与退籍，永住与归化的比较
- **中国文件**：出生・亲属关系・结婚公证，海牙认证（Apostille），日文翻译
- **营业许可**：中餐馆、深夜卖酒、民泊、二手买卖、装修・建筑、酒类进口等，以及签租房合同前的确认清单
- **不许可后的对策**：听取理由、再申请、审查请求・诉讼的期限

## 结构

```
cn-gyoseishoshi/
├── SKILL.md                  # 基本原则・分工・流程・输出格式
└── references/
    ├── sources.md            # 法令原文・公开判例的引用规则（中文版）
    ├── visa.md               # 在留资格・永住・归化（依据条文・指南・判例索引）
    ├── china-docs.md         # 中国文件的公证・海牙认证・归化与中国国籍・双边手续
    └── business.md           # 开公司・经营管理签证・营业许可・签约前确认
```

不依赖脚本或外部 API，任何 AI 都可以使用。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-gyoseishoshi` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-gyoseishoshi ~/.claude/skills/
```

### ChatGPT（自定义 GPT / Projects）
- 把 `SKILL.md` 正文（去掉开头 `---` 包围的部分）粘贴到 Instructions
- 把 `references/` 下的文件上传到 Knowledge
- 正文中的"`references/xxx.md`"可理解为"知识库中的 xxx.md"

### Gemini（Gems）/ 其他
- 把 `SKILL.md` 正文粘贴到指令栏，`references/` 的文件作为知识添加
- 不能上传文件时，在对话开头粘贴相关的 reference

## 法令原文・判例的获取（推荐组合）

- 获取条文推荐同时使用基于 e-Gov 法令 API V2 的 [jp-law-skill](https://github.com/HighBridgeDragon/jp-law-skill) 或 e-Gov 法令 API 的 MCP 服务器。
- 能联网获取网页时，直接参照 [e-Gov 法令検索](https://laws.e-gov.go.jp/) 和 [裁判所 裁判例検索](https://www.courts.go.jp/app/hanrei_jp/search1)。
- 都无法使用时，会给出要确认的条文・资料和网址，并注明原文未获取（不会凭记忆复述条文）。

## 提问示例

- "我是技人国签证，换到新公司做销售，签证没问题吗？要申报什么？给我看条文。"
- "留学生打工每周最多几个小时？寒暑假呢？"
- "来日本 9 年了，中间有两年国民年金没交，现在能申请永住吗？"
- "想开一家中餐馆并办经营管理签证，要准备什么？"
- "归化需要哪些中国的公证材料？要办海牙认证吗？"
- "永住申请被拒了，下一步怎么办？"
- "孩子在日本出生了，签证要怎么办？"

## 相关 skill
- 日文版：[jp-gyoseishoshi](../jp-gyoseishoshi)
- 公司设立登记・继承登记：[cn-shihoshoshi](../cn-shihoshoshi)
- 社保・劳务：[cn-sharoshi](../cn-sharoshi)
- 纠纷・诉讼・强制遣返的争议：[jp-legal-assistant](../jp-legal-assistant)
- 在日本找工作・换工作：[jp-tenshoku](../jp-tenshoku)
