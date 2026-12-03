# Context-Aware NLP Excuse & Scenario Generation Engine (NLP + SQL)

An interactive Natural Language Generation (NLG) and SQL Telemetry Analytics pipeline powered by **HuggingFace Transformers (`Qwen/Qwen2.5-1.5B-Instruct`), PyTorch, SQLite, and Pandas**.

## Key Features
- **1,000-Row Curated Dataset & ETL Pipeline:** Programmatically curates, cleans, and validates a structured 1,000-record multi-attribute scenario dataset (`excuse_dataset_1000.csv`) across Category (*Academic, Professional, Social*), Target Audience, Urgency Level, and Tone, indexing it into a relational SQL table (`dataset_table`).
- **SQL-Backed Dynamic Few-Shot Prompting:** Queries `dataset_table` via parameterized SQL `SELECT` statements at inference time to inject category-matched style reference examples into the LLM prompt.
- **Culturally & Contextually Grounded Generation:** Uses `AutoModelForCausalLM` and `AutoTokenizer` (`Qwen2.5-1.5B-Instruct`) with system-prompt salutation guardrails (`Respected Professor,`, `Good morning,`, `Mom,`, `Hey bro,`) to generate realistic, grammatically natural responses.
- **Automated SQL Telemetry & Analytics:** Logs every user prompt and generated response into a relational `user_history` SQL table and executes aggregated `GROUP BY` analytics queries to track request distributions across category and urgency segments.

## Tech Stack
- **NLP & Deep Learning:** Python, PyTorch, HuggingFace Transformers (`Qwen2.5-1.5B-Instruct`)
- **Data Engineering & Analytics:** SQL (SQLite3), Pandas, CSV ETL Pipelines
