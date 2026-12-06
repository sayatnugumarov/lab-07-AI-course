# DECOMPOSITION — the task in named parts, before any code

**Task:** find an ordering policy for the shop in three ways, score them with one rule, change one condition of the shop, and recommend one way.

The names below are my plan.

## 1. The subproblems

| # | Subproblem | What it does | README part |
|---|---|---|---|
| S1 | **Shop** | Simulates one day. Also gives the full tables `P` and `R`. Has the delivery fee K. | Part 1 |
| S2 | **Scoring rule** | Gives a policy one number: exact discounted profit from stock 5, γ = 0.95. | Part 1 |
| S3 | **Order-up-to sweep** | Tries every "fill up to S" rule and keeps the best. | Part 1 |
| S4 | **Value iteration** | Finds the best policy from `P` and `R`. | Part 2a |
| S5 | **Q-learning** | Learns a policy from simulated days only. | Part 2b |
| S6 | **Comparison** | Runs S3–S5 on one shop and ten seeds, computes regret, saves `results.json`. | Parts 3, 4, 5 |
| S7 | **Recommendation** | Chooses one route and says when the choice would change. | JUSTIFICATION.md |

- **Complete:** every part of the README is in one row of the table.
- **No overlap:** S2 scores *one* policy. S6 decides *which* policies are scored and turns scores into regret.
- **Part 4 is not a new subproblem.** It is S6 again with a different input (fee K or number of days).
- **Why S1 and S2 are apart:** in Part 4 the shop changes, but the scoring rule must stay the same.

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| S1 | prices, demand, fee K | one day: `(reward, next_stock)`; `P` `(actions, states, states)`; `R` `(states, actions)` |
| S2 | policy (one order per stock level) | score in tenge |
| S3 | simulated days | best level S and its policy |
| S4 | `P`, `R`, γ | best values `V`, best policy |
| S5 | simulated days, seed, α, ε | table `Q` `(states, actions)`, policy |
| S6 | shop, seeds, number of days | table of regret (mean, sd, min, max) and cost; `results.json` |
| S7 | `results.json` | written choice |

**Data flow:**

1. S1 builds the shop.
2. S4 uses `P` and `R` → best policy → S2 gives the **optimum**.
3. S3 and S5 use simulated days → their policies.
4. S6 scores every policy with S2: **regret = optimum − score**.
5. Part 4: change K or the number of days and repeat steps 1–4.
6. S7 uses the saved numbers.

Each part needs only its own inputs, so it can be built and tested alone.

**If something goes wrong:**

- S2 refuses a policy with an order that does not fit on the shelf.
- S4 stops with an error if the values do not settle.
- S5 only picks orders that fit, so its policy is always allowed.
- S6 shows every seed, so a bad run is not hidden.

## 3. Constraints, assumptions and the reason for the split

**Constraints:**

- S2 is the same for every route and every shop.
- S4 may use `P` and `R`, but no simulated days. S5 may use only simulated days.
- S6 uses the same seeds, γ and start stock for all routes, and changes only one condition at a time.
- S7 quotes only numbers from my own run.

**Assumptions:**

1. `P` and `R` describe the same shop as the simulator (matters for S4, S6).
2. The shop never ends, so Q-learning still looks ahead on the last day of an episode (S5).
3. Ten seeds are enough to see how much runs differ (S6, S7).

**Why this split:** each part has one job, and the three routes meet only in S6. So I can test each route alone before comparing them, and all of them are judged by the same rule.

**Alternative I rejected:** one part per notebook Part (1, 2a, 2b, 3, 4, 5). Parts 3 and 4 do the same comparison, so it would appear twice, and a bug could be fixed in one place but not the other.

**Most dangerous assumption:** number 1. If `P` and `R` do not match the simulator, value iteration solves a different shop, and every regret number is wrong.
