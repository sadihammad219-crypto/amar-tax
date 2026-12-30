# Amar Tax — Multi-Agent Tax Readiness Demonstration

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![CrewAI](https://img.shields.io/badge/CrewAI-C2410C?style=flat-square) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Local simulation](https://img.shields.io/badge/Local%20simulation-475569?style=flat-square)

A Bangladesh individual-tax readiness demonstration using multi-agent orchestration, validated input, deterministic calculations and Markdown reporting.

> **Educational simulation only.** The supplied fictional 2026–27 database is the only tax-rule source. This is not tax advice, an official tax calculator or a production filing service.

## Project at a glance

| Component | Evidence |
| :--- | :--- |
| 4-agent workflow | [CrewAI orchestration](crew.py) with structured task handoffs |
| Offline-first | [Deterministic fallback runner](offline.py), usable without LLM credentials |
| Evaluation | [4 test cases](tests/test_tax_logic.py) and [4 stored example reports](reports/) |
| Structured reporting | [Validated profiles](models.py), [calculation logic](tax_logic.py), [report formatter](reporter.py) |

The default CLI uses the local runner so the sample calculation logic is reproducible. CrewAI provider execution is optional.

## Architecture

```text
Profile → Classifier → Slab Calculator → Document Organizer → Compliance Reviewer → Markdown report
                         ↑ context passed between every downstream CrewAI task ↑
```

`crew.py` declares the four CrewAI agents, their role/goal/backstory, sequential task delegation, `context=[...]`, `verbose=True`, a custom tool, and a Pydantic task output. `offline.py` is a deterministic local fallback, so the project remains demonstrable without API credentials or if an LLM/API request fails. Both paths use the same local data and calculator. `--live-crew` wraps provider execution in `try/except`, logs failure, and falls back to the local DB.

## Install and run

```bash
git clone https://github.com/sadihammad219-crypto/amar-tax.git
cd amar-tax
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py --profile example_profile.json --output reports/example.md
python -m unittest discover -s tests -v
python run_examples.py
```

On Windows PowerShell use `.\.venv\Scripts\Activate.ps1` for activation.

The CLI deliberately uses the offline fallback runner to ensure reproducible tax results. To exercise a configured CrewAI provider, run `python main.py --live-crew`; its LLM must be configured through CrewAI's normal environment settings.

## Recorded simulated scenarios

| Scenario | Result |
|---|---|
| 34-year-old woman, income 1,500,000, investment 200,000, Dhaka | Gross 140,000; rebate 30,000; net 110,000; Passed |
| 16-year-old, income 500,000 | Minor flag; Flagged |
| 45-year-old male, income 300,000, Rangpur | Not mandatory; zero tax |
| Income 800,000, investment 1,000,000 | Investment-exceeds-income flag; allowed investment capped at 160,000 |

[`run_examples.py`](run_examples.py) generates four ready-to-open Markdown artifacts in [`reports/`](reports/). These outputs exercise assignment-defined sample rules, not actual legal or tax rules. The repository includes the scenario tests, but no new execution of the suite is asserted here.

## Limitations

The project uses a fixed simulated database and does not integrate with real tax filing or independently validate current Bangladesh law. Use synthetic profiles and keep provider credentials private.


---

**Hammad Sadi** · [GitHub portfolio](https://github.com/sadihammad219-crypto) · [LinkedIn](https://www.linkedin.com/in/hammad-sadi-7a44993ba/)
