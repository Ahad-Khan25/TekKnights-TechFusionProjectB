# CityLab Diagnostic AI — Clinical Lab Report Explainer (Claude + MCP)

> Patient-facing diagnostic report interpretation suite built for clinical laboratory workflows—combining structured biomarker extraction, deterministic reference-interval flagging, **Anthropic Claude**, **Model Context Protocol (MCP)** context tools, and trilingual plain-language summaries (`English`, `Urdu`, `Roman Urdu`).

---

## Problem & Clinical Guardrails

Patients receiving multi-page diagnostic PDFs struggle to interpret clinical abbreviations (`HbA1c`, `TSH`, `ALT`, lipid panels) and reference ranges, while unconstrained medical chatbots risk fabricating diagnostic conclusions.

**CityLab Diagnostic AI** separates deterministic biomarker parsing from grounded language explanation:
1. **Deterministic Report Parser:** Extracts test names, measured values, units, and laboratory reference intervals from uploaded diagnostic reports.
2. **Reference-Interval Flagging:** Categorizes out-of-range biomarkers (`Low`, `Normal`, `Borderline`, `High`) in code before invoking the LLM.
3. **Claude + MCP Grounded Explanation:** Uses Anthropic Claude with MCP reference tools to generate structured, non-alarmist patient explanations in **English, Urdu, or Roman Urdu**, enforcing explicit non-diagnostic clinical safety disclaimers.

---

## Architecture

```mermaid
flowchart LR
    Upload(["Patient Lab Report<br/>PDF / Image / Text"]) --> Parser["Biomarker & Unit<br/>Extractor"]
    Parser --> Flag["Deterministic Reference-Range<br/>Classifier"]
    Flag --> Claude["Anthropic Claude +<br/>MCP Clinical Context Tools"]
    Claude --> Guard["Safety Disclaimer &<br/>Non-Diagnostic Policy Filter"]
    Guard --> UI(["Trilingual Patient Dashboard<br/>EN · Urdu · Roman Urdu"])
```

---

## Quickstart

```bash
git clone https://github.com/Ahad-Khan25/TekKnights-TechFusionProjectB.git
cd TekKnights-TechFusionProjectB
cp .env.example .env
# Or launch via Docker Compose:
docker compose up --build
```

### Run Automated Tests

```bash
pytest -q
```

## License

Released under the [MIT License](./LICENSE).
