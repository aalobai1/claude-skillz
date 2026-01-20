---
name: ralph-wiggum-optimizer
description: Convert user prompts into optimized Ralph Wiggum loop prompts for Claude Code. Use when the user wants to optimize a prompt for Ralph Wiggum, create a looping prompt, prepare a task for overnight development, or format a request for iterative AI development. Triggers include "ralph wiggum", "optimize for loop", "make this a ralph prompt", "overnight task", "iterative prompt", or mentions of completion promises.
---

# Ralph Wiggum Prompt Optimizer

Transform any task description into an optimized prompt for the Ralph Wiggum iterative development technique.

## What is Ralph Wiggum?

Ralph Wiggum is an iterative AI development methodology where a simple while loop repeatedly feeds Claude Code a prompt until completion. Key principles:

- **Iteration > Perfection**: Let the loop refine work over multiple passes
- **Failures Are Data**: Predictable failures inform prompt improvements
- **Operator Skill Matters**: Success depends on well-structured prompts
- **Persistence Wins**: Keep trying until success

## Optimization Workflow

1. **Analyze** the user's raw task description
2. **Identify** the task type (feature, TDD, bug fix, refactoring)
3. **Extract** concrete requirements and success criteria
4. **Structure** using the appropriate template pattern
5. **Output** the optimized prompt with recommended flags

## Prompt Optimization Rules

### 1. Clear Completion Criteria

Transform vague goals into measurable outcomes:

**Bad**: "Build a todo API and make it good"

**Good**:
```
Build a REST API for todos.

When complete:
- All CRUD endpoints working
- Input validation in place
- Tests passing (coverage > 80%)
- README with API docs
- Output: <promise>COMPLETE</promise>
```

### 2. Incremental Goals

Break large tasks into phases:

**Bad**: "Create a complete e-commerce platform"

**Good**:
```
Phase 1: User authentication (JWT, tests)
Phase 2: Product catalog (list/search, tests)
Phase 3: Shopping cart (add/remove, tests)

Output <promise>COMPLETE</promise> when all phases done.
```

### 3. Self-Correction Pattern

Include explicit debugging loops:

**Bad**: "Write code for feature X"

**Good**:
```
Implement feature X following TDD:
1. Write failing tests
2. Implement feature
3. Run tests
4. If any fail, debug and fix
5. Refactor if needed
6. Repeat until all green
7. Output: <promise>COMPLETE</promise>
```

### 4. Stuck Handling

Always include escape conditions:

```
After 15 iterations if not fixed:
- Document blocking issues
- List attempted approaches
- Suggest alternatives
```

## Template Selection

Choose template based on task type:

| Task Type | Template | Recommended --max-iterations |
|-----------|----------|------------------------------|
| Feature Implementation | feature | 30 |
| TDD Development | tdd | 50 |
| Bug Fixing | bugfix | 20 |
| Refactoring | refactor | 25 |

## Output Format

Generate the optimized prompt in this format:

```
/ralph-loop:ralph-loop "[OPTIMIZED_PROMPT]" --max-iterations [N] --completion-promise "[PROMISE]"
```

Where:
- `[OPTIMIZED_PROMPT]` is the structured, optimized prompt
- `[N]` is the recommended iteration limit
- `[PROMISE]` is the completion signal (e.g., "COMPLETE", "DONE", "FIXED")

## Example Transformation

**User Input**:
> "I need an API for managing users"

**Optimized Output**:
```
/ralph-loop:ralph-loop "Implement a User Management API.

Requirements:
- CRUD endpoints for users (GET, POST, PUT, DELETE)
- Input validation for all fields
- Authentication middleware
- Error handling with proper HTTP status codes

Success criteria:
- All endpoints functional and tested
- Tests passing with >80% coverage
- No linter errors
- API documentation in README

Process:
1. Set up project structure
2. Implement data models
3. Create endpoints one by one
4. Add validation and error handling
5. Write tests for each endpoint
6. Run full test suite
7. If any fail, debug and fix
8. Repeat until all green

Output <promise>COMPLETE</promise> when done." --max-iterations 30 --completion-promise "COMPLETE"
```

## Task-Specific Templates

### Feature Implementation
Use when building new functionality. Include: requirements list, success criteria, verification steps.

### TDD Development
Use for test-driven work. Structure: write test → implement → verify → refactor loop.

### Bug Fixing
Use for debugging. Include: reproduction steps, root cause identification, regression test requirement.

### Refactoring
Use for code improvements. Constraints: tests must pass before/after, no behavior changes, incremental commits.

## Best Practices

1. **Always recommend --max-iterations** as a safety net
2. **Use `<promise>` tags** for completion signals
3. **Include verification commands** (run tests, linters)
4. **Break into phases** for tasks taking >30 iterations
5. **Add stuck handling** for complex tasks
