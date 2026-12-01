# Agentic AI Data Dictionary

[![JSON validation](https://github.com/Milan-Github/Milan_Repository/actions/workflows/validate.yml/badge.svg)](https://github.com/Milan-Github/Milan_Repository/actions/workflows/validate.yml)

An agentic, Databricks-native framework that **automatically generates and maintains a business + technical data dictionary** for any Unity Catalog table. It profiles columns, uses an LLM to propose business names, descriptions, domains, and PII classification, validates the output, repairs failures with AI, applies a confidence gate, and publishes the curated dictionary — end to end.

## How it works

The pipeline is orchestrated as a parameterized Lakeflow Job (9 tasks, linear DAG):

```
preflight discovery
  └─> profile columns
        └─> AI semantic generation
              └─> validate & diagnose
                    └─> AI repair
                          └─> revalidate
                                └─> confidence gate
                                      └─> publish dictionary
                                            └─> run summary
```

| Stage | Notebook | What it does |
| --- | --- | --- |
| 1 | `Scripts/02_preflight_discovery` | Discovers target table and columns, registers the run |
| 2 | `Scripts/03_profile_columns` | Profiles types, nullability, and representative values |
| 3 | `Scripts/04_ai_semantic_generation` | LLM proposes business name, description, domain, PII candidacy |
| 4 | `Scripts/05_validate_diagnose` | Validates AI output against schema and rules; diagnoses failures |
| 5 | `Scripts/06_ai_repair_revalidate` | AI-driven repair of failed recommendations |
| 6 | `Scripts/07_revalidate_repair` | Re-runs validation on repaired rows |
| 7 | `Scripts/08_confidence_gate` | Applies thresholds: auto-approve, human review, or reject |
| 8 | `Scripts/09_publish_data_dictionary` | Publishes approved entries to the data dictionary table |
| 9 | `Scripts/10_run_summary` | Emits per-run summary and metrics |

## Repository structure

```
.
├── Agentic AI Data Dictionary/
│   ├── One Time Set-ups/          # bootstrap: schemas, config, sample source data
│   │   ├── 00_setup_project_foundation.ipynb
│   │   ├── 01_create_source_dataset.ipynb
│   │   └── 03-InsertQueries.ipynb
│   ├── Scripts/                   # the 9-stage pipeline (02–10)
│   ├── agentic_ai_data_dictionary_job.json   # Lakeflow Job definition
│   └── Agentic_AI_Data_Dictionary_Project_Handbook.docx
└── Agentic AI Data Dictionary - Monitoring & Insights.lvdash.json  # AI/BI dashboard
```

## Prerequisites

* A Databricks workspace with **Unity Catalog** enabled
* Compute: serverless (recommended) or a standard cluster
* Access to a model serving endpoint / system AI model (default: `system.ai.meta-llama-3-1-8b-instruct`)
* Permissions to create schemas and tables in the target catalog

## Quickstart

1. **Clone this repo into a Databricks Git folder** (Repos → Add repo → Git provider: GitHub).
2. **Run the one-time setup notebooks** in order: `00_setup_project_foundation` (creates the `agentic_dd_metadata` and `agentic_dd_source` schemas plus `framework_config`), then `01_create_source_dataset` and `03-InsertQueries` to load the synthetic source tables.
3. **Create the Lakeflow Job** from `agentic_ai_data_dictionary_job.json` (Workflows → Create Job → import JSON). Note: task `notebook_path` values are absolute workspace paths — update them to your cloned repo path.
4. **Run the job** against any table via its parameters:

| Parameter | Default | Description |
| --- | --- | --- |
| `catalog_name` | `workspace` | Target catalog |
| `schema_name` | `agentic_dd_source` | Target schema |
| `table_name` | `orders` | Table to document |
| `run_id` | `ADD_{{job.run_id}}` | Run identifier for lineage |
| `job_run_id` | `{{job.run_id}}` | Lakeflow Job run id |

Alternatively, run `Scripts/02` through `Scripts/10` top-to-bottom in a notebook.

## Configuration

Runtime behavior is controlled by the `framework_config` table (seeded as `DEFAULT_V1`):

| Setting | Default | Meaning |
| --- | --- | --- |
| `model_name` | `system.ai.meta-llama-3-1-8b-instruct` | Model used for semantic analysis and repair |
| `auto_approve_threshold` | `0.90` | Confidence ≥ this → AUTO_APPROVED |
| `human_review_threshold` | `0.70` | Confidence ≥ this → HUMAN_REVIEW |
| `max_repair_attempts` | `1` | Max AI repair rounds per failing entry |
| `profiling_sample_limit` | `5` | Representative values passed to the model |

## Outputs

* `workspace.agentic_dd_source` — synthetic source tables (`customers`, `payments`, `order_items`, `products`)
* `workspace.agentic_dd_metadata` — control, profiling, AI recommendation, and validation tables
* `workspace.agentic_dd_metadata.data_dictionary` — **the published dictionary**: business name/description/domain, classification, `pii_candidate`, `technical_data_type`, confidence score, and `approval_status` (`AUTO_APPROVED`, `HUMAN_REVIEW`, `HUMAN_APPROVED`, `HUMAN_REJECTED`, `INSUFFICIENT_EVIDENCE`)

## Monitoring

Import `Agentic AI Data Dictionary - Monitoring & Insights.lvdash.json` (Dashboards → Import) for run health, approval mix, and confidence metrics.

## CI notes

* Notebooks are stored as `.ipynb` (source format) — they import cleanly into any Databricks workspace via Git folders.
* The job JSON is plain, checkable JSON: a CI step can `jq`-validate it and flag stale `notebook_path` values.
* All artifacts are declarative files (no UI-only configuration), so the whole project is reproducible from a fresh clone plus the setup notebooks.
* CI checks (all implemented in the workflow): JSON validity of every `.json`/`.ipynb` file, notebook structure validation (nbformat ≥ 4, non-empty cells), and resolution of every Lakeflow Job notebook reference against the repo.

### CD: deploy to Databricks

On every push to `master` (after validation passes), the workflow **deploys the repo to the workspace** with the Databricks CLI: it imports the project notebooks and files, updates the monitoring dashboard, and resets the Lakeflow Job from the committed JSON definition — making GitHub the source of truth.

Required GitHub repository secrets:

| Secret | Value |
| --- | --- |
| `DATABRICKS_HOST` | Your workspace URL (e.g. `https://adb-….azuredatabricks.net`) |
| `DATABRICKS_TOKEN` | A Databricks PAT (User Settings → Developer → Access tokens) |

## License

Released under the [MIT License](LICENSE.md).
