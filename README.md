# Self-RAG

A notebook-based project for exploring and running a Self-RAG workflow.

## Repository structure

```text
Self-RAG/
├── documents/
├── self_rag_step1.ipynb
├── self_rag_step2.ipynb
├── self_rag_step3.ipynb
├── self_rag_step4.ipynb
├── self_rag_step5.ipynb
├── self_rag_step6.ipynb
├── self_rag_step7.ipynb
└── self_rag_web.ipynb
```

## Notebooks

The repository contains a sequence of seven notebooks (`self_rag_step1.ipynb` through
`self_rag_step7.ipynb`) and a separate web-related notebook (`self_rag_web.ipynb`).

Open the notebooks in Jupyter Notebook, JupyterLab, or Google Colab. Run the cells
in the intended order and review each notebook's imports and configuration cells
before execution.

## Requirements

The exact dependencies and model/API configuration are defined by the notebooks.
Before running the project:

1. Open the notebook you want to execute.
2. Review its installation/import cells and install the required packages.
3. Configure any required model credentials or API keys using environment variables
   or your notebook environment's secret manager.
4. Confirm that the files needed by the notebook are present in `documents/`.

**Security:** Do not commit API keys, passwords, access tokens, or private `.env` files
to the repository.

## Running the notebooks

1. Clone or download this repository.
2. Open the project folder in Jupyter or upload it to Google Colab.
3. Start with `self_rag_step1.ipynb` and continue through the numbered notebooks
   as required by the workflow.
4. Open `self_rag_web.ipynb` for the web-related workflow.

## Notes

This README describes the repository layout currently present. For exact setup
commands, dependency versions, model details, and notebook-specific explanations,
refer to the relevant notebook cells.
