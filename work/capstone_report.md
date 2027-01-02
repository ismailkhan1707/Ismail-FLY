# Capstone Report — Refresh / Content Opportunity Scoring

- **Author:** Ismail
- **Lane:** Refresh / Content Opportunity Scoring (Lane 2)
- **Repo:** https://github.com/ismailkhan1707/Ismail-FLY
- **Date:** December 2026
- **Paper:** https://ismailkhan1707.github.io/Ismail-FLY/

## 0. Abstract

An editor can open about 50 pages a week, so which 50 should come first? I used an anonymized slice of 30,000 pages from 32 clients, where 54.2% of pages were labelled declining by a short-window impression rule, and compared a transparent rule built from prior-month data against a logistic regression, scoring both on whole clients held out of training. On those clients the model's top 50 pages were 84% declining, against 78% for the rule and 54% for random picking, and its ROC-AUC advantage over the rule (+0.09, 90% range +0.07 to +0.12 across client resamples) held up, while the top-50 advantage was only directional. Most of the model's signal comes from 90-day traffic columns that overlap the label window, so it finds pages that already look like decliners; it does not forecast, and nothing here shows that refreshing a page causes recovery. The output is a ranked review queue with reason codes and confidence labels, offered as decision-support for review order.

## 1. Problem framing

- **Decision:** which pages an editor should open first when review time is limited (50 pages a week).
- **Unit of analysis:** one page. **Output:** a ranked list with a reason code, an action and a confidence label per page.
- **Human action:** open the page, then refresh the content, rework the title and snippet, or leave it.
- **Cost of a wrong call:** a false positive near the top wastes review time; a false negative leaves a real decline unreviewed longer. So I judge by Precision@K, always beside the base rate (0.542).
- **Why data helps:** staleness gave a mixed signal (stale pages declined more overall, 60.8% vs 51.2%, but only about 2.8 points more within the same client, higher in 9 of 13 clients). Prior-month CTR was confirmed (69.0% declining for CTR under 0.1% vs 47.9% for 1%+). One threshold is not enough, so I tested whether a model combining many signals ranks better; it could have been no.

## 2. Data safety

- **Data:** the anonymized starter slice of the FlyRank ML Internship dataset: 30,000 pages, 32 clients, no date column.
- **Deliberately excluded:** `trend_direction` and `trend_pct` (the label source); all last-30 and previous-30-day columns (they rebuild the label with 1.0000 agreement); the bucketed tier columns (copies of columns already used); `content_id` and `client_id` as features (grouping only).
- **Leakage risks considered:** a label-derived column sends AUC from 0.686 to 1.000, so the harness detects leakage. Both 30-day windows sit inside the 90-day totals on 100% of rows, so 15 of the kept columns overlap the label window; removing them leaves AUC 0.584. I kept them and disclose it.
- **Client-identifying information:** no client names, domains, URLs or queries exist in the data or the paper, and pseudonymous IDs are never features or shown in result tables. *(Keep the next sentence only after you have scanned `work/` yourself.)* I checked the notebooks and their saved outputs in `work/` and found no client-identifying details.

## 3. Baseline

A score from previous-30-day data only: 200+ impressions, CTR under 0.5%, stale pages (90+ days) counted double, bigger pages ranked higher. It needs no training and is scored on the same 30,000 pages, on held-out clients, with the same metric. It reads columns the models may not see (which tilts toward the rule), but its thresholds were chosen with the labels in view (which makes it optimistic). Numbers: p@10 0.80, p@50 0.78, p@100 0.77, ROC-AUC 0.594, worst-fold p@50 0.48; random picking 0.542.

## 4. Model / analysis

- **Method:** ranking. Four classifiers (logistic regression, depth-3 tree, random forest, gradient boosting), library defaults, no tuning (the forest and boosting averaged over seeds [0, 1, 2]); predicted probability used as the ranking score.
- **Target / proxy:** a page is "declining" when its impressions in the last 30 days are below 80% of the previous 30.
- **Features (25):** `search_volume`, `competition`, `cpc`, `word_count`, `char_count`, `impressions_90d`, `clicks_90d`, `pageviews_90d`, `sessions_90d`, `users_90d`, `engaged_sessions_90d`, `ai_sessions_90d`, `scroll_events_90d`, `days_with_impressions`, `days_with_sessions`, `content_age_days`, `days_since_last_update`, `ctr`, `avg_position`, `engagement_rate`, `scroll_rate`, `ai_traffic_pct`, `content_type`, `main_intent`, `competition_level`.
- **Left out on purpose:** `content_id`, `client_id`, `trend_direction`, `trend_pct`, `impressions_last_30d`, `clicks_last_30d`, `sessions_last_30d`, `impressions_prev_30d`, `clicks_prev_30d`, `sessions_prev_30d`, and the tier columns.
- **Preprocessing:** position 0 recoded as missing; heavy-tailed counts log-transformed; median imputation with missing-indicators; one-hot categoricals.

## 5. Evaluation

- **Split:** 5-fold cross-validation grouped by `client_id`, asserted to have no client in both train and test. Clients differ a lot (share declining from 0.00 to 0.94), so a random split would mostly measure memorisation; with one, the forest's p@50 would be 0.98 instead of 0.57.
- **Model vs baseline, same split (p@50 / ROC-AUC):** logistic regression 0.84 / 0.686; rule 0.78 / 0.594; random 0.542 / 0.500. One page moves p@50 by 0.02, so the p@50 gap is three pages in 50; the AUC gain is +0.09 (90% range +0.07 to +0.12) over 200 client resamples, while the p@50 gain ranges +0.00 to +0.34 (ahead in 92% of resamples).
- **Seed noise:** the random forest and gradient boosting are run with seeds [0, 1, 2] and averaged. Gradient boosting's p@50 averaged 0.82 (single runs 0.78 to 0.88), so it is tied with logistic regression (0.84) at the review capacity; gradient boosting has the slightly higher AUC (0.693 vs 0.686). I use logistic regression for the queue because it is deterministic and readable. The random forest averaged 0.57.
- **Errors:** in the top 50, 42 pages were declining and 8 were not; 7 of those 8 misses rank on page one. The top 50 spans 7 clients (largest: 32%). AUC by content type: feedly 0.82, keyword 0.67, comparison 0.56 (near chance).

## 6. Interpretation

The model leans on exposure: shuffling 90-day impressions costs 0.104 AUC, clicks 0.057, average position 0.039. Combined with the leakage test, this means it finds pages whose traffic already looks like declining pages; it is detection, not forecasting. Negative and surprising results: staleness was only a mixed signal once clients are separated; a flexible model looks perfect on a random split and ordinary on held-out clients; comparison articles are near chance; and the reason codes do not separate good picks from bad ones (about 87% of queued pages were declining whichever action they carry), while the confidence bands do (high 0.80, medium 0.70, low 0.47).

## 7. Recommendation

Work a queue of the top 200 pages by out-of-fold score, 50 a week (about 42 declining pages per week expected, against 39 for the rule and 27 for random picking).

| Action | Reason code | Pages | Share declining |
|---|---|---|---|
| `refresh_content_review` | `stale_visible_page` | 116 | 0.87 |
| `review_title_and_snippet` | `low_ctr_visible_page` | 70 | 0.86 |
| `confirm_before_acting_page_one` | `page_one_watch` | 6 | 1.00 |
| `monitor` | `model_rank_only` | 8 | 0.88 |

**Tomorrow:** an editor opens the queue per client, opens each page before acting, confirms the decline on page-one pages, and treats pages under 1,000 impressions (29 of 200) with extra care. **Confidence:** moderate in the overall order, low that the exact top-50 margin matters, none that a refresh recovers traffic. **Limits:** the queue holds 174 of 16,262 declining pages (1.1%); it is dominated by a few clients unless capped (cap of 15: 19 clients, share declining 0.77 vs 0.87). **Never automate** publishing, rewriting, merging or deleting a page, judging a writer or client, or promising a client a recovery. **Re-check** if the share declining leaves 0.44–0.64, Precision@50 on fresh labels drops below 0.70, median 90-day impressions moves more than 50%, or the label or feature columns change (alarm levels are my judgment).

## 8. Reproducibility

```bash
git clone https://github.com/ismailkhan1707/Ismail-FLY.git
cd Ismail-FLY
pip install -r requirements.txt nbformat nbclient ipykernel
python -c "import nbformat; from nbclient import NotebookClient; nb = nbformat.read('work/notebooks/capstone.ipynb', as_version=4); NotebookClient(nb, timeout=1800, kernel_name='python3').execute(); print('capstone executed')"
```

- **Seeds:** 42 for splits and resampling; [0, 1, 2] for the random forest and gradient boosting. **Environment:** `requirements.txt` (pandas ≥ 2.2, numpy ≥ 1.26, scikit-learn ≥ 1.4, matplotlib ≥ 3.8); the run that made the receipts used Python 3.13.18, scikit-learn 1.6.1, pandas 2.2.3 and numpy 2.4.6 (also in the `env` block of `work/outputs/capstone_metrics.json`).
- **Notebooks:** `work/notebooks/` w01 to w07 and `capstone.ipynb`. **Receipts:** `work/outputs/capstone_metrics.json`, `model_metrics.json`, `w04_baseline_metrics.json`, `playbook_summary.json`.
- No sealed-holdout claim is made; every result comes from the grouped cross-validation above.

## 9. Acknowledgments & data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai). An independent internship project, not an official FlyRank publication; any mistakes are mine.
