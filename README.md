# AI Multi-Agent CRM Automation Platform

Production-style, stateful CRM automation system built with LangGraph, LangChain, FastAPI, Streamlit, SMTP/IMAP, and Google Calendar API.  
The platform orchestrates multiple specialized agents to automate lead qualification, outreach, response handling, meeting scheduling, and post-call analytics.

---

## Overview

This project demonstrates an end-to-end customer acquisition workflow managed by a supervisor agent.  
It is designed as a practical reference implementation for multi-agent orchestration with human-in-the-loop approvals.

## Architecture (Mermaid)

High-level data flow: **Lead → Supervisor → specialized agents → LLM/tools → CRM & channels**.

```mermaid
flowchart TB
    subgraph Sources["Input"]
        LD[("Leads / synthetic data")]
    end
    subgraph Sup["Supervisor (LangGraph)"]
        SV[Supervisor orchestration & state]
    end
    subgraph Agents["Specialized agents"]
        A1[Lead discovery & scoring]
        A2[Interaction + LLM drafts]
        A3[Scheduler & calendar]
        A4[Call analytics]
    end
    subgraph External["Integrations"]
        LLM[(LLM API)]
        SMTP[SMTP / IMAP email]
        CAL[Google Calendar]
        OUT[Pipeline outputs / summary.txt]
    end
    LD --> SV
    SV --> A1
    SV --> A2
    SV --> A3
    SV --> A4
    A2 --> LLM
    A2 --> SMTP
    A3 --> CAL
    A1 --> OUT
    A4 --> OUT
```

![Platform Dashboard Screenshot](docs/assets/platform-dashboard-overview.svg)

### Workflow

1. **Lead Discovery Agent**
   - Scores synthetic B2B leads and prioritizes high-intent accounts.

2. **Interaction Agent**
   - Generates personalized outreach drafts.
   - Supports manual approval before send.
   - Sends emails via SMTP and monitors replies over IMAP.

3. **Scheduler Agent**
   - Parses availability from incoming responses.
   - Creates meeting events through Google Calendar API.

4. **Analytics Agent**
   - Processes call transcripts.
   - Produces summaries, key pain points, and next actions.
   - Persists outputs to `summary.txt`.

5. **Supervisor Agent**
   - Coordinates stateful, cross-agent execution.
   - Tracks progression and transitions between pipeline stages.

---

## Core Capabilities

| Capability | Description |
|---|---|
| Lead Prioritization | AI-assisted ranking of prospect intent |
| Outreach Automation | LLM-generated, editable email drafts |
| Reply Detection | Inbox polling and response capture via IMAP |
| Meeting Scheduling | Automated calendar event creation |
| Call Insight Extraction | Transcript analysis and action recommendations |
| Operational Visibility | Streamlit dashboard with pipeline status |

---

## Tech Stack

- Python
- LangGraph + LangChain
- Streamlit
- FastAPI
- SMTP / IMAP
- Google Calendar API
- OpenAI-compatible LLM provider

---

## Getting Started

### 1) Install dependencies

```bash
pip install -r requirements.txt
```

### 2) Configure environment variables

Create a `.env` file in the project root:

```env
SMTP_EMAIL=your-email@gmail.com
SMTP_PASS=your-app-password
IMAP_EMAIL=your-email@gmail.com
IMAP_PASS=your-app-password
OPENAI_API_KEY=your-api-key
```

### 3) Configure Google Calendar access

1. Enable Calendar API in Google Cloud.
2. Download OAuth client credentials as `credentials.json`.
3. Place `credentials.json` in the project root.
4. Run once and complete OAuth consent.
5. Confirm that `token.json` is generated.

---

## Run

### Streamlit interface

```bash
streamlit run streamlit_app.py
```

### Supervisor workflow (CLI)

```bash
python main.py
```

---

## Project Structure

- `main.py`: supervisor execution entry point
- `streamlit_app.py`: dashboard and approval interface
- `Agents/`: agent implementations and orchestration logic
- `tools.py`: tool integrations used by agents
- `synthetic_clients.json`: demo lead dataset
- `call_transcripts.json`: demo transcript input
- `summary.txt`: generated analytics output

---

## Notes

- Sample datasets are synthetic and safe for demonstration.
- Replace synthetic data sources with production connectors for real deployments.

- Fix the off-by-one error in the date range iterator

- Remove the deprecated wrapper and use the library API directly

- Clean up the commented-out code that was left from debugging

- Adjust timeout and retry settings based on production observations

- Refactor config loading into a separate module for better testability

- Implement request ID propagation for better tracing across services

- Add a comment explaining why we disable the linter on this line

- Handle timeout gracefully and return a clear error to the caller

- Handle missing optional field in the response without raising

- Adjust default timeout value to prevent premature connection drops

- Fix bug where the parser would hang on malformed input

- Update the example config with all available options and comments

- Bump minimum Python version to 3.10 and update type hints accordingly

- Bump the Docker base image to get the latest security patches

- Fix incorrect type hint that was causing mypy to fail in CI

- Simplify the config merge logic so overrides are predictable

- Adjust default timeout value to prevent premature connection drops

- Update the license file and add the new third-party notices

- Refactor the main entry point to make it easier to test

- Refactor config loading into a separate module for better testability

- Update the changelog with the fixes included in this release

- Simplify the auth flow by using a single token source

- Simplify the CLI by merging the two similar subcommands into one

- Implement proper backoff with jitter for the retry logic

- Clean up duplicate logic between the sync and async code paths

- Clean up the formatting and run the linter on the changed files

- Simplify the auth flow by using a single token source

- Update the API docs with the new query parameters and examples

- Improve the error recovery when the database connection is lost

- Adjust buffer size for the stream reader to reduce memory usage

- Add a note in the README about the breaking change in 2.0

- Fix the off-by-one error in the date range iterator

- Fix the test that was flaky due to reliance on system time

- Correct the docstring to match the actual behavior of the function

- Correct the timestamp format to use ISO 8601 for consistency

- Support loading config from multiple files with later overriding earlier

- Support optional config file path via env var for easier deployment

- Simplify the config merge logic so overrides are predictable

- Update dependencies and resolve compatibility warning from pytest

- Update README with installation steps and environment variable documentation

- Implement retry logic for the API client when the remote returns 5xx

- Simplify the main loop by extracting request handling into a dedicated function

- Improve the CLI help text so it's clear how to use each option

- Fix the test that was flaky due to reliance on system time

- Clean up the commented-out code that was left from debugging

- Fix incorrect type hint that was causing mypy to fail in CI

- Clean up unused imports and fix formatting to match the project style guide

- Support config reload without restart via SIGHUP or file watch

- Implement a small in-memory cache for the config to avoid re-reading

- Support both relative and absolute paths for the config file

- Add validation for the config schema before applying settings

- Implement fallback to default value when config key is missing

- Bump the Docker base image to get the latest security patches

- Add validation for the config schema before applying settings

- Improve performance by caching the result of the expensive lookup

- Support optional config file path via env var for easier deployment

- Update the license file and add the new third-party notices

- Refactor error handling to use a custom exception hierarchy

- Support passing secrets via a separate file for security

- Improve logging so we can trace requests through the pipeline in production

- Bump the tool version and update the pre-commit hook config

- Improve the CLI help text so it's clear how to use each option

- Handle the redirect response and follow it to get the final resource

- Adjust the queue size to prevent drops under burst traffic

- Remove deprecated CLI flag and update docs to use the new option

- Improve the startup time by lazy-loading the heavy modules

- Remove the temporary debug endpoint before the release

- Support environment-specific overrides via separate config files

- Improve the startup time by lazy-loading the heavy modules

- Bump the CI image to use the latest stable runner version

- Adjust default timeout value to prevent premature connection drops

- Update the example config with all available options and comments

- Handle connection reset by the peer without crashing the worker

- Refactor exports so the public API is clearer and easier to use

- Simplify the dependency injection so it's easier to mock in tests

- Add a unit test for the edge case when the list is empty

- Improve performance by caching the result of the expensive lookup

- Clean up the TODO comments that were already addressed

- Handle the case when the config file exists but is not readable

- Remove hardcoded credentials and move to env-based configuration

- Fix the off-by-one error in the date range iterator

- Clean up leftover code from the previous implementation

- Remove the temporary debug endpoint before the release
