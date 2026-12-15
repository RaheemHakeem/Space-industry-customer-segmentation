# Space-industry-customer-segmentation
K-Means segmentation of 11,948 US space companies with a Power BI dashboard (capstone project).

# About the Project

The client is a technology advisory firm offering cloud, custom software, automation and DevOps, data platforms, AI, IT operations and support for space companies. It has a large list of contacts in the US space industry but no clear picture of what the companies those contacts work for actually do.

The goal was to turn the raw data into clear, explainable segments. Each contact takes the segment of the company they work for.

# The project answered four research questions:

- What do the companies sell, and who do they sell to?
- Which distinct segments can clustering find?
- How are the client's contacts spread across those segments?
- Which of the client's services may best match each segment?

# My Role
I was the team lead for a team of four, and I worked mainly on:

- Data preparation and analysis (Python notebook): linking the three data sheets by company ID, grouping 21 sales categories into 6 interest groups, building the 11 clustering features, and running and comparing the K-Means models.
- Power BI dashboard: preparing the data model, writing the DAX measures, and designing the three report pages, the KPI cards and the dark theme.
- Team coordination: planning tasks and timelines and keeping the notebook, report, dashboard and slides consistent with each other.
# Key Skills & Tools
- Python (pandas, NumPy, scikit-learn, matplotlib): data cleaning, feature engineering and clustering.
- Exploratory data analysis: sales mix and government vs prime contractor split. 
- Unsupervised machine learning: K-Means, StandardScaler, log transforms, elbow method, silhouette score. 
- Power BI and DAX: data model, measures, slicers and KPI cards. 
- Data storytelling: final report and presentation slides. 
- Project leadership: coordinating a four-person team on a client project
# Project Highlights
- Seven explainable segments. We compared 5, 6, 7 and 8 clusters and chose 7, the smallest number that gave each main product interest its own segment (silhouette score 0.35).
- Supply chain insight. 58% of companies sell mainly to the US government and 42% mainly to prime contractors. The largest segment (3,134 companies) is defined by supplying several primes, not by one product type.
- Contact list mapped to segments. 1,377 contact-list companies were placed in a segment. Prime Supply Chain held the most (475), followed by Engineering & Test (252) and Electronics & RF (200).
- Avoided an inflated count. The contact count repeats on every record of a large company, so summing it overstated the totals. Contacts were counted by unique company name instead.
- Interactive dashboard. Three pages (Overview, Segment Profiles, Location & Buyers) with linked filters and KPI cards that compare any selection with all companies.
