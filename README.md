# NieriSoft.LoanCalc — Architecture Plan

Loan calculation API in .NET. Training project by Ranieri Guimarães França.
Goal: master .NET architecture with a real banking domain: loan simulation.

## Features (roadmap, one at a time)
1. **V1** — Price table (French system), pre-fixed rate, DC/365 exponential.
2. **V2** — SAC (constant amortization), SAM (mixed), Bullet (single payment).
3. **V3** — Day-count conventions: DC/360 simple, DC/365 simple, DU/252 compound (CDI/Selic), DC/360 exponential.
4. **V4** — Post-fixed rates with index (CDI, Selic, IPCA), fees, insurance.
5. **V5** — Client application consuming the API, saving XML request/response locally, structured logging.

## Architecture (Clean Architecture)
- **Domain** — entities and pure rules: `Loan`, `Installment`, `AmortizationSystem` (Price/SAC/SAM/Bullet), `DayCountConvention`, `InterestRate`. No database, no framework.
- **Application** — use cases: `SimulateLoan`, DTOs, interfaces (`ILoanRepository`, `ILogger` abstractions).
- **Infrastructure** — XML file storage, logging (Serilog), index providers (future: BCB API for Selic/CDI).
- **Api** (origin server) — ASP.NET Core Web API, endpoints: `POST /api/loans/simulate`.
- **Client** — console app consuming the API, saving XMLs locally, logging errors.

## Rules
- Money: always `decimal`, never `double`.
- Rounding: banker's rounding rules documented and tested.
- Tests: xUnit for every formula (Price, SAC, conventions) with known examples:
  - R$ 100,000, 12% p.a., 12 months → Price installment R$ 8,856.21, total interest R$ 6,274.48.
  - Same loan SAC → first installment R$ 9,282.21, total interest R$ 6,167.72.
- Every API call logged; XML request/response saved with timestamp.

## Day-count conventions reference
| Convention | Regime | Formula | Common use |
|---|---|---|---|
| DC/360 | Simple | (rate/360) × days | Corporate FX loans, title discount |
| DC/365 | Simple | (rate/365) × days | Civil contracts, late charges |
| DU/252 | Compound | (1+rate)^(businessDays/252) − 1 | CDI/Selic indexed bank loans in Brazil |
| DC/360 exp | Compound | (1+rate)^(days/360) − 1 | Pre-fixed commercial, daily capitalization |
| DC/365 exp | Compound | (1+rate)^(days/365) − 1 | Pre-fixed personal/mortgage loans |

## Amortization systems reference
| System | Installment | Use |
|---|---|---|
| Price | Fixed | Personal loans, vehicles, retail |
| SAC | Decreasing | Mortgage (SFH/SFI), BNDES |
| SAM | Average of Price and SAC | Specific mortgage, credit cooperatives |
| Bullet | Single payment at maturity | Working capital, commercial notes, debentures |
