# Notebooks

Run each notebook from its own folder. Notebooks marked *API* call the OpenAI API (key from the Colab secret or environment variable `OPENAI_API_KEY`, or a hidden prompt); a rerun writes to `data/runs_rerun/`, so the published runs in `data/runs/` are never changed. Notebooks marked *ACLED* need the ACLED data in `data/ACLED/`.


## 1_Prepare_Events (original)

| Notebook | What it does |
|---|---|
| `Process_ACLED_All_Events_with_Types` | Clean the raw ACLED data (*ACLED*) |
| `Process_Get_ACLED_Embeddings` | Embed the event descriptions (*ACLED*, *API*) |
| `Examine_ACLED_Events_PCA&Clusters` | Compare ways of clustering the embeddings (*ACLED*) |
| `Get_ACLED_Events_1PC2Clusters` | Cluster the events into peaceful and severe, select the 50 events (Figure 2; *ACLED*) |


## 2_Run_LLM_Agents

| Notebook | Version | What it does |
|---|---|---|
| `Run_gpt35turbo1106_Isolated` | original | Isolated sharing decisions, 50 events × 32 profiles |
| `Run_gpt35turbo1106_Network` | original | Network runs on 10 events |
| `Run_gpt35turbo1106_DecisionExamples` | original | Example decisions with reasons (Figure 4) |
| `Run_gpt35turbo0125_Isolated` | revision | Isolated decisions, ablations and reasons |
| `Run_gpt35turbo0125_Network` | revision | Network runs on new networks, and probes for the additional analyses |
| `Run_gpt35turbo0125_NetworkStructure` | revision | Directed networks, other degrees and a larger network |
| `Run_gpt4omini_Isolated`, `Run_gpt6luna_Isolated` | revision | Isolated decisions, ablations and reasons |
| `Run_gpt4omini_Network`, `Run_gpt6luna_Network` | revision | Network runs on new networks |
| `Run_gpt56luna_IsolatedAndNetwork`, `Run_gpt56terra_IsolatedAndNetwork` | revision | Isolated decisions, ablations, reasons and network runs |

All notebooks in this folder are *API* and *ACLED*. gpt-3.5-turbo-1106 and gpt-3.5-turbo-0125 can no longer be called.


## 3_Analyze_Results

| Notebook | Version | What it does |
|---|---|---|
| `Generate_Paper_Figures` | revision | Every figure and table of the revised paper from `data/runs/` (no API calls, no ACLED data) |
| `Examine_ODE_InitialGrowth` | original | Initial growth of the ODE model (Figure 7) |


## Additional_Analyses (not in the paper)

| Notebook | What it does |
|---|---|
| `Examine_Decision_Reasons_AllLLMs` | The reasons the LLMs give for sharing or not, for example events and profiles (*ACLED* for the event text) |
| `Examine_gpt35turbo0125_Probes` | New events, neutral wording on networks, self-reported likelihoods and log-probabilities of gpt-3.5-turbo-0125 (*ACLED* only for the event-landscape figures, which are skipped without it) |
| `Examine_Laya_DecisionModel` | The same sharing question asked to the Laya decision model (*ACLED*) |
| `Original_Submission/` | Analyses of the original submission replaced in the revision: Tukey grouping of the profiles (`GroupProfiles_by_DecisionBehaviors`), dynamics by trait group (`ProcessData_byBig5PortraitGroups`), the logistic models (`RunInference_LogisticModel_*`) and the two-group ODE (`RunInference_ODE`) |
