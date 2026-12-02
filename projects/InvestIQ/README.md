# InvestIQ

InvestIQ is a financial data analysis and AI-powered investment research project. It combines financial data processing, machine learning, retrieval-augmented generation (RAG), and an interactive Streamlit application.

## Project Structure

- `app/` – Streamlit application and supporting modules.
- `data/raw/` – Raw datasets, including the share prices dataset managed with Git LFS.
- `data/processed/` – Processed datasets and generated data.
- `data/training/` – Training-related data.
- `data/rag_documents/` – Documents used by the RAG workflow.
- `notebooks/` – Main notebooks, including the Colab startup notebook.
- `experiments/` – Data processing, machine learning, RAG, and UI experiments.
- `models/classical_ml/` – Classical machine learning model artifacts.
- `models/fine_tuning/` – Fine-tuned model artifacts.
- `vector_database/active/` – Active vector database files.
- `documentation/` – Project documentation and team collaboration rules.
- `archive/` – Archived project materials.

## Running in Google Colab

1. Clone the repository into the Colab environment.
2. Open `notebooks/Colab_Startup.ipynb`.
3. Run its cells in order to install dependencies and start the Streamlit application.
4. Open the application using the Colab port preview provided by the notebook.

The startup notebook expects the repository to be available in the Colab environment. It does not clone the repository automatically.

## Data and Model Files

The project uses Git LFS for large files such as `data/raw/share_prices.csv`. Make sure Git LFS files are downloaded when cloning the repository.

Some application components may require API credentials or environment variables. Configure any required values in Colab according to the relevant application module.

## Documentation

See `documentation/INVESTIQ_PROJECT_DOCUMENTATION.ipynb` for the detailed project documentation.
