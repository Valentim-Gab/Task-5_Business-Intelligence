<div align="center">

# Task 5 - Business Intelligence

[Português](README.md) | English

A **Business Intelligence** assignment: modeling a sales database, analytical SQL queries and visualizations in **Power BI**.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

## About

Assignment 5 for the Business Intelligence course, done in pair with Gabriel Vieira Casanova. The problem statement and exercises are in `Tarefa 5 - Problema e exercícios.pdf`, and there is a [presentation video](https://youtu.be/INkgLKci9HY).

## How it works

1. **Modeling**: dimensional model (`Modelo Dimensional.pdf`) and logical model in PostgreSQL (`Modelo lógico.sql`) with the `marca`, `categoria`, `produto`, `estoque` and `venda` tables.
2. **Analytical queries**: Python notebooks connect to PostgreSQL with `psycopg2` and load the results into pandas DataFrames. The queries use BI aggregation features:
   - `GROUPING SETS` for stock by brand and category;
   - `ROLLUP` for sales count by product, brand and category between 2016 and 2023;
   - a CTE (`WITH`) with subqueries to filter 2023 sales by volume and price.
3. **Visualization**: one Power BI dashboard (`.pbix`) per exercise.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| PostgreSQL | Logical model and queries with `GROUPING SETS`, `ROLLUP` and CTEs |
| Python + psycopg2 | Connecting and running the queries |
| pandas + Jupyter | Organizing and checking the results |
| Power BI | Dashboards with the required indicators |
| Dimensional modeling | Sales and stock facts with product, brand and category dimensions |

## Getting started

1. Create the database with `Modelo lógico.sql` and adjust the connection in the `Scripts Python/` notebooks.
2. Run the notebooks in Jupyter.
3. Open the `.pbix` files in Power BI Desktop.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
