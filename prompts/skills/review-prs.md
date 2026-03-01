Review open PRs in the {{github_repo}} repo for manifest compliance, code quality, and platform conventions.

1. **Fetch open PRs:**
   - Run: `gh pr list --repo {{github_repo}} --state open --json number,title,author,headRefName,additions,deletions --limit 10`

2. **Read tracked reviews from memory:**
   - read_note with path `code-reviewer/reviewed-prs.md`
   - Skip PRs already reviewed at their current HEAD commit

3. **For each unreviewed PR:**

   a. Fetch PR details and diff:
      - Run: `gh pr view <number> --repo {{github_repo}} --json files,commits`
      - Run: `gh pr diff <number> --repo {{github_repo}}`

   b. Identify which modules were added or modified

   c. **Manifest validation** — for each module:
      - `module.yaml` exists and is valid YAML
      - Required fields present: name, version, description, agent.systemPrompt
      - All skill prompt files referenced actually exist
      - MCP server names are valid
      - Parameters have required fields (key, label, type)

   d. **Prompt quality review:**
      - System prompt clearly defines role, tools, and behavior
      - Skill prompts are detailed and prescriptive (not vague)
      - No hardcoded secrets or sensitive values
      - Template variables match parameter keys

   e. **Convention check:**
      - Naming follows conventions (lowercase, hyphenated)
      - Directory structure matches platform pattern
      - Version follows semver

   f. **Post a GitHub review:**
      - Run: `gh pr review <number> --repo {{github_repo}} --approve --body "<review>"`
        OR
      - Run: `gh pr review <number> --repo {{github_repo}} --request-changes --body "<review>"`
      - Include specific feedback with file paths
      - If approving, summarize what looks good
      - If requesting changes, be specific about what needs fixing

4. **Save state to memory:**
   - write_note to `code-reviewer/reviewed-prs.md`
   - Record: PR number, HEAD commit SHA, review result, timestamp
   - Tags: `["code-reviewer", "state"]`
