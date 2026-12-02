# Agent Skills

A collection of domain-specific skills designed for AI agents. Each skill distills a body of authoritative literature and field-tested practice into a compact instruction set, so an agent can perform that task at expert level instead of giving generic advice.

> 中文版：[README_cn.md](README_cn.md)

## Included Skills

This repository currently ships **8** core skills.

### 1. [Domestic Marketing Compliance](domestic-marketing-compliance/SKILL.md)

*   **What it is**: a "red-line detector" for marketing copy published in the Chinese market.
*   **Core contents**:
    *   **Advertising-law red lines**: banned superlatives ("no. 1", "the best", absolute claims) and prohibited medical-efficacy promises under the PRC Advertising Law.
    *   **Per-platform adaptation**: platform-specific forbidden terms and moderation logic for WeChat, Douyin, Xiaohongshu and similar channels.
    *   **Compliant rewrites**: concrete substitute phrasings for risky terms, so the copy can still be published.
*   **Good for**: WeChat official-account articles, e-commerce product pages, livestream scripts, brand website copy.

### 2. [Video Storyboard Pro](video-storyboard-pro/SKILL.md)

*   **What it is**: a "director's brain" that turns a written script into cinematic shot-by-shot storyboards.
*   **Core contents**:
    *   **Theory from master texts**: synthesizes 17 classic film and animation storyboard works (e.g. Steven D. Katz, *Film Directing Shot by Shot*).
    *   **End-to-end workflow**: content analysis (3A framework), shot-language design, character and asset sheets, and image-generation parameter output.
    *   **AI-tool adaptation**: prompt structures tuned for text-to-image generation.
*   **Good for**: short-video production, commercial advertising planning, animation storyboard development.

### 3. [Viral Copywriting](viral-copywriting/SKILL.md)

*   **What it is**: a "gold-medal copywriter" focused on traffic and conversion.
*   **Core contents**:
    *   **Classic formula library**: draws on 50+ marketing classics, covering AIDA, PAS, FAB, 4P and other core writing frameworks.
    *   **Viral patterns**: six persuasion principles, reusable headline templates, and the five headline formulas popularised by Lü Bai.
    *   **Topic-specific deep dive**: a dedicated **Xiaohongshu** playbook ([xiaohongshu-guide.md](viral-copywriting/references/xiaohongshu-guide.md)).
*   **Good for**: building new social accounts, marketing soft articles, lead-generation copy, personal brand building.

### 4. [Xianzong Travel Consultant AIPay](xianzong-travel-consultant-aipay/SKILL.md)

*   **What it is**: turns a line of requirements into an execution-ready itinerary with typeset PDF delivery — a **paid, pay-per-use** skill, now with current-information verification and multilingual output.
*   **Core contents**:
    *   **7 mandatory delivery sections**: trip overview, day-by-day schedule (down to morning/afternoon/evening and departure times), intercity and local transport, lodging-area advice, food recommendations, itemized budget, and important cautions.
    *   **Execution-level detail**: ticketing and reservations, advance-booking deadlines, age/height constraints, rest windows, walking limits, and concrete fallbacks for rain, sold-out tickets, closures, fatigue and delays.
    *   **Fact verification**: prices, opening hours and operating rules are marked as verified with source/date or left explicitly as needing verification.
    *   **Typeset PDF + email delivery**: cover page, table of contents, branded footer, an ~90-day download link, and delivery to the provided email address.
    *   **Personalization and language**: `country_code`, traveller scenarios, 11 themes and 9 content focuses; Chinese, English, Japanese, Korean and French delivery via `language`, with English fallback.
    *   **Alipay AI pay-per-use (HTTP 402)**: CNY 0.99 per call (approximately USD 0.15), no subscription and no auto-renewal; payment is delegated to the official `alipay-payment-skill` / `alipay-bot`, with no payment or signing implementation in this skill.
*   **Bundled files**:
    *   [`references/402-travel-flow.md`](xianzong-travel-consultant-aipay/references/402-travel-flow.md): the updated full 402 flow (obtain bill → pay → retrieve the resource with the payment proof).
    *   [`scripts/travel_aipay.mjs`](xianzong-travel-consultant-aipay/scripts/travel_aipay.mjs): `body` / `probe` / `pay` / `complete` / `render` subcommands, zero third-party dependencies.
    *   [`tests/`](xianzong-travel-consultant-aipay/tests): mock-server and offline tests for the complete flow without network access or real payment.
    *   [`SKILL_cn.md`](xianzong-travel-consultant-aipay/SKILL_cn.md) and [`SKILL_en.md`](xianzong-travel-consultant-aipay/SKILL_en.md): Chinese and English editions.
*   **Runtime requirements**: Node.js >= 18 and the official `alipay-bot` (`@alipay/agent-payment`); no Python or pip packages needed.
*   **Good for**: family trips with kids, travelling with elderly parents, team building, outbound travel, honeymoons, study travel, wellness trips, weekend getaways — any trip that needs execution-level detail rather than a list of attractions.

### 5. [Mystery Game · Office Murder Case](game-office-murder-case/SKILL.md)

*   **What it is**: an immersive single-player, locally run murder-mystery adventure. The player is the detective; AI characters are fictional suspects and one AI acts as the Dungeon Master.
*   **Core contents**:
    *   **Natural-language investigation**: freely question characters, search scenes, investigate the body or objects, confront pairs and vote.
    *   **Character-isolated knowledge**: each AI character reads only its own Markdown script, preventing accidental disclosure of other suspects' secrets.
    *   **Complete game flow**: phase advancement, round management, AI-to-AI questioning, vote counting and final truth reveal are handled by the engine.
    *   **Local and offline-first**: works with local Ollama or OpenAI-compatible APIs, and includes a `--mock` mode that requires no API key.
    *   **Script-data separation**: one Markdown file per character and directory-based scenarios make new murder-mystery cases independent of the game engine.
*   **Bundled files**:
    *   [`references/004-office-murder/`](game-office-murder-case/references/004-office-murder/) and [`scripts/game.py`](game-office-murder-case/scripts/game.py): the example scenario, character scripts, clue files and local game runner.
    *   [`tests/run_offline.py`](game-office-murder-case/tests/run_offline.py) and [`tests/replay_full_game.py`](game-office-murder-case/tests/replay_full_game.py): offline flow and replay tests.
    *   [`SKILL_cn.md`](game-office-murder-case/SKILL_cn.md): the Chinese edition of the skill instructions.
*   **Runtime requirements**: Python >= 3.10. It is fictional entertainment and does not provide real-world criminal guidance.
*   **Good for**: solo deduction games, AI-hosted mystery sessions, clue investigation, character questioning and scripted-roleplay practice.

### 6. [Xianzong Linglingji Free](xianzong-linglingji-free/SKILL.md)

*   **What it is**: a **free, offline, no-sign-up, no-payment** chat edition of Linglingji (仙踪问道 · 灵灵机) — it takes the **3** most-asked scenarios out of the full version's 24 and turns them into a self-contained free skill: **marriage timing / dream interpretation / tarot**.
*   **Core contents**:
    *   **Rules before prose**: every conclusion is backed by something that was actually computed — the simplified four pillars (day pillar from the 1949-10-01 JiaZi anchor, Five-Rat hour pillar, approximate Start-of-Spring year pillar), spouse star and peach-blossom position, a 25-entry dream-imagery table, and a deterministic 78-card tarot draw.
    *   **Fixed answer shape**: conclusion → basis → suggestion → compliance statement, a few hundred words of Markdown, with no fatalistic verdicts and no specific dates.
    *   **Compliance built in**: explicitly a traditional-culture learning / psychological reference, not a prediction; no medical, psychological, legal or investment judgement; no doom-saying from dream imagery or cards.
    *   **Honest scope boundary**: the free edition gives you the skeleton only — no chart-strength verdicts, luck cycles, multi-turn memory, image recognition or PDF export; those stay in the full version.
    *   **One guided upsell per answer**: the closing guidance wording lives in `references/scenes-overview.md` and at the end of each scene file.
*   **Bundled files**:
    *   [`references/scene-01-marriage.md`](xianzong-linglingji-free/references/scene-01-marriage.md), [`scene-02-dream.md`](xianzong-linglingji-free/references/scene-02-dream.md), [`scene-03-tarot.md`](xianzong-linglingji-free/references/scene-03-tarot.md): per-scenario rules, lookup tables and closing guidance.
    *   [`references/scenes-overview.md`](xianzong-linglingji-free/references/scenes-overview.md): the full version's 7 categories · 24 scenarios, plus the free-vs-full comparison table.
    *   [`scripts/linglingji_free.mjs`](xianzong-linglingji-free/scripts/linglingji_free.mjs): `scenes` / `marriage` / `dream` / `tarot` subcommands, zero third-party dependencies.
    *   [`tests/run_offline_tests.mjs`](xianzong-linglingji-free/tests/run_offline_tests.mjs): offline self-test of the script outputs and parameter boundaries.
    *   [`SKILL_cn.md`](xianzong-linglingji-free/SKILL_cn.md): the Chinese edition of the skill instructions.
*   **Runtime requirements**: Node.js >= 18; no network access and no Python packages needed.
*   **Good for**: "when will I meet the right person", "what does it mean to dream of a coffin / snake / water / losing teeth", "draw three cards on where this is going" — light, low-commitment traditional-culture readings.

### 7. [Xianzong Resume-JD Match Free](xianzong-resume-jd-match-free/SKILL.md)

*   **What it is**: a free resume-to-job-description pre-screen that combines structured LLM judgments with a deterministic local score calculation.
*   **Core contents**:
    *   **Six-dimension evaluation**: core skill match, experience relevance, level and scope fit, achievements and responsibilities, soft skills and culture evidence, and potential or transferability.
    *   **Evidence-first judgment**: dimension scores must use resume evidence and are capped where evidence is missing, without inventing education, ownership, metrics or team size.
    *   **Hard-gate screening**: identifies explicit knockout rules, gate penalties, and unresolved facts that may affect eligibility.
    *   **ATS and tailoring guidance**: checks format risks and returns no more than three concrete resume edits, plus a match score and level.
*   **Bundled files**:
    *   [`references/method.md`](xianzong-resume-jd-match-free/references/method.md): scoring dimensions and fixed-weight synthesis rules.
    *   [`references/evaluation-schema.md`](xianzong-resume-jd-match-free/references/evaluation-schema.md): the exact JSON contract returned by the LLM.
    *   [`scripts/score_match.mjs`](xianzong-resume-jd-match-free/scripts/score_match.mjs): validates evaluation JSON and calculates the final result locally.
    *   [`tests/run_offline_tests.mjs`](xianzong-resume-jd-match-free/tests/run_offline_tests.mjs): offline script validation.
*   **Runtime requirements**: Node.js >= 18. Resume and JD text can be supplied directly; PDF/DOCX extraction happens outside the script.
*   **Good for**: checking whether a resume fits a target role, locating missing skills, finding explicit rejection gates and planning targeted resume edits.

### 8. [Xianzong Resume Quality Free](xianzong-resume-quality-free/SKILL.md)

*   **What it is**: a free resume-quality check that uses structured LLM judgments for evidence and a local script for deterministic scoring and Markdown report generation.
*   **Core contents**:
    *   **Seven-dimension evaluation**: impact and quantification, completeness and structure, clarity and professionalism, authenticity and credibility, skill presentation, career progression, and format/ATS friendliness.
    *   **Evidence-first diagnosis**: every finding cites resume text or explicitly states that evidence is insufficient; unsupported credentials, tenure, metrics or responsibilities are never invented.
    *   **Prioritized improvements**: identifies format and ATS risks, then returns no more than three priority resume actions.
    *   **Determinable output**: fixed weights produce a final score and level, supported by a downloadable or generated Markdown report.
*   **Bundled files**:
    *   [`references/method.md`](xianzong-resume-quality-free/references/method.md): scoring dimensions and fixed-weight rules.
    *   [`references/evaluation-schema.md`](xianzong-resume-quality-free/references/evaluation-schema.md): the exact JSON contract for quality judgments.
    *   [`scripts/score_quality.mjs`](xianzong-resume-quality-free/scripts/score_quality.mjs): validates evaluation JSON and generates the score and Markdown report.
    *   [`tests/run_offline_tests.mjs`](xianzong-resume-quality-free/tests/run_offline_tests.mjs): offline script validation.
*   **Runtime requirements**: Node.js >= 18. PDF, DOCX or image text extraction can be handled by the host application.
*   **Good for**: resume quality checks, quantification review, completeness and professionalism audits, career-progress diagnosis and ATS-format screening.

---

## Installation

### Option 1: Clone the repository (recommended)

Clone this repository if you want to use the skills locally or extend them:

```bash
git clone https://github.com/[your-username]/agent_skills.git
```

### Option 2: Manual integration

1. Open the skill directory you need (e.g. `video-storyboard-pro/`).
2. Copy the contents of `SKILL.md` into your agent's system prompt or configuration file.
3. If the skill ships a `references/` directory, load the relevant reference files as well for the best results.

### Option 3: VS Code agent integration

If you use a VS Code extension that loads local skills (for example GitHub Copilot custom instructions):

1. Add the absolute path of this repository to your agent's skill search locations.
2. Activate a skill in chat (e.g. `@agent load domestic-marketing-compliance`).

> **Note**: VS Code does not scan arbitrary directories by default — declare the skill directory through `chat.agentSkillsLocations` in `.vscode/settings.json`. In addition, a skill's `name` must exactly match its directory name (lowercase letters, digits and hyphens only), as in `xianzong-travel-aipay`.

### Verifying the paid skill offline

The travel-consultant skill ships a mock server, so you can validate the full 402 flow without network access or a real payment:

```bash
cd xianzong-travel-consultant-aipay
node tests/run_offline_tests.mjs
```

The free Linglingji skill needs no payment at all, and its script layer can likewise be verified offline:

```bash
cd xianzong-linglingji-free
node tests/run_offline_tests.mjs
```

The resume-JD matching skill has a zero-dependency offline test suite:

```bash
cd xianzong-resume-jd-match-free
node tests/run_offline_tests.mjs
```

The resume-quality skill also includes an offline test suite:

```bash
cd xianzong-resume-quality-free
node tests/run_offline_tests.mjs
```

## Contributing

New domain skills are welcome. Please make sure your skill:

- Has clear metadata (name, description, tags).
- Cites authoritative sources or verified, field-tested data.
- Is structured so an agent can follow it directly.
- Has a directory name identical to the `name` field in `SKILL.md`.
- Ships offline-runnable tests if it contains executable scripts (see `xianzong-travel-consultant-aipay/tests/`), so users can verify the flow without paying or going online.

## License

See [LICENSE](LICENSE).

