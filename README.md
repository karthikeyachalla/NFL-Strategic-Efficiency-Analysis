# NFL Strategic Efficiency and Risk Analysis

![NFL Analysis](https://img.shields.io/badge/Project-Data%20Analytics%20%26%20Visualization-blue)
![Python](https://img.shields.io/badge/Tools-Python%20%7C%20Pandas%20%7C%20Power%20BI-orange)

## Project Overview
This project presents a **Data-Driven Analysis of Strategic Efficiency and Risk in the NFL**. By analyzing granular NFL play-by-play data, we quantify offensive strategy and efficiency across six core analytical tracks. Using advanced metrics like **Expected Points Added (EPA)**, the study identifies high-leverage offensive patterns and risk-prone disciplinary zones on the field.

**Author:** Karthikeya Challa (23WU0104013)  
**Instructor:** Dr. Amit Swamy  
**Institution:** School of Technology, Woxsen University  

---

## Repository Structure
The project is organized into the following directories:

```text
├── data/
│   └── NFL_Play_by_Play_Dataset.xlt       # Core dataset for analysis
├── visualizations/
│   ├── power_bi/
│   │   └── Power_BI_Dashboard_Report.pdf  # Power BI Visualizations and Reports
│   └── python_plots/                      # Python-generated visualizations (Matplotlib/Seaborn)
│       └── [Visualizations].jpeg
└── reports/
    ├── NFL_Strategic_Analysis_Poster.pdf  # Final Project Poster
    └── Project_Requirements_Dr_Amit_Swamy.pdf # Project Documentation & Brief
```

---

## Methodology
The project systematically addressed six analytical tracks:
1.  **Comprehensive Play-Levels:** Examined play distribution and aggregated yardage metrics.
2.  **Game and Team Context:** Compared aggregate performance and efficiency metrics (Total EPA) across teams and segments.
3.  **Play Mechanics and Strategy:** Quantified efficiency of various offensive formations and the run-pass pivot against defensive fronts.
4.  **Performance and Efficiency Analysis:** Utilized EPA to rank play outcomes, identifying high-risk, high-reward scenarios.
5.  **Field Position and Penalty Insights:** Mapped penalty costs to field zones and audited team disciplinary performance.
6.  **Track-Based Research Flexibility:** Utilized time-series metrics like WPA (Win Probability Added) to assess situational game flow.

---

## Key Findings & Results
*   **Offensive Strategy:** Passing plays generally offer higher EPA compared to running plays, though the Wildcat formation shows significant situational efficiency.
*   **Run vs. Defenders in the Box:** Average run yards drop significantly when facing 8+ defenders in the box, reinforcing the strategic importance of pass-heavy audibles in crowded fronts.
*   **Efficiency vs. Frequency:** High-variance outcomes (Interceptions, Sacks) carry the largest negative EPA impact (~ -4.5).
*   **Penalty Impact:** The 20-29 yard line zone (Red Zone entry) was identified as the single highest sum of penalty yards lost, making it the most costly region for operational errors.

---

## Recommendations
Based on the analysis, the following strategic shifts are recommended:
*   **8-Man Box Pass Package:** Mandate a strategic shift from run to pass whenever the defense fronts 8+ defenders to maximize EPA.
*   **Wildcat Utilization:** Increase the frequency and diversity of plays from the Wildcat formation to capitalize on its high situational EPA.
*   **Disciplinary Audit:** Conduct targeted training to reduce penalties in the 20-29 yard zone, guided by field position and penalty insights.

---

## Tools Used
*   **Python:** Data cleaning, manipulation (Pandas), and visualization (Matplotlib, Seaborn).
*   **Power BI:** Interactive dashboarding and situational analysis.
*   **Excel:** Initial data inspection and formatting.

---

## Conclusion
This project successfully generates quantitative insights across NFL situational contexts. The data confirms that strategy is highly sensitive to defensive alignment and situational variables. A data-informed approach allows team staff to proactively manage risk and optimize play-calling for maximum efficiency.
