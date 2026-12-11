# Azure ML: marketing campaign model

An Azure Machine Learning pipeline for a marketing campaign response model.

| Folder | Contents |
|---|---|
| [`model/`](model/) | Model training (`model.py`) and helpers |
| [`register_model/`](register_model/) | Registers the trained model in the workspace |
| [`notify/`](notify/) | Sends a notification when a run finishes |
| [`aie_university_azure_machine_learning/`](aie_university_azure_machine_learning/) | Course exercises: datasets, a control script, complex training runs, retraining triggers and event notifications |

Each step has its own conda `environment.yml`.
