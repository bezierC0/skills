# jp-tenshoku

日本で転職活動をする社会人のための AI スキル。
職種・業界・年代を問わず、キャリアの棚卸しから応募書類、求人評価、面接、内定比較、退職〜入社の手続きまでを一貫して支援します。

> 経歴は捏造せず、ユーザーが話した事実だけを言い換え・数値化します。制度や各サイトの仕様は変わるため、最新情報は公式で確認してください。

## できること

- **キャリアの棚卸し**：経験の掘り起こし、ポータブルスキルの言語化、方向性の整理
- **応募書類**：履歴書・職務経歴書の添削と作成、志望動機・自己PR
- **求人評価**：求人票の読み解き、マッチ度判定（S〜D）、ブラック企業リスクの確認
- **サイト・エージェント戦略**：doda／リクナビNEXT／マイナビ転職／ビズリーチ／エージェント／ハローワーク等の使い分けとレジュメ最適化
- **スカウト**：判定と返信文の作成
- **面接対策**：想定問答、模擬面接、逆質問
- **応募管理・年収交渉・内定比較**
- **退職と手続き**：退職交渉、健康保険・年金・住民税・雇用保険

## 構成

```
jp-tenshoku/
├── SKILL.md                    # 基本原則・ワークフロー・出力形式
├── jp-tenshoku.skill           # claude.ai / Desktop アップロード用パッケージ
└── references/
    ├── career-strategy.md      # キャリア戦略・棚卸し
    ├── documents.md            # 応募書類テンプレート
    ├── job-evaluation.md       # 求人評価・ブラック企業サイン
    ├── job-sites.md            # 転職サイト・エージェントガイド
    ├── interview.md            # 面接・年収交渉・内定比較
    └── procedures.md           # 退職・入社の手続き
```

スクリプトや外部 API に依存しないため、どの AI でも使えます。

## 使い方

### Claude（claude.ai / Desktop）
Settings > Capabilities（Skills）で `jp-tenshoku.skill` をアップロード。

### Claude Code
```
cp -r jp-tenshoku ~/.claude/skills/
```

### ChatGPT（カスタム GPT / Projects）
- Instructions に `SKILL.md` の本文（`---` で囲まれた先頭部分を除く）を貼り付け
- Knowledge に `references/` の6ファイルをアップロード
- 本文中の「`references/xxx.md` を読む」は「ナレッジの xxx.md を参照」と読み替えられます

### Gemini（Gems）／ その他
- 指示欄に `SKILL.md` の本文を貼り付け、`references/` のファイルを知識として追加
- ファイル添付ができない場合は、関係する reference を会話の最初に貼り付け

## 話しかけ方の例

- 「転職を考えています。まずキャリアの棚卸しを手伝って」
- 「この職務経歴書を添削して」（本文を貼り付け）
- 「この求人票、応募する価値ありますか？」（求人票を貼り付け）
- 「ビズリーチのスカウトが来た。返信すべき？」
- 「来週の一次面接の想定問答を作って」
- 「退職してから入社までの保険・年金の手続きは？」

## 関連スキル
業界特有の対策は、業界別スキルを併用してください：[jp-tenshoku-it](../jp-tenshoku-it)（IT・Web）／[jp-tenshoku-manufacturing](../jp-tenshoku-manufacturing)（製造業）／[jp-tenshoku-service](../jp-tenshoku-service)（サービス業）／[jp-tenshoku-medical-care](../jp-tenshoku-medical-care)（医療・介護・福祉）。

退職時のトラブル（未払い残業代、退職拒否、ハラスメント等）の法的整理には、同リポジトリの [jp-legal-assistant](../jp-legal-assistant) を併用してください。
