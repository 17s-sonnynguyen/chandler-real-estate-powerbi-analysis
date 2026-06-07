# What Makes a Home Worth More? A Data Analysis of 16,000+ Chandler Property Sales

## Overview
- Analyzed 16,137 real estate transactions in Chandler, Arizona, cleaning and transforming raw MLS data in Power BI to extract key variables including garage presence, HOA fees, bedroom/bathroom count, and neighborhood subdivision
- Built an interactive 8-chart dashboard answering stakeholder questions about how property features, community fees, and location impact sale price — using DAX measures for average price, median price, days on market, and price per square foot
- Identified actionable market insights including a measurable garage price premium, a positive correlation between HOA fee levels and sale price, and neighborhood-level rankings by speed of sale — providing a data-driven foundation for real estate decision-making in the Chandler market

## Questions Answered
| # | Question |
|---|---|
| Q1 | Do more bedrooms raise the price? |
| Q2 | Do more bathrooms raise the price? |
| Q3 | Does building height affect price? |
| Q4 | Do homes with a garage sell for more? |
| Q5 | Do HOA communities cost more? |
| Q6 | Does a higher HOA fee mean a higher price? |
| Q7 | Which neighborhoods sell the fastest? |
| Q8 | Does ownership length affect price? |

## Tools Used
- **Power BI Desktop** — data cleaning, transformation, and visualization
- **Power Query** — custom column creation and data shaping
- **DAX** — calculated measures for price analysis

## Dataset
- 16,137 residential property sales in Chandler, Arizona (Maricopa County)
- Source: MLS (Multiple Listing Service)
- Key fields: Sold Price, Bedrooms, Bathrooms, Stories, Garage, HOA, Subdivision, Days on Market

## Files
| File | Description |
|---|---|
| `chandler_real_estate_analysis.pdf` | Exported Power BI dashboard — 2 pages, 8 charts |

## How to Open the Full Report
1. Download [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) — free
2. Clone or download this repository
3. Open `chandler_real_estate_report.pbix` in Power BI Desktop
4. Interact with slicers to filter by Year Built and Zip Code

## Key Findings
- Homes with a garage sell for significantly more than those without
- HOA communities command a price premium, and higher HOA fees correlate with higher sale prices
- More bedrooms and bathrooms consistently push prices higher, though gains flatten at the high end
- Neighborhood speed of sale (Days on Market) varies significantly across Chandler subdivisions
