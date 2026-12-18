# AnnoQ Database Processing Suite

## Overview

The Annoq Data Processing Suite is designed for efficient conversion and handling of AnnoQ PANTHER and ENHANCER function data files for use with Elasticsearch. It consists of a Bash script for managing the overall data processing workflow and a Python script for converting tab-separated values (TSV) files into a JSON format optimized for Elasticsearch.

## Installation

Clone the repository and set up the required environment:

```bash
git clone [repository-url]
cd [repository-name]
```

install packages in requirement.txt

## Prerequisites

- Python 3.9.12 or higher.
- Elasticsearch tested with 8.5.*.
- HPC
  
## 1.1  Conversion Tool

This tool is designed for converting VCF files (in TSV format) with added PANTHER and ENHANCER functions into JSON format for efficient processing with Elasticsearch. It includes functionalities to process data in bulk, generate JSON files, and handle them in both local and HPC cluster environments.

- Converts VCF files to JSON.
- Adds unique IDs to each record (combining chromosome, position, reference, and alternate values).
- Supports execution in both local and cluster environments.


## Setup commands for environment (if applicable)

### Usage

#### Local Execution

To run the script locally, use the following command:

```bash
bash scripts/run_jobs.sh --work_name [work_name] --base_dir [base_directory] --es_index [es_index] --local
```

#### Cluster Execution

For execution on a cluster with Slurm Workload Manager, use:

```bash
bash scripts/run_jobs.sh --work_name [work_name] --base_dir [base_directory] --es_index [es_index]
```

Replace [work_name], [base_directory], and [es_index] with your specific parameters.

#### Parameters

--work_name - Name of the work or task.
--base_dir - Base directory for input and output data.
--es_index - Elasticsearch index name.
--local - (Optional) Flag to run the script locally.


## Script Details

The main script run_jobs.sh handles the overall process flow:

1. Validates input parameters and directories.
2. Prepares and cleans output and slurm directories.
3. Iterates over files in the input directory for processing.
4. Generates and executes Slurm batch scripts for each file or runs them locally.

The batch template (db_batch.template) includes:

SLURM job configurations.
Environment setup.
Execution of the Python script for JSON conversion.

## 1.2 Loading/Indexing Tool

This tool show instructions how to use a set of bash and Python scripts designed for indexing documents into Elasticsearch. These tools allow you to create or recreate an Elasticsearch index with specific mappings and settings, and then bulk load JSON documents into the index from a specified directory.

### Dependents on two data files

* ./data/doc_type.pkl
* ./data/annoq_mappings.json

### Prerequisites

Before you begin, ensure you have the following installed on your system:

- Elasticsearch
- Python 3.10
- Ensure your Elasticsearch instance is running and accessible.

### Usage

Bash Script: run_es_job.sh
The bash script serves as the entry point for the indexing process. It validates the input arguments, initializes the Elasticsearch index with specified mappings and settings, and then proceeds to index documents from a given input directory.

```bash
bash run_es_job.sh --index_name <index_name> --mappings_file <mappings_file> --settings_file <settings_file> --input_dir <input_dir>
```

#### Arguments

- --index_name: The name of the Elasticsearch index.
- --mappings_file: Path to the JSON file containing index mappings.
- --settings_file: Path to the JSON file containing index settings.
- --input_dir: Directory containing JSON documents to be indexed.

### Python Script: reinit

The reinit Python module is responsible for creating or recreating the Elasticsearch index based on the provided mappings and settings.

### Usage Example

```bash
python -m src.reinit --index_name "your_index_name" --mappings_file "path/to/mappings.json" --settings_file "path/to/settings.json"
```

### Python Script: index_es_json

The index_es_json Python module indexes JSON documents into the specified Elasticsearch index. It supports bulk loading through different strategies, including parallel, streaming, and standard bulk load.

#### Usage Example

```bash
python3 -m src.index_es_json "/path/to/input_directory"
```

> **Important — the load target comes from the environment, not the CLI.**
> `index_es_json` bulk-loads into the index named by `ANNOQ_ANNOTATIONS_INDEX` in `.env`
> (see `src/config/settings.py`), **not** a command-line argument. It must be set to the same
> name you passed to `reinit --index_name`, or the documents will be created in a different
> index than the one you just initialized. (If the input JSON records carry an embedded
> `_index`, Elasticsearch's bulk API routes them to that index — keep it consistent with `.env`.)

## Detailed Steps

Run the index initialization and the document load as **two separate commands** (this mirrors the
production flow, where `scripts/run_es_job.sh` performs the same two steps in sequence):

1. **Prepare mappings and settings** — `data/annoq_mappings.json` and `data/annoq_settings.json`
   are generated upstream in `annoq-data-builder` from the annotation-tree CSV, which lives in
   **both site repos** until the switchover: `annoq-site/metadata/annotation_tree.csv`
   (authoritative until [annoq-site#78](https://github.com/USCbiostats/annoq-site/issues/78) merges to `master`) and
   `annoq-site-v2/metadata/annotation_tree.csv`.
2. **Set the target index in `.env`** — `ANNOQ_ANNOTATIONS_INDEX=<index_name>` (and
   `ANNOQ_ES_URL`).
3. **Initialize the index** (deletes then recreates it with the mappings + settings):

   ```bash
   python -m src.reinit \
     --index_name <index_name> \
     --mappings_file data/annoq_mappings.json \
     --settings_file data/annoq_settings.json
   ```

4. **Load the documents** into that same index:

   ```bash
   python -m src.index_es_json <input_dir>
   ```

5. **Verify:**

   ```bash
   curl -s "$ANNOQ_ES_URL/<index_name>/_refresh"
   curl -s "$ANNOQ_ES_URL/<index_name>/_count?pretty"
   ```

### Worked example — chr18 HRC-mapping feasibility test

```bash
# .env: ANNOQ_ANNOTATIONS_INDEX=annoq-annotations-tm-hrc-test-20260709
python -m src.reinit \
  --index_name annoq-annotations-tm-hrc-test-20260709 \
  --mappings_file data/annoq_mappings.json \
  --settings_file data/annoq_settings.json
python -m src.index_es_json output/tm-hrc-topmed-test-20260709/chr18_5000.vcf
```

Logging
The index_es_json script logs its progress and any errors encountered during the indexing process. Check the logfile.log for details.

## Troubleshooting

Make sure to run run_job.sh first
Ensure Elasticsearch is running and accessible.
Validate the JSON format of your mappings and settings files.
Check the logfile.log for any errors or warnings that occurred during indexing.

## 2. Elasticsearch cluster (Docker Compose)

The production TopMed cluster (10 Elasticsearch nodes plus Kibana) is defined by two files:

| File | Use |
| --- | --- |
| `doc-comp-top-med-prod.yaml` | Normal operation of a cluster that already exists. |
| `doc-comp-top-med-prod.bootstrap.yaml` | Override for the **first start of a new, empty cluster only**. Adds `cluster.initial_master_nodes` to every node. |

On the server, `doc-comp-top-med-prod.yaml` is deployed as `docker-compose.yml` in the deployment directory. The Compose project name is `annoqtopmeddata`; the commands below pass it explicitly so they always act on the existing containers and volumes.

The commands use `docker-compose` (the standalone Compose v2 binary), which is what the production server has installed. Where Compose is installed as a Docker plugin instead, `docker compose` (with a space) is equivalent. Compose v2 is required; the files do not work with Compose v1.

### Creating a new cluster

1. Create the external network once: `docker network create elastic`
2. Start with the bootstrap override:

   ```bash
   docker-compose -p annoqtopmeddata \
     -f doc-comp-top-med-prod.yaml \
     -f doc-comp-top-med-prod.bootstrap.yaml up -d
   ```

3. Wait until the cluster is green with 10 nodes:

   ```bash
   curl -s 'http://localhost:9200/_cluster/health?pretty'
   ```

4. Start again **without** the override, before loading data. This recreates the nodes once and removes the bootstrap setting:

   ```bash
   docker-compose -p annoqtopmeddata -f doc-comp-top-med-prod.yaml up -d
   ```

### Operating an existing cluster

```bash
docker-compose -p annoqtopmeddata -f doc-comp-top-med-prod.yaml up -d
```

Never use the bootstrap override on a cluster that already holds data. `cluster.initial_master_nodes` is only for the first election of a new cluster; Elastic recommends removing it once the cluster has formed.

### Network exposure

- Security is disabled (`xpack.security.enabled=false`), so Elasticsearch has no authentication.
- For that reason Elasticsearch (9200, 9300) and Kibana (5601) are published on `127.0.0.1` only. Do not change them to `0.0.0.0`. Docker-published ports bypass `ufw`, so a host firewall does not protect them.
- Everything that talks to Elasticsearch (the API, the loading scripts in `scripts/`) must run on the same host and use `http://localhost:9200`.
- To use Kibana from your own machine, open an SSH tunnel and browse to `http://localhost:5601`:

  ```bash
  ssh -L 5601:localhost:5601 <user>@<server>
  ```

The same localhost-only port bindings apply to the development files `docker-compose.yml` and `docker-compose-cluster.yml`.
