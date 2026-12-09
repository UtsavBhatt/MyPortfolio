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
<img width="1461" height="209" alt="image" src="https://github.com/user-attachments/assets/6bca04ab-808d-4f3f-b09b-a2357d4975d0" />

- Portfolio market value, weighted yield, modified duration and aggregate DV01.
- Portfolio composition and maturity profile, with sector and credit-rating views.

**Bond-level analytics**
<img width="1468" height="728" alt="image" src="https://github.com/user-attachments/assets/b77e3620-fbfe-4cfd-8c35-d2ab26415449" />

- Model price and yield to maturity.
- Macaulay duration, modified duration and convexity.
- Position-level DV01 and indicative yield differential to the Treasury benchmark.

**Risk and scenario analysis**
<img width="1455" height="475" alt="image" src="https://github.com/user-attachments/assets/939ceb7c-9e3a-4a56-be8d-94ebc3521947" />

- Portfolio DV01 allocation across maturity buckets.
- Parallel yield-shock scenarios comparing exact bond repricing with duration-only and duration-plus-convexity estimates.
- Bond-level price sensitivity under alternative yield scenarios.

**Treasury curve and holdings**
<img width="1451" height="439" alt="image" src="https://github.com/user-attachments/assets/57328b13-ac1c-4b12-b016-3d61372f016a" />

- Treasury benchmark curve visualisation and interpolated benchmark comparisons.
- Holdings filters by sector, credit rating and bond type.
<img width="1496" height="549" alt="image" src="https://github.com/user-attachments/assets/2ae31108-6908-407e-8c4e-becd29259eea" />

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
