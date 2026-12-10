# SAARTHI — Live Demo

**SAARTHI** (ServiceNow Analytics and AI Reasoning for Ticket Handling and Analysis) is a multi-agent AI assistant for ServiceNow ITSM. It routes natural-language questions to one of three specialized flows — conversational, analytical, and operational — each with its own planning, retrieval, and response-generation agents.

This repository contains a **self-contained demo build only**. It is not the full application.

## What this demo is

- A static, pre-recorded showcase of three real SAARTHI responses, originally produced by the live pipeline (LLM planner → ServiceNow retriever → LLM responder) and captured via Langfuse tracing.
- Fully self-contained: no ServiceNow connection, no LLM API calls, no credentials, no environment variables required.
- Safe to deploy publicly at zero ongoing cost, since it never makes an external network call.

## What this demo is *not*

- It does not connect to a live ServiceNow instance.
- It cannot answer arbitrary questions — only the three sample questions below (and close rewordings of them) return real answers. Anything else returns a short message explaining this is a limited demo.
- It is not the production backend, which includes live ServiceNow retrieval, LLM-based query planning, and multi-agent orchestration.

## Try it live

Ask (or click a sidebar suggestion for) one of these:

1. *"Hi, who are you? What can you help me with? Explain how you can assist me"*
2. *"Show me the number of incidents grouped by priority. Display the results as a bar chart and identify which priority has the highest incident volume."*
3. *"Perform a root cause analysis for incident INC0000601. Retrieve the incident details, investigate the symptoms and work notes, and provide the likely root cause, supporting evidence and recommended corrective actions."*

## Running locally

```bash
pip install -r requirements.txt
streamlit run streamlit_demo.py
```

## Stack

- [Streamlit](https://streamlit.io/) for the UI
- [Altair](https://altair-viz.github.io/) for charts
- [Pandas](https://pandas.pydata.org/) for the chart data frame

## License

All rights reserved. This code is provided for demonstration purposes only and may not be copied, modified, or redistributed without permission.
