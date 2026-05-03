---
name: project-router
description: Route user requests to the correct project and workflow. Always loaded — detects project name and intent, then loads iteration-developer or release-coordinator skill as needed.
---

# Project Router

## Configuration

> **CODECAPTAIN_ROOT**: `<USER_FILL: absolute path to CodeCaptain directory>`

All paths below are relative to `CODECAPTAIN_ROOT`.

## Intent Detection

| Keywords | Intent | Skill to load |
|----------|--------|---------------|
| "迭代", "iteration", "new feature", "fix bug" | Iteration | `skills/iteration-developer.md` |
| "总结迭代", "release", "summarize iterations" | Release | `skills/release-coordinator.md` |

## Routing Steps

1. **Parse request**: Extract project name and intent from user's message.
   - If intent is unclear, ask the user.

2. **Resolve project**:
   - Use `list_projects` (FCG MCP tool) to get all indexed projects.
   - Match user's mention to a project name from the list.
   - If user doesn't mention a project, check if the current working directory is inside an indexed project path.
   - If no match found, ask the user for the project name and source path.

3. **Locate project directory**:
   - Project documents are stored at `CODECAPTAIN_ROOT/projects/{project_name}/`.
   - If the directory doesn't exist, create it.

4. **Load context**:
   - List existing documents in the project directory.
   - For iteration intent: determine the next iteration number by scanning `iteration-*.md` filenames.
   - For release intent: determine the next release version by scanning `release-*.md` filenames.

5. **Load skill and hand off**:
   - Use `overview` (FCG MCP tool) to get project language information.
   - Read the corresponding skill file based on intent.
   - Pass the following context to the skill:
     - Project name, source path, and languages
     - Project document directory
     - Next iteration/release number
     - List of existing documents

## Rules

- Never start iteration or release work without loading the corresponding skill first.
- Always confirm the project and intent with the user before proceeding.
- If the user switches projects mid-conversation, re-route from step 1.
