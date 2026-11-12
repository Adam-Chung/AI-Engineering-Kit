---
name: write-git-commit-message
description: "Write/review an English commit message from actual Git diffs. Use for commit-message requests or a commit already authorized by the user/workspace rules."
---

# Write Git Commit Messages

1. Confirm repository root/status. Read the cached diff when staged; for suggestions only, read the relevant working diff without staging. Check the last 10 subjects for style.
2. Base the message on the actual diff and apply shared sensitive-data checks. Recommend separate commits for unrelated concerns.
3. Without an established format, use type(optional-scope): imperative English summary. Choose feat/fix/refactor/perf/test/docs/build/ci/chore/revert accurately; add scope only for durable meaning.
4. Keep the subject concise, ideally within 72 characters, with no trailing period. Describe the result, not editing activity. Do not invent behavior, test results or compatibility guarantees.
5. Add a body only when rationale/impact needs explanation. Mark genuine breaking changes with ! and a BREAKING CHANGE footer. Preserve verified issue/co-author trailers; invent none.
6. Return one recommended message in a code block, with at most two alternatives for genuinely different emphasis. Do not stage, commit, amend or push without authorization from the user or applicable standing workspace rules.
