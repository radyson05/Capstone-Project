# Data and Assumptions

I used ChatGPT/Codex to help document the inputs. The analysis and decision are mine; this project is educational and not investment advice.

## Nike operating evidence

The default input is NIKE Direct revenue's reported −6% change for fiscal 2026, from $18.8 billion to $17.7 billion, as summarized in the Project 1 research from [Nike's FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/320187/000032018726000088/nke-20260531.htm). The other AI-prompt facts concern reported Digital and Greater China changes. The user can enter a different number as a hypothetical, not as a newly reported result. The app does not fetch current data.

The selection threshold of −5% is an analyst-defined scenario rule. The reported company metric is historical; there is no evidence in this build that it predicts diversified ETF returns. Check the original filing and period before making an inference.

## Sentinel teaching inputs

The portfolio component reuses fixed assumptions from Project 2. Annual returns and volatilities are decimal rates, not observed performance or a current market forecast.

| Asset | Annual return assumption | Annual volatility assumption | Correlation with SPY |
| --- | ---: | ---: | ---: |
| SPY | 10.8% | 18.5% | 1.00 by definition |
| VXUS | 7.2% | 20.5% | 0.18 |
| IEF | 4.1% | 7.5% | −0.06 |
| GLD | 6.4% | 16.0% | 0.04 |
| BIL | 4.5% | 0.8% | −0.08 |

The model deducts 10 basis points from the annual return assumption. It includes the diagonal variance terms and correlations between SPY and each other asset, but omits correlations among the other four assets. It estimates one-month 95% VaR using 1.65 times annual volatility divided by the square root of 12, less one-twelfth of annual return, with a floor of zero. This simplified normal approximation is not a stress test of all tail losses.

The displayed limits require BIL of at least 10%, no asset over 45%, equities no more than 60%, and modeled one-month VaR no more than 6%. The method has no live prices, backtest, tax analysis, tested costs or investor-specific suitability assessment.
