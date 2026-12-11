# Azure ML: marketing campaign model

An Azure Machine Learning pipeline that trains, registers and reports on a model predicting the profit of a marketing campaign.

| Folder | Contents |
|---|---|
| [`model/`](model/) | Model training (`model.py`) and helpers |
| [`register_model/`](register_model/) | Registers the trained model in the workspace |
| [`notify/`](notify/) | Logs that the pipeline succeeded, with a link to the run (a placeholder for a real notification service) |
| [`aie_university_azure_machine_learning/`](aie_university_azure_machine_learning/) | Course exercises: datasets, a control script, complex training runs, retraining triggers and event notifications |

Each step has its own conda `environment.yml`.
