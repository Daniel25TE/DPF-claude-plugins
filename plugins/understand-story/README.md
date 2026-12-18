# understand-story

Explain a Jira story or ticket before you start working on it.

## What it does

Run `/understand-story DPF-1234` and Claude will:

1. Read the ticket, its comments, related tickets, linked PRs, Slack threads and Confluence pages
2. Find and read the implementation guide, if one exists in your workspace
3. Get the repos involved up to date with master (it never switches branches or touches uncommitted work)
4. Explain the story in parts: the basics, the problem, what is being asked (goal and ACs),
   what you will need to do, and the open questions
5. Pause after each part so you can ask questions before moving on

Every claim comes with its source. Anything Claude can't find is listed as an open question,
not guessed. It is read-only: no Jira comments, Slack posts, edits or branches.

## Usage

```
/understand-story DPF-1234
/understand-story DPF-1234 path/to/DPF-1234-implementation-guide.md
```

## Installation

```bash
claude plugin install understand-story@DPF-claude-plugins
```

## Requirements

- Atlassian MCP connected (Jira and Confluence read access)
- Slack MCP connected (optional, for linked Slack threads)
- `git` and `gh` available, with the relevant repos cloned in your workspace
