# Planning Task Orchestrator

A GitHub Copilot prompt that transforms complex coding tasks into a structured, reviewable workflow with automatic planning, step-by-step execution, and code review.

## Features

- **Automatic Planning** - Breaks down complex tasks into atomic, verifiable steps
- **Interactive Approval** - Review and modify the plan before execution
- **Step-by-Step Execution** - Implements one task at a time with clear progress tracking
- **Built-in Code Review** - Every implementation is automatically reviewed before marking complete
- **Fix Loop** - Issues found during review are fixed before proceeding
- **Progress Visibility** - Uses VS Code's todo list to show real-time progress

## Requirements

- VS Code with GitHub Copilot Chat extension
- Copilot Chat agent mode enabled

## Installation

1. Create a `.github/copilot-prompts/` directory in your project root
2. Copy `planning-task.prompt.md` to that directory
3. The prompt will appear in Copilot Chat's prompt picker

```bash
mkdir -p .github/copilot-prompts
cp planning-task.prompt.md .github/copilot-prompts/
```

## Usage

1. Open GitHub Copilot Chat in VS Code
2. Click the prompt picker (book icon) and select "Planning Task Workflow"
3. Describe your complex task
4. Review the generated plan
5. Approve or request changes
6. Watch as each step is implemented and reviewed

### Example

```
Create a new REST API endpoint for user notifications with:
- GET /notifications - list all notifications for current user
- POST /notifications/{id}/read - mark as read
- DELETE /notifications/{id} - delete notification
- Include proper authorization and validation
```

The orchestrator will:
1. Generate a detailed plan with ~8-12 steps
2. Ask for your approval
3. Implement each step one by one
4. Review each implementation
5. Fix any issues found
6. Report progress after each completed step

## Workflow Diagram

```
┌─────────────────┐
│  User provides  │
│   complex task  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Planning Agent │
│  creates steps  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│   User reviews  │────►│  Modify plan    │
│      plan       │ No  │                 │
└────────┬────────┘     └────────┬────────┘
         │ Yes                   │
         ▼                       │
         ◄───────────────────────┘
         │
         ▼
┌─────────────────┐
│   For each task │◄────────────────┐
└────────┬────────┘                 │
         │                          │
         ▼                          │
┌─────────────────┐                 │
│  Implementation │                 │
│     Agent       │                 │
└────────┬────────┘                 │
         │                          │
         ▼                          │
┌─────────────────┐     ┌───────────┴───┐
│  Review Agent   │────►│   Fix issues  │
│                 │Fail │               │
└────────┬────────┘     └───────────────┘
         │ Pass
         ▼
┌─────────────────┐
│ Mark completed  │
│   Next task     │─────────────────┐
└────────┬────────┘                 │
         │                          │
         ▼                          │
    All done? ──────────────────────┘
         │ Yes                   No
         ▼
┌─────────────────┐
│    Summary &    │
│   Completion    │
└─────────────────┘
```

## Customization

### Adding Project-Specific Conventions

The prompt references `.github/copilot-instructions.md` for coding conventions. Create this file to enforce your project's standards:

```markdown
# Copilot Instructions

## Coding Conventions
- Use TypeScript strict mode
- Follow ESLint rules
- Write unit tests for all new functions
- Use conventional commits
```

### Modifying the Prompt

You can customize the prompt for your workflow:
- Add specific review criteria
- Include testing requirements
- Reference additional documentation
- Modify the planning agent instructions

## License

This is free and unencumbered software released into the public domain. See [UNLICENSE](UNLICENSE) for details.
