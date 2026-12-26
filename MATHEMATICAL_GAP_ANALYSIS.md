# Mathematical gap analysis

Scope is limited to calculations found in the repository. Pure calculation functions and reference tests exist for EMI, SIP future value, CAGR and FD maturity, along with controller and client request tests. The API and client calculator test commands could not start on 24 December 2026 because npm reported `ENOSPC` (no space left on device); the examples below describe code and checked-in test fixtures, not a successful test run in this refresh. No external oracle is declared.

## Implemented calculations

### Loan EMI

`apps/api/src/services/financeCalculations.ts` computes monthly rate `r = annualPercent / 1200`, number of payments `n = tenureMonths`, and principal `P`. For `r = 0`, EMI is `P/n`; otherwise:

`EMI = P × r × (1+r)^n / ((1+r)^n − 1)`.

This is the standard fixed-payment amortizing loan formula under a nominal annual interest rate divided into 12 equal monthly periods, payments at month end, unchanged rate, and no fees/insurance. The pure helper has zero-rate and overflow guards. Checked-in tests include a numerical reference, present-value identity, amortization balance and boundary cases. The authenticated calculator UI labels the rate convention. Loan-record EMI behavior remains a separate stored estimate and outstanding balance is not automatically amortized.

### Dashboard income, expenses, savings rate, balances and ratios

`dashboardService.ts` converts weekly source income to `amount × 52/12`, annual to `/12`, monthly unchanged; it filters active and currently effective sources. Current-month transaction expense/income is a calendar month in UTC. `totalIncome = recurringIncome + transactionIncome`; savings rate is `(totalIncome − currentMonthExpenses)/totalIncome × 100`. Assets sum account balances + legacy Investment.currentValue; liabilities sum Loan.outstanding; net worth is assets minus liabilities. Debt-to-income is sum of stored EMI / totalIncome × 100. Emergency-fund months is liquid checking/savings/salary account balances / current-month expenses. A heuristic health score clamps savings rate, DTI and fund months to component bands (40/30/30 points). `dashboardService.test.ts` covers effective dates, recurrence conversion, additive transaction income and user scoping using mocked Prisma delegates.

Assumptions/limitations: recurring source amounts treated as gross monthly-equivalent cash flow regardless of one-off timing; all transaction amounts positive magnitudes with type carrying sign; no account balance reconciliation from transactions; empty income/expense conditions return nulls; monthly expense denominator is a single observed month. Critical arithmetic discrepancy: if any recurring source yields positive income, transaction income is ignored rather than added, so salary transactions can disappear from the income total; conversely fallback is transaction income only when recurring total is zero. Expense can exceed income, producing negative savings rate later clamped to zero for score. Debt-to-income uses contractual EMI even if loans are nearly paid and no income is recorded yields null. Emergency fund ratio fluctuates with current-month spend and is null if no spend. These are dashboard indicators, not standardized financial health measures.

### Monthly snapshot and budget progress

Snapshot stores the current point estimate under `(userId, UTC year, month)` on every dashboard request; later requests overwrite values and `capturedAt`. `netWorthChange` compares against prior calendar month snapshot if present. A current-month snapshot is not a true monthly close; missing prior visit means missing comparison and within-month edits rewrite history. Budget progress is `min(100, currentAmount/max(1,targetAmount) × 100)`, remaining gap is nonnegative, time is months `(targetDate-now)/(30.4375 days)` floored to 1, required saving is gap/months. No check for already-past target, target amount under 1 currency unit, or overfunded display beyond 100%; no link between goal contributions and cash flow. These are planning estimates.

### FIFO stock holdings and realized P&L

`stockLedger.ts` orders active trades by trade date, creation time, ID. Buy lot basis is `quantity × executionPrice + fees`; sells consume earliest lots, prorate each lot's decimal cost, and realize `sale quantity × price − sell fees − matched basis`. A reversal filters the reversed original and itself from the active ledger. Fees and prices use Prisma Decimal, quantity is integer shares. A checked-in fixture asserts remaining cost ₹241.00 and realized P&L ₹66.00 for its sample trades. `portfolioAnalytics.ts` joins user-entered prices to FIFO holdings, marks prices stale after seven days, and reports incomplete totals if any active position lacks a price. Rebalance preview requires a complete current valuation. This is not a quote feed, tax reporting, corporate-action adjusted basis, or IRR. Fractional shares are rejected; multi-currency and same-day ordering are not comprehensively covered.

## Monte Carlo model audit

`apps/web/src/lib/investment-simulation.ts` defines fixed annual arithmetic growth assumptions and annual volatilities:

| Asset | annual growth input | annual volatility input |
|---|---:|---:|
| Equity | 12% | 15% |
| Debt | 7% | 3% |
| Gold | 8% | 10% |

For each asset and month it draws independent standard normal `Z` and samples `R = exp((ln(1+CAGR) − σ²/2)/12 + σ/√12 × Z) − 1`. Weighted portfolio simple return is sum of allocation weights times each asset's sampled return. Portfolio balance is updated `V ← V(1+Rportfolio) + SIP`; therefore contributions occur at month end and do not earn return until the next month. It simulates 1,000 paths and linearly interpolates empirical P10/P50/P90 at year ends.

The lognormal conversion is internally consistent if CAGR inputs mean annual expected arithmetic return under lognormal assumptions: the monthly expected gross return is `(1+CAGR)^(1/12)`, and annualized variance is approximately supplied σ². Independent reference cases: with all weights and SIP zero, all percentiles should be zero; with monthly SIP and returns zero, year `t` value should be `12 × SIP × t` (this is a formula identity, but implementation has no deterministic injection/test). These cases are not encoded as tests.

Material gaps: `Math.random` prevents deterministic replay; no explicit RNG seed, confidence intervals, convergence check or testable injected sampler; the three assets' innovations are sampled independently, imposing zero correlation; portfolio weighted returns can be negative below −100% in aggregate in extreme samples; no rebalance/reinvestment drift convention is disclosed; 1,000 paths give noisy tails; no inflation, tax, fees, contribution escalation, sequence scenario or historical calibration. A test file and `test:web:simulation` command now exist, but this refresh could not start npm tests because of `ENOSPC`. P10/P90 are simulated percentiles conditional on assumptions, not confidence bounds or guarantees.

## Remaining calculation and risk-metric gaps

| Metric | Standard form / convention to specify | Required data and edge cases |
|---|---|---|
| XIRR / money-weighted return | Solve `Σ CF_i/(1+r)^((date_i−date_0)/365)=0` with explicit day-count convention and root policy | At least one positive/negative cash flow, irregular dates, multiple/no roots, `r≤−1`, convergence/bracketing and duplicate dates. Missing. |
| Time-weighted portfolio return | Chain-linked subperiod returns, labeled separately from XIRR | Valuation series, external flows, distributions, fees, currency, missing/stale prices. Missing. |
| Standalone calculator verification | EMI, SIP future value, CAGR and FD maturity functions and UI/API routes exist | Test fixtures exist, but test commands failed to start in this refresh due to `ENOSPC`; no browser journey was observed. |
| Volatility | Sample standard deviation of periodic returns, annualized by `√periods/year` | Frequency, sample/population estimator, missing observations, total vs excess returns. Missing. |
| Sharpe | `(annual portfolio return − annual risk-free rate)/annualized volatility` with matched period conventions | Risk-free series/rate, annualization and zero-volatility case. Missing. |
| Drawdown | `V_t / max_{s≤t} V_s − 1`; maximum is minimum drawdown | Consistent total-return series, external flows adjusted, inception/initial peak handling. Missing. |
| VaR / CVaR | Quantile loss and conditional mean tail loss at stated horizon/confidence/model | Return/loss sign convention, historical/parametric/simulated estimator, finite sample/tail interpolation. Missing. |

No external calculation library/oracle is declared. The EMI and FIFO examples above are independently hand-checked identities/fixtures only. The projection has no deterministic cross-check. Do not represent these metrics as implemented or validated in a demo.
