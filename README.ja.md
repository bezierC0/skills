# Skills

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

**日本**と**中国**で暮らし・働く人のための、個人用 AI エージェント・スキル集です。
各スキルは `SKILL.md`（指示とメタデータ）と任意の `references/` からなる独立したフォルダで、[Agent Skills](https://github.com/anthropics/skills) の形式に準拠しています。Claude（Claude Code・claude.ai・Claude Desktop）でそのまま使えるほか、ChatGPT や Gemini などにも流用できます。

## スキル一覧

### 🇯🇵 日本向け（`jp-*`）

| スキル | 概要 |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | 弁護士に相談する前の、日本法に基づく自己チェック。契約書レビュー、労働問題、不動産、内容証明、訴状への対応、本人訴訟における答弁書・準備書面のドラフトと主張整理。 |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | 司法書士の業務分野：不動産・相続登記（相続登記の義務化）、遺言、相続放棄、商業登記、成年後見、供託、簡易裁判所の手続。法令原文と公開裁判例を根拠に回答。 |
| [jp-sharoshi](skills/jp-sharoshi) | 社労士の業務分野：労働時間・残業代、有給休暇、解雇、同一労働同一賃金、ハラスメント、就業規則、労災、雇用保険、健康保険・年金。法令原文と最高裁判例を根拠に回答。 |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | 行政書士の業務分野：在留資格（ビザ）、永住、帰化、許認可、定款、内容証明。法令原文・入管庁のガイドライン・公開事例を根拠に回答。 |
| [jp-fudosan](skills/jp-fudosan) | 不動産（賃貸・売買）を仲介任せにしないための自己チェック：初期費用の分解と交渉、賃貸の特約、敷金・原状回復、住宅ローンの予算、価格の妥当性、重説・売買契約、仲介手数料。法令原文・判例・国交省ガイドラインを根拠に回答。 |
| [jp-zeimu](skills/jp-zeimu) | 個人の税金（所得税・住民税）を自分で申告するための自己チェック：確定申告の要否、年末調整、医療費控除・ふるさと納税・住宅ローン控除・扶養控除、副業、開業・青色申告、インボイス・消費税、株・NISA・暗号資産、e-Tax の手順、修正。法令原文・国税庁資料・公表裁決を根拠に回答。 |
| [jp-hoken](skills/jp-hoken) | 保険（生命・医療・がん・貯蓄型/外貨建て・火災・地震・自動車）を営業任せにしないための自己チェック：公的保障から必要保障額を計算、保険証券の棚卸し、提案書のチェック、告知義務、クーリング・オフ、解約、請求・支払拒否。法令原文・判例・金融庁や業界 ADR の資料を根拠に回答。 |
| [jp-tenshoku](skills/jp-tenshoku) | 日本での転職支援。キャリアの棚卸し、履歴書・職務経歴書の添削、求人票の評価、スカウト返信、面接対策、年収交渉、退職交渉、退職後の手続き（健康保険・年金・住民税・雇用保険）。 |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | 業界別：IT・Web。SIer／自社開発／SES の見分け方、スキルシート・技術スタックの書き方、コーディングテスト・技術面接、未経験からの IT 転職。 |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | 業界別：製造業（メーカー）。設計・生産技術・品質保証・生産管理などの職種、交替勤務と勤務地、資格。 |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | 業界別：サービス業（小売・飲食・ホテル・接客）。店長からのキャリアパス、接客実績の数値化、異業種への転職。 |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | 業界別：医療・介護・福祉。施設の種類、資格とキャリアパス、夜勤と手当、施設見学のポイント。 |

### 🇨🇳 中国人向け（`cn-*`）

在日中国人などの中国人ユーザー向けの中国語スキル。対応する `jp-*` スキルをもとに作成し、相互に参照しています。

| スキル | 概要 |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | jp-gyoseishoshi の中国語版（在日中国人向け）。就労ビザ、永住、帰化と中国国籍、中国の公証書・アポスティーユ、会社設立・許認可。 |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | jp-shihoshoshi の中国語版（在日中国人向け）。外国人の不動産取得と登記、国際相続（準拠法・戸籍がない場合の相続人の証明）、会社設立、少額訴訟。 |
| [cn-sharoshi](skills/cn-sharoshi) | jp-sharoshi の中国語版（在日中国人・中国人経営者向け）。残業代、解雇と在留資格、社会保険、脱退一時金、日中社会保障協定。 |
| [cn-fudosan](skills/cn-fudosan) | jp-fudosan の中国語版（在日中国人向け）。外国人の部屋探し、永住権なしでの購入とローン、投資用マンションの勧誘、帰国後の海外からの売却。 |
| [cn-zeimu](skills/cn-zeimu) | jp-zeimu の中国語版（在日中国人向け）。中国に住む親族の扶養控除、非永住者の課税範囲（中国の所得・資産）、日中租税協定、帰国時の手続き、在留期間更新・永住申請と納税。 |
| [cn-hoken](skills/cn-hoken) | jp-hoken の中国語版（在日中国人向け）。外国人の保険加入、帰国後の契約の扱い、香港の保険の勧誘、中国での病歴の告知。 |

## ディレクトリ構成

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
    ├── jp-tenshoku/                 # 汎用（業界共通）
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

命名ルール：`jp-` は日本での生活・仕事向けのスキル（日本語）、`cn-` は在日中国人などの中国人ユーザー向けの中国語スキルです。`jp-` スキルをもとにした `cn-` スキルは同じ名前を使います（例：`jp-gyoseishoshi` ↔ `cn-gyoseishoshi`）。

## インストール

### Claude Code

スキルのフォルダを個人用スキルディレクトリ（またはプロジェクトの `.claude/skills/`）にコピーします。

```bash
git clone https://github.com/bezierC0/skills.git
cp -r skills/skills/jp-tenshoku ~/.claude/skills/
```

Windows（PowerShell）の場合：

```powershell
Copy-Item -Recurse skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

スキルのフォルダを zip 化（または同梱の `.skill` ファイルを使用）し、**Settings → Capabilities → Skills** からアップロードします。

### ChatGPT / Gemini / その他

スクリプトや外部 API に依存しないため、どの AI でも使えます。

1. `SKILL.md` の本文（先頭の `---` で囲まれた部分を除く）をカスタム指示（カスタム GPT、Projects、Gem など）に貼り付けます。
2. `references/` 内のファイルをナレッジとしてアップロードします。
3. ファイル添付ができない場合は、関係する reference を会話の最初に貼り付けてください。

## 使い方

インストール後は普段どおり話しかけるだけで、description に基づいてスキルが自動で呼び出されます。例：

- 「この業務委託契約書をレビューして」 → `jp-legal-assistant`
- 「職務経歴書を添削してほしい」「この求人、応募する価値ある？」 → `jp-tenshoku`

## 免責事項

本リポジトリのスキルの出力は、一般的な情報提供と文書作成の補助に過ぎず、法律・税務その他の専門的助言では**ありません**。法令・制度・各サイトの仕様は頻繁に変わります。必ず公式情報で確認し、個別の事案については弁護士・社会保険労務士・税理士などの専門家にご相談ください。

## コントリビュート

Issue・Pull Request を歓迎します。スキルを追加する際は：

- 対象ユーザーを `jp-` / `cn-` の接頭辞で示してください（命名ルール参照）。
- `SKILL.md` は簡潔に保ち、長い参考資料は `references/` に分けてください。
- 条文・判例・数値を捏造しないこと。不確かな点は「要確認」と明記してください。

## ライセンス

[MIT](LICENSE) © 2026 littleCatBaby
