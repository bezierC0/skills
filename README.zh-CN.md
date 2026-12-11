# Skills

[English](README.md) | **简体中文** | [日本語](README.ja.md)

面向在**日本**和**中国**生活、工作的人的个人 AI Agent Skill 合集。
每个 skill 是一个独立文件夹，包含 `SKILL.md`（指令 + 元数据）以及可选的 `references/`，遵循 [Agent Skills](https://github.com/anthropics/skills) 格式。可直接用于 Claude（Claude Code、claude.ai、Claude Desktop），也可以改用于 ChatGPT、Gemini 等其他 AI 助手。

## Skill 列表

### 🇯🇵 日本用（`jp-*`）

| Skill | 说明 |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | 在咨询律师之前，基于日本法律进行自我检查：合同审查、劳动纠纷、不动产、内容证明（内容証明）、应诉，以及本人诉讼时答辩书・准备书面的起草与主张整理。 |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | 司法书士业务：不动产・继承登记（继承登记义务化）、遗嘱、继承放弃、公司登记、成年监护、提存、简易法院程序。回答时引用法律原文和公开判例。 |
| [jp-sharoshi](skills/jp-sharoshi) | 社劳士业务：工时与加班费、带薪年假、解雇、同工同酬、职场骚扰、就业规则、工伤、雇佣保险、健康保险与年金。回答时引用法律原文和最高法院判例。 |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | 行政书士业务：在留资格（签证）、永住、归化、营业许可、公司章程、内容证明。回答时引用法律原文、入管厅指南与公开案例。 |
| [jp-fudosan](skills/jp-fudosan) | 不动产（租房・买房・卖房）：不完全依赖中介，自己核对初期费用与交涉、租房特约、押金与原状恢复纠纷、房贷预算、价格判断、重要事项说明与合同、中介费。回答引用法律原文、判例和国交省指南。 |
| [jp-zeimu](skills/jp-zeimu) | 个人税务（所得税・住民税）自己申报：是否需要确定申告、年末调整、医疗费控除・故乡纳税・房贷减税・扶养控除、副业、个人事业和青色申告、インボイス和消费税、股票・NISA・虚拟货币、e-Tax 操作、错误的更正。回答引用法律原文、国税厅资料和公表裁决。 |
| [jp-hoken](skills/jp-hoken) | 保险（寿险・医疗・癌症・储蓄型/外币・火灾・地震・车险）：不完全依赖营业员，先看公的保障再算需要额，整理保单、检查提案书、告知义务、冷静期、退保、理赔与拒赔。回答引用法律原文、判例和金融厅・行业 ADR 资料。 |
| [jp-tenshoku](skills/jp-tenshoku) | 日本转职（転職）助手：职业经历盘点、履历书 / 职务经历书修改、招聘信息评估、スカウト回复、面试准备、年薪谈判、离职交涉及离职后手续（健康保险・年金・住民税・雇用保险）。 |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | 行业补充：IT・Web。SIer／自社开发／SES 的区别、技能表和技术栈简历、编程测试与技术面试、从其他行业转入 IT。 |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | 行业补充：制造业（メーカー）。设计、生产技术、品质、生产管理等岗位，倒班与工厂地点，相关资格。 |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | 行业补充：服务业（零售・餐饮・酒店・接客）。店长职业路径、服务业成果的数字化、转往其他行业。 |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | 行业补充：医疗・介护・福祉。设施类型、资格路线、夜班与补贴、设施参观要点。 |

### 🇨🇳 面向中国人（`cn-*`）

面向中国人（包括在日中国人）的中文 skill。以对应的 `jp-*` skill 为基础，两者相互引用。

| Skill | 说明 |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | jp-gyoseishoshi 的中文版，面向在日中国人：工作签证、永住、归化与中国国籍、中国公证书与海牙认证、开公司与营业许可。 |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | jp-shihoshoshi 的中文版，面向在日中国人：外国人买房登记、跨国继承（适用哪国法律、没有户籍时如何证明继承人）、在日本开公司、少额诉讼。 |
| [cn-sharoshi](skills/cn-sharoshi) | jp-sharoshi 的中文版，面向在日中国人和中国人雇主：加班费、解雇与签证、社保、年金脱退一时金、中日社会保障协定。 |
| [cn-fudosan](skills/cn-fudosan) | jp-fudosan 的中文版，面向在日中国人：外国人租房、没有永住时买房和房贷、投资公寓推销陷阱、回国后在海外卖日本的房子。 |
| [cn-zeimu](skills/cn-zeimu) | jp-zeimu 的中文版，面向在日中国人：扶养在中国的亲属、非永住者对中国收入和资产的课税、日中租税协定、回国时的手续、签证更新和永住申请需要的纳税记录。 |
| [cn-hoken](skills/cn-hoken) | jp-hoken 的中文版，面向在日中国人：外国人投保、回国后保单怎么办、香港保险的推销、在中国的病史告知。 |

## 目录结构

```
skills/
├── README.md            # English
├── README.zh-CN.md      # 简体中文
├── README.ja.md         # 日本語
├── LICENSE
└── skills/
    ├── jp-legal-assistant/
    │   ├── SKILL.md
    │   └── references/
    ├── jp-shihoshoshi/
    ├── jp-sharoshi/
    ├── jp-gyoseishoshi/
    ├── jp-fudosan/
    ├── jp-zeimu/
    ├── jp-hoken/
    ├── cn-gyoseishoshi/
    ├── cn-shihoshoshi/
    ├── cn-sharoshi/
    ├── cn-fudosan/
    ├── cn-zeimu/
    ├── cn-hoken/
    ├── jp-tenshoku/                 # 通用（不分行业）
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

命名规则：`jp-` = 在日本生活、工作用的 skill（日文）；`cn-` = 面向中国人（包括在日中国人）的中文 skill。基于 `jp-` skill 制作的 `cn-` skill 使用相同的后缀（例：`jp-gyoseishoshi` ↔ `cn-gyoseishoshi`）。

## 安装

### Claude Code

把 skill 文件夹复制到个人 skills 目录（或项目的 `.claude/skills/`）：

```bash
git clone https://github.com/bezierC0/skills.git
cp -r skills/skills/jp-tenshoku ~/.claude/skills/
```

Windows（PowerShell）：

```powershell
Copy-Item -Recurse skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

将 skill 文件夹打包成 zip（或使用已提供的 `.skill` 文件），在 **Settings → Capabilities → Skills** 中上传。

### ChatGPT / Gemini / 其他

这些 skill 不含脚本、不依赖外部 API，因此在任何 AI 上都能用：

1. 将 `SKILL.md` 正文（去掉开头 `---` 包围的部分）粘贴到自定义指令中（Custom GPT、Project、Gem 等）。
2. 将 `references/` 下的文件作为知识库上传。
3. 如果不支持上传文件，在对话开头粘贴相关的 reference 文件。

## 使用方法

安装后直接自然对话即可，skill 会根据 description 自动触发。例如：

- 「帮我看看这份日本的业务委托合同有没有风险」 → `jp-legal-assistant`
- 「帮我改一下职务经历书」 / 「这个求人值得投吗」 → `jp-tenshoku`

## 免责声明

本仓库 skill 的输出仅为一般性信息与文书起草辅助，**不构成**法律、税务或其他专业意见。法律、制度和各网站功能经常变化，请务必以官方信息为准，并就具体情况咨询律师、社会保险劳务士、税理士等专业人士。

## 贡献

欢迎提交 Issue 和 Pull Request。新增 skill 时：

- 用 `jp-` / `cn-` 前缀标明目标用户（见上面的命名规则）。
- `SKILL.md` 保持精简，较长的参考资料放到 `references/`。
- 不要编造法条、判例或数字，不确定之处标注"待确认"。

## 许可证

[MIT](LICENSE) © 2026 littleCatBaby
