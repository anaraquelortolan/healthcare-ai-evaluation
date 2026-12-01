# Healthcare AI Evaluation

**Evaluating the accuracy, quality, performance, and cost of AI assistants for healthcare data analytics.**

## Overview

Healthcare AI Evaluation is a portfolio project focused on building a framework to evaluate Large Language Models (LLMs) in healthcare insurance data analytics.

The project explores how AI assistants can translate natural language questions into SQL queries, retrieve information from structured healthcare datasets, and generate reliable analytical answers.

Beyond generating answers, the framework evaluates answer quality and monitors model performance through observability metrics.

## Project Objectives

- Build an AI assistant for healthcare insurance data analytics.
- Translate natural language questions into SQL queries.
- Evaluate generated answers against a Golden Dataset.
- Assess answer quality using LLM-as-a-Judge.
- Monitor model usage, latency, and costs.
- Develop a reusable framework for comparing different LLM providers.

## Dataset

The project uses **synthetic healthcare insurance data** covering January–December 2025.

| Dataset | Records |
|---|---:|
| Companies | 50 |
| Beneficiaries | 5,000 |
| Utilization events | 100,000 |
| Claims | 80,000 |
| Premiums | 60,000 |
| **Total** | **245,050** |

All financial values are represented in Brazilian Reais (BRL).

No real patient or insurance member data is used.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data processing and development environment |
| PySpark | Data transformation |
| SQL | Analytical queries |
| Delta Lake | Data storage |
| Gemini | LLM-powered Text-to-SQL assistant |
| Langfuse | LLM observability and tracing |
| Python | Application and evaluation logic |

## Data Architecture

The project follows the Medallion Architecture:

- **Bronze:** Raw synthetic healthcare datasets.
- **Silver:** Cleaned and transformed datasets.
- **Gold:** Analytical tables and healthcare KPIs.

Gold tables include company, monthly, specialty, health plan, and age-group indicators.

## AI Assistant

The Healthcare AI Assistant uses a Text-to-SQL workflow:

1. Receives a natural language question.
2. Generates a SQL query based on the database schema and business rules.
3. Executes the query in Databricks.
4. Converts query results into a natural language answer.

The current implementation uses Gemini through a configurable Model Adapter.

## Evaluation Framework

A Golden Dataset with 10 analytical questions is used to assess the assistant.

Evaluation includes:

- SQL and answer correctness.
- Relevance.
- Faithfulness to retrieved data.
- Clarity.
- Formatting.

An LLM-as-a-Judge approach is used to assess answer quality.

### Initial Evaluation Results

In the initial evaluation run:

- 8 questions were successfully evaluated.
- All 8 evaluated answers were correct.
- 2 questions could not be evaluated due to API rate-limit errors.
- The evaluated answers received an average score of 5/5 across the five answer-quality dimensions.

These results represent an initial test, not a comprehensive model benchmark.

## Observability with Langfuse

Langfuse is integrated to monitor:

- Model and provider information.
- Input and output tokens.
- Token usage.
- Estimated model costs.
- SQL generation latency.
- Answer generation latency.
- End-to-end execution time.
- Execution errors and traces.

This allows the evaluation framework to monitor not only answer quality but also operational performance.

## Current Development Status

**Implemented**
- Synthetic healthcare dataset.
- Medallion data architecture.
- Gold analytical tables.
- Gemini Text-to-SQL assistant.
- Golden Dataset.
- LLM-as-a-Judge evaluation.
- Langfuse observability.
- Configurable Model Adapter interface.

**Planned**
- Additional LLM provider integrations (OpenAI and Anthropic Claude).
- Cross-model benchmarking.
- Expanded evaluation datasets.
- Comparative analysis of accuracy, latency, and cost.

## Project Structure

The repository structure and documentation will evolve as development progresses.

## Disclaimer

This is an independent portfolio project using synthetic data. It is intended for educational and technical demonstration purposes and does not provide medical advice or clinical decision-making.

## Author

Healthcare professional and data analyst exploring the intersection of healthcare analytics, data engineering, and artificial intelligence.

## Project Architecture
![Healthcare AI Evaluation Architecture](images/architecture.png)