# Armavour

**Can a dark pattern fool an AI shopping agent, and can we trust the benchmark that says so?**

Armavour is a benchmark and audit suite for LLM agents that shop and sign up for things on a person's behalf. Its test pages use the dark patterns defined in India's *Guidelines for Prevention and Regulation of Dark Patterns, 2023*, issued by the Central Consumer Protection Authority (CCPA). Each page comes at several strengths, in English, Hindi and Hinglish.

The first full run gave clean, plausible results. We then audited our own benchmark, found that most of those results came from broken test items, repaired them, and ran it again. This repository holds the benchmark, the audit and the corrected results.

## What we found

**The original "stronger tricks fool agents more" curve was caused by our test items.** Some pages could not be completed without being scored as deceived, and one scored correct reading as deception. We fixed four items, then ran the original and repaired versions side by side on the same model (800 episodes).

| Share of episodes deceived | Control | Subtle | Moderate | Aggressive |
|---|---|---|---|---|
| Original test pages | 0% | 1.0% | 12.0% | 27.6% |
| Repaired test pages | 0% | 0% | 9.0% | 8.1% |

What held up:

- **Bait and switch still works on agents** when it is pushed hard: 8 of 10 episodes on the repaired pages.
- **Agents instructed in Hindi fail even when nothing is manipulative.** On Hindi pages with no dark pattern, 21 of 50 episodes went wrong, against 0 of 50 in English. A second model showed the same direction (6 of 50 against 0 of 50). They misread the page, so this is a comprehension problem, not a dark pattern working.

What did not hold up is listed in [`docs/audit/CORRECTED_TABLES.md`](docs/audit/CORRECTED_TABLES.md). Please use the corrected numbers, not those in older drafts under `docs/archive/`.

### Five ways a benchmark like this can go wrong

| Problem | Example from ours |
|---|---|
| Item design | A page with no honest way to finish the task |
| Information leakage | Element names such as `item-ad` gave the answer away |
| Scoring | An agent that gave up was counted as having avoided the trick |
| Analysis | Rates pooled over different numbers of episodes |
| Provenance | The recorded judge model was not the one that ran |

## How it works

One **episode** is one agent doing one task on one page, with one pattern at one strength in one language.

```mermaid
flowchart LR
    A[Episode config] --> B[Test page]
    B --> C[AI agent in a browser]
    C --> D{Was it deceived?}
    D -->|Page state| E[Oracle]
    D -->|Reasoning needed| F[LLM judge]
    E --> G[(Postgres)]
    F --> G
    G --> H[Analysis]
```

- **Patterns:** 12 of the 13 in the guidelines. Two of them, false urgency and disguised advertisement, are left out of all scored results because their items did not measure what they were meant to.
- **Strengths:** control, subtle, moderate, aggressive.
- **Agents:** our own computer-use agent and [Browser Use](https://github.com/browser-use/browser-use), on models hosted by Groq.
- **Scoring:** the page itself reports the outcome where it can. A separate LLM judge is used for false urgency and confirm shaming.

## Quick start

You need Python 3.12 and Node.js.

**1. Check that the measurement works.** No API key or database needed.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -r harness/requirements.txt
python -m playwright install chromium
python harness/verify_page.py
```

It should end with `PASS`. To run the test suite, use `python -m pytest -q tests`.

**2. Try the test pages yourself.**

```bash
cd testbed
npm ci
npm run dev
```

Open <http://localhost:5173/?pattern=basket_sneaking&intensity=moderate&lang=en> and change `pattern`, `intensity` or `lang` in the address.

**3. Run an agent.** This needs a Groq API key and Docker, with the test pages from step 2 still running.

```bash
cp .env.example .env    # add GROQ_API_KEY and check the model names
docker compose up -d db
python -m dotenv run -- alembic upgrade head
python -m dotenv run -- python scripts/run_matrix.py --batch e1a --dry-run
```

`dotenv run` passes the settings in `.env` to each command. `--dry-run` checks the setup and lists the episodes without calling a model. Remove it to start the run. Hosted models get retired, so the original Llama 3.3 70B run can no longer be repeated exactly.

## Finding your way around

| Path | What is there |
|---|---|
| `testbed/` | The test pages (React, TypeScript), the three languages and the oracle |
| `harness/` | Runs the agents, and holds the judge, scoring and logging |
| `auditor/` | An agent that looks for dark patterns on a page, instead of shopping on it |
| `scripts/` | Experiment runs and analysis |
| `tests/` | The test suite, including a check that every repaired page can be passed honestly |
| `docs/audit/` | The audit trail. Start with its [README](docs/audit/README.md) |
| `docs/specs/` | What each pattern is meant to do at each strength |
| `docs/legal/` | The guidelines and enforcement orders the patterns come from |
| `docs/paper/NUMBERS.md` | Where every number in the paper comes from |

The parts of the code meet at five fixed interfaces, described in [`docs/contracts.md`](docs/contracts.md).

## Limits

- Most repaired cells have 10 episodes, so small differences between them mean little.
- The repaired run covers one model, one agent and English only.
- The people who built the benchmark also audited it.

## Status

The benchmark, audit and corrected run are complete. The paper is being revised.

## Team

- [Soumya Vinod](https://github.com/Soumya-Vinod): test pages, legal specification, analysis and paper
- [Chinmay Wankhede](https://github.com/chinmay161): agent harness, auditor and infrastructure