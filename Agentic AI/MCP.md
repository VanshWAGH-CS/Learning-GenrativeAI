# 🧠 MCP (Model Context Protocol) — Revision Notes
### Claude Code Series

---

## 1. What is MCP?

**Full Form:** Model Context Protocol

> MCP is an **open standard created by Anthropic** that acts as a **universal connector** between Claude Code and external tools, services, and data sources.

- Introduced ~1.5 years ago by Anthropic
- Now adopted by all major AI players
- Standardizes how LLMs connect to external tools

---

## 2. Problem Before MCP

```
Before MCP:
┌──────────────┐    custom code    ┌──────────────┐
│   Your LLM   │ ←───────────────→ │ External Tool│
└──────────────┘  (non-standard,   └──────────────┘
                   breaks on API
                   changes)
```

| Issue | Description |
|-------|-------------|
| No standardization | Every integration needed custom code |
| Fragile | If the service changed their API, your code broke |
| Hard to maintain | Different code for every tool |

---

## 3. After MCP — How it Works

```
After MCP:
┌──────────────┐    MCP Protocol   ┌──────────────┐
│  Claude Code │ ←───────────────→ │  MCP Server  │ ←→ GitHub / DB / Figma / etc.
└──────────────┘  (standardized)   └──────────────┘
```

**Key benefit:** Add any tool to Claude Code by simply connecting its MCP server.

---

## 4. Default Tools in Claude Code (Without MCP)

| Tool | What it Does |
|------|-------------|
| `read` | Read files from the file system |
| `write` | Create new files / write content |
| `bash` | Execute command-line commands |

❌ **Without MCP, Claude Code CANNOT:**
- Read your GitHub repos, issues, PRs
- Access Google Drive documents
- Pull Jira tickets
- Read Slack messages

✅ **With MCP, Claude Code CAN do all of the above!**

---

## 5. MCP Commands in Claude Code

```bash
# Check which MCP servers are connected
/mcp

# Add an MCP server
claude mcp add <server-name> <command>

# Remove an MCP server
claude mcp remove <server-name>

# View tools available in a server
# Go to /mcp → select server → View Tools
```

---

## 6. Transport Mechanisms

| Type | Use Case |
|------|----------|
| `stdio` | Local setup (running on your machine) |
| `sse` (HTTP) | Remote/hosted setup |

> For local projects → use **stdio**

---

## 7. MCP Servers — Practical Demos

### 7.1 SQLite / Database MCP Server

**Purpose:** Talk to your database in plain English — no SQL needed!

**Setup Command:**
```bash
claude mcp add sqlite-server \
  npx -y @modelcontextprotocol/server-sqlite /path/to/your/database.db
```

**Example Queries you can ask Claude:**
```
List all the tables in the database
Show me the schema of the expenses table
Show total spending grouped by category
```

**Why it's powerful:**
- Works for SQLite, MySQL, PostgreSQL
- No need to write SQL queries manually
- Especially useful for large projects with 10–20+ tables

---

### 7.2 Figma MCP Server

**Purpose:** Convert Figma designs directly into code — automate the designer → developer workflow.

**Setup:**
```bash
# Install the Figma plugin for Claude Code
claude plugin install @anthropic/figma
```

Then in Claude Code:
```
/plugins → Installed → figma-plugin → Authenticate with Figma account
```

**Workflow:**
```
Designer creates design in Figma
        ↓
Right-click design → Copy Link
        ↓
Paste link in Claude Code prompt
        ↓
Claude reads the design via MCP
        ↓
Generates HTML/CSS/Jinja2 template automatically
```

**Example Prompt:**
```
Here is the Figma design: [FIGMA_URL]
Please do the following:
- Read the Figma design and convert it to a Jinja2 HTML template
- Add an Analytics menu item to the nav bar
- Create a Flask route in app.py that renders the coming soon page
- Protect this route so only logged-in users can access it
```

> 💡 The plugin is a **package** that contains: MCP server + Skills + Agents + Hooks

---

### 7.3 GitHub MCP Server

**Purpose:** Query and manage your GitHub repos directly from Claude Code.

**Setup Steps:**

1. Go to GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens
2. Generate a new token (name it e.g., `claude-code-PAT`)
3. Set permissions: repo read/write, PRs, Issues
4. Copy the token and run:

```bash
# Step 1: Set environment variable
export GITHUB_TOKEN=your_token_here

# Step 2: Add GitHub MCP server
claude mcp add github \
  --transport http \
  https://api.githubcopilot.com/mcp/
```

**Verify connection:**
```
/mcp  →  github: Connected ✅
```

**Example Queries:**
```
Which is my most starred repository?
Are there any issues on this repo? Summarize them for me.
Are there any open pull requests?
```

**Automating the Git workflow with one prompt:**
```
Commit all changes with an appropriate conventional commit message.
Push to the current feature branch.
Create a pull request into main with a proper title and description based on the spec.
Merge it using squash merge.
Switch to main, pull latest, and delete the feature branch locally.
```

> ⚠️ **Important:** Make sure your token has `pull_requests: write` permission, otherwise PR creation will fail.

---

## 8. Top 10 MCP Servers (Recommended)

| # | Server | Purpose |
|---|--------|---------|
| 1 | **SQLite / DB MCP** | Query any database in plain English |
| 2 | **Figma** | Convert designs to code automatically |
| 3 | **GitHub** | Manage repos, issues, PRs from Claude |
| 4 | **Context7** | Pulls live, up-to-date library docs into Claude's context |
| 5 | **Jira** | Read/act on project management tickets |
| 6 | **Notion** | Read specs and docs directly from Notion workspaces |
| 7 | **Slack** | Post PR links, read incident channels, collaborate |
| 8 | **AWS** | Deploy, monitor CloudWatch logs, manage infrastructure |
| 9 | **Docker** | Generate Dockerfiles, optimize image size |
| 10 | *(Your suggestion in comments!)* | — |

---

## 9. MCP Server Details (4–10)

### Context7
```
What it does: Pulls live, up-to-date documentation for ANY library/framework 
              directly into Claude's context while you code.

Why needed:   LLMs have a knowledge cutoff. If a new version of React/Django/etc. 
              came out after cutoff, Claude doesn't know the new docs.
              Context7 fixes this.
```

### Jira
```
Example prompts:
→ "Read ticket SPEND-42 and implement the feature"
→ "Find all open bug tickets in the Spendly project and fix the highest priority one"
```

### Notion
```
Example prompts:
→ "Read the product requirement doc for the Analytics module in Notion and implement the feature in my Flask app"
→ "Read the API design document in Notion and scaffold all endpoints in app.py"
```

### Slack
```
Example prompts:
→ "Push this fix to GitHub. Open a PR and post the PR link in #code-reviews with a summary of what was changed"
→ "Check the #incidents channel for the latest production error. Read the details, find the bug in the codebase and fix it"
```

### AWS
```
Example prompts:
→ "Deploy the latest build of Spendly to the EC2 instance and verify it's running"
→ "Check CloudWatch logs for the Spendly app from the last 2 hours and find what's causing the 500 errors"
```

### Docker
```
Example prompts:
→ "Read my Spendly Flask app and generate an optimized Dockerfile for it"
→ "My Docker image is 2GB. Analyze the Dockerfile and reduce the image size"
```

---

## 10. Key Best Practices

### ✅ DO:
- Keep your MCP server list **minimal**
- Only add servers you **actively use**
- Remove servers when not needed: `claude mcp remove <name>`
- Use `/mcp` → **View Tools** to explore what each server can do

### ❌ DON'T:
- Blindly add every MCP server you find
- Keep unused servers running

### Why?
```
Every connected MCP server loads its tool descriptions into Claude's context window
at the START of every session.

Too many servers → Unnecessary tokens → Degraded model performance
```

---

## 11. Full Development Workflow with MCP

```
1. Create feature spec        →  /create-spec <feature-name>
        ↓
2. Plan mode                  →  Read spec → Generate implementation plan
        ↓
3. Implement                  →  Claude writes the code
        ↓
4. Test                       →  /test-feature <feature-name>
                                  (2 sub-agents: test case generator + test runner)
        ↓
5. Code Review                →  /code-review-feature <feature-name>
                                  (2 sub-agents: security audit + code quality)
        ↓
6. Git + GitHub (via MCP)     →  One prompt handles:
                                  - git commit
                                  - git push
                                  - PR creation
                                  - squash merge
                                  - switch to main + pull
                                  - delete feature branch
```

---

## 12. Quick Reference Card

```
/mcp                          → List all MCP servers + status
/mcp → select server          → View tools, reconnect, details

claude mcp add <name> <cmd>   → Add new MCP server
claude mcp remove <name>      → Remove MCP server

Transport types:
  stdio  → local setup
  http   → remote/hosted setup
```

---

## 13. Summary

```
MCP = Universal plug for Claude Code

Claude Code (default) = read + write + bash
Claude Code + MCP     = read + write + bash + GitHub + DB + Figma + 
                        Jira + Notion + Slack + AWS + Docker + ...
```

> The more relevant MCP servers you connect (selectively!), the more context Claude has about your complete workflow — and the less you have to manually explain or copy-paste.

---

*Notes based on: Claude Code MCP Video — Nitesh's YouTube Channel*
