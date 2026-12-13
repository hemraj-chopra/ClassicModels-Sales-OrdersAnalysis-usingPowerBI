# Sales Anomaly Detection

![Anomaly detection](../images/04_anomaly_detection.png)

## What the chart shows
- Line chart of sales over time, x-axis labelled Jul 2003, Jan 2004, Jul 2004, Jan 2005. The series runs from about Jan 2003 to about mid 2005 (~2.5 years).
- A grey band shows the expected range; pin markers flag points outside it.
- Y-axis spans $0K to $140K.

## Flagged points (approximate, read from the screenshot)
| Period (approx.) | Count | Direction | Approx. value range |
|------------------|-------|-----------|---------------------|
| Nov–Dec 2003 | 5 | High | $87K – $127K |
| Aug–Oct 2004 | 4 | 2 near $0K, 2 high | ~$88K–$90K (high) |
| Oct–Nov 2004 | 3 | High | ~$97K – $129K |
| Apr–Jun 2005 | 2 | High | ~$75K – $83K |

Total: about 14 markers. The highest flagged point is about $129K in late 2004.

## Notes
- Counts, dates and values are visual estimates; recompute them in Power BI (hover the markers) before quoting exact numbers.
- The chart identifies *where* sales deviate from expectation, not *why*. Investigating causes requires the order-level data (customers, products, order sizes).
- Several flagged points cluster in Q4 of 2003 and 2004. That pattern is visible on the chart, but whether it reflects seasonality is not established here.
