# Baseline Output and Checks

I used ChatGPT/Codex to help adapt the application and run software checks. The analysis and decision are mine; this project is educational and not investment advice.

The baseline below was executed through the local Flask test client. It is a reproducible educational snapshot, not a current investment recommendation. No Purdue AI response was supplied in this run.

| Input or result | Baseline |
| --- | --- |
| NIKE Direct reported revenue change | −6.0% |
| Portfolio rule | Risk-off at a decline of 5% or more |
| SPY / VXUS / IEF / GLD / BIL | 15% / 10% / 35% / 20% / 20% |
| Mandate | PASS, under the model's fixed assumptions |
| Annual modeled return after 10 bps cost | 5.855% |
| Annual modeled volatility | 5.556% |
| One-month 95% modeled VaR | 2.159% |
| Action | Defer pending a validated AI assessment |
| System disposition | Defer decision use |

In a separate software test, the baseline was paired with a deliberately constructed JSON response labeled `ordinary`. The app showed a contradiction and deferred. Invalid JSON and a non-finite input also produced errors. This synthetic test is not a Purdue AI output and does not establish that the portfolio rule is economically valid. The changed-input record and actual Purdue output remain in [validation-and-ai-use.md](validation-and-ai-use.md).
