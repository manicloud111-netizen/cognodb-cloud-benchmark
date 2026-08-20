# CognoDB Cloud Benchmark

Reproducible graph-database benchmark comparing **CognoDB Cloud**, **Neo4j Aura**, and **Memgraph Cloud** on the same SNAP soc-Pokec sample and equivalent client-side workloads.

> **Submission note:** This repository reports only measurements that were actually executed. No missing platform or metric is fabricated. The current completed run covers three platforms; the Wexa assignment asks for CognoDB plus at least four other graph databases, so this repository should be described as a partial benchmark if submitted in its current form.

## 1. Dataset

Source: SNAP soc-Pokec social network.

- Source: https://snap.stanford.edu/data/soc-Pokec.html
- Sampling: first 100,000 valid directed relationships from the official relationship file, preserving source order.
- Nodes: **49,683**
- Relationships: **100,000**
- Relationship type: `FOLLOWS`
- Node label: `Person`
- Node property used for lookup/index: `user_id`

The exact dataset metadata is stored in `data/dataset_metadata.json`.

## 2. Platforms and fairness

| Platform | Deployment | Dataset | Client | Notes |
|---|---|---|---|---|
| CognoDB Cloud | Free-tier instance | Same 49,683 / 100,000 | Python + Neo4j Bolt driver | Remote cloud service |
| Neo4j Aura | Free-tier instance | Same 49,683 / 100,000 | Python + Neo4j Bolt driver | Remote cloud service |
| Memgraph Cloud | Free-tier instance | Same 49,683 / 100,000 | Python + Neo4j Bolt driver | Remote cloud service |

The benchmark uses the same dataset, logical Cypher workloads, Python client, random seed (`42`), warm-up policy, and measurement count across the three completed platforms.

Wexa's assignment specifies tier parity and asks for the advertised resources to be documented for every platform. Exact provider resource specifications were not captured in the current run, so they are intentionally not guessed here.

## 3. Methodology

For read workloads:

- 20 warm-up iterations.
- 200 measured iterations.
- Random seed: `42` where a start node/sample is selected.
- Reported latency: p50 and p95, plus mean/min/max in raw JSON.
- Query execution time is measured from `session.run()` through `result.consume()` using `time.perf_counter()`.

Workloads:

1. **1-hop traversal**
2. **2-hop traversal**
3. **3-hop traversal**
4. **Indexed point lookup** on `Person.user_id`
5. **FOLLOWS group-by aggregation**
6. **Mixed workload** with 10 concurrent clients and a configured 60% read / 40% write mix for approximately 60 seconds
7. **Data loading** for Neo4j Aura and Memgraph Cloud

The workload scripts are in `scripts/` and write structured JSON to `results/<platform>/`.

## 4. Results

### Traversals — p50 / p95 latency (ms)

| Platform | 1-hop | 2-hop | 3-hop |
|---|---:|---:|---:|
| CognoDB | 306.848 / 365.421 | 307.449 / 408.259 | 308.840 / 376.590 |
| Memgraph | 300.760 / 353.594 | 263.781 / 326.908 | 265.640 / 350.744 |
| Neo4j Aura | 83.136 / 100.851 | 83.827 / 102.540 | 85.344 / 107.350 |

### Indexed point lookup — p50 / p95 latency (ms)

| Platform | Index | p50 | p95 |
|---|---|---:|---:|
| CognoDB | `Person.user_id` | 307.070 | 344.247 |
| Memgraph | `Person.user_id` | 279.575 | 340.980 |
| Neo4j Aura | `Person.user_id` | 83.259 | 100.225 |

### Aggregation — p50 / p95 latency (ms)

Query shape: count/group-by over outgoing `FOLLOWS` relationships.

| Platform | p50 | p95 |
|---|---:|---:|
| CognoDB | 840.121 | 979.851 |
| Memgraph | 711.143 | 787.527 |
| Neo4j Aura | 261.455 | 342.374 |

### Mixed read/write workload

10 concurrent clients, approximately 60% reads / 40% writes, ~60 seconds.

| Platform | Duration (s) | Ops | Errors | Throughput (ops/s) |
|---|---:|---:|---:|---:|
| CognoDB | 60.163 | 1,914 | 0 | 31.814 |
| Memgraph | 60.289 | 2,028 | 0 | 33.638 |
| Neo4j Aura | 60.110 | 6,781 | 0 | 112.811 |

### Data loading

| Platform | Nodes/s | Relationships/s | Total load (s) |
|---|---:|---:|---:|
| CognoDB | Not measured | Not measured | Not measured |
| Memgraph | 2,479.776 | 2,575.542 | 59.251 |
| Neo4j Aura | 6,714.870 | 5,835.685 | 24.716 |

## 5. Interpretation

In this run, Neo4j Aura produced the lowest measured latency across the traversal and indexed lookup workloads and the highest mixed-workload throughput. Memgraph was generally closer to CognoDB on traversal latency and slightly higher on mixed-workload throughput than CognoDB. CognoDB's measured 1/2/3-hop p50 values were approximately 307–309 ms, while its mixed workload sustained 31.814 operations/s with zero recorded errors.

These observations are workload-specific and should not be interpreted as universal database rankings. The benchmark was run against free-tier/cloud deployments, and provider-side resource allocation, throttling, network path, and service variability can affect results.

## 6. Reproduction

### Prerequisites

- Python 3.11+
- Access credentials for each platform.
- The same dataset in `data/nodes.csv` and `data/relationships.csv`.

### Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Environment variables

Copy `.env.example` to `.env` and fill in credentials locally. **Never commit `.env`.**

Required variable groups:

- CognoDB: `COGNODB_URI`, `COGNODB_USERNAME`, `COGNODB_PASSWORD`
- Neo4j: `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`
- Memgraph: `MEMGRAPH_HOST`, `MEMGRAPH_PORT`, `MEMGRAPH_USERNAME`, `MEMGRAPH_PASSWORD`, `MEMGRAPH_USE_SSL`

### Validate the dataset

```bash
python scripts/validate_dataset.py
```

### Test connectivity

```bash
python scripts/test_cognodb.py
python scripts/test_neo4j.py
python scripts/test_memgraph.py
```

### Run benchmarks

CognoDB:

```bash
python scripts/load_cognodb.py
python scripts/benchmark_traversals.py
python scripts/benchmark_lookups.py
python scripts/benchmark_aggregation.py
python scripts/benchmark_mixed.py
```

Neo4j Aura:

```bash
python scripts/load_neo4j.py
python scripts/benchmark_traversals_neo4j.py
python scripts/benchmark_lookups_neo4j.py
python scripts/benchmark_aggregation_neo4j.py
python scripts/benchmark_mixed_neo4j.py
```

Memgraph Cloud:

```bash
python scripts/load_memgraph.py
python scripts/benchmark_traversals_memgraph.py
python scripts/benchmark_lookups_memgraph.py
python scripts/benchmark_aggregation_memgraph.py
python scripts/benchmark_mixed_memgraph.py
```

## 7. Caveats and limitations

1. The Wexa specification requests CognoDB plus at least four other graph databases. Only CognoDB, Neo4j Aura, and Memgraph Cloud have completed measured results in this repository.
2. CognoDB load-throughput numbers were not captured in the current run.
3. A single concurrency level (10 clients) was measured for the mixed workload; 1/10/40 concurrency sweeps were not completed.
4. Exact provider-side vCPU/RAM/storage specifications were not captured for all three services, so no unsupported resource-equivalence claim is made.
5. Network latency is included because the benchmark clients connect to cloud services remotely.
6. Results are from the recorded runs in `results/`; rerunning may produce different values because cloud infrastructure and network conditions vary.

## 8. Repository structure

```text
benchmark/              Result-writing helper
 data/                  Prepared benchmark dataset + metadata
 results/               Recorded JSON benchmark results
 scripts/               Dataset, load, connectivity and workload runners
 requirements.txt       Pinned Python dependencies
 .env.example           Credential variable template
 README.md              Methodology, results and reproduction guide
```

## 9. Security

No passwords or live connection credentials should be committed. The `.gitignore` excludes `.env`. Use environment variables for all secrets.

## 10. License / source attribution

The benchmark dataset is derived from the public SNAP soc-Pokec dataset. See the SNAP source page for the dataset's terms and attribution requirements.
