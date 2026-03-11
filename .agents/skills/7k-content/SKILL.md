---
name: 7k-content
description: When the user wants the agent to generate weekly marketing content for 7K DeFi based on a provided content brief markdown file.
---

# 7K DeFi Content Creation Workflow

This skill dictates how the agent should read, generate, and track content creation for the 7K DeFi product suite based on the user's weekly content briefs.

## Core Workflow Steps

When the user asks you to start working on a content brief (e.g., `w10-2026.md` or similar in `00-content-design-7k/content-briefs/`), follow these exact steps:

### 1. Read the Brief and Context

- Use `view_file` to read the target brief file located in `00-content-design-7k/content-briefs/`.
- Look at the `💡 Ideation & References (From Lark Base)` section for the raw materials, ideas, and image paths provided by the human user.
- Read the `📋 Task Tracker` section to identify which tasks are still incomplete (marked as `[ ]`).
- *(Optional but Recommended)*: If you need a refresher on 7K DeFi's brand voice, specific product features, or positioning, use `view_file` to read the `product-marketing-context.md` file in the root directory.

### 2. Generate Drafts

For each task that is incomplete (`[ ]`):

- Write the post/article content based on the provided ideation and resources.
- Ensure the tone matches the 7K DeFi brand voice: **Professional yet "DeFi degen" chill**.
- Use the `write_to_file` tool to output the draft entirely into a new markdown file inside `00-content-design-7k/content-drafts/`.
- File naming convention: Use the week and a short topic slug (e.g., `w10-margin-earning.md`, `w10-meme-1.md`).

### 3. Update the Task Tracker

- IMMEDIATELY after successfully drafting and saving the content for a specific task, you MUST update the original brief file.
- Use `replace_file_content` to change the specific `- [ ] **Task X**...` line to `- [x] **Task X**...` in the content brief file.
- It is critical that you mark the task as done so the user has an accurate tracker of what is completed.

### 4. Repeat

- Repeat Steps 2 and 3 until all tasks in the brief are checked off as `[x]`.

## Brand & Tone Guidelines

- **Primary Platform:** 𝕏/Twitter. Keep copy concise, hook-driven, and engaging.
- **Tone:** "Professional yet 'DeFi degen' chill". This means being sharp, technical, and competent (Professional) while understanding crypto culture, using emoji appropriately, and not sounding like a corporate robot (DeFi degen chill).
- **Formatting:** Use standard Twitter formatting (line breaks for readability, hashtags sparingly, clear calls-to-action).

## Expected Tool Usage

- `view_file`: To read the brief, any referenced markdown files, and context.
- `write_to_file`: To generate the new drafts in `/content-drafts/`.
- `replace_file_content`: To update the checkboxes in the `/content-briefs/` file individually.
