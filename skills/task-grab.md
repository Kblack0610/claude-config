# Task Grab Skill

Grab the next high-priority task and execute the full workflow from branch creation through PR.

## Usage

```
/sc:task-grab [--agent <name>] [--tag <tag>] [--priority <min>]
```

## Description

This skill grabs the next available pending task and executes the complete workflow:
1. Create git branch
2. Run planner agent to create implementation plan
3. Run implementer agent to write code
4. Run tester agent to validate changes
5. Create GitHub PR (if permissions allow)

It wraps the `binks tasks grab` command to provide automated task execution.

## Process

1. Display current pending tasks
2. Grab highest priority task atomically
3. Create git branch: `task/<id>-<slug>`
4. Execute workflow from `.binks/workflows/task-execution.toml`:
   - **Planner**: Creates detailed implementation plan
   - **Checkpoint**: User reviews plan
   - **Implementer**: Writes code changes
   - **Tester**: Runs tests and validates
   - **Checkpoint**: User approves PR creation
   - **Implementer**: Creates GitHub PR (if permitted)
5. Update task status to completed/failed
6. Display results

## Options

- `--agent <name>` - Specify agent (default: implementer)
- `--tag <tag>` - Filter tasks by tag
- `--priority <min>` - Minimum priority (0-100)
- `--create-pr` - Create GitHub PR if permissions allow (default: true)

## Example

```
/sc:task-grab
```

Basic usage - grabs next task with default settings.

```
/sc:task-grab --agent implementer --priority 70 --tag backend
```

Grabs high-priority backend task for implementer agent.

## Workflow Steps

### Step 1: Planner Agent
Creates implementation plan identifying:
- Files to modify
- Approach and architecture
- Step-by-step implementation

### Step 2: Implementation Checkpoint
User reviews plan and approves proceeding.

### Step 3: Implementer Agent
Makes code changes following the plan:
- Follows project conventions
- Adds tests as needed
- Ensures code quality

### Step 4: Tester Agent
Validates implementation:
- Runs `cargo test`
- Runs `cargo clippy`
- Verifies requirements met
- Checks for edge cases

### Step 5: PR Checkpoint
User reviews test results and approves PR creation.

### Step 6: PR Creation
If agent has GitHub write permission:
- Creates pull request
- Links to task in description
- Updates task with PR URL

## Output

```
Grabbed task: abc12345-def6
Title: Implement user authentication

Created branch: task/abc12345-implement-user-authentication

Executing workflow...

[Planner creates implementation plan]
Review the implementation plan above. Proceed with implementation? (y/n)

[Implementer writes code]
[Tester validates changes]

Tests and validation complete. Ready to create PR? (y/n)

[PR creation if approved]

Task execution complete!
  Task ID: abc12345
  Branch: task/abc12345-implement-user-authentication
  PR: https://github.com/owner/repo/pull/123
```

## Permissions

The implementer agent needs:
- `can_write_github: true` - To create pull requests
- `github_token_env: "GITHUB_TOKEN"` - GitHub authentication
- `allowed_tools: ["filesystem", "serena", "git", "github-gh"]`

Permissions are checked before PR creation. If not granted, the workflow completes without creating a PR.

## Related

- `/sc:task-create` - Create tasks from plan files
- `binks tasks list` - List all tasks
- `binks tasks show <id>` - Show task details
- `binks tasks update <id>` - Update task status/priority
