# cn-shihoshoshi

面向**在日中国人**的司法书士业务 AI skill（中文版）。
用中文说明日本的不动产登记、继承、公司登记、简易法院手续等，并以**日本法令原文**和**法务局资料・公开判例**作为依据回答。

日文版：[jp-shihoshoshi](../jp-shihoshoshi)。两个版本相互对应，可以同时安装。

> 本 skill 的输出是一般性的法律信息，不能代替专家的个别咨询。作为依据的条文・判例以实际获取到的原文为准，获取不到时会明确标注“需确认”。

## 能做什么

- **外国人买房**：以本人名义登记、住在海外时的材料（宣誓供述书・签名证明）、回国后的地址变更登记义务
- **跨国继承**：中国籍人在日本去世时适用哪国法律（通則法・涉外民事关系法律适用法・反致），没有户籍时如何证明继承人
- **继承登记**：3 年内的申请义务、继承人申告登记、继承放弃（3 个月）、遗嘱（遗嘱方式的准据法）
- **公司登记**：中国人在日本设立公司、代表董事全部住在海外的情况、签名证明代替印鉴证明、董事任期与重任登记
- **简易法院**：押金不退、小额欠款的少额诉讼、收到支付督促时的期限
- **成年监护・提存**：父母认知症时的财产管理、房东拒收房租

## 结构

```
cn-shihoshoshi/
├── SKILL.md                  # 基本原则・分工・流程・输出格式
└── references/
    ├── sources.md            # 法令原文・公开判例的引用规则（中文）
    ├── property.md           # 不动产・继承（含涉外继承、外国人登记材料）
    └── company-court.md      # 公司登记・简易法院・成年监护・提存
```

不依赖脚本或外部 API，任何 AI 都可以使用。

## 使用方法

### Claude（claude.ai / Desktop）
把 `cn-shihoshoshi` 文件夹压缩成 zip，在 Settings > Capabilities（Skills）中上传。

### Claude Code
```
cp -r cn-shihoshoshi ~/.claude/skills/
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

- “我在日本买了房，现在回国了，住址变了要办登记吗？给我看条文。”
- “父亲是中国籍，在日本去世了，日本的房子按哪国法律继承？”
- “我和老婆都住在中国，可以在日本注册公司吗？”
- “房东不退押金，金额 20 万日元，能自己打官司吗？”
- “收到了支付督促，不是我的欠款，怎么办？”

## 相关 skill
- 日文版：[jp-shihoshoshi](../jp-shihoshoshi)
- 签证・营业许可・公司章程：[cn-gyoseishoshi](../cn-gyoseishoshi)
- 劳动・社保：[cn-sharoshi](../cn-sharoshi)
- 超过 140 万日元的纠纷・诉讼：[jp-legal-assistant](../jp-legal-assistant)
