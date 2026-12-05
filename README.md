# Mobile OS Market Share 2008–2014

*Tech analytics · Time series*

Monthly mobile web usage share for 26 operating systems, December 2008 to December 2014: the rise of Android and the collapse of Symbian, BlackBerry and feature phones.

**[Open the interactive dashboard](https://mgonella-alt.github.io/mobile-os-market-share/)** · [Findings deck (PDF)](deck/mobile-os-market-share-findings.pdf) · [PowerPoint](deck/mobile-os-market-share-findings.pptx)

![Dashboard screenshot](images/dashboard.png)

## At a glance

| Android share | iOS share | Symbian share | Leader |
|---|---|---|---|
| **59.0%** | **25.1%** | **1.6%** | **Android** |

## Key findings

- Android went from 0% to 59% of usage, overtaking Symbian in May 2012 and iOS in August 2011.
- Symbian led with 42% in December 2008 but fell to 1.6% by December 2014.
- iOS moved between 19% and 42% and ended near a quarter of usage; Android took most of the share Symbian and BlackBerry lost.
- Series 40 feature phones surged to a 15% peak (Sep 2012) before falling away.
- Data-quality fix: 1,772 of 1,898 rows had no date; dates were rebuilt from the file's fixed monthly block order.

## Data & method

- Each month is a block of 26 rows in a fixed OS order; the date was rebuilt as Dec 2008 + n months for the nth appearance of each OS.
- Checked the rebuilt dates against the 126 rows that kept their date (all match), and that each month sums to 100% (±0.03).
- Pivoted long → wide; the top 6 platforms are kept and the other 20 grouped as 'All others'.
- Period filter limits charts and KPIs to a single year.

**Source:** mobile_os_usage.csv (StatCounter-style monthly shares)

## Dashboard features

- KPI cards, 4 charts and a **period filter** that recomputes everything
- Hover tooltips, a table view for every chart, light/dark mode
- Colour-blind-safe palette, no dual axes, values formatted for reading

## Repository contents

```
index.html                 interactive dashboard (self-contained, Chart.js)
data/                      raw data used
analysis/                  Python: cleaning, metrics and dashboard build
deck/                      findings deck (.pptx and .pdf)
images/dashboard.png       screenshot
```

## Reproduce

```bash
pip install -r analysis/requirements.txt
python analysis/build.py      # rebuilds index.html from data/
```

## Tools

Python (pandas, NumPy) · Chart.js · PowerPoint (native, editable charts) · GitHub Pages

---
Michael Gonella · Data Analytics Portfolio
