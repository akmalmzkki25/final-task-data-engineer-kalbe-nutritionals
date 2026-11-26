# Data engineering practice: SQL, star schema and scheduled file transfer

A small collection of data engineering exercises covering relational SQL, dimensional modelling and shell automation.

## Contents

| File | Purpose |
| --- | --- |
| `assign3.ipynb` | Python notebook that connects to MySQL with `mysql-connector-python`, creates a database, inserts a record into an employee table and queries it |
| `crud.sql` | CRUD practice on an `inventory` table (create, insert, select, update, delete) plus a filtered query on a `customers_order` table |
| `starsScheme.sql` | MySQL definition of a star schema: an `Orders` fact table with `Customers`, `Items`, `Warehouses`, `Employees` and `Dates` dimension tables |
| `starsScheme.drawio` | Diagram of the star schema |
| `main1.sh` | Shell script that copies `daily_market_price.xlsx` from a local source folder into an HDFS-style data directory and appends a timestamped entry to a log file |
| `cronjob.sh` | Cron entry that runs `main1.sh` every day at 07:00 |
| `local/data/market/`, `hdfs/data/data1/` | Sample source file and the target directory used by the script |

## Tech stack

- MySQL and SQL
- Python (Jupyter Notebook)
- Bash and cron

## Running it

- SQL files: run `crud.sql` and `starsScheme.sql` against a MySQL server.
- Notebook: install `mysql-connector-python` and make sure a local MySQL server is running, then run the cells in order.
- Transfer script: from the repository root, run `bash main1.sh`. To schedule it, add the cron line from `cronjob.sh` to your crontab.
