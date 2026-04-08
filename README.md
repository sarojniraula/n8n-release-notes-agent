# AI-Powered Release Notes Generator (n8n)

## Overview
This project implements an AI-powered automation workflow that generates human-readable release notes by analyzing GitHub commits between the latest release tag and the current repository HEAD.  
The solution is built using **n8n** and follows an agent-based design suitable for production-style automation.

---

## Setup Instructions

### Requirements
- **n8n** (self-hosted)
- **Ollama** running locally
- A local LLM model (used: `llama3`)
- Internet access for GitHub API calls

### Optional Credentials
- **GitHub API token** (recommended to avoid rate limits)
  - Can be provided via HTTP Request node headers

### Credentials
- n8n credentials (such as the Ollama LLM connection and optional GitHub API token) are not included in the exported workflow JSON for security reasons.
- After importing the workflow, the required credentials must be configured manually in the n8n UI.
- When running n8n in Docker with Ollama on the host machine, the Ollama base URL should be set to http://host.docker.internal:11434

### Running the Workflow
1. Import the provided n8n workflow JSON file.
2. Start the workflow in test mode.
3. Trigger the webhook with a POST request containing:
```json
{
  "owner": "n8n-io",
  "repo": "n8n"
}
```
4. The workflow automatically determines the commit range by resolving the latest release tag and comparing it against the current repository HEAD.
5. The workflow responds with generated release notes.

---

## Architecture Explanation

The workflow is designed with clear separation of responsibilities:

- **Webhook Trigger**  
  Receives repository identifiers and exposes the workflow as an API.

- **Commit Range Resolution (HTTP Requests)**  
  Automatically determines the comparison range by fetching the latest release tag (with a fallback to the latest Git tag) and resolving the repository’s default branch HEAD.

- **Commit Comparison (GitHub Compare API)**  
  Fetches all commits between the derived release tag and the current HEAD.

- **Data Normalization (Edit Fields)**  
  Reduces the GitHub response to a clean, structured format suitable for LLM input.

- **AI Agent**  
  Analyzes commit messages, categorizes changes, detects PR references, and generates release notes.
  The agent focuses purely on reasoning and summarization.

- **Webhook Response**  
  Returns the generated release notes to the caller.

This architecture mirrors a production workflow where data retrieval, orchestration, and reasoning are clearly separated.

---

## Known Limitations

- The locally used model (`llama3` via Ollama) does **not support tool invocation**.
  - A GitHub Pull Request enrichment tool is included in the workflow but deactivated.
- Pull request and ticket enrichment is therefore limited to information present in commit messages.
- Large commit ranges are handled by capping the number of commits passed to the LLM to stay within context and runtime limits.
- The generated release notes are therefore based on a representative subset when the full range is large.

---

## Ideas for Future Improvements

- Use a tool-capable LLM to enable live pull request enrichment.
- Integrate Jira or Linear ticket lookups.
- Batch or summarize very large commit sets.
- Automatically publish release notes to GitHub Releases or communication channels.

---
