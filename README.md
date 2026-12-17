# Learning-LLM-Dynamics

Code and data for the paper **"Modeling the spread of information among LLM agents across model generations"** (preprint: [arXiv:2602.23437](https://arxiv.org/abs/2602.23437)).

If you use the code or data in this repository, please cite our paper:

```bibtex
@misc{tian2026learning,
  title         = {Learning dynamics from online-offline systems of {LLM} agents},
  author        = {Tian, Moyi and Mohler, George and Brantingham, P. Jeffrey and Rodr{\'i}guez, Nancy},
  year          = {2026},
  eprint        = {2602.23437},
  archivePrefix = {arXiv},
  primaryClass  = {cs.SI},
  doi           = {10.48550/arXiv.2602.23437},
  url           = {https://arxiv.org/abs/2602.23437}
}
```

We simulate how news about real-world events spreads on networks of LLM agents with Big Five personality profiles, for six OpenAI LLMs from four model generations (gpt-3.5-turbo-1106, gpt-3.5-turbo-0125, gpt-4o-mini, gpt-5.6-luna, gpt-5.6-terra and gpt-6-luna), and describe the spread with a logistic agent-based model and a multi-group mean-field model.

## Versions

- **Original submission:** the code and data of the first version (gpt-3.5-turbo-1106 only) are kept unchanged on the branch [`original-ver`](../../tree/original-ver) and under the Git tag [`v1-original-submission`](../../tree/v1-original-submission).
- **Revision (this version):** adds five LLMs, new experiments and new analyses. The original gpt-3.5-turbo-1106 runs are still used, and the tables below mark each notebook and dataset as *original* or *revision*.

## Data source

Event data were obtained from ACLED (Armed Conflict Location & Event Data). We used ACLED data on events in the Philippines from February 24, 2021, to February 27, 2024.

ACLED data are available for academic use upon registration at https://acleddata.com. Due to ACLED's data use agreement, the event data are **not redistributed** in this repository, and the saved runs contain no event descriptions (only event numbers). `data/events/Events_Used.csv` lists the ACLED event IDs of the 50 events we used, so that the same events can be retrieved from ACLED. Notebooks that need the event text read it from `data/ACLED/` (see `data/ACLED/README.md`).

## Environment setup

The notebooks were developed in Google Colab and also run locally. To reproduce the environment, install conda and run:

```
conda env create -f environment.yml
conda activate learning-llm-dynamics
```

The run notebooks of the revision use the current OpenAI Python library (`openai>=1.0`); the original gpt-3.5-turbo-1106 run notebooks and `Process_Get_ACLED_Embeddings` were written for `openai==0.28`.

Notebooks are run from their own folder (paths are relative to the repository root, two folders up). In Colab, clone the repository and open the notebook from the clone (or set `REPO_ROOT` in the first code cell).

Notebooks that call the OpenAI API read the key from the Colab secret or environment variable `OPENAI_API_KEY`, or ask for it with a hidden prompt; the key is never written into a notebook. gpt-3.5-turbo-1106 and gpt-3.5-turbo-0125 have been retired by OpenAI, so their runs cannot be repeated, but every analysis runs from the saved data in `data/runs/`.

## Repository structure

```
data/
  ACLED/          ACLED event data (not distributed; place your own download here)
  events/         the 50 events used: ACLED event ID, date, severity class, role
  runs/           raw LLM outputs, one folder per LLM (isolated decisions, ablations, network runs)
  processed/      key result tables (the numbers behind every figure and table) and derived data
notebooks/
  1_Prepare_Events/      clean the ACLED data, embed and cluster the events, select events
  2_Run_LLM_Agents/      LLM runs: isolated decisions, ablations and network simulations, per LLM
  3_Analyze_Results/     all figures and tables of the paper
  Additional_Analyses/   analyses not in the paper, and the superseded analyses of the original submission
figures/
  Paper/                 every code-generated figure of the paper (main text and Supplementary Material)
  Additional/            figures not used in the paper
  Original_Submission/   figures of the original submission that the revision replaced
```

Each folder has a short README. A quick start: `notebooks/3_Analyze_Results/Generate_Paper_Figures.ipynb` reproduces all revision figures and tables from `data/runs/` in a few minutes, without any API calls or ACLED data.

## Workflow

| Step | Notebooks | Version |
|---|---|---|
| 1. Prepare events | `1_Prepare_Events/Process_ACLED_All_Events_with_Types` → `Process_Get_ACLED_Embeddings` → `Examine_ACLED_Events_PCA&Clusters` → `Get_ACLED_Events_1PC2Clusters` | original |
| 2. Run the LLM agents | `2_Run_LLM_Agents/Run_gpt35turbo1106_*` | original |
|  | `2_Run_LLM_Agents/Run_gpt35turbo0125_*`, `Run_gpt4omini_*`, `Run_gpt56luna_*`, `Run_gpt56terra_*`, `Run_gpt6luna_*` | revision |
| 3. Analyze | `3_Analyze_Results/Generate_Paper_Figures` (all revision figures and tables) | revision |
|  | `3_Analyze_Results/Examine_ODE_InitialGrowth` (Figure 7) | original |

## Figures and tables of the paper

“Section” in the table refers to the numbered sections of `notebooks/3_Analyze_Results/Generate_Paper_Figures.ipynb`, which makes most figures and tables of the revised paper; its sections 0–2 load the data and must always run first. Generated files are in `figures/Paper/` (figures) and `data/processed/tables/` (numbers).

| Paper | Content | Notebook | File |
|---|---|---|---|
| Figure 1 | Overview of the network simulation | schematic (not generated by code) | |
| Figure 2 | Events along the first principal component | `1_Prepare_Events/Get_ACLED_Events_1PC2Clusters` | `event_distribution_PC1.pdf` |
| Figure 3 | Prompts | schematic | |
| Figure 4 | Example decisions and reasons | `2_Run_LLM_Agents/Run_gpt35turbo1106_DecisionExamples` | printed in the notebook |
| Figure 5 | Mean engagement of six LLMs | Section 3: Network runs | `MeanEngagement_AllEvents_AllModels.pdf` |
| Figure 6 | Isolated sharing decisions | schematic | |
| Figure 7 | Initial growth of the ODE model | `3_Analyze_Results/Examine_ODE_InitialGrowth` | `E_initial_growth_overlay.pdf` |
| Figure 8 | Effects of traits and severity | Section 4: Logistic model | `TraitEffects_IsolatedRates_AllModels.pdf` |
| Figure 9 | Choosing the number of trait groups | Section 6: Trait groups and mean-field model | `TraitGroups_EventCV_vs_k_AllModels.pdf` |
| Figure 10 | Trait groups of each LLM | Section 12: Trait groups across LLMs | `TraitGroups_GroupMap_AllModels.pdf` |
| Figure 11 | Model comparison on held-out events | Section 11: Model comparison | `FairComparison_Curves3_eventCV.pdf` |
| Table 1 | Normalized RMSE on held-out events | Section 11: Model comparison | `FairComparison_Logistic_vs_TraitGroups.csv` |
| Figure S1 | All network runs | Section 3: Network runs | `SimulationTrajectories_AllModels.pdf` |
| Figure S2 | Final engagement of every run | Section 3: Network runs | `FinalEngagement_AllModels.pdf` |
| Figure S3 | Mean engagement, peaceful and severe events | Section 3: Network runs | `MeanEngagement_PeacefulEvents_AllModels.pdf`, `MeanEngagement_SevereEvents_AllModels.pdf` |
| Figure S4 | Event-level bootstrap intervals | Section 3: Network runs | `MeanEngagement_EventBootstrap_AllModels.pdf` |
| Figure S5 | Isolated sharing rates | Section 5: Edge-based model | `IsolatedSharingRates_Violins_AllModels.pdf` |
| Figure S6 | Model size and model generation | Section 10: Size and generation | `SizeVsGeneration_ProfileRates.pdf` |
| Figure S7 | Temperature and prompt ablations | Section 7: Ablations | `Ablation_VarianceDecomposition_AllModels.pdf` |
| Figure S8 | Simulated logistic model vs network runs | Section 4: Logistic model | `LogisticModel_Simulated_vs_Data_AllModels.pdf` |
| Figure S9 | Profile probabilities of the logistic model | Section 4: Logistic model | `LogisticModel_ProfileProbabilities_AllModels.pdf` |
| Figure S10 | Profile-specific severity effects | Section 9: Severity effects | `Logistic_SeverityEffectPerProfile_AllModels.pdf` |
| Figure S11 | Edge-based model vs network runs | Section 5: Edge-based model | `EdgeModel_vs_Data_AllModels.pdf` |
| Figure S12 | One-group and multi-group mean-field models | Section 6: Trait groups and mean-field model | `MeanField_SI_vs_TraitGroupODE_AllModels.pdf` |
| Figure S13 | Trait groups of the 32 profiles | Section 6: Trait groups and mean-field model | `TraitGroups_Profiles_AllModels.pdf` |
| Figure S14 | Profiles on two principal components | Section 12: Trait groups across LLMs | `TraitProfiles_PCA_Map_AllModels.pdf` |
| Figure S15 | Directed networks, other degrees, larger network | Section 8: Network structure | `Structure_Directed_Degree_Size_0125.pdf` |
| Table S1 | Trait-effect regression | Section 4: Logistic model | `TraitEffects_IsolatedRates.csv` |
| Tables S2, S4 | RMSE of the logistic and edge-based models | Section 4: Logistic model | `RMSE_LogisticVsEdgeModel.csv` |
| Table S3 | One vs profile-specific severity effects | Section 9: Severity effects | `Logistic_SeverityInteraction.csv` |
| Table S5 | Fitted rates of the trait groups | Section 6: Trait groups and mean-field model | `MeanField_GroupRates.csv` |
| Table S6 | Number of groups needed by the dynamics | Section 6: Trait groups and mean-field model | `MeanField_PostHocSweep.csv` |
| Table S7 | Model comparison in three designs | Section 11: Model comparison | `FairComparison_Logistic_vs_TraitGroups.csv` |

`figures/MANIFEST.csv` lists every figure made by `Generate_Paper_Figures` with its figure number in the paper and a one-line description.

## Additional analyses

`notebooks/Additional_Analyses/` holds analyses that are not part of the paper: the reasons the LLMs give for their decisions, probes of gpt-3.5-turbo-0125 (new events, self-reported likelihoods, log-probabilities), and a comparison with the Laya decision model. Its subfolder `Original_Submission/` keeps the analyses of the original submission that the revision replaced (Tukey grouping, the earlier logistic and ODE inference).

## License

The code and data in this repository are released under the [MIT License](LICENSE). The ACLED event data are not included and remain subject to ACLED's terms of use.
