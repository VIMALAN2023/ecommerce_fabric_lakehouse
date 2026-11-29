# E-Commerce Customer 360 Lakehouse on Microsoft Fabric

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Lakehouse-008272?logo=microsoft&logoColor=white)
![Azure](https://img.shields.io/badge/ADLS-Gen2-0078D4?logo=microsoftazure&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Delta%20Lake-E25A1C?logo=apachespark&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-reporting-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end data engineering pipeline that turns five messy e-commerce sources into a single **Customer 360** table for analytics. Raw CSVs land in ADLS Gen2, a Fabric pipeline ingests them into a Lakehouse, PySpark cleans them through a **Bronze → Silver → Gold medallion architecture** on Delta Lake, and Power BI reports on the result.

![Architecture](docs/architecture_diagram.png)

## The problem

Customer data is spread across five systems: profiles, orders, payments, support tickets and web activity. None of them agree on formats. The sample data in [`data/sample`](data/sample) is deliberately dirty to reflect that:

```text
customer_id,name,EMAIL,gender,dob,location
1001,john DOE,John.DOE@Gmail.Com,male,1990/05/12,new york
1002,sara kHAN,SARA.khan@GMAIL.com,F,12-06-1988,MUMBAI
1003,,tom@outlook.com,Male,,san francisco
```

Mixed-case names and emails, four different date formats, `F` / `female` / `Female` for the same value, missing keys and missing amounts.

## Pipeline

```mermaid
flowchart LR
    A[CSV files<br/>ADLS Gen2] --> B[Fabric Data Pipeline<br/>Get Metadata → ForEach → Copy]
    B --> C[Bronze<br/>raw files + Delta tables]
    C --> D[Silver<br/>cleaned Delta tables]
    D --> E[Gold<br/>gold_customer360]
    E --> F[Power BI]
```

| Layer | What happens | Output |
|---|---|---|
| **Ingestion** | A Fabric pipeline lists the files in ADLS (Get Metadata), loops over them (ForEach) and copies each into the Lakehouse | `Files/Bronze/*` |
| **Bronze** | Raw data loaded as-is and saved as Delta tables, so the original is always available for replay | `customers`, `orders`, `payments`, `support`, `web` |
| **Silver** | Standardises names, emails and gender; parses four date formats (`yyyy/MM/dd`, `dd-MM-yyyy`, `yyyyMMdd`, `yyyy-MM-dd`) into one `DATE` type; casts amounts; drops rows missing business keys | `silver_customers`, `silver_orders`, `silver_payments`, `silver_support`, `silver_web` |
| **Gold** | Joins all five Silver tables on `customer_id` into one analytics-ready view of each customer | `gold_customer360` |

### Gold table: `gold_customer360`

| Domain | Columns |
|---|---|
| Customer | `customer_id`, `name`, `email`, `gender`, `dob`, `location` |
| Orders | `order_id`, `order_date`, `order_amount`, `order_status` |
| Payments | `payment_method`, `payment_status`, `payment_amount` |
| Support | `ticket_id`, `issue_type`, `ticket_date`, `resolution_status` |
| Web | `page_viewed`, `device_type`, `session_time` |

## Tech stack

| Area | Tools |
|---|---|
| Storage | Azure Data Lake Storage Gen2, OneLake |
| Orchestration | Microsoft Fabric Data Pipelines |
| Processing | PySpark in Fabric notebooks, Spark SQL |
| Table format | Delta Lake |
| Reporting | Power BI |

## Run it yourself

You need a Microsoft Fabric workspace (the [free trial](https://learn.microsoft.com/fabric/get-started/fabric-trial) works) and an ADLS Gen2 storage account.

1. **Upload** the CSVs from `data/sample/` to a container in ADLS Gen2, e.g. `ecommerce/raw/`.
2. **Create** a Fabric workspace and a Lakehouse named `ecommerce_lakehouse`.
3. **Build the pipeline**: *Get Metadata* (child items) → *ForEach* → *Copy data* into `Files/Bronze/`.
4. **Import** `notebooks/bronze_silver_gold_notebook.ipynb` into the workspace, attach the Lakehouse, and run all cells. Update the `abfss://` paths in the first cell to your workspace.
5. **Report**: create a Power BI report on `gold_customer360`. Useful visuals include revenue by date, orders per customer, payment-method mix, support issues over time and web engagement by device.

## Project structure

```text
ecommerce_fabric_lakehouse/
├── data/sample/                          # Five dirty sample CSVs
├── docs/architecture_diagram.png
├── notebooks/bronze_silver_gold_notebook.ipynb
└── README.md
```

## Next steps

- Aggregate the Gold layer per customer (lifetime value, order count, open tickets) instead of one row per joined event
- Incremental loads with Delta `MERGE` instead of full overwrites
- Data quality checks between layers
- Schedule the pipeline and notebook as one Fabric job

## License

[MIT](LICENSE) © Vimalan S
