# Task Create Skill

Decompose a plan file into manageable tasks in the database.

## Usage

```
/sc:task-create [plan-path]
```

## Description

This skill decomposes a plan file from `/projects/plans/` into individual tasks stored in the libsql database. It wraps the `binks tasks create` command to provide a user-friendly interface for task decomposition.

## Process

1. If no plan path provided, list available plans in `/projects/plans/`
2. Prompt user to select a plan file
3. Execute `binks tasks create --plan <path> --auto-assign`
4. Display created tasks with IDs, priorities, and titles
5. Suggest using `/sc:task-grab` to start working on tasks

## Example

```
/sc:task-create /projects/plans/binks-agent/feature-implementation.md
```

This will:
- Parse the plan file
- Extract tasks from markdown headers, checkboxes, or numbered lists
- Detect priorities ([P0], [P1], [P2] tags)
- Auto-assign tasks to appropriate agents
- Store tasks in database with pending status

## Output

```
Created 5 task(s):

ID           PRIORITY TITLE
────────────────────────────────────────────────────────────────────────
abc12345     P1       Setup database layer
def67890     P0       Implement plan parser
ghi24680     P1       Create CLI commands
...

Use /sc:task-grab to start working on these tasks.
```

## Related

- `/sc:task-grab` - Grab and execute next task
- `binks tasks list` - List all tasks
- `binks tasks show <id>` - Show task details
