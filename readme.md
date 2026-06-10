# LLM Temperature & Parameter Comparison Template

This repository provides a flexible Jupyter Notebook template to compare how different `temperature` settings impact the output style, tone, and structure of Large Language Models (LLMs).

## Overview
The notebook demonstrates how parameter tuning—specifically the **temperature** setting—alters model behavior. By using the same input across two different configurations, you can observe the shift from precise, factual summarization to more creative, expressive writing.

* **Low Temperature (0.2):** Optimized for precision, factual accuracy, and conciseness (ideal for data summarization).
* **High Temperature (0.8):** Optimized for creativity, variety, and engaging tone (ideal for content generation and marketing).

## How It Works
The pipeline consists of two distinct stages:
1.  **Summarization Chain (`temperature=0.2`):** Processes raw input into a structured, fact-heavy summary.
2.  **Creative Chain (`temperature=0.8`):** Takes the summary and transforms it into an "eye-candy" blog post designed for high engagement.

## Requirements
* `python-dotenv`
* `langchain`
* `langchain-google-genai`
* A valid Google Gemini API key.

## Usage
1.  Set up your `.env` file with your `api_key`.
2.  Run the first cell to initialize the models.
3.  Input any text you wish to analyze.
4.  The notebook will automatically output the factual summary followed by the creative transformation.

---
*Note: The content currently in the notebook serves as an example demonstrating the tool's capabilities. You can replace the input text with any topic to test how your models perform across different temperature settings.*