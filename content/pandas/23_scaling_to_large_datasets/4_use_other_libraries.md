# Use Other Libraries When Data Outgrows pandas

- **Polars** or **DuckDB** for lazy query optimisation.
- **Dask** for distributed processing when cluster resources exist.
- **PySpark** for integration with existing Hadoop/Spark infrastructure.

Keep pandas as a finishing tool: run heavy joins in DuckDB, then bring summarised results back for styling and charts.
