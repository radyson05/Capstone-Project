# Validation and AI Use Record

I used ChatGPT/Codex to adapt code, run software checks, and draft documentation. The analysis and decision are mine; this project is educational and not investment advice.

**Status: incomplete.** Preserve actual evidence and finish the open items before submission. Do not describe a synthetic test as an AI response.

## Sources, dates and AI-use details

The corporate evidence is Nike's [FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/320187/000032018726000088/nke-20260531.htm), for the fiscal year ended May 31, 2026. My earlier Project 1 research records an access date of September 1, 2026. Sentinel's fixed teaching assumptions come from my Project 2 app, whose snapshot is labeled November 22, 2026. The application does not retrieve later company results or live portfolio prices; no point-in-time backtest is claimed. See [data and assumptions](data-and-assumptions.md) and [executed output](executed-output.md).

| Material use | Tool and exposed model/version | Interaction date | Disposition |
| --- | --- | --- | --- |
| Adapted the application, generated documentation, and checked software behavior | ChatGPT/Codex; exact model/version from the original interactions was not recorded | December 10, 2026 | Code and outputs retained for review; synthetic tests identified as such |
| Drafted the changed-input prediction | ChatGPT/Codex; exact model/version from the original interaction was not recorded | December 10, 2026 | AI assistance disclosed below; expected values are predictions, not results |
| In-app interpretation | Purdue GenAI Studio; actual model and version pending the real run | Pending | No actual response or review recorded yet |

The exact version was not retained and should not be guessed. Add any other tools, dates, versions and material uses you actually used, along with how you checked or rejected their output.

## Reuse and implementation

Project 1 supplies Nike Direct and regional operating research, sourced to the FY2026 10-K. Project 2 supplies the Sentinel portfolio weights, risk calculation, and mandate checks in `sentinel.py`. `app.py:call_genai` is the Purdue AI call, `validate_ai_output` is its output guard, and `evaluate` applies the shared-input integration and conflict gate. The original Sentinel app accepted a selected regime rather than calculating its described market signal; the capstone explicitly labels its new Nike threshold as an analyst-defined scenario rule.

## Checks actually performed

On the local Flask test client, the default page returned HTTP 200 and displayed deferral without a validated AI response. A **synthetic**, manually constructed JSON response labeled `ordinary` with the default −6% input produced HTTP 200 and the conflict deferral. The synthetic response tests disagreement across the shared corporate input and the AI/decision component; it is not output from a model. An invalid JSON response produced the JSON guard error. A `nan` input produced the finite-input error and deferral. The default model returned weights of 15/10/35/20/20 percent, mandate PASS, annual return 5.855%, annual volatility 5.556%, and one-month VaR 2.159%. These checks do not establish financial validity.

The schema guard enforces keys, allowed labels, basic rationale length, and allowed IDs. It does not verify whether the rationale actually follows the evidence. A human must inspect all claims, verify citations and record a challenge or correction. Check for prompt injection and unsupported claims; do not use a malformed or unverified response.

## Actual generative AI run and challenge — pending

Use the in-app exact prompt with Purdue's API or, if it fails, the manual protocol. Save the exact prompt, model and date, raw response, validation result, the specific claim challenged, source evidence, correction and impact on the decision. **No actual Purdue output or challenge has been recorded yet.** Record API failure accurately if applicable; do not paste a fabricated response.

The exact default-case prompt is:

```text
Review the following Nike evidence for a committee. Do not invent facts or prices. Return ONLY JSON with keys concern, rationale, fact_ids. concern must be elevated or ordinary; rationale must be a short explanation; fact_ids must be a nonempty list containing only F1, F2, F3 or SCENARIO. This is an interpretive operating-risk judgment, not an investment recommendation.
F1: Nike FY2026 NIKE Direct revenue declined 6% as reported, from $18.8bn to $17.7bn.
F2: Nike FY2026 Digital sales declined 12%; Nike attributed the decline primarily to reduced traffic.
F3: Nike FY2026 Greater China revenue declined 11% as reported; Nike expected negative effects through fiscal 2027.
SCENARIO: user-selected reported NIKE Direct revenue change is -6.0%. If SCENARIO differs from F1, treat it as a hypothetical, not a reported result.
```

For another input, use the prompt displayed by the app for that input; preserve it exactly. A reviewer should verify whether each cited identifier supports the model's reasoning and compare any claimed numbers to the underlying filing.

## Locked Changed-Input Record — prediction drafted; run pending

I used ChatGPT/Codex to draft this prediction. My professor told me to disregard the AI-off authorship requirement; the published [course architecture](https://github.com/CinderZhang/FIN43900-Fall2026/blob/main/PROJECT-SUBMISSION-ARCHITECTURE.md) states that the prediction should be human-authored without AI. I will disclose this assistance and confirm that the professor's instruction applies to this record.

**Baseline:** NIKE Direct revenue change of −6.0%, the reported FY2026 input.  
**Changed input:** −4.0%, a hypothetical; hold the other settings fixed and do not request or paste an AI assessment during the run.  
**Prediction:** I expect the portfolio to change from risk-off to neutral because the hypothetical decline is less severe than the app's 5% threshold. I expect the combined SPY and VXUS allocation to increase from 25% to 40%, with the balance moving out of defensive assets. This is a prediction about the model's rule, not proof that Nike revenue predicts ETF performance.  
**Expected decision effect:** Without a validated AI output in either case, I expect the action to remain deferred even though the model allocation changes. The separate system-use decision also remains deferred while validation is incomplete.  
**Prediction recorded:** December 10, 2026, 7:52 p.m. Eastern time; drafted with AI assistance and recorded before the changed-input run.  
**Pre-run GitHub commit:** [link to the commit made before running]  
**Baseline output:** [record actual output after the commit]  
**Changed output:** [record actual output after the commit]  
**Comparison, decision effect and diagnosis:** [reconcile the actual results to the prediction, including any disagreement]

Commit the prediction and timestamp to GitHub before running the changed-input case. Preserve the original commit and link it here after the run. The outcome has not yet been observed and must not be backdated or invented.
