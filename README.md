# jira2todoist

Polls Jira for open issues assigned to or watched by you and creates Todoist
tasks in the `#Work` project. Skips issues already tracked, and optionally
prompts to complete Todoist tasks once the linked Jira issue is resolved.

This project is largely AI generated.  

## Requirements

- Python 3.10+
- A Jira Cloud instance (API token auth)
- A Todoist account with an API token

## Setup

### 1. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Create a Jira API token

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click **Create API token**, label it `jira2todoist`
3. Copy the token (shown only once)

### 3. Get your Todoist API token

1. Open Todoist → Settings → Integrations → Developer
2. Copy the **API token**

### 4. Find your `#Work` project name

You can use either the project **name** (e.g. `Work`) or its numeric **id**.
To see your projects:

```bash
td project list
```

The script accepts either form in `TODOIST_WORK_PROJECT`.

### 5. Configure environment variables

Add these to your shell profile (`~/.zshrc`, `~/.bashrc`) or a `.env` file
loaded before running the script:

```bash
# Jira
export JIRA_EMAIL="you@example.com"
export JIRA_API_TOKEN="your-jira-api-token"
export JIRA_DOMAIN="your-company.atlassian.net"   # no https://, no trailing slash

# Todoist
export TODOIST_API_TOKEN="your-todoist-api-token"
export TODOIST_WORK_PROJECT="Work"               # project name or numeric id
export TODOIST_WORK_SECTION=""                    # optional: section name or id

# Optional
export JIRA_PROJECTS="ABUSE,OTHER"                # comma-separated; empty = all projects
```

## Usage

```bash
# Default: create missing tasks (silent, safe for cron)
python jira_sync.py

# Preview what would happen without making changes
python jira_sync.py --dry-run

# Re-check tracked Jira issues and prompt to complete resolved ones
python jira_sync.py --check-closed

# Debug logging
python jira_sync.py --verbose
```

### What it does

1. Queries Jira for issues where you are the assignee **or** a watcher, that
   are unresolved and not in a `Done` status category:
   ```
   (assignee = currentUser() OR watcher = currentUser())
   AND resolution = EMPTY
   AND statusCategory != Done
   ORDER BY updated DESC
   ```
2. Filters by `JIRA_PROJECTS` if set.
3. Fetches existing tasks in the `#Work` project (or the configured section).
4. For each Jira issue whose key is not already tracked, creates a Todoist task:
   - **Title:** `[ABUSE-12345] Short summary`
   - **Description:** markdown link to the issue, a stable
     `<!-- jira-key: KEY -->` marker, and status/type/priority metadata
   - **Priority:** `p2` for Jira `Highest`/`High`, `p3` otherwise
   - **Due date:** copied from Jira when present
5. With `--check-closed`, re-checks each tracked Jira issue and prompts to
   complete the Todoist task if the issue is now resolved/Done.

### Project / section resolution

`TODOIST_WORK_PROJECT` and `TODOIST_WORK_SECTION` accept either a **name** or a
numeric **id**:

- If the value is all digits, it is treated as an id and used directly.
- Otherwise the script lists your projects (or the project's sections) via the
  Todoist API and matches by name (case-insensitive). A leading `#` in the
  name is ignored, so `Work` and `#Work` both work.
- An exact name match wins; a single substring match is accepted; multiple
  substring matches raise an ambiguity error (set the id instead).

The resolution happens once per run, right after Jira/Todoist auth.

### Duplicate detection

The script extracts Jira keys from existing Todoist tasks using two patterns:

- The `<!-- jira-key: KEY -->` marker in the description
- The `[KEY-123]` prefix in the task title

If either is present, the issue is considered already tracked and creation
is skipped. This means tasks created by other tools that follow the same
`[KEY-123]` title convention will also be detected.

## Scheduling

### macOS (launchd)

Copy `com.user.jira-sync.plist` to `~/Library/LaunchAgents/` and customize
the paths:

```bash
cp com.user.jira-sync.plist ~/Library/LaunchAgents/
# Edit the plist to update:
#   - /Users/YOU/Git/jira2todoist/jira_sync.py  (script path)
#   - /Users/YOU/Git/jira2todoist/.venv/bin/python  (python path)
#   - EnvironmentVariables section with your tokens
launchctl load ~/Library/LaunchAgents/com.user.jira-sync.plist
```

By default it runs every 30 minutes. To run on a different schedule, edit the
`StartInterval` value (in seconds).

### Linux/macOS (cron)

```cron
*/30 * * * * /Users/you/Git/jira2todoist/.venv/bin/python /Users/you/Git/jira2todoist/jira_sync.py >> /tmp/jira-sync.log 2>&1
```

Make sure your environment variables are available to the cron/launchd job
(export them in the plist, or source a profile file from the cron entry).

## Project layout

```
jira2todoist/
├── jira_sync.py          # CLI entry point
├── config.py             # Environment variable loading
├── jira_client.py        # Jira REST API v3 wrapper
├── todoist_client.py     # Todoist API v1 wrapper
├── requirements.txt      # Python dependencies
├── com.user.jira-sync.plist  # macOS launchd template
└── README.md
```

## Troubleshooting

- **`Jira authentication failed (401)`** — `JIRA_EMAIL` or `JIRA_API_TOKEN`
  is wrong. The email must be the Atlassian account the token was created
  under.
- **`Todoist authentication failed (401)`** — `TODOIST_API_TOKEN` is wrong or
  expired. Re-copy it from Todoist → Settings → Integrations → Developer.
- **No issues found** — your account may not be the assignee or watcher of
  any open issue. Try `--verbose` to see the Jira query and result count.
- **Duplicate tasks created** — another tool may be creating tasks without
  the `[KEY-123]` title or `<!-- jira-key: -->` marker. Run with `--dry-run`
  to inspect the keys the script extracts from existing tasks.

## Notes

- The script only ever creates tasks in the single configured project/section.
  It never moves, edits, or deletes existing tasks (only `--check-closed`
  closes tasks, and only after a `y` confirmation).
- `--check-closed` is interactive and should not be used from cron/launchd.
- The Todoist free tier does not support `deadlineDate`; the script uses
  `due_string` only, which is free-tier compatible.
