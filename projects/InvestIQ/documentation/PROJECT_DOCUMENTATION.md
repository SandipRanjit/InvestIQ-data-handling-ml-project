# InvestIQ — AI Investment Analytics Platform

## 1. Project Overview

**InvestIQ** is an AI-assisted investment analytics platform developed as a team project for the **Data Handling and Machine Learning** course.

The project combines structured financial data, classical machine learning, a fine-tuned language model, and Retrieval-Augmented Generation (RAG) into a single interactive Streamlit application.

The purpose of InvestIQ is to help users explore companies and financial information through:

- Financial data analysis
- Company comparison and ranking
- Investment scoring
- User-defined investment preferences
- Classical machine learning
- AI-generated financial explanations
- Retrieval-Augmented Generation using company financial documents

The application is designed as a **research and analysis tool**. Its results are based on the project's financial dataset, implemented scoring methods, machine-learning model, and retrieved documents.

---

## 2. Problem Statement

Investment analysis can require the comparison of many companies and large amounts of financial information.

A user may need to:

- Compare financial performance between companies
- Examine profitability and historical growth
- Assess financial stability and risk
- Consider historical investment returns
- Filter companies according to personal investment preferences
- Understand financial information presented in company documents

The project explores how machine learning and language models can be combined with structured financial data and document retrieval to make this analysis easier to explore through one interface.

---

## 3. Project Objectives

The main objectives of InvestIQ were to:

1. Build a structured financial dataset for company analysis.
2. Develop an investment scoring system using financial indicators.
3. Implement a classical machine-learning model for investment-return classification.
4. Fine-tune a Qwen language model for the project's financial analysis tasks.
5. Build a RAG system using company financial documents.
6. Combine the different components into an interactive Streamlit application.
7. Provide explanations and financial information through a conversational AI interface.
8. Demonstrate how structured data and unstructured financial documents can be used together.

---

## 4. Project Scope

The current project focuses on:

- Structured financial data analysis
- Company screening and ranking
- Classical machine learning
- Qwen language-model fine-tuning
- Retrieval-Augmented Generation
- Interactive Streamlit visualization
- Conversational financial research

The project does not currently implement the planned neural-network yield prediction component. That part is intended for the later Neural Networks course.

Keeping the current implementation focused allowed the team to concentrate on the components required for the present course.

---

## 5. Development Environment

InvestIQ was developed and tested primarily using **Google Colab**.

The source code and project files are organized in the GitHub repository. Google Colab provides the temporary Python execution environment, while the repository provides the project structure and files.

The application is launched from the cloned repository and displayed through the Google Colab browser-based port proxy.

**Main technologies**

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- Qwen2.5-1.5B-Instruct
- PEFT / LoRA
- Sentence Transformers
- ChromaDB
- Cross-Encoder reranking
- Streamlit
- Plotly
- Pandas
- Scikit-learn
- Joblib
- LangChain text splitters

---

## 6. System Architecture

The overall system combines structured-data analysis with AI-based document and language-model components.

```text
                         USER
                           |
                           v
                    STREAMLIT UI
                           |
          +----------------+------------------+
          |                |                  |
          v                v                  v
     Preferences       Dashboard           AI Chat
          |                |                  |
          v                v          +-------+-------+
   Investment Score   Visualisation   |       |       |
          |                           Base   Fine-   RAG
          |                           Qwen  Tuned     |
          |                                  Qwen     |
          |                                   |       |
          |                                   |       |
          v                                   v       v
   Classical ML                           Retrieved  Context
          |                                     |
          +----------------+--------------------+
                           |
                           v
                  Financial Analysis
```

The RAG pipeline is:

```mermaid
flowchart TD
    A[Financial Documents] --> B[Document Chunking]
    B --> C[Generate Embeddings]
    C --> D[(ChromaDB Vector Store)]

    Q[User Question] --> Q1[Embed Question]
    Q1 --> E[Retrieve Candidate Chunks]
    D --> E
    E --> F[Cross-Encoder Reranking]
    F --> G[Relevant Context]

    Q --> H[Fine-Tuned Qwen]
    G --> H
    H --> I[Grounded Answer]
```

---

## 7. Main Project Components

The project contains a merged structured financial dataset used for company analysis.

**Main file:**

`projects/InvestIQ/data/processed/merged_dataset.csv`

The final merged dataset contains:

- 386 rows
- 45 columns
- 97 unique companies
- Fiscal years 2020–2024
- No duplicate company-year rows

The dataset provides the structured financial information used by the investment-analysis components.

The corresponding notebook used to create the merged dataset is:

`projects/InvestIQ/experiments/data_processing/merged_dataset.ipynb`

---

## 8. Investment Scoring

InvestIQ uses a scoring system to evaluate companies using selected financial indicators.

The analysis considers factors such as:

- Profitability
- Historical growth
- Financial stability
- Historical investment return

User preferences can also affect the analysis, including:

- Investment amount
- Investment horizon
- Sector
- Risk preference
- Investment goal

The scoring component is located in:

`projects/InvestIQ/app/modules/investment_score.py`

The resulting scores are used by the application to support company screening, ranking, and visual analysis.

The scoring system is a project-defined analytical model rather than a claim that one company is objectively the best investment.

---

## 9. Classical Machine Learning

The project also includes a classical machine-learning component for investment-return classification.

The model development notebook is:

`projects/InvestIQ/experiments/classical_ml/classical_ML_investment_return_classification.ipynb`

The trained model and supporting files are:

```text
projects/InvestIQ/models/classical_ml/
├── InvestIQ_classical_ml_features.json
├── InvestIQ_classical_ml_imputer.pkl
└── InvestIQ_decision_tree_model.pkl
```

The model is integrated into the application through:

`projects/InvestIQ/app/modules/classical_ml.py`

The model is used as one analytical component of the overall system rather than as the only source of investment analysis.

---

## 10. Base Qwen Model

The project uses `Qwen/Qwen2.5-1.5B-Instruct` as the base language model.

The Base Qwen component provides general financial-analysis responses using the base model with a project-specific system prompt.

**Implementation:**

`projects/InvestIQ/app/modules/base_qwen.py`

The base model provides a useful comparison point for evaluating the effect of fine-tuning.

---

## 11. Fine-Tuned Qwen Model

A Qwen model was fine-tuned for the InvestIQ project using a PEFT/LoRA adapter.

**Base model:**

`Qwen/Qwen2.5-1.5B-Instruct`

The fine-tuned adapter is stored at:

`projects/InvestIQ/models/fine_tuning/version01/Finetuned_version01/InvestIQ_finetuned_adapter_updated/`

Important files include:

```text
adapter_config.json
adapter_model.safetensors
chat_template.jinja
README.md
tokenizer_config.json
tokenizer.json
```

The application loads the base Qwen model and applies the trained adapter.

**Implementation:**

`projects/InvestIQ/app/modules/finetuned_qwen.py`

The fine-tuned model is used both as a standalone chat method and as the generation model for the RAG pipeline.

---

## 12. Retrieval-Augmented Generation (RAG)

The RAG component allows the system to answer questions using retrieved company financial documents rather than relying only on the language model's internal knowledge.

### RAG data

Original financial documents are stored under:

`projects/InvestIQ/data/rag_documents/`

The documents are organized by company.

Processed RAG chunks are stored in:

`projects/InvestIQ/data/processed/rag_chunks/InvestIQ_all_RAG_chunks.json`

The RAG database is stored in:

`projects/InvestIQ/vector_database/active/`

The current Chroma collection is:

`investiq_rag`

### RAG Process

The RAG pipeline follows these stages:

**1. Document preparation**

Company financial documents are collected and divided into smaller chunks.

**2. Embedding**

Each chunk is converted into a numerical vector using:

`all-MiniLM-L6-v2`

**3. Vector retrieval**

The embeddings are stored in ChromaDB.

When the user asks a question, the question is embedded and compared with the stored document chunks.

**4. Candidate retrieval**

The system initially retrieves a set of potentially relevant document chunks.

**5. Reranking**

The retrieved candidates are reranked using:

`cross-encoder/ms-marco-MiniLM-L-6-v2`

This allows the system to select the most relevant pieces of retrieved context.

**6. Grounded generation**

The selected context is provided to the fine-tuned Qwen model.

The RAG prompt instructs the model to:

- Use only the retrieved context
- Avoid inventing information
- State when the available context is insufficient
- Use source IDs for supported factual information
- Avoid inventing source IDs

The RAG implementation is:

`projects/InvestIQ/app/modules/rag.py`

---

## 13. RAG Source Tracking

One of the important design decisions in the project is separating retrieval evidence from the language model's response.

The Python RAG pipeline determines which document chunks were actually retrieved.

Each retrieved source contains information such as:

```text
Source ID
Company
Section
Reranker score
```

The model is instructed to cite only source IDs that actually exist in the retrieved context.

This provides a clearer connection between an AI-generated answer and the financial documents used to generate it.

---

## 14. Streamlit Application

The final user interface is implemented using Streamlit.

**Main application:**

`projects/InvestIQ/app/app.py`

The application contains several main areas:

**Home**

Introduces the InvestIQ platform and its main capabilities.

**Investment Preferences**

Users can specify:

- Investment amount
- Investment horizon
- Sector
- Risk preference
- Investment goal

**Dashboard**

The dashboard presents the results of the financial analysis using visual elements.

Plotly is used for interactive visualizations.

**Analysis**

The analysis section provides company-level financial analysis and comparison.

**AI Chat**

The conversational interface allows the user to select between:

- Base Qwen
- Fine-Tuned Qwen
- RAG

The RAG method additionally provides information about the retrieved sources.

---

## 15. Streamlit Application Modules

The main application modules are located in:

`projects/InvestIQ/app/modules/`

Important files include:

```text
analysis.py
base_qwen.py
chat.py
classical_ml.py
dashboard.py
finetuned_qwen.py
investment_score.py
preferences.py
rag.py
styles.py
utils.py
```

Their main responsibilities are:

| File | Purpose |
|---|---|
| `app.py` | Main Streamlit application |
| `dashboard.py` | Dashboard and visual analytics |
| `analysis.py` | Investment analysis |
| `investment_score.py` | Investment scoring |
| `classical_ml.py` | Classical ML model integration |
| `base_qwen.py` | Base Qwen model |
| `finetuned_qwen.py` | Fine-tuned Qwen model |
| `rag.py` | RAG retrieval and generation |
| `chat.py` | Chat interface and response handling |
| `preferences.py` | User investment preferences |
| `styles.py` | UI styling |
| `utils.py` | Shared utility functions |

---

## 16. Project Folder Structure

The repository separates Metropolia coursework from the InvestIQ project.

```text
AI-Learning-Repo/
├── README.md
├── .gitignore
├── .gitattributes
├── courses/
│   ├── week_01/
│   ├── week_02/
│   ├── week_03/
│   ├── week_04/
│   └── week_05/
└── projects/
    └── InvestIQ/
        ├── README.md
        ├── app/
        │   ├── app.py
        │   ├── modules/
        │   ├── assets/
        │   └── .streamlit/
        ├── data/
        │   ├── raw/
        │   ├── processed/
        │   ├── training/
        │   └── rag_documents/
        ├── notebooks/
        ├── experiments/
        ├── models/
        │   ├── classical_ml/
        │   └── fine_tuning/
        ├── vector_database/
        │   └── active/
        ├── documentation/
        └── archive/
```

The `courses/` directory contains coursework and class activities.

The `projects/InvestIQ/` directory contains the InvestIQ application, datasets, models, experiments, vector database, and project documentation.

Older experiments and previous versions are retained in the relevant archive locations.

---

## 17. Important File Locations

**Main application**

`projects/InvestIQ/app/app.py`

**Application startup notebook**

`projects/InvestIQ/notebooks/Colab_Startup.ipynb`

**Original UI development notebook**

`projects/InvestIQ/experiments/ui/Finalized_UI.ipynb`

**Structured financial dataset**

`projects/InvestIQ/data/processed/merged_dataset.csv`

**Classical ML model artifacts**

`projects/InvestIQ/models/classical_ml/`

**Fine-tuned model adapter**

`projects/InvestIQ/models/fine_tuning/version01/Finetuned_version01/InvestIQ_finetuned_adapter_updated/`

**RAG documents**

`projects/InvestIQ/data/rag_documents/`

**Processed RAG chunks JSON**

`projects/InvestIQ/data/processed/rag_chunks/InvestIQ_all_RAG_chunks.json`

**ChromaDB**

`projects/InvestIQ/vector_database/active/`

**RAG implementation**

`projects/InvestIQ/app/modules/rag.py`

**Project documentation**

`projects/InvestIQ/documentation/`

---

## 18. How to Run the Project

InvestIQ is designed to run in Google Colab.

**Step 1 — Get the repository**

Clone the updated GitHub repository into the Colab runtime, or use the repository if it is already available in `/content`.

**Step 2 — Open the startup notebook**

`projects/InvestIQ/notebooks/Colab_Startup.ipynb`

**Step 3 — Run the notebook cells in order**

The startup notebook locates the repository, installs application dependencies, sets the application working directory, starts Streamlit, and displays the application through the Google Colab port proxy.

The Streamlit application uses port `8501`.

**Step 4 — Use the application**

1. Open the displayed Streamlit interface.
2. Select investment preferences.
3. Run the investment analysis.
4. Review the dashboard and company analysis.
5. Use the AI chat interface.
6. Select Base Qwen, Fine-Tuned Qwen, or RAG.
7. Ask questions about companies, financial information, risk, or investment analysis.

The original `Finalized_UI.ipynb` remains in the experiments folder as a development notebook. It is not the current startup notebook.

---

## 19. Application Workflow

A typical user workflow is:

```mermaid
flowchart TD
    A[Open InvestIQ] --> B[Set Investment Preferences]
    B --> C[Run Analysis]
    C --> D[Financial Data Processing]
    D --> E[Investment Scoring]
    E --> F[Company Ranking / Analysis]
    F --> G[Dashboard Visualization]
    G --> H[Ask AI Questions]

    H --> I[Base Qwen]
    H --> J[Fine-Tuned Qwen]
    H --> K[RAG]

    K --> L[Retrieve Documents]
    L --> M[Reranking]
    M --> N[Fine-Tuned Qwen]
    N --> O[Grounded Answer]
```

---

## 20. AI Chat Response Handling

The application separates the internal model response from the user-facing chat interface.

The language-model components may return structured information internally, especially when working with RAG.

The chat layer processes these responses before displaying them to the user.

The goal is to present:

- Clear natural-language answers
- Relevant information
- RAG source information where applicable

rather than displaying raw backend JSON directly to the user.

The chat implementation is:

`projects/InvestIQ/app/modules/chat.py`

---

## 21. Testing and Validation

Different parts of the system were tested independently during development.

Testing included:

**Dataset**

- Checking dataset dimensions
- Checking duplicate company-year records
- Checking company coverage
- Checking fiscal-year coverage

**Classical ML**

- Model training
- Feature preparation
- Imputation
- Model loading
- Application integration

**Fine-Tuned Qwen**

- Model loading
- Adapter loading
- Response generation
- Comparison with the base Qwen model

**RAG**

- Document retrieval
- Embedding generation
- ChromaDB retrieval
- Cross-Encoder reranking
- Source metadata
- Grounded response generation

**Streamlit**

- Application startup
- Preference selection
- Dashboard rendering
- Analysis workflow
- Chat interaction
- Switching between AI methods

---

## 22. Known Limitations

The current implementation has several limitations.

### 22.1 Project data coverage

The quality of the analysis depends on the financial data available in the project's dataset and documents.

### 22.2 Language-model limitations

Qwen is a relatively small language model compared with larger commercial language models. Its responses may therefore be less detailed or less robust for complex financial questions.

### 22.3 RAG retrieval

The quality of a RAG answer depends on retrieving the correct and relevant document chunks.

Incorrect or incomplete retrieval can affect the generated answer.

### 22.4 Computational performance

Model loading and text generation can take noticeable time in the Google Colab environment.

The RAG method also requires additional processing for embedding and reranking.

### 22.5 Investment scoring

The investment score is a project-defined analytical framework. It should not be interpreted as a guaranteed prediction of future investment performance.

### 22.6 Not financial advice

InvestIQ is an educational and technical project demonstrating machine learning, NLP, RAG, and financial-data analysis.

Its output should not be treated as professional financial advice or a guarantee of investment performance.

---

## 23. Future Development

Possible future improvements include:

- Improving company-specific RAG retrieval
- Improving retrieval filtering and source relevance
- Reducing model response time
- Improving model evaluation
- Expanding the financial dataset
- Adding more financial documents
- Improving investment-score calibration
- Adding more robust evaluation metrics
- Improving the conversational interface
- Adding the planned neural-network component
- Supporting additional financial-analysis tasks

The neural-network component can be developed as part of the later Neural Networks course.

---

## 24. Final System

The final InvestIQ system combines:

```mermaid
flowchart TD
    A[Structured Financial Data] --> B[Investment Scoring]
    B --> C[Classical Machine Learning]
    C --> D[Base Qwen]
    D --> E[Fine-Tuned Qwen]
    E --> F[Retrieval-Augmented Generation]
    F --> G[Streamlit UI]
    G --> H[InvestIQ]
```

The project demonstrates how different machine-learning and NLP techniques can be combined into one practical application.

The main focus of the project is not to replace professional investment analysis, but to demonstrate the development of an end-to-end machine-learning application that combines structured data, classical ML, fine-tuned language models, document retrieval, and an interactive user interface.

---

## 25. Conclusion

InvestIQ brings together structured financial data, classical machine learning, fine-tuned language modelling, and Retrieval-Augmented Generation in an interactive Streamlit application.

The project demonstrates the complete workflow from data preparation and machine-learning development to model integration, document retrieval, and user-interface development.

The final system provides a practical demonstration of how different machine-learning techniques can work together to support financial-data exploration and AI-assisted research.

