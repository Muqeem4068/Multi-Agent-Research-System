# Multi-Agent AI Research System

A Python-based multi-agent AI research system built with LangChain. It automates research through web searching, webpage content extraction, report generation, and critical review.

## Overview

The system uses multiple AI agents and tools to transform a research topic into a structured research report.

## Main Components

1. **Search Agent:** Searches the web for relevant information using the Tavily Search API.
2. **Reader Agent:** Extracts and processes webpage content using BeautifulSoup.
3. **Writer Chain:** Generates a structured research report using an OpenAI language model.
4. **Critic Chain:** Reviews the generated report and provides feedback.

## Technologies Used

- Python
- LangChain
- OpenAI GPT-4o-mini
- Tavily Search API
- BeautifulSoup
- Requests
- Streamlit

## Project Structure

```text
Multi-Agent-Research-System/
├── agents.py
├── app.py
├── pipeline.py
├── tools.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Muqeem4068/Multi-Agent-Research-System.git
cd Multi-Agent-Research-System
```

Create and activate a virtual environment:

```bash
py -3.11 -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install streamlit
```

## API Configuration

Create a `.env` file in the project root directory and add your API keys:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Never upload your `.env` file or expose your API keys publicly.

## Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

Alternatively, run the command-line pipeline:

```bash
python pipeline.py
```

## Research Workflow

Research Topic → Search Agent → Reader Agent → Writer Chain → Critic Chain → Research Report

## Acknowledgements

This project is based on the original work by **Akarsh Vyas**.

Original Repository: https://github.com/AkarshVyas/Multi-agent-research-system

Tutorial: https://www.youtube.com/watch?v=P22qI2RnNjA

This repository is maintained as a learning and educational project, with attribution to the original source.
