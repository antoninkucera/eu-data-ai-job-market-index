# EU & Global AI / Data Job Market Index (Aggregated Summary Dataset)

Open aggregated summary dataset tracking enterprise demand across **21 canonical AI, ML, Data Science, BI, and Data Engineering roles**, cloud platforms, and **30+ monitored countries** (including EU TOP 25 enterprise employers, US, UK, CH, CA).

- **Latest Snapshot**: `2026-12-07`
- **Total Active Postings (Monitored Perimeter)**: `33,138` across `1,490` active hiring companies
- **Live Interactive Explorer**: [vector87.com](https://vector87.com/)

> **Note on Scope & IP**: This repository publishes **aggregated, read-only summary statistics** (percentages and counts) for research, benchmarking, and analysis. Scraping pipelines, career portal URLs, and raw job postings are not included.

---

## Included Files

1. [`data/q4_2026_country_benchmark.csv`](data/q4_2026_country_benchmark.csv) - Country-level active postings, hiring company counts, seniority split (Junior/Mid/Senior+), and work-mode breakdown (`2026-12-07` snapshot).
2. [`data/q4_2026_role_seniority_benchmark.csv`](data/q4_2026_role_seniority_benchmark.csv) - Role-level demand share, Junior vs. Senior+ squeeze, and explicit Remote/Hybrid flexibility across 20 active canonical roles.
3. [`data/q4_2026_skills_us_vs_europe.csv`](data/q4_2026_skills_us_vs_europe.csv) - Top 35 parsed skills and platforms comparing US vs. European enterprise demand.
4. [`data/roles_demand_summary.csv`](data/roles_demand_summary.csv) - Demand share, seniority ratio, remote share, and top skills/technologies across 21 canonical roles. Full interactive profiles: [vector87.com/roles/](https://vector87.com/roles/)
5. [`data/tech_stack_penetration.csv`](data/tech_stack_penetration.csv) - Enterprise job posting penetration across cloud hyperscalers (AWS, Azure, GCP), data platforms (Databricks, Snowflake, BigQuery, dbt), and core tools. Live comparison: [vector87.com/cloud-tech/](https://vector87.com/cloud-tech/)
6. [`data/country_job_counts.csv`](data/country_job_counts.csv) - Active AI/Data postings and hiring employer counts across monitored countries. Country rankings & relocation matrix: [vector87.com/places/](https://vector87.com/places/)

### IT Labor Market Macro & AI Capability Benchmarks (`data/it-market/`)

Harmonized `OPEN_LICENSE` official labor-market series and empirical AI benchmark tables backing the live analysis at [vector87.com/it-market/](https://vector87.com/it-market/) ([Czech edition](https://vector87.com/cs/it-market/)):

7. [`data/it-market/macro_it_job_postings_index_2020_2026.csv`](data/it-market/macro_it_job_postings_index_2020_2026.csv) - Monthly US & Germany job postings index (`Feb 2020 = 100`) for Data & Analytics, Software Development, and the whole job market (Indeed Hiring Lab, `CC BY 4.0`, 166 rows).
8. [`data/it-market/macro_it_employment_trajectories_2019_2026.csv`](data/it-market/macro_it_employment_trajectories_2019_2026.csv) - Working IT specialists across EU-27 and Czechia (Eurostat, `CC BY 4.0`) plus US computer systems design payrolls (US BLS, `Public Domain`, 22 rows).
9. [`data/it-market/macro_country_it_economy_latest.csv`](data/it-market/macro_country_it_economy_latest.csv) - Country-level ICT specialist share, enterprise AI adoption, vacancy rates, and ICT services exports/wages (`OPEN_LICENSE`, 240 rows).
10. [`data/it-market/metr_ai_verifiable_task_horizons.csv`](data/it-market/metr_ai_verifiable_task_horizons.csv) - Frontier AI model `80%` and `50%` verifiable task-completion time horizons (METR, `CC BY 4.0`, 18 SOTA models).
11. [`data/it-market/vector87_genai_in_traditional_data_roles_summary.csv`](data/it-market/vector87_genai_in_traditional_data_roles_summary.csv) - Summary of GenAI required vs. mentioned across traditional non-AI data roles (`2026-12-13` snapshot, 7 rows). Study: [vector87.com/research/ai-skills-traditional-data-roles/](https://vector87.com/research/ai-skills-traditional-data-roles/)

---

## Snapshot Highlights (2026-11-30)

### Top 5 Canonical Roles by Active Openings
| Role | Active Jobs | Market Share | Remote Share |
|---|---:|---:|---:|
| Data Analyst | 19,948 | 67.09% | 20.0% |
| AI Developer | 4,678 | 15.73% | 18.5% |
| Data Scientist | 997 | 3.35% | 19.5% |
| Machine Learning Engineer | 811 | 2.73% | 18.0% |
| Data Engineer | 731 | 2.46% | 19.7% |

### Top Monitored Markets by Active Openings
| Country | Active Jobs | Hiring Companies |
|---|---:|---:|
| United States (US) | 5,777 | 662 |
| France (FR) | 2,817 | 110 |
| Germany (DE) | 2,071 | 129 |
| Lithuania (LT) | 1,903 | 57 |
| Luxembourg (LU) | 1,571 | 68 |
| Hungary (HU) | 1,500 | 62 |
| United Kingdom (GB) | 1,068 | 116 |
| Romania (RO) | 1,042 | 76 |

---

## Methodology & Interactive Tools

- **Methodology & Perimeter**: [vector87.com/methodology/](https://vector87.com/methodology/)
- **Salary Benchmarks (US, UK, EU, CZ)**: [vector87.com/salaries/](https://vector87.com/salaries/)
- **Technology Comparisons**: [vector87.com/compare/](https://vector87.com/compare/)
- **Skill Gap Analyzer**: [vector87.com/academy/analyzer/](https://vector87.com/academy/analyzer/)

## License & Citation

Published under [CC BY 4.0](LICENSE). When citing or reusing this dataset in articles, notebooks, or benchmarks, please link back to **[Vector87.com](https://vector87.com/)**.
