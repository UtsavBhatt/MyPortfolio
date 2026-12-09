---
title: "Bond Desk — Fixed Income Portfolio Analytics"
permalink: /projects/bond-desk/
layout: single
author_profile: false
classes: wide portfolio-page project-detail
---

<p class="eyebrow">FIXED INCOME · PORTFOLIO ANALYTICS · PYTHON</p>

# Bond Desk — Fixed Income Portfolio Analytics

A browser-based fixed income portfolio analytics application built with Python and Streamlit. The dashboard brings bond-level pricing and risk measures together with portfolio exposures, benchmark yields and rate-shock analysis.

<div class="project-action-row">
  <a class="work-button work-button-dark" href="https://bond-analytics-engine.streamlit.app/" target="_blank" rel="noopener">Open live Bond Desk ↗</a>
  <a class="work-button work-button-light" href="https://github.com/UtsavBhatt/Bond-Analytics" target="_blank" rel="noopener">View source code ↗</a>
</div>

## What the dashboard covers

**Portfolio overview**

- Portfolio market value, weighted yield, modified duration and aggregate DV01.
- Portfolio composition and maturity profile, with sector and credit-rating views.

**Bond-level analytics**

- Model price and yield to maturity.
- Macaulay duration, modified duration and convexity.
- Position-level DV01 and indicative yield differential to the Treasury benchmark.

**Risk and scenario analysis**

- Portfolio DV01 allocation across maturity buckets.
- Parallel yield-shock scenarios comparing exact bond repricing with duration-only and duration-plus-convexity estimates.
- Bond-level price sensitivity under alternative yield scenarios.

**Treasury curve and holdings**

- Treasury benchmark curve visualisation and interpolated benchmark comparisons.
- Holdings filters by sector, credit rating and bond type.
- Downloadable enriched portfolio analytics in CSV format.

## Data and implementation

The application loads a structured Excel workbook containing a Portfolio sheet and a Treasury_Curve sheet. The included demonstration portfolio contains 25 bond positions. A replacement workbook can be uploaded through the application.

The pricing and portfolio-risk logic is separated into Python modules, with the Streamlit application providing the interactive interface.

<div class="project-action-row">
  <a class="work-button work-button-dark" href="https://github.com/UtsavBhatt/Bond-Analytics/blob/main/app.py" target="_blank" rel="noopener">Application code ↗</a>
  <a class="work-button work-button-light" href="https://github.com/UtsavBhatt/Bond-Analytics/tree/main/src" target="_blank" rel="noopener">Pricing & risk modules ↗</a>
</div>

**Tools:** Python · Streamlit · pandas · NumPy · Plotly · Excel

[Back to selected work]({{ '/projects/' | relative_url }})
