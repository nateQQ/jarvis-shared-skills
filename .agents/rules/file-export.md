---
description: Rules for exporting files
---

# File Export Rules

Whenever an agent generates, creates, or exports a new markdown file or document for the user, it MUST include the following metadata block at the top of the file (directly under the H1 title):

```markdown
> **Created:** [Current Date/Time]
> **Last Updated:** [Current Date/Time]
```

When an agent updates an existing file, it MUST update the `Last Updated:` timestamp to reflect the current time.
