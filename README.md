<div align="center">

# Task 5 - Business Intelligence

Português | [English](README.en.md)

Trabalho de **Business Intelligence**: modelagem de um banco de vendas, consultas analíticas em SQL e visualizações no **Power BI**.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

## Sobre

Tarefa 5 da disciplina de Business Intelligence, feita em dupla com Gabriel Vieira Casanova. O enunciado e os exercícios estão em `Tarefa 5 - Problema e exercícios.pdf`, e há um [vídeo de apresentação](https://youtu.be/INkgLKci9HY).

## Como funciona

1. **Modelagem**: modelo dimensional (`Modelo Dimensional.pdf`) e modelo lógico em PostgreSQL (`Modelo lógico.sql`) com as tabelas `marca`, `categoria`, `produto`, `estoque` e `venda`.
2. **Consultas analíticas**: notebooks em Python conectam ao PostgreSQL com `psycopg2` e carregam os resultados em DataFrames do pandas. As consultas usam recursos de agregação para BI:
   - `GROUPING SETS` para o estoque por marca e categoria;
   - `ROLLUP` para a quantidade de vendas por produto, marca e categoria entre 2016 e 2023;
   - CTE (`WITH`) com subconsultas para filtrar as vendas de 2023 por volume e preço.
3. **Visualização**: um painel do Power BI (`.pbix`) para cada exercício.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| PostgreSQL | Modelo lógico e consultas com `GROUPING SETS`, `ROLLUP` e CTE |
| Python + psycopg2 | Conexão e execução das consultas |
| pandas + Jupyter | Organização e conferência dos resultados |
| Power BI | Painéis com os indicadores pedidos |
| Modelagem dimensional | Fatos de venda e estoque e dimensões de produto, marca e categoria |

## Como executar

1. Crie o banco com `Modelo lógico.sql` e ajuste a conexão nos notebooks de `Scripts Python/`.
2. Execute os notebooks no Jupyter.
3. Abra os arquivos `.pbix` no Power BI Desktop.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
