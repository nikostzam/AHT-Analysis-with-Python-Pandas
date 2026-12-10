# Call-center AHT smart targets with pandas

**Python project.** A pandas pipeline that sets fair Average Handling Time (AHT) goals per skill, gives each agent a capped target for next month using IQR outlier removal and Six Sigma control limits, and then tests whether those targets point at real performance differences.

**Tools:** Python · pandas · NumPy · Matplotlib · Jupyter

**Notebook:** [`AHT_Smart_target.ipynb`](AHT_Smart_target.ipynb): every step explained, with outputs.

---

## Key findings

Sample dataset: 20,000 daily records for 100 agents across 5 skills, January to October 2024.

1. **The goals, not the agents, explain the gap.** Every skill averages 449–453 seconds per call, but the goals range from 300 to 500 seconds, so attainment runs from 0.67 to 1.10 purely by skill. A median-based goal per skill brings every skill to about 1.00.
2. **One month says nothing about the next.** The correlation between an agent's attainment in one month and the next is −0.05, effectively zero.
3. **Flagged agents recover on their own.** Agents flagged "far below" improve from 0.80 to 0.90 the following month before any new target applies; "on target" agents fall from 0.99 to 0.89. This is regression to the mean: a target system built on single months would take credit for improvements that happen anyway.

![Attainment by skill](images/1_attainment_by_skill.png)

![This month vs next month](images/2_this_month_vs_next.png)

![Bands next month](images/3_bands_next_month.png)

## Recommendation

1. **Reset skill goals to the median agent's AHT per skill** before anything else.
2. **Don't set individual targets from one month of data.** Coach only agents who fall below the control limit repeatedly (for example 2 of the last 3 months).
3. **Re-run the validation step** (notebook section 7) after any change to check that targets track real differences.

## What the notebook does

| Section | Step | pandas techniques |
|---|---|---|
| 1 | Load and check the data: missing values, duplicates, consistency | `read_csv` with date parsing, `duplicated`, `allclose` |
| 2 | Dynamic goal per skill: median agent AHT | `groupby().agg()` with named aggregations, `median` |
| 3 | Monthly attainment per agent, from totals | `dt.to_period`, `groupby` |
| 4 | Monthly limits: IQR fences, mean, standard deviation, control limits | `groupby().apply()` returning a `Series`, `quantile` |
| 5 | Next month's target by band, with capped reductions | `np.select`, `rank(method="dense")`, `MonthBegin` offsets |
| 6 | Final output: daily rows with their target, checked for no duplication | `merge`, `assert` |
| 7 | Validation: this month vs next month by band | self-`merge`, correlation |

Attainment = goal handling time ÷ actual handling time. 1.00 is exactly on goal; above 1 is faster than goal.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook AHT_Smart_target.ipynb
```

## Notes

- October 2024 has only 4 days of data and is left out of the validation step.
- The dataset is a sample; findings describe this sample, and the validation step is the part worth re-running on real data.
- A companion project implements the same pipeline in SQL Server: [AHT_Analysis_SQL](https://github.com/nikostzam/AHT_Analysis_SQL). Both produce identical targets for all 1,000 agent-months.
