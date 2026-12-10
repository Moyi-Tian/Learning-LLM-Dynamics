# Data

```
ACLED/       ACLED event data: not distributed (see ACLED/README.md)
events/      Events_Used.csv: the 50 events, with ACLED event ID, date, severity class and role (no event text)
runs/        raw LLM outputs, one folder per LLM
processed/   key result tables and derived data
runs_rerun/  created when a run notebook is rerun (not part of the repository)
```

Events are identified by their row number in the cleaned ACLED file (`event`), which `events/Events_Used.csv` maps to the ACLED event ID. Severity: 0 = peaceful, 1 = severe. Personality profiles are written as five binary digits in the order openness, conscientiousness, extraversion, neuroticism, agreeableness (1 = high); `profile_idx` is that binary number (0 to 31).


## runs/

| Folder | Version | Contents |
|---|---|---|
| `gpt-3.5-turbo-1106/` | original | `isolated_runs/`: isolated decisions, 50 events × 32 profiles × 10 answers; `network_runs/`: 50 network runs (10 events × 5) |
| `gpt-3.5-turbo-0125/` | revision | isolated decisions, ablations and reasons (`stage_*`), 50 network runs (`network_runs/`), network-structure runs (`network_structure/`), and the probes of the additional analyses (`probes/`) |
| `gpt-4o-mini/`, `gpt-5.6-luna/`, `gpt-5.6-terra/`, `gpt-6-luna/` | revision | isolated decisions, ablations and reasons (`stage_*`), 50 network runs (`network_runs/`) |
| `laya/` | revision (additional) | answers of the Laya decision model |

Every LLM's network runs use their own random networks: no network (graph, seed agent, profile assignment) is shared between LLMs.

**Request-level stages** (`stage_<STAGE>.jsonl.gz`, compressed JSON lines, one record per API call with the event, severity, profile, sampled temperature, raw reply, the model name the API reported and token counts; `<STAGE>_cell_rates.csv` gives the share of "Yes" per event × profile):

| Stage | Experiment | Size |
|---|---|---|
| `OFFLINE` | isolated sharing decisions, the paper's prompt (`offline_cell_rates.csv`) | 50 events × 32 profiles × 20 |
| `E` | neutral wording ("based on your personality" removed) | 10 network events × 32 × 20 |
| `C` | no persona | 10 network events × 100 |
| `TSWEEP` | fixed temperatures 0.7, 1.0 and 1.3 (0.7 and 1.3 for gpt-3.5-turbo-0125) | 10 network events × 32 × 20 per temperature |
| `REASON` | decision with a stated reason (`reasoning_replies.csv`) | 10 network events × 32 × 2 |
| `F` | probability of answering "Yes" from the log-probabilities, with the paper's prompt, the neutral wording and no persona (`logprob_rates.csv`; not for gpt-3.5-turbo-0125) | 50 events × 32 profiles |

**Other files in each LLM folder:**
- `isolated_runs/*.pkl`: the isolated decisions per event in the original gpt-3.5-turbo-1106 format (`Traits`, `yes_fraction`).
- `network_runs/*.pkl`: one file per network run with the network (`graph`), the engagement of every agent at every step (`engagements`), every prompt and reply (`dynamics_logs`) and the seeds. File names give the event, network size, degree, seed agent, network seed and trait seed.
- `network_curves.csv`: fraction of engaged agents per step for every network run.
- `config.json`: the settings of the run notebook; `prompt_templates.txt`: the prompts, with the event text replaced by a placeholder.
- `reasoning_examples/`: example reasons, and summaries of the hidden reasoning of the newer LLMs (additional analyses only).

**gpt-3.5-turbo-0125 extras:**
- `network_structure/`: runs on directed networks where each agent follows 3, 5 or 10 others (`DIRK3`, `DIRECTED`, `DIRK10`), undirected networks with degree 3 or 10 (`K3`, `K10`) and a network of 512 agents (`N512`) (Supplementary Section S8).
- `probes/`: network runs on 10 further events (`network_runs_new_events/`), with the neutral wording (`network_runs_neutral_wording/`) and on the network setups of the gpt-3.5-turbo-1106 runs (`network_runs_1106_setups/`), self-reported likelihoods (`stage_SELFREPORT`) and log-probabilities (`stage_LOGPROB40`). Used only in the additional analyses.


## processed/

- `tables/`: the numbers behind every figure and table of the revised paper, written by `notebooks/3_Analyze_Results/Generate_Paper_Figures.ipynb` (for example `Network_Curves.csv`, every network run of every LLM step by step; `Runs_Statistics.csv`, one row per run).
- `gpt-3.5-turbo-1106/`: network dynamics aggregated by trait group (original submission).
- `additional/`: tables written by the additional analyses.
