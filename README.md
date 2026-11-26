<p align="center">✦ &nbsp; HUZI9951 &nbsp; ✦</p>

# Churn models — logistic regression and random forest

Two Spark ML notebooks from the pet-club churn project. They share the Parquet table, seed `42`, and a stratified 75/25 split with the gradient-boosted trees notebook, so the three results sit on the same test.

| Notebook | Model |
| --- | --- |
| `02a_logistic_regression.ipynb` | Logistic regression on the log-odds of churn, with scaling |
| `02b_random_forest.ipynb` | Random forest pipeline |

## What you need locally

The notebooks look for `PerfectPetClub.db` or `data/processed/customer_churn.parquet`, and for `feature_contract.json` from the ETL step. Those data files are not committed here. The extract, transform, and boosted-trees work lives in [DataEngineering_team](https://github.com/Huzi9951/DataEngineering_team).

Java 17 on `JAVA_HOME`, then:

```bash
pip install pyspark pandas numpy matplotlib seaborn
```

Customer id is dropped. A column with only one value is dropped, because it cannot separate customers and it breaks scaling in the logistic model.
