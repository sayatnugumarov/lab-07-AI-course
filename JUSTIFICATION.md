# JUSTIFICATION — which route, and why

All numbers below come from my own notebook run and my results.json. These settings are used everywhere, except where I write something different: γ = 0.95, start stock 5, seeds 0–9, Q-learning with the default step size (α = 0.5, half-life 50, ε = 0.2; I did not change them), and the sweep with 30 episodes per level. "Lecture shop" means fee K = 0; "fee shop" means K = 200 tenge.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (Part 2a), `epsilon_greedy` and `q_update` (Part 2b), and I chose the fee (Part 4b). Everything else was supplied: the shop, the three drivers, the scoring rule and the comparison.

**Checks.** Both checks passed (`check_bellman_backup: all three tests passed`, `check_q_learning: all tests passed`).

- `check_bellman_backup` tests the backup with V = 0 (Q must equal R), with a constant V (Q must equal R + γ·1000), and with an uneven V at five (stock, order) pairs, compared with an average over the demand computed directly from the shop's daily rules. It does **not** test convergence or the policy that comes out.
- `check_q_learning` tests that ε = 0 picks the best order, that ε = 1 only picks orders that fit and spreads over them, that ε = 0.2 picks the best order 80–93 % of the time, and one update on known numbers (Q moves from 10 to 18.7). It does **not** test that learning works over many days, or the last day of an episode.

**What was the same for all three routes:** the shop (`SHOP` or `SHOP_K`), γ = 0.95 (`GAMMA`), the scoring rule (`score_policy`, exact value from stock 5 in an endless shop), and the seeds 0–9 (`SEEDS`) for the two routes that use randomness. All of this goes through `compare_strategies` in Parts 3 and 4b, so a reader can see it in one call.

**What was not the same:** the amount of experience. In Parts 3 and 4b the sweep used 33,000 days, Q-learning 100,000 days, and value iteration 0 days (it used the table `P`, `R` instead). Value iteration ran once, because it has no randomness. Part 4c fixes the days problem: both sample routes get (almost) the same number of days.

## 2. Why each route behaves as it does

**Value iteration: the Bellman backup is a contraction.** Each sweep makes the error at least γ = 0.95 times smaller, so V must settle to the one true optimal value, and the greedy policy is then optimal. *Expected:* exact result, a few hundred sweeps. *Run:* it stopped after 386 sweeps (25,476 backups in the lecture shop, 24,882 in the fee shop), used 0 days, and no route scored above it. *Where it stops working:* it needs `P` and `R`. If the manager does not know the demand distribution, or the model is wrong, it solves the wrong shop. It also needs a table of size states × actions × states, which becomes too big with many products or a large shelf.

**Order-up-to sweep: Monte Carlo averages over a fixed family of rules.** It can only find the best rule *inside* the "fill up to S" family. With no delivery fee, the best policy of this kind of shop is a fill-up-to rule, so the sweep should reach the optimum. With a fee, the best policy waits and then orders a lot (an (s, S) rule), so the sweep should lose, and more days cannot fix that. *Run:* lecture shop regret 0.0 (value iteration's policy is "order up to 4 when stock ≤ 3", the same as order-up-to-4). Fee shop regret 983.3, sd 0.0: all ten seeds picked level 4, the best level in the family, but the optimal policy is "order up to 6 when stock ≤ 2". In 4c the regret was 1,004.2 at 2,200 days and 983.3 at 29,700 and 99,000 days. More days removed the noise (fewer wrong picks), but not the 983.3 gap. *Where it stops working:* whenever the best policy is outside the family it searches.

**Q-learning: stochastic approximation of the Bellman equation from samples.** If every (state, order) pair is tried again and again (ε = 0.2 makes sure of this) and the step size gets smaller in the right way (α / (1 + n/50) does), Q moves towards the optimal Q. But with a finite number of days, Q is noisy, and the greedy policy can pick the wrong order when two orders have close Q values. *Expected:* regret goes down with days, but not to zero and not smoothly. *Run (fee shop):* mean regret 641.8 at 1,000 days, 351.4 at 3,000, 204.6 at 10,000, 46.2 at 30,000, and 86.2 at 100,000. So it improved a lot, but 100,000 days was not better than 30,000. *Where it stops working:* when days are expensive. In a real shop 30,000 days is about 82 years. While it explores, it also places random orders that lose money.

## 3. What was measured

**Conditions.** The score is `score_policy`: exact expected discounted return from stock 5, γ = 0.95, endless shop, so the score itself has no noise. Ten seeds (0–9) for the sweep and Q-learning. Budgets: Q-learning 100,000 days and sweep 30 episodes (33,000 days) in Parts 3 and 4b; in 4c both get 1,000 to 100,000 days. Q-learning step size and ε are the defaults. Anyone can reproduce this by running my notebook top to bottom; the only number that will differ is sec/run.

**Results (regret in tenge; sd = spread of the score across ten seeds):**

| Shop | Optimum | Sweep regret | Q-learning regret (100,000 days) | Value iteration |
|---|---|---|---|---|
| Lecture, K = 0 | 8,460.2 | 0.0 (sd 0.0) | 39.2 (sd 41.5; scores 8,341.5 to 8,460.2) | 0.0, 0 days, 0.02 s |
| Fee, K = 200 | 6,065.5 | 983.3 (sd 0.0) | 86.2 (sd 108.2; scores 5,691.6 to 6,044.3) | 0.0, 0 days, 0.02 s |

Time per run in Colab: value iteration about 0.02 s, sweep 0.57–0.78 s, Q-learning about 4.5–4.7 s.

**Same number of days (Part 4c, fee shop):**

| Days | Q-learning mean / sd / max | Sweep days used | Sweep mean / max |
|---|---|---|---|
| 1,000 | 641.8 / 355.3 / 1,424.8 | 2,200 | 1,004.2 / 1,192.5 |
| 3,000 | 351.4 / 221.3 / 747.6 | 2,200 | 1,004.2 / 1,192.5 |
| 10,000 | 204.6 / 203.2 / 687.3 | 9,900 | 1,004.2 / 1,192.5 |
| 30,000 | 46.2 / 40.5 / 135.5 | 29,700 | 983.3 / 983.3 |
| 100,000 | 86.2 / 108.2 / 373.9 | 99,000 | 983.3 / 983.3 |

Q-learning had a lower mean regret than the sweep at every budget.

**Why K = 200.** In the 4a table the best order-up-to rule loses 54.3 tenge at K = 50, 352.1 at K = 100 and 983.3 at K = 200. At 200 the loss is clear (about 16 % of the optimum), and the optimal policy has a clearly different shape ("order up to 6 when stock ≤ 2"). 200 tenge is also exactly one unit's margin (500 − 300), so it is a realistic delivery fee. The README's reference measurements also use K = 200, and my Q-learning numbers (46.2 at 30,000 days, 86.2 at 100,000) are the same as those, which is a good sign that my code is correct.

**Why regret and not the score.** With a fee, scores move down for every route, so the numbers are hard to compare between shops. Regret (optimum − score) says directly how much each route loses, in tenge, and it stays meaningful even if scores become negative.

**Why the same seeds.** With the same seeds, both sample routes see the same random demand streams. So a difference between them comes from the route, not from luck. The spread across the ten seeds shows how far one single run can be trusted.

## 4. The choice, and what would reverse it

**I recommend value iteration** for a shop manager who knows the prices and costs and has a good estimate of the daily demand distribution (for example from past sales). Those are enough to build `P` and `R`. For this manager, one day of experience costs a real day of profit, so a route that needs 0 days is a big advantage.

**Against the alternatives (fee shop, K = 200):**

- **vs. Q-learning:** value iteration is better by 86.2 tenge on average, and by 373.9 tenge for the worst of ten seeds. It needs 0 days instead of 100,000 (about 274 years of a real shop), and about 0.02 s instead of 4.5 s.
- **vs. the sweep:** value iteration is better by 983.3 tenge, and it needs 0 days instead of 33,000.

**Without a fee (K = 0) the choice matters much less.** The sweep also reached the optimum (regret 0.0), and its answer (order up to 4) is a simple rule that staff understand. Value iteration gives the same rule, so there is no loss either way.

**What would change my recommendation:**

- **The manager has no model** (demand is unknown or keeps changing) but has a good simulator or very cheap experience → Q-learning, because it needs no `P`, and in 4c it beat the sweep at every budget.
- **There is no delivery fee and the manager wants the simplest rule** → the sweep is enough (regret 0.0 at K = 0).
- **The shop becomes too big for a table** (many products, delivery delays, large shelves) → value iteration and tabular Q-learning both stop being practical, and an approximate method would be needed. My data does not test this.
- **Only a few days of real experience are available** (for example 1,000 days, regret 641.8) → Q-learning alone is too weak. It is better to estimate demand from those days and use value iteration.

## 5. What this comparison cannot settle

- **One shop design.** I tested one demand distribution, one set of prices, one γ, and only two fees in the full comparison (0 and 200). The 4a table covers more fees, but only for the sweep against the optimum.
- **One learner setting.** I did not change α, the half-life or ε. The README shows that a different step size can give much worse results, so Q-learning's numbers depend on this choice.
- **Ten seeds only.** Some differences are smaller than the spread:
  - Q-learning at 30,000 days (46.2, sd 40.5) vs. 100,000 days (86.2, sd 108.2): the difference of 40 is smaller than the spread, so I cannot say that more days made it worse. I can only say that more days did not clearly make it better.
  - Q-learning in the lecture shop (regret 39.2, sd 41.5) is about one sd from 0, so its gap to the optimum there is not certain.
  - The big differences are safe: sweep vs. optimum in the fee shop (983.3 with sd 0.0), and sweep vs. Q-learning in the fee shop (983.3 vs. 86.2).
- **A perfect model.** My recommendation assumes the manager's `P` and `R` are correct. I never tested value iteration with a demand distribution *estimated* from a limited number of days. This is the most important missing test, because my whole choice depends on it.
- **Start stock 5 only.** The score is measured from one start stock.

**What I would run next:** (1) estimate the demand distribution from 1,000 or 3,000 simulated days, run value iteration on that estimate, and compare its regret with Q-learning's at the same budget; (2) use 30 seeds instead of 10; (3) repeat Q-learning with a few α and ε settings; (4) repeat the full comparison at K = 100 and K = 300.

**How this tempers section 4:** the ranking "value iteration first" is certain only *when the model is correct*. The ranking "Q-learning before the sweep in the fee shop" is strong at every budget. The exact size of Q-learning's regret is uncertain, because it depends on the seed and on settings I did not vary.

## 6. AI-use declaration

I used Claude to help me understand the assignment, explain the Q-learning update and array shapes, and improve the structure and wording of DECOMPOSITION.md and JUSTIFICATION.md. It helped me write the three required functions (`bellman_backup`, `epsilon_greedy`, and `q_update`) and understand how they work. I entered the code into Colab myself, ran the notebook, passed both checks, and verified all the numbers in my justification against my notebook output. I used Claude mainly for explanations, coding assistance, and improving my written work.
