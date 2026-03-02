# Google ADK Example Agent

An example agent built with the [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/).

## Prerequisites

- Python 3.13+
- A Google Cloud project

## Setup

1. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## Deploy to Google Agent Engine:

```bash
adk deploy agent_engine --project="YOUR_PROJECT_ID_HERE" --region="us-central1" --display_name="adk-agent-example" my_agent
```
