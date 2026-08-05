# Automate PR Reviews with AI Using GitHub Actions

Code reviews are a bottleneck. Senior engineers spend hours reviewing PRs, and half the feedback is stuff a machine could catch — missing error handling, inconsistent naming, security anti-patterns, missing tests.

What if every PR got an instant AI review before a human even looked at it?

In this post, I'll show you how to set up an AI-powered PR reviewer using GitHub Actions that runs on every pull request, leaves inline comments, and catches issues your linter can't.

---

## Why AI PR Reviews?

Traditional static analysis (ESLint, SonarQube) catches syntax issues. But AI can catch:

- **Logic errors** — "This condition will never be true"
- **Security issues** — "This input isn't sanitized before SQL query"
- **Design feedback** — "This function does 3 things, consider splitting"
- **Missing edge cases** — "What happens when the list is empty?"
- **Documentation gaps** — "This public API has no JSDoc"

It's not replacing human reviewers. It's giving them a head start.

---

## Architecture

```
Developer pushes PR
        │
        ▼
┌──────────────────────┐
│   GitHub Actions      │
│   Trigger: PR opened  │
│   or synchronized     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Fetch PR diff via    │
│  GitHub API           │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Send diff + context  │
│  to AI (Claude API)   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse AI response    │
│  Post inline comments │
│  on PR via GitHub API │
└──────────────────────┘
```

---

## Implementation

### Step 1: Create the GitHub Action Workflow

```yaml
# .github/workflows/ai-pr-review.yml
name: AI PR Review

on:
  pull_request:
    types: [opened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install anthropic PyGithub

      - name: Run AI Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
          REPO_NAME: ${{ github.repository }}
        run: python .github/scripts/ai_review.py
```

### Step 2: The Review Script

```python
# .github/scripts/ai_review.py
import os
import json
import anthropic
from github import Github

def get_pr_diff():
    """Fetch the PR diff using PyGithub."""
    gh = Github(os.environ["GITHUB_TOKEN"])
    repo = gh.get_repo(os.environ["REPO_NAME"])
    pr = repo.get_pull(int(os.environ["PR_NUMBER"]))

    files_changed = []
    for file in pr.get_files():
        if file.patch and file.filename.endswith(('.py', '.java', '.ts', '.js', '.go')):
            files_changed.append({
                "filename": file.filename,
                "patch": file.patch,
                "status": file.status
            })

    return pr, files_changed


def review_with_ai(files_changed):
    """Send the diff to Claude for review."""
    client = anthropic.Anthropic()

    diff_text = "\n\n".join([
        f"### {f['filename']} ({f['status']})\n```\n{f['patch']}\n```"
        for f in files_changed
    ])

    prompt = f"""You are a senior software engineer reviewing a pull request.
Review the following code changes and provide feedback.

For each issue found, respond in this JSON format:
{{
  "reviews": [
    {{
      "file": "path/to/file.py",
      "line": 42,
      "severity": "critical|warning|suggestion",
      "comment": "Your review comment here"
    }}
  ],
  "summary": "Brief overall assessment"
}}

Focus on:
1. Bugs and logic errors
2. Security vulnerabilities
3. Performance issues
4. Missing error handling
5. Code clarity (only if significantly confusing)

Do NOT comment on:
- Style preferences (formatting, naming conventions) unless truly confusing
- Minor refactoring that doesn't affect correctness

Here are the changes:

{diff_text}"""

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=4096,
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.content[0].text)


def post_review_comments(pr, review_result):
    """Post inline comments on the PR."""
    # Post summary as a regular comment
    summary = review_result.get("summary", "Review complete.")
    severity_icons = {"critical": "🔴", "warning": "🟡", "suggestion": "💡"}

    body = f"## AI Review Summary\n\n{summary}\n\n"
    body += f"Found **{len(review_result.get('reviews', []))}** issues.\n\n"

    for review in review_result.get("reviews", []):
        icon = severity_icons.get(review["severity"], "💡")
        body += f"- {icon} **{review['file']}:{review['line']}** — {review['comment']}\n"

    pr.create_issue_comment(body)

    # Post inline comments on specific lines
    commit = pr.get_commits().reversed[0]
    for review in review_result.get("reviews", []):
        if review["severity"] in ("critical", "warning"):
            try:
                pr.create_review_comment(
                    body=f"{'🔴' if review['severity'] == 'critical' else '🟡'} **{review['severity'].upper()}**: {review['comment']}",
                    commit=commit,
                    path=review["file"],
                    line=review["line"]
                )
            except Exception as e:
                print(f"Could not post inline comment: {e}")


def main():
    pr, files_changed = get_pr_diff()

    if not files_changed:
        pr.create_issue_comment("AI Review: No reviewable code changes found in this PR.")
        return

    # Skip if diff is too large (token limits)
    total_patch_size = sum(len(f["patch"]) for f in files_changed)
    if total_patch_size > 50000:
        pr.create_issue_comment(
            "AI Review: PR diff is too large for automated review. "
            "Please request a human review."
        )
        return

    review_result = review_with_ai(files_changed)
    post_review_comments(pr, review_result)


if __name__ == "__main__":
    main()
```

### Step 3: Add Your API Key

In your repo: **Settings → Secrets and Variables → Actions → New repository secret**

- Name: `ANTHROPIC_API_KEY`
- Value: Your Claude API key

`GITHUB_TOKEN` is provided automatically by GitHub Actions.

---

## What It Looks Like in Practice

When someone opens a PR, within 30-60 seconds they see:

```
🤖 AI Review Summary

This PR adds a new user registration endpoint. Overall structure is clean
but there are 2 security concerns and 1 missing edge case.

Found 3 issues.

- 🔴 src/auth/register.py:45 — Password is stored without hashing. Use bcrypt.
- 🟡 src/auth/register.py:32 — Email input not validated. Could accept malformed data.
- 💡 src/auth/register.py:67 — Consider what happens if DB insert fails after email is sent.
```

Plus inline comments on the exact lines.

---

## Advanced: Configurable Review Rules

Add a `.ai-review.yml` in your repo root to customize behavior:

```yaml
# .ai-review.yml
review:
  # Only review these file types
  include_patterns:
    - "**/*.py"
    - "**/*.java"
    - "**/*.ts"

  # Never review these
  exclude_patterns:
    - "**/*.test.*"
    - "**/migrations/**"
    - "**/*.generated.*"

  # Focus areas
  focus:
    - security
    - error-handling
    - performance

  # Severity threshold for inline comments (skip suggestions)
  inline_comment_threshold: warning

  # Max files to review per PR
  max_files: 20
```

Update the script to read this config:

```python
import yaml

def load_config():
    config_path = ".ai-review.yml"
    if os.path.exists(config_path):
        with open(config_path) as f:
            return yaml.safe_load(f)
    return {}
```

---

## Cost Analysis

| PR Size | Tokens (approx) | Cost per review |
|---------|-----------------|-----------------|
| Small (< 100 lines) | ~2K input + ~1K output | ~$0.01 |
| Medium (100-500 lines) | ~8K input + ~2K output | ~$0.04 |
| Large (500-1000 lines) | ~20K input + ~4K output | ~$0.10 |

For a team doing 20 PRs/day: **~$1-2/day**. Compare that to the engineering hours saved.

---

## Tips from Production Use

1. **Don't block merges on AI review** — Use it as advisory, not a gate. False positives will frustrate the team.

2. **Tune the prompt over time** — Start broad, then narrow focus to what your team actually finds useful.

3. **Skip test files** — AI reviews of tests are rarely helpful and double your costs.

4. **Add context** — Include your team's coding standards or architecture docs in the prompt for more relevant feedback.

5. **Rate limit** — If a PR gets force-pushed 10 times, you don't want 10 reviews. Add a cooldown or only review on the latest push.

6. **Track usefulness** — Add a 👍/👎 reaction mechanism. If developers consistently downvote AI comments, adjust the prompt.

---

## Alternatives to Building Your Own

| Tool | Approach | Pricing |
|------|----------|---------|
| **Build your own (this post)** | Full control, any model | API costs only |
| **CodeRabbit** | SaaS, GitHub App | Free tier + paid |
| **Sourcery** | Python-focused | Free for open source |
| **Amazon CodeGuru** | AWS-native | Per lines reviewed |

Building your own gives you full control over the prompt, model choice, and review logic. The SaaS tools are easier to set up but less customizable.

---

## TL;DR

> Set up a GitHub Action that sends PR diffs to Claude, gets structured feedback, and posts inline comments. Takes 30 minutes to set up, saves hours per week, and catches bugs before humans review.

The code above is production-ready. Clone it, add your API key, and push. Your next PR gets an AI review.

---

*Follow for more practical AI engineering workflows.*
