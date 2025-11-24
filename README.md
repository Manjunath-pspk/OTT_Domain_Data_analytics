# OTT-Domain-Data-Analytics

## Project Overview
This project analyzes the performance and user behavior of **JioCinema** and **Hotstar** OTT platforms from January to November 2024 to provide actionable insights for a potential strategic merger. The analysis focuses on:

- Subscriber growth and demographic patterns  
- Inactivity trends  
- Subscription upgrades and downgrades  
- Content consumption behavior across devices and demographics  

The goal is to help Jio optimize post-merger strategies and establish Jio-Hotstar as a leading OTT platform in India.

---

## Problem Statement
Jio, a leading telecom provider in India, plans to merge with Hotstar, a prominent streaming platform. The merger aims to combine JioCinema's subscriber base with Hotstar's diverse content library.  
This analysis provides insights into subscriber behavior, content consumption, and platform performance to guide strategic decisions post-merger.

---

## Dataset Description
The datasets used for this analysis are provided in the `data/` folder:

- `subscribers.csv` : Subscriber information including subscription date, plan type, last active date, age group, and city tier.  
- `content.csv` : Metadata about content including content type, language, runtime, and release year.  
- `content_consumption.csv` : Records of user content consumption including device type, watch time, and content ID.

---

## Key Insights / Findings
- **Subscription Trends:** Daily and monthly subscription growth patterns, peak signup periods.  
- **Upgrade/Downgrade Behavior:** Which subscription plans are most frequently upgraded or downgraded and by which demographics.  
- **Device Preferences:** Users’ preferred devices for streaming content.  
- **Content Consumption:** Patterns of total watch time, popular content types, and language preferences.

> Detailed visualizations and dashboards are available in the `notebooks/final_project_hotstar.ipynb`.

---

## 📊 Visualizations
### Subscription & Plan Trends
![Subscription Trend](docs/subscription_trend.jpg)  
*Monthly subscription trend (Jan–Nov 2024) showing net additions and key peaks.*

![Monthly Plan Change](docs/monthly_plan_change.jpg)  
*Monthly counts of upgrades vs downgrades.*

### Content & Device Behavior
![Device Watch Time](docs/device_watchtime.jpg)  
*Average watch time per device type (mobile, desktop, TV).*

### Subscriber Segmentation & Inactivity
![Inactive by Age](docs/inactive_by_age.jpg)  
*Number of inactive users by age group (30+ days inactivity).*

![Inactive by Plan](docs/inactive_by_plan.jpg)  
*Which plans have higher inactivity rates (helps target retention offers).*

---

## ▶ How to Run Locally
1. Clone the repository:
```bash
git clone https://github.com/AdityPriya/OTT-Domain-Data-Analytics-Jio-Hotstar.git
cd OTT-Domain-Data-Analytics-Jio-Hotstar
