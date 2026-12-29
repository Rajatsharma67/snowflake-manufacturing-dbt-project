<p align="center">
  <img src="logo.svg" alt="Manufacturing analytics project logo" width="120" />
</p>

<h1 align="center">Snowflake Manufacturing Analytics</h1>
<p align="center"><strong>Manufacturing data modeling with Snowflake + dbt</strong></p>
<p align="center">Transform production, machine and inventory data into analytical marts with incremental processing and historical inventory tracking.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" alt="dbt" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
</p>
<p align="center">
  <a href="#overview">Overview</a> · <a href="#architecture">Architecture</a> · <a href="#models">Models</a> · <a href="#data-quality-and-history">Quality &amp; history</a> · <a href="#getting-started">Getting started</a>
</p>

---

## Overview

This project demonstrates a manufacturing analytics workflow in Snowflake using dbt seeds, staging views, intermediate models, marts and snapshots. It organizes production output, machine efficiency and inventory status into SQL models for reporting.

## Architecture

<p align="center">
  <img src="architecture.svg" alt="CSV seeds flow through dbt staging and ephemeral models into Snowflake marts, with an inventory snapshot for history" width="100%" />
</p>

<details>
<summary>View the dbt model flow</summary>

```mermaid
flowchart LR
    P["production seed"] --> SP["stg_production"]
    M["machines seed"] --> SM["stg_machines"]
    I["inventory seed"] --> SI["stg_inventory"]
    SP --> FP["fact_production · incremental"]
    SP --> E["int_machine_efficiency · ephemeral"]
    SM --> E
    SM --> DM["dim_machines"]
    E --> DM
    SI --> S["int_inventory_status · ephemeral"]
    SI --> FI["fact_inventory"]
    S --> FI
    SI --> H["inventory_snapshot · history"]
    classDef seed fill:#e4efff,stroke:#3973bf,color:#102c61
    classDef mart fill:#dff5ef,stroke:#368a78,color:#16483c
    class P,M,I seed
    class FP,DM,FI,H mart
```

</details>

## Tech stack

| Technology | Role |
| :--- | :--- |
| Snowflake | Cloud data warehouse |
| dbt | SQL model dependencies, materializations, tests and snapshots |
| SQL / Jinja | Transformations and incremental model logic |
| CSV seeds | Sample production, machine and inventory data |

## Models

| Model | Purpose |
| :--- | :--- |
| `stg_production` | Stages production records and update timestamps |
| `stg_machines` | Stages machine names, locations and capacity |
| `stg_inventory` | Stages product stock levels |
| `int_machine_efficiency` | Calculates output relative to average machine capacity |
| `int_inventory_status` | Classifies stock as LOW, MEDIUM or HIGH |
| `fact_production` | Incremental production records keyed by `production_id` |
| `dim_machines` | Machine attributes and calculated efficiency |
| `fact_inventory` | Product stock levels and classifications |

The efficiency formula in the model is `SUM(quantity) / AVG(capacity) * 100`. Its interpretation depends on the capacity unit and production time window.

## Data quality and history

- The supplied schema definitions specify unique and non-null checks for production and machine IDs.
- The inventory snapshot uses `product_id` as its key and `last_updated` to detect changes with the timestamp strategy.
- The production fact model filters on `updated_at` during incremental runs. Review the watermark and late-arriving record behavior before using it with live data.

## Repository files

```text
├── dbt_project.yml
├── models.zip       # Staging, intermediate and mart SQL
├── seeds.zip        # Production, machines and inventory CSVs
├── snapshots.zip    # Inventory snapshot
├── tests.zip        # Schema test definitions
├── analyses.zip
├── macro.zip
├──           # README visuals
└── README.md
```

## Getting started

### 1. Clone and unpack

```bash
git clone https://github.com/Rajatsharma67/snowflake-manufacturing-dbt-project.git
cd snowflake-manufacturing-dbt-project
```

Extract the archives into the repository root. The archives contain top-level directories such as `models/`, `seeds/` and `snapshots/`. The project configuration expects `macros/` for macros. Move `tests/schema.yml` into `models/` so dbt can discover the generic model test definitions.

The checked-in project name contains hyphens. dbt project names must be valid identifiers. Before running dbt, change `name` in `dbt_project.yml` to `snowflake_manufacturing_dbt_project` and update the matching key under `models:` to the same name. The separate `profile` value can remain unchanged.
### 2. Install dbt

```bash
python -m venv .venv
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

```bash
pip install dbt-snowflake
```

### 3. Configure Snowflake

Create a dbt profile named `snowflake-manufacturing-dbt-project`, matching `dbt_project.yml`. Configure your Snowflake account, user, role, warehouse, database and schema in your local `profiles.yml`. Use an authentication method supported by your Snowflake environment.

```bash
dbt debug
```

### 4. Build and validate

Run from the directory containing `dbt_project.yml`.

```bash
dbt seed
dbt run
dbt test
dbt snapshot
```

The snapshot writes to the configured `snapshots` target schema. Make sure the selected Snowflake role has the required access to the target database and schemas.

## Business questions

- How much production output does each machine generate?
- Which machines have the highest calculated efficiency?
- Which products fall into low, medium or high stock categories?
- How do inventory levels change between snapshots?

Production delays are a potential extension. The supplied seed models do not include explicit delay timestamps.

## Contributing

Issues and pull requests are welcome. Useful extensions include production delay metrics, additional quality tests and clearer capacity definitions.

---

<p align="center">Manufacturing analytics · Snowflake + dbt portfolio project</p>

