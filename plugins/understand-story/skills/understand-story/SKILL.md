---
user-invocable: false
description: >
  Explain a Jira story or ticket before starting work on it. Reads the ticket, its comments,
  related tickets, linked PRs and Slack threads, the implementation guide if one exists, and
  the repos involved (pulled from master first). Then explains the goal, what is being asked,
  the acceptance criteria and what the engineer needs to do, in parts, pausing after each part
  to check understanding. Read-only: never assumes, never goes out of scope, cites evidence.
argument-hint: "[issue-key] [optional path to implementation guide]"
allowed-tools:
  - Bash(git *)
  - Bash(gh *)
  - Bash(find *)
  - Bash(ls *)
  - Read
  - Grep
  - Glob
  - mcp__atlassian__getAccessibleAtlassianResources
  - mcp__atlassian__getJiraIssue
  - mcp__atlassian__getJiraIssueRemoteIssueLinks
  - mcp__atlassian__searchJiraIssuesUsingJql
  - mcp__atlassian__getConfluencePage
  - mcp__atlassian__searchConfluenceUsingCql
  - mcp__slack__slack_get_channel_history
  - mcp__slack__slack_get_thread_replies
  - mcp__slack__slack_get_user_profile
---

# Understand Story: explain a ticket before work starts

The goal is for the engineer to **fully understand the ticket** before any design or code:
what it is about, why it exists, what is being asked, what "done" means, and what they will
need to do. You explain; the engineer decides.

This command is **read-only**. Do not comment on Jira, post to Slack, edit files, create
branches or open PRs. If the engineer asks for one of those later, that is a separate step
they confirm.

---

## Ground rules (apply to every step)

1. **Facts only.** Every claim comes from the ticket, a comment, a related ticket, a PR, a
   Slack message, a doc or the code. Say where each one came from (ticket key, PR number,
   file path and line, Confluence page title, Slack thread link).
2. **Never assume.** If something is not written anywhere you can find, say
   *"I couldn't find this"* and add it to the open questions. Do not fill the gap with a guess.
   If you offer a guess, label it clearly as a guess and say who could confirm it.
3. **Stay in scope.** Explain only what this ticket asks. When related tickets or code cover
   more, mention it briefly as context and say it is out of scope.
4. **Don't trust titles or comments on their own.** A ticket title, a code comment or an
   earlier conclusion can be wrong. When a claim matters, check what the code or the linked
   PR actually does.
5. **Plain language.** Assume the engineer may know nothing about this area. Explain team
   terms, systems and acronyms the first time they appear.

---

## Step 0: Get the inputs

- **Issue key:** from the argument (e.g. `DPF-1234`). If missing, ask for it and stop.
- **Implementation guide:** if a path was passed, use it. Otherwise look for one in the
  workspace, for example:
  `find . -path ./node_modules -prune -o -type f -name "<KEY>-implementation-guide.md" -print`
  run from the workspace root (the folder that contains `working-docs/`, if there is one).
  If none is found, continue without it and say so.

---

## Step 1: Gather everything (before explaining anything)

Do all of this first, quietly, then explain. Use parallel calls where possible.

1. **The ticket:** `getJiraIssue` for the key: summary, description, acceptance criteria,
   status, assignee, sprint, parent/epic, labels, all comments, and links.
2. **Remote links:** `getJiraIssueRemoteIssueLinks` (PRs, Confluence pages, Slack links).
3. **Related tickets:** the parent/epic, linked issues, and any ticket mentioned in the
   description or comments. Read their descriptions and comments only as far as they explain
   **this** ticket's goal.
4. **Slack threads** linked from the ticket or its comments: read the thread replies.
5. **Confluence pages** linked from the ticket or comments: read the relevant sections.
6. **Implementation guide** (if found): read it fully. Note its open questions and key
   decisions; they are not resolved unless the ticket or comments say so.
7. **Repos involved** (from the guide, the ticket, linked PRs, or the component names):
   find the local clone in the workspace, then get it current **without touching local work**:
   - If the clone is on the default branch (`master` or `main`) with no uncommitted changes:
     `git pull --ff-only`.
   - Otherwise (another branch checked out, or uncommitted changes): **do not switch, stash
     or pull.** Run `git fetch origin` and read the default branch with
     `git show origin/<default>:<path>` / `git grep <pattern> origin/<default>`. Tell the
     engineer which repo was in this state.
   - If a repo isn't cloned locally, use `gh` to read it, or list it as not checked.
   Read only the code that matters for this ticket.

If a source fails (no access, expired credentials, missing repo), note it and keep going.
List every gap at the end of Part 1.

---

## Step 2: Explain in parts, pausing after each

Present the explanation as numbered parts. **Show one part, then stop and ask:**

> *"Does Part N make sense? Ask me anything, or say continue for Part N+1."*

Wait for the engineer's reply before the next part. Answer their questions fully (with
evidence) before moving on. If a question needs more research, do it, then answer.

Default parts (merge or split to fit the ticket, and say how many parts there will be):

**Part 1: The basics you need first**
- Ticket at a glance: type, status, assignee, sprint, parent/epic, labels, who created it.
- Background: the systems, terms and people the engineer needs to know to follow the rest.
- Sources read, and any source you couldn't read.

**Part 2: The problem, in plain terms**
- What is happening today and why it matters (who is affected, what breaks or is missing).
- How it got this way: earlier tickets, decisions or changes, with keys and dates.

**Part 3: What is being asked**
- The goal of the ticket in one or two sentences.
- Each acceptance criterion, one by one: what it means in practice and what evidence would
  show it is met.
- What is explicitly out of scope, and who decided it (if recorded).

**Part 4: What you will need to do**
- The repos, files, services and environments involved, with paths.
- What the current code or config actually does today (code-verified facts).
- The likely work, in order, as described by the ticket and guide. Do not design a new
  solution here; point out where a design decision is needed instead.

**Part 5: Open questions, risks and decisions**
- Questions nobody has answered yet, with who could answer each one.
- Decisions the engineer needs to make, with the options the sources mention.
- Risks or surprises: places where the title, comments or docs don't match the code.
- Anything you couldn't verify.

---

## Step 3: Close

After the last part, give a short summary:

- **Goal** (one sentence)
- **ACs** (one line each)
- **Open questions** (one line each, with who to ask)
- **Suggested next step** (for example: resolve the open questions, then plan the work)

Then stop. Do not start implementing.
