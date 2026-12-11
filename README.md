# Nike and Sentinel Integrated Financial Analysis System

I used ChatGPT/Codex to help adapt code, validate software behavior, and draft documentation. The analysis and decision are mine; this project is educational and not investment advice.

**Working build; not submission-ready.** The locked prediction, actual Purdue AI evidence, final review, GitHub links, and videos remain outstanding. The system is recommended for **deferral** for decision use until those items and independent validation are complete.

## Run locally

Requires Python 3.10 or later and internet access for dependency installation. In PowerShell, from this folder:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. Enter a Nike Direct revenue change, then request an AI review or paste a response using the manual protocol. The app displays the exact prompt under the expandable protocol. The default is the reported FY2026 change; a different value is a hypothetical scenario. A response is usable only after a human checks the cited facts and the reasoning.

To call Purdue GenAI Studio, create your own API key through your account and set `$env:GENAI_API_KEY` in the local PowerShell session; optionally set `$env:GENAI_MODEL` to an available model ID. `.env.example` lists the variables but is not automatically loaded by the app. Do not commit a key. See [Purdue RCAC API documentation](https://docs.rcac.purdue.edu/services/genai/api/). If the API is unavailable, send the exact displayed prompt through the permitted manual route, paste the actual response into the app, and preserve the prompt, response and your validation in the record.

## Integration and reuse

Nike Direct revenue change from Project 1 is a shared input: an analyst-defined decline threshold of 5% or more selects the Project 2 defensive Sentinel portfolio; otherwise the neutral portfolio is shown. The same input appears in the AI evidence and the contradiction check. The model reuses Project 2 portfolio weights, risk calculations and mandate checks in `sentinel.py`, adapted from the existing Sentinel Flask app. The corporate source is the Project 1 Nike research and its cited [FY2026 10-K](https://www.sec.gov/Archives/edgar/data/320187/000032018726000088/nke-20260531.htm). The threshold is a scenario assumption, not a proven signal or valuation.

`app.py:call_genai` requests an interpretive assessment; `validate_ai_output` checks its structure and evidence IDs. `evaluate` applies the contradiction and mandate gates. A syntactically valid answer may still be wrong, and human validation is essential. The AI interpretation affects the conditional research-pilot gate; it does not authorize trades.

## Limits and records

Portfolio returns, volatilities and correlations are fixed teaching assumptions. The risk calculation omits correlations between non-SPY assets, has no backtest, and is not current market data. The model does not estimate Nike value, prove causation, establish suitability, or execute trades. See the [baseline output](docs/executed-output.md), [data and assumptions](docs/data-and-assumptions.md), [decision memo](docs/decision-memo.md), [validation record](docs/validation-and-ai-use.md), [launch draft](docs/launch-post.md), and [manifest](docs/manifest.md). The AI-assisted prediction in the validation record must be committed before the changed-input run; the record discloses its authorship and the reported professor instruction.
