# Skills

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

A personal collection of AI agent skills for people living and working across **Japan** and **China**.
Each skill is a self-contained folder with a `SKILL.md` (instructions + metadata) and optional `references/`, following the [Agent Skills](https://github.com/anthropics/skills) format. They work with Claude (Claude Code, claude.ai, Claude Desktop), and can be adapted to ChatGPT, Gemini and other assistants.

## Skills

### 🇯🇵 For Japan (`jp-*`)

| Skill | Description |
| --- | --- |
| [jp-legal-assistant](skills/jp-legal-assistant) | Self-check for legal issues under Japanese law before consulting a lawyer: contract review, labor disputes, real estate, demand letters (内容証明), responding to lawsuits, and drafting answers/briefs for self-represented litigation. |
| [jp-shihoshoshi](skills/jp-shihoshoshi) | Judicial scrivener (司法書士) areas: real-estate and inheritance registration (mandatory inheritance registration), wills, renunciation of inheritance, corporate registration, adult guardianship, deposits, summary court procedures. Answers cite statute text and public case law. |
| [jp-sharoshi](skills/jp-sharoshi) | Labor and social security attorney (社労士) areas: working hours and overtime pay, paid leave, dismissal, equal pay, harassment, work rules, workers' comp, employment insurance, health insurance and pensions. Answers cite statute text and Supreme Court cases. |
| [jp-gyoseishoshi](skills/jp-gyoseishoshi) | Administrative scrivener (行政書士) areas: residence status / visas, permanent residency, naturalization, business permits, company articles, demand letters. Answers cite statute text, Immigration Services Agency guidelines and public cases. |
| [jp-fudosan](skills/jp-fudosan) | Real estate (renting, buying, selling) without relying blindly on agents: move-in cost breakdown and negotiation, lease clauses, deposit and restoration disputes, mortgage budget, price checks, disclosure documents and contracts, brokerage fees. Answers cite statute text, case law and MLIT guidelines. |
| [jp-zeimu](skills/jp-zeimu) | Personal income tax and resident tax self-filing: whether you must file, year-end adjustment, deductions (medical, furusato nozei, mortgage, dependents), side jobs, sole proprietorship and blue return, invoice/consumption tax, stocks/NISA/crypto, e-Tax steps, amendments. Answers cite statute text, NTA materials and published rulings. |
| [jp-hoken](skills/jp-hoken) | Insurance (life, medical, cancer, savings/foreign-currency, fire, earthquake, auto) without relying blindly on agents: public coverage first, required coverage calculation, policy review, checking agent proposals, disclosure duty, cooling-off, surrender, claims and denied claims. Answers cite statute text, case law and FSA/industry ADR materials. |
| [jp-tenshoku](skills/jp-tenshoku) | Career-change (転職) assistant for the Japanese job market: career inventory, 履歴書 / 職務経歴書 review, job posting evaluation, scout replies, interview prep, salary negotiation, resignation and post-resignation procedures (insurance, pension, tax). |
| [jp-tenshoku-it](skills/jp-tenshoku-it) | Industry add-on for IT / Web: SIer vs. in-house vs. SES, skill sheets and tech-stack résumés, coding tests and technical interviews, entering IT from another field. |
| [jp-tenshoku-manufacturing](skills/jp-tenshoku-manufacturing) | Industry add-on for manufacturing: design, production engineering, quality and production control roles, shift work and plant locations, certifications. |
| [jp-tenshoku-service](skills/jp-tenshoku-service) | Industry add-on for the service sector (retail, food service, hotels, customer-facing roles): store-manager careers, quantifying service results, moving to other industries. |
| [jp-tenshoku-medical-care](skills/jp-tenshoku-medical-care) | Industry add-on for healthcare, nursing care and welfare: facility types, qualification paths, night shifts and allowances, facility visits. |

### 🇨🇳 For Chinese users (`cn-*`)

Chinese-language skills for Chinese people, including Chinese residents in Japan. Each one is based on the matching `jp-*` skill, and the two link to each other.

| Skill | Description |
| --- | --- |
| [cn-gyoseishoshi](skills/cn-gyoseishoshi) | Chinese-language version of jp-gyoseishoshi for Chinese residents in Japan: work visas, permanent residency, naturalization and loss of Chinese nationality, Chinese notarial documents and apostille, starting a business. |
| [cn-shihoshoshi](skills/cn-shihoshoshi) | Chinese-language version of jp-shihoshoshi for Chinese residents in Japan: buying property as a foreigner, cross-border inheritance (which country's law applies, proving heirs without a koseki), setting up a company, small claims. |
| [cn-sharoshi](skills/cn-sharoshi) | Chinese-language version of jp-sharoshi for Chinese residents and Chinese-run employers in Japan: overtime pay, dismissal and its effect on visas, social insurance, pension lump-sum withdrawal, Japan–China social security agreement. |
| [cn-fudosan](skills/cn-fudosan) | Chinese-language version of jp-fudosan for Chinese residents in Japan: renting as a foreigner, buying without permanent residency, investment-condo sales traps, selling Japanese property from abroad. |
| [cn-zeimu](skills/cn-zeimu) | Chinese-language version of jp-zeimu for Chinese residents in Japan: claiming dependents living in China, non-permanent resident taxation of China income and assets, Japan–China tax treaty, leaving Japan, tax records for visa renewal and permanent residency. |
| [cn-hoken](skills/cn-hoken) | Chinese-language version of jp-hoken for Chinese residents in Japan: buying insurance as a foreigner, keeping policies after returning to China, Hong Kong insurance solicitation, disclosure of medical history from China. |

## Repository layout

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
    ├── jp-tenshoku/                 # general
    │   ├── SKILL.md
    │   └── references/
    ├── jp-tenshoku-it/
    ├── jp-tenshoku-manufacturing/
    ├── jp-tenshoku-service/
    └── jp-tenshoku-medical-care/
```

Naming convention: `jp-` = skills for life and work in Japan (written in Japanese); `cn-` = Chinese-language skills for Chinese users, such as Chinese residents in Japan. A `cn-` skill based on a `jp-` skill keeps the same suffix (e.g. `jp-gyoseishoshi` ↔ `cn-gyoseishoshi`).

## Installation

### Claude Code

Copy a skill folder into your personal skills directory (or into a project's `.claude/skills/`):

```bash
git clone https://github.com/bezierC0/skills.git
cp -r skills/skills/jp-tenshoku ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
Copy-Item -Recurse skills\skills\jp-tenshoku "$env:USERPROFILE\.claude\skills\"
```

### claude.ai / Claude Desktop

Zip the skill folder (or use a prebuilt `.skill` file if provided) and upload it under **Settings → Capabilities → Skills**.

### ChatGPT / Gemini / others

These skills contain no scripts and no external API dependencies, so they work anywhere:

1. Paste the body of `SKILL.md` (without the `---` front matter) into the custom instructions (Custom GPT, Project, Gem, …).
2. Upload the files in `references/` as knowledge files.
3. If file uploads aren't supported, paste the relevant reference file at the start of the conversation.

## Usage

Once installed, just talk naturally — the skill is triggered automatically by its description. For example:

- 「この業務委託契約書をレビューして」 → `jp-legal-assistant`
- 「職務経歴書を添削してほしい」 / "Help me evaluate this job posting in Japan" → `jp-tenshoku`

## Disclaimer

The output of these skills is general information and drafting assistance only. It is **not** legal, tax, or professional advice. Laws, systems and website features change frequently — always verify with official sources and consult a qualified professional (lawyer, 社会保険労務士, tax accountant, etc.) for your specific situation.

## Contributing

Issues and pull requests are welcome. When adding a skill:

- Use the `jp-` / `cn-` prefix to indicate the target users (see the naming convention above).
- Keep `SKILL.md` focused; move long reference material into `references/`.
- Never fabricate statutes, case law, or numbers — mark uncertain points as "to be verified".

## License

[MIT](LICENSE) © 2026 littleCatBaby
