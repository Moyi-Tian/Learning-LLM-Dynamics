# ACLED data (not distributed)

ACLED data are available for academic use upon registration at https://acleddata.com. Because of ACLED's data use agreement, no ACLED data are included in this repository.

To rerun the notebooks that need the event text, download the ACLED events in the Philippines from February 24, 2021, to February 27, 2024, save them here as `ACLED_2021-02-24-2024-02-27-Philippines.csv`, and run the notebooks in `notebooks/1_Prepare_Events/`. They write the cleaned files to this folder:

- `cleaned_ALL_ACLED_2021-02-24-2024-02-27-Philippines_with_types.csv`
- `cleaned_ALL_ACLED_2021-02-24-2024-02-27-Philippines_with_types_text-embedding-3-small.csv`
- `cleaned_ALL_ACLED_2021-02-24-2024-02-27-Philippines_with_types_text-embedding-3-small_2Clusters.csv`

Everything in this folder except this README is ignored by Git.
