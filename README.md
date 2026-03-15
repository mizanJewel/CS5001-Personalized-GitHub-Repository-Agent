# GitHub Repository Agent 🤖

A personalized AI agent CLI that reviews code, drafts GitHub Issues/PRs, and improves existing ones — powered by **Ollama** local/cloud LLMs with **zero external python3 dependencies**.

---

## Architecture: Multi-Agent Patterns

```
┌─────────────────────────────────────────────────────────────┐
│                    agent.py (CLI Router)                    │
└──────────┬────────────────────────────────────┬────────────┘
           │                                    │
    ┌──────▼──────┐                    ┌────────▼────────┐
    │  Reviewer   │ ← analyzes diffs   │    Planner      │ ← decides action
    │  Agent      │   & critiques      │    Agent        │   & scopes drafts
    └──────┬──────┘                    └────────┬────────┘
           │                                    │
    ┌──────▼──────┐                    ┌────────▼────────┐
    │   Writer    │ ← drafts Issues    │  Gatekeeper     │ ← reflects + enforces
    │   Agent     │   & PRs            │  Agent          │   human approval
    └─────────────┘                    └─────────────────┘
           │                                    │
    ┌──────▼──────────────────────────────────▼────────┐
    │              Real Tools (Tool Use Pattern)       │
    │   GitTools: git diff, git log, file reads        │
    │   GitHubTools: Issues API, PRs API               │
    │   OllamaClient: LLM calls (llama3.2, etc.)       │
    └──────────────────────────────────────────────────┘
```

### Required Patterns
| Pattern       | Implementation                                                    |
|---------------|-------------------------------------------------------------------|
| **Planning**  | `PlannerAgent.plan_draft()` — structured plan before every draft  |
| **Tool Use**  | `GitTools` (git diff, file reads), `GitHubTools` (real API calls) |
| **Reflection**| `GatekeeperAgent.reflect()` — produces a reflection artifact      |
| **Multi-Agent**| 4 distinct agents: Reviewer, Planner, Writer, Gatekeeper         |

---

## Setup

### 1. Install Ollama
```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows: download from https://ollama.com
```

### 2. Pull the model (requires sign-in — it's a cloud model)
```bash
# Sign in to ollama.com (free account required)
ollama signin

# Pull gpt-oss:120b-cloud
# This is a cloud model — runs on ollama.com's servers, no local GPU needed
ollama pull gpt-oss:120b-cloud
```

> **What is `gpt-oss:120b-cloud`?**
> It's OpenAI's open-weight 120B parameter model served via Ollama's cloud inference.
> The `-cloud` tag means inference happens on ollama.com — you need to be signed in but need no local GPU.
> The model uses MXFP4 quantization and supports tool use, structured outputs, and chain-of-thought reasoning.

### 3. Start Ollama server
```bash
ollama serve
# Runs at http://localhost:11434 by default
```

### 4. Clone / place agent in your repo
```bash
# Copy the github-agent/ folder into (or next to) your project
cd your-project/
```

### 5. Configure environment variables
```bash
# Required for real GitHub integration (optional for demo mode)
export GITHUB_TOKEN="ghp_your_token_here"
export GITHUB_REPO="owner/repo-name"         # e.g. "alice/my-app"

# Optional overrides
export OLLAMA_HOST="http://localhost:11434"   # default
export OLLAMA_MODEL="llama3.2"               # default
export GITHUB_BASE_BRANCH="main"             # default
```

> **Demo Mode**: Without `GITHUB_TOKEN` and `GITHUB_REPO`, the agent runs fully but simulates GitHub API calls. All analysis, drafting, and reflection work normally.

---

## Usage

All commands are run from your git repository root:

```bash
cd path/to/github-agent/
```

---

### Task 1: Review Changes

```bash
# Review changes vs main branch
python3 agent.py review --base main

# Review specific commit range
python3 agent.py review --range HEAD~3..HEAD

# Review last 5 commits
python3 agent.py review --range HEAD~5..HEAD
```

**Example output:**
```
============================================================
🤖 GitHub Repository Agent - Review Mode
============================================================

[Tool] Fetching git diff...
[Tool] Diff retrieved (2847 chars, Changes vs base: main)
[Tool] Changed files: src/auth.py, tests/test_auth.py
[Reviewer] Analyzing code changes...
[Reviewer] Code changes detected in auth module

============================================================
📋 REVIEW ANALYSIS
============================================================
Category     : feature
Risk Level   : high
Issues Found : 3
  • Missing input validation in login endpoint
  • No unit tests added for new auth logic
  • Error messages may leak sensitive information

🎯 PLANNER DECISION: create_issue
   Justification: High risk changes detected: Missing input validation; No tests

✅ Review complete. Use 'agent draft' to create an Issue or PR.
```

---

### Task 2: Draft and Create Issue or PR

**From a review (run `review` first):**
```bash
python3 agent.py draft issue
python3 agent.py draft pr
```

**From explicit instruction:**
```bash
python3 agent.py draft issue --instruction "Add rate limiting to login endpoint"
python3 agent.py draft pr --instruction "Refactor duplicated pricing logic into PricingService"
```

**Example output:**
```
[Planner] Scope validated.
[Writer] Draft ISSUE created.
[Gatekeeper] Running reflection check...

============================================================
📝 DRAFT ISSUE
============================================================
Title  : Missing input validation in login API endpoint

Problem:
The login API endpoint does not validate user input before processing...

Evidence:
The diff shows no input sanitization logic in auth.py line 47-63...

Acceptance Criteria:
- [ ] Input validation added for all required fields
- [ ] Empty/null inputs return 400 Bad Request
- [ ] Unit tests cover all validation cases

Risk Level: high

============================================================
🔍 REFLECTION REPORT
============================================================
Verdict : PASS
  ✅ has_title: Missing input validation in login API endpoint
  ✅ has_problem: Problem description present
  ✅ has_evidence: Evidence provided
  ✅ has_acceptance_criteria: Criteria present
  ✅ has_risk: Risk: high

[Gatekeeper] Reflection verdict: PASS.

💡 Run 'agent approve --yes' to create or '--no' to reject.
```

---

### Approve or Reject

```bash
# Approve — creates the Issue/PR on GitHub
python3 agent.py approve --yes

# Reject — aborts safely, nothing is created
python3 agent.py approve --no
```

**If YES:**
```
[Gatekeeper] Creating ISSUE on GitHub...
[Tool] GitHub API call successful.

✅ ISSUE created!
   URL  : https://github.com/owner/repo/issues/42
   Number: #42
```

**If NO:**
```
[Gatekeeper] Draft rejected. No changes made.

🚫 Aborted safely. Nothing was created on GitHub.
```

---

### Task 3: Improve Existing Issue or PR

```bash
python3 agent.py improve issue --number 42
python3 agent.py improve pr --number 17
```

**Example output:**
```
============================================================
🤖 GitHub Repository Agent - Improve ISSUE #42
============================================================

[Tool] Fetching issue #42 from GitHub...
[Tool] Fetched: 'login doesnt work'
[Reviewer] Critiquing issue...
[Reviewer] Found 5 issues.

============================================================
🔎 CRITIQUE OF ISSUE #42
============================================================
Title  : login doesnt work

Critique:
  ⚠️  Title is vague and doesn't describe the specific problem
  ⚠️  No acceptance criteria defined
  ⚠️  Missing reproduction steps or evidence
  ⚠️  No risk level specified
  ⚠️  Expected vs actual behavior not compared

[Writer] Drafting improved version...
[Writer] Proposed improved structured version.

============================================================
✨ PROPOSED IMPROVED ISSUE
============================================================
Title  : Login endpoint returns 500 when email field is empty

Problem:
Submitting the login form with an empty email field causes an unhandled
server error (HTTP 500) instead of a validation error (HTTP 400)...

Acceptance Criteria:
- [ ] Empty email returns 400 with descriptive error message
- [ ] Empty password returns 400 with descriptive error message  
- [ ] Unit tests cover both cases

Risk Level: high

🔍 REFLECTION REPORT
Verdict: PASS
  ✅ has_title: Login endpoint returns 500 when...
  ✅ has_problem: Problem description present
  ...

[Gatekeeper] Reflection verdict: PASS.

💡 This is a suggestion only. To apply, use the GitHub web UI or API.
```

---

## Project Structure

```
github-agent/
├── agent.py                  # CLI entry point & command routing
├── requirements.txt          # No pip installs needed (stdlib only)
├── README.md
│
├── agents/
│   ├── reviewer.py           # Reviewer Agent: analyzes diffs & critiques
│   ├── planner.py            # Planner Agent: decides action & plans drafts
│   ├── writer.py             # Writer Agent: writes & improves Issues/PRs
│   └── gatekeeper.py         # Gatekeeper Agent: reflects & enforces approval
│
├── tools/
│   ├── git_tools.py          # Real git subprocess calls
│   └── github_tools.py       # Real GitHub REST API calls
│
└── utils/
    ├── ollama_client.py      # Ollama LLM client with fallback
    ├── state.py              # JSON state persistence between commands
    └── display.py            # Colored terminal output
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `Connection refused` on Ollama | Run `ollama serve` in another terminal |
| `401 / auth error` on gpt-oss:120b-cloud | Run `ollama signin` then retry |
| Model not found | Run `ollama pull gpt-oss:120b-cloud` after signing in |
| GitHub 401 error | Check `GITHUB_TOKEN` is valid and has `repo` scope |
| GitHub 422 error on PR | Ensure head branch exists and differs from base |
| No diff found | Make sure you have uncommitted changes or commits ahead of base |
| JSON parse errors | Normal — agent uses fallback structured responses |

---

## Changing the Model

```bash
# Default (cloud inference, no GPU needed, requires ollama signin)
export OLLAMA_MODEL="gpt-oss:120b-cloud"

# Local alternative (65GB download, requires 80GB GPU like H100)
export OLLAMA_MODEL="gpt-oss:120b"

# Smaller / faster cloud model
export OLLAMA_MODEL="gpt-oss:20b-cloud"

# Use a different Ollama host
export OLLAMA_HOST="https://your-ollama-server"
```


## demo example for running 

```
# Download/copy the github-agent/ folder, then:
bash setup.sh
```

```
export GITHUB_TOKEN=ghp_your_token_here
export GITHUB_REPO=mizanJewel/CS5001-Prompting-With-RAG
```

```
# Clone repo & run the full demo
bash run_demo.sh
```

```
# run commands individually inside repo
cd CS5001-Prompting-With-RAG

# Task 1 — Review
python ../agent.py review --base main
python ../agent.py review --range HEAD~3..HEAD

# Task 2 — Draft Issue
python ../agent.py draft issue --instruction "Add input validation to RAG retriever"
python ../agent.py draft pr    --instruction "Refactor duplicated build_prompt logic"
python ../agent.py approve --yes   # creates on GitHub ✅
python ../agent.py approve --no    # aborts safely 🚫

# Task 3 — Improve existing
python ../agent.py improve issue --number 1
python ../agent.py improve pr    --number 1
```# CS5001-Personalized-GitHub-Repository-Agent
