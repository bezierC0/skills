# cn-sharoshi

面向**在日中国人**的社劳士业务 AI skill（中文版）。
用中文说明日本的劳动法和社会保险，并以**日本法令原文**和**厚生劳动省・日本年金机构的资料、公开判例**作为依据回答。员工和中国人经营的公司（雇主）都能用。

日文版：[jp-sharoshi](../jp-sharoshi)。两个版本相互对应，可以同时安装。

> 本 skill 的输出是一般性的法律信息，不能代替专家的个别咨询。作为依据的条文・判例以实际获取到的原文为准，获取不到时会明确标注“需确认”。

## 能做什么

- **加班费・工作时间**：36 协定与加班上限、加班费、固定加班费、欠薪计算与时效
- **年假・解雇**：带薪年假（春节连休）、解雇・不续签・无期转换，以及**被解雇后的签证注意事项**
- **同工同酬・骚扰**：与日本籍员工的待遇差别（禁止国籍差别）、职场骚扰
- **技能实习・特定技能**：违约金、强制储蓄、扣押护照、克扣工资
- **中国人老板的劳务管理**：雇人手续、外国人雇佣状况申报、按中国习惯容易违法的做法
- **社会保险**：工伤（外国人同样适用）、失业保险与签证、社保加入、在中国的家属能否作为被扶养人
- **回国时的年金**：脱退一时金的利弊、中日社会保障协定（防止双重加入，不通算期间）
- **永住与年金**：未缴・迟缴对永住审查的影响

## 结构

```
cn-sharoshi/
├── SKILL.md                  # 基本原则・分工・流程・输出格式
└── references/
    ├── sources.md            # 法令原文・公开判例的引用规则（中文）
    ├── labor.md              # 劳动法（依据条文・最高法院判例索引・中国人雇主的注意点）
    └── social-insurance.md   # 工伤・失业保险・社保・脱退一时金・中日社保协定・永住与年金
```

不依赖脚本或外部 API，任何 AI 都可以使用。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-sharoshi` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-sharoshi ~/.claude/skills/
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

- “公司说工资里包含 30 小时加班费，超过的部分能要吗？有判例吗？”
- “被公司辞退了，签证会受影响吗？要申报什么？”
- “我准备回国，厚生年金要不要申请脱退一时金？”
- “父母在中国，能加入我的健康保险当被扶养人吗？”
- “我开了一家中餐馆，雇了 3 个人，要办哪些手续？”
- “以前留学时没交国民年金，会影响永住吗？”

## 相关 skill
- 日文版：[jp-sharoshi](../jp-sharoshi)
- 签证・永住：[cn-gyoseishoshi](../cn-gyoseishoshi)
- 登记・继承：[cn-shihoshoshi](../cn-shihoshoshi)
- 劳动审判・诉讼：[jp-legal-assistant](../jp-legal-assistant)
- 找工作・换工作：[jp-tenshoku](../jp-tenshoku)
