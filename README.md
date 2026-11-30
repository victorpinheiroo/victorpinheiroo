<a href="https://victorpinheiroo.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Victor Pinheiro, Data Engineer: I build data pipelines that don't lose data quietly." src="assets/banner-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://victorpinheiroo.github.io"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/victorpinheiroo/">LinkedIn</a> ·
  <a href="https://victorpinheiroo.github.io/assets/cv/Victor_Pinheiro_CV_EN.pdf">CV (EN)</a> ·
  <a href="https://victorpinheiroo.github.io/assets/cv/Victor_Pinheiro_CV_PT.pdf">CV (PT)</a> ·
  <a href="mailto:vitorpinheirocontato@gmail.com">vitorpinheirocontato@gmail.com</a>
</p>

### Now

- **Data Engineer at Lean Solutions Group**, remote for a US client: Azure Data Factory, Synapse → Microsoft Fabric migration, PySpark, Purview.
- **Building** [macro-sql-br](https://github.com/victorpinheiroo/macro-sql-br) (text-to-SQL over governed metrics) and [evalgate-br](https://github.com/victorpinheiroo/evalgate-br) (a CI gate for LLM prompt changes).
- **Before:** Itaú Unibanco (AWS Glue, RAG) · ACT Digital (Snowflake, Informatica IDMC) · JEM Systems (US team) · DHL Supply Chain (Power BI, RPA).

### Caught before it reached a report

| Caught | What happened | Source |
|---:|---|---|
| **50K rows** | silent truncation found and fixed in production | work · Lean |
| **4,903 rows** | silently dropped by the original code, exposed by my migration | [tb-surveillance-databricks](https://github.com/victorpinheiroo/tb-surveillance-databricks) |
| **~35×** | inflated upstream file, root-caused and blocked by a volume gate | [known-issues.md](https://github.com/victorpinheiroo/tb-surveillance-datasus/blob/master/docs/known-issues.md) |
| **0 cells** | differing across 5 gold tables after a pandas → PySpark migration | [parity report](https://github.com/victorpinheiroo/tb-surveillance-databricks#parity-report) |

### Stack

<p>
  <img src="assets/icons/python.svg" width="36" height="36" alt="Python" title="Python">&nbsp;
  <img src="assets/icons/apachespark.svg" width="36" height="36" alt="PySpark" title="PySpark">&nbsp;
  <img src="assets/icons/databricks.svg" width="36" height="36" alt="Databricks" title="Databricks">&nbsp;
  <img src="assets/icons/deltalake.svg" width="36" height="36" alt="Delta Lake" title="Delta Lake">&nbsp;
  <img src="assets/icons/azure.svg" width="36" height="36" alt="Azure" title="Azure (Data Factory, Data Lake, Synapse, Fabric, Purview)">&nbsp;
  <img src="assets/icons/aws.svg" width="36" height="36" alt="AWS" title="AWS (Glue, S3, Athena)">&nbsp;
  <img src="assets/icons/snowflake.svg" width="36" height="36" alt="Snowflake" title="Snowflake">&nbsp;
  <img src="assets/icons/powerbi.svg" width="36" height="36" alt="Power BI" title="Power BI">&nbsp;
  <img src="assets/icons/duckdb.svg" width="36" height="36" alt="DuckDB" title="DuckDB">&nbsp;
  <img src="assets/icons/docker.svg" width="36" height="36" alt="Docker" title="Docker">&nbsp;
  <img src="assets/icons/githubactions.svg" width="36" height="36" alt="GitHub Actions" title="GitHub Actions">&nbsp;
  <img src="assets/icons/langchain.svg" width="36" height="36" alt="LangChain" title="LangChain (RAG)">
</p>

**Languages** Python · SQL (T-SQL) · PySpark · Polars · pandas<br>
**Practices** Medallion (bronze/silver/gold) · Dimensional modeling · Data quality gates · MDM · Data catalog (Purview) · ADRs

### Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/victorpinheiroo/tb-surveillance-datasus">tb-surveillance-datasus</a></b><br>
      <sub>Medallion pipeline on real Brazilian public-health data (SINAN × SIM × IBGE), monthly on GitHub Actions, with a DuckDB-WASM dashboard.</sub><br><br>
      <code>270/270</code> state×year coverage · <code>5</code> ADRs<br><br>
      <a href="https://github.com/victorpinheiroo/tb-surveillance-datasus/actions/workflows/pipeline.yml"><img src="https://github.com/victorpinheiroo/tb-surveillance-datasus/actions/workflows/pipeline.yml/badge.svg" alt="Pipeline status"></a>
      · <a href="https://victorpinheiroo.github.io/tb-surveillance-datasus/">live dashboard</a>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/victorpinheiroo/tb-surveillance-databricks">tb-surveillance-databricks</a></b><br>
      <sub>The same pipeline rebuilt in PySpark + Delta Lake on Databricks, proven by a row-by-row parity report.</sub><br><br>
      Parity <code>PASS</code> · <code>0</code> cells differing · <code>43</code> tests
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/victorpinheiroo/macro-sql-br">macro-sql-br</a></b> <sub>· in progress</sub><br>
      <sub>Plain-language questions about Brazil's rates, inflation and public finances. The LLM picks governed metrics; a verifier catches time-series mistakes.</sub><br><br>
      <code>245/248</code> correct via metrics vs <code>78/248</code> free SQL · verifier <code>142/142</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/victorpinheiroo/reforma-tributaria-assistant">reforma-tributaria-assistant</a></b><br>
      <sub>RAG over Brazil's tax-reform law; amounts come from the Federal Revenue's official calculator over MCP, never from the model.</sub><br><br>
      <code>52/62</code> end to end · <code>0</code> wrong amounts shown
    </td>
  </tr>
</table>

<sub>More on the <a href="https://victorpinheiroo.github.io">portfolio</a>, including a live SQL console over my gold layer. São Paulo, Brazil (GMT-3) · Portuguese · English · Spanish · open to remote roles.</sub>
