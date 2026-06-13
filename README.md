# Learn PySpark

Estudo prático de PySpark com Databricks, cobrindo os principais conceitos
utilizados em pipelines de dados em produção.

---

## Conceitos Aplicados

- **Schema manual** com `StructType` e controle de `nullable`
- **Lazy evaluation** — diferença entre transformations e actions
- **Transformações encadeadas** — `filter`, `withColumn`, `select`, `when/otherwise`
- **Broadcast Join** — otimização de joins com tabelas pequenas
- **Query Plan** — análise com `explain()` e `BroadcastHashJoin`
- **UDF** — User Defined Functions e impacto na performance
- **Delta Lake** — escrita, particionamento e time travel
- **Parquet particionado** — partition pruning por mês e região

---

## Stack

- PySpark
- Databricks (Community Edition)
- Delta Lake
- Python 3

---

## Estrutura
pyspark-hubspot/

notebooks/

pyspark_learn.py   # notebook exportado do Databricks

.gitignore

README.md

---

## Mini Projeto

Pipeline de deals HubSpot mockado em PySpark:

1. Criação de DataFrame com schema explícito
2. Transformações encadeadas com categorização de valor
3. Broadcast join com tabela de owners/regiões
4. UDF para classificação de perfil de mercado
5. Escrita em Delta Lake particionado por região
6. Leitura via catálogo Databricks
