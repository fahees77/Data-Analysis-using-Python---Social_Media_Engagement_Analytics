# Social Media Engagement Analytics Using Python

Cleaning, exploring and visualising 5,000 social media posts.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy

**Run:** open `Social_Media_Engagement_Analytics.ipynb` in Google Colab or Jupyter.

## Summary of Findings

**Data:** 5,000 posts (2022–2023). Missing likes, comments and shares were recovered from engagement_rate where possible; other gaps were filled with the median or a label. 547 posts have more interactions than impressions and were flagged.

| Question | Finding (median engagement rate unless stated) |
|---|---|
| Best post type | Image (0.264), then text, reel, video |
| Best category | Education (0.278), then fashion |
| Top countries | UAE (0.273), Australia (0.270), Germany (0.269) |
| Age | Highest for 13–17 (0.275), lowest for 55–64 (0.242) |
| Verified accounts | Lower (0.237) than non-verified (0.256) |
| Device and watch time | Mobile highest (4,088 sec average) |
| Timing | Tuesday has the highest average impressions (51,309) |
| Sentiment | Negative (0.256), positive (0.255) and neutral (0.252) are almost equal |

**Conclusion:** the gaps above are small, and none of the tested differences is statistically significant (Kruskal-Wallis, p > 0.05). In this dataset, post type, category, country, age, verification and sentiment do not reliably predict engagement rate.

**Recommendation:** don't change content strategy based on these rankings. Collect post time, reach and follower-level data, then run controlled A/B tests.

**Limitations:** posted_at has no clock time, so the best hour of day cannot be found (day of week was used). The even spread of values suggests the data may be synthetic.
