# 🎓 Claude Code Learning Plan for Beginners

> A step-by-step guide to mastering Claude Code using this showcase directory

**Time estimate:** 3-5 hours total (can be done over multiple sessions)

---

## 📋 Prerequisites

- ✅ Claude Code CLI installed
- ✅ Basic understanding of command line
- ✅ This showcase directory cloned
- ✅ Text editor (VS Code, etc.)

---

## 🎯 Learning Path Overview

```
Phase 1: Foundations (30 min)
   ↓
Phase 2: Skills System (45 min)
   ↓
Phase 3: Commands & Agents (45 min)
   ↓
Phase 4: Hooks & Automation (60 min)
   ↓
Phase 5: Advanced Integration (60 min)
```

---

## Phase 1: Foundations (30 minutes)

### 🎯 Goals
- Understand what Claude Code is
- Learn the 5 core concepts
- Set up your first CLAUDE.md

### 📚 Core Concepts to Learn

#### 1. **CLAUDE.md - Project Memory**
Claude's persistent memory about your project.

**Read this:**
- `CLAUDE.md` (in this directory)
- `README.md` section: "CLAUDE.md - Project Memory"

**Key Takeaways:**
- Lives at project root or `.claude/CLAUDE.md`
- Loaded automatically on every session
- Contains project context, conventions, commands

#### 2. **The .claude Directory**
Your Claude Code configuration hub.

```
.claude/
├── settings.json    ← Hooks & automation
├── skills/          ← Domain knowledge
├── agents/          ← Specialized AI assistants
├── commands/        ← Custom /slash commands
└── hooks/           ← Script automations
```

### ✍️ Exercise 1.1: Read Your First CLAUDE.md

```bash
# Read the example CLAUDE.md
cat CLAUDE.md
```

**Questions to answer:**
- What stack does this project use?
- What's the test command?
- What are the critical rules?

### ✍️ Exercise 1.2: Understand Directory Structure

```bash
# Explore the .claude directory
ls -R .claude/

# Count how many skills exist
ls .claude/skills/
```

**What you should see:**
- 6 skills
- 2 agents
- 6 commands
- Hook scripts

### 📝 Phase 1 Checkpoint

**You should now understand:**
- ✅ CLAUDE.md is Claude's project memory
- ✅ `.claude/` contains all configuration
- ✅ Claude Code has 5 main features: Memory, Skills, Agents, Commands, Hooks

---

## Phase 2: Skills System (45 minutes)

### 🎯 Goals
- Understand what skills are
- Learn skill structure
- Write your first skill
- See skills in action

### 📚 What Are Skills?

Skills are **domain knowledge documents** that teach Claude your project's patterns.

**Example:** "When writing tests, use factory functions like `getMockUser(overrides)`"

### ✍️ Exercise 2.1: Read a Simple Skill

```bash
# Read the testing patterns skill
cat .claude/skills/testing-patterns/SKILL.md
```

**Look for these sections:**
1. **Frontmatter** (name, description)
2. **When to Use** (triggers)
3. **Core Patterns** (examples)
4. **Anti-Patterns** (what to avoid)

**Questions:**
- What's the skill name?
- When should this skill be used?
- What's an anti-pattern to avoid?

### ✍️ Exercise 2.2: Read a Complex Skill

```bash
# Read the React UI patterns skill
cat .claude/skills/react-ui-patterns/SKILL.md
```

**Key Concepts:**
- Loading state rules
- Error handling requirements
- Button state patterns

**Question:** When should loading indicators be shown?

### ✍️ Exercise 2.3: Anatomy of a SKILL.md File

```markdown
---
name: skill-name                 # Lowercase with hyphens
description: What it does and when to use it. Include keywords!
---

# Skill Title

## When to Use
- Trigger 1
- Trigger 2

## Core Patterns

### Pattern Name
```typescript
// Example code
```

## Anti-Patterns
What NOT to do
```

**Critical:** The `description` field determines when Claude activates the skill!

### ✍️ Exercise 2.4: Create Your First Skill

Create a simple skill for error handling.

```bash
# Create directory
mkdir -p practice-skills/error-handling

# Create the skill file
cat > practice-skills/error-handling/SKILL.md << 'EOF'
---
name: error-handling
description: Error handling patterns. Use when implementing error handling, try-catch blocks, or user error feedback.
---

# Error Handling Patterns

## Core Rules

1. **Always surface errors to users**
   - No silent failures
   - Show error messages
   - Provide retry options

2. **Log for debugging**
   ```typescript
   try {
     await riskyOperation();
   } catch (error) {
     console.error('Operation failed:', error);
     showErrorToast('Failed to complete operation');
   }
   ```

## Anti-Patterns

❌ Silent catch
```typescript
try {
  await operation();
} catch (e) {
  // Nothing - user has no idea!
}
```

✅ Proper handling
```typescript
try {
  await operation();
} catch (error) {
  console.error('Operation failed:', error);
  toast.error('Operation failed');
}
```
EOF
```

**Congratulations!** You wrote your first skill! 🎉

### 📝 Phase 2 Checkpoint

**You should now understand:**
- ✅ Skills are markdown documents that teach Claude patterns
- ✅ Skills have frontmatter (name, description)
- ✅ Skills activate based on keywords in description
- ✅ Skills should include examples and anti-patterns
- ✅ You can create custom skills for your project

**Test yourself:** Can you explain when the "testing-patterns" skill would activate?

---

## Phase 3: Commands & Agents (45 minutes)

### 🎯 Goals
- Understand slash commands
- Learn about agents
- Use a command
- See an agent in action

### 📚 Part A: Commands (20 min)

Commands are **custom workflows** you trigger with `/command-name`.

#### Exercise 3.1: Read a Simple Command

```bash
# Read the onboard command
cat .claude/commands/onboard.md
```

**Structure:**
```markdown
---
description: Brief description for command list
---

# Command Instructions

Your task is to: $ARGUMENTS

## Steps
1. Do this
2. Then this
```

**Variables available:**
- `$ARGUMENTS` - All arguments as string
- `$1`, `$2` - Individual arguments

#### Exercise 3.2: Read a Complex Command

```bash
# Read the PR review command
cat .claude/commands/pr-review.md
```

**Notice:**
- Inline bash: `!`git branch --show-current``
- Structured workflow
- Integration with git

#### Exercise 3.3: Try a Command

In Claude Code CLI, try:

```
/onboard implement a simple calculator function
```

**What happens:**
1. Command reads the task
2. Explores relevant code
3. Suggests implementation approach

### 📚 Part B: Agents (25 min)

Agents are **specialized AI assistants** with their own instructions.

#### Exercise 3.4: Read the Code Reviewer Agent

```bash
# Read the code reviewer
cat .claude/agents/code-reviewer.md
```

**Structure:**
```markdown
---
name: code-reviewer
description: When to use this agent
model: opus  # or sonnet, haiku
---

# Agent System Prompt

You are a senior code reviewer...

## Your Process
1. Do this
2. Check that
3. Provide feedback

## Checklist
- [ ] Item 1
- [ ] Item 2
```

**Key Differences from Commands:**
- Agents have their own personality/role
- Agents can choose their own tools
- Agents are more autonomous

#### Exercise 3.5: Agent vs Command

**Command:**
- Fixed workflow
- You control the steps
- Fast execution
- Example: `/pr-summary`

**Agent:**
- Autonomous decision-making
- Agent chooses approach
- More thorough
- Example: `code-reviewer` agent

### 📝 Phase 3 Checkpoint

**You should now understand:**
- ✅ Commands are triggered with `/command-name`
- ✅ Commands follow fixed workflows
- ✅ Agents are autonomous AI assistants
- ✅ Agents have their own instructions and can make decisions
- ✅ When to use commands vs agents

---

## Phase 4: Hooks & Automation (60 minutes)

### 🎯 Goals
- Understand hook events
- Learn hook configuration
- See automated quality gates
- Understand skill evaluation hooks

### 📚 What Are Hooks?

Hooks are **automated scripts** that run at specific events.

**Events:**
- `PreToolUse` - Before Claude uses a tool (can block)
- `PostToolUse` - After tool completes
- `UserPromptSubmit` - When you submit a prompt
- `Stop` - When agent finishes

### ✍️ Exercise 4.1: Read Hook Configuration

```bash
# Read the settings file
cat .claude/settings.json

# Read human-readable docs
cat .claude/settings.md
```

**Look for:**
- Hook events
- Command to run
- Matchers (which tools trigger it)

### ✍️ Exercise 4.2: Understand a Simple Hook

Example: Block edits on main branch

```json
{
  "PreToolUse": [{
    "matcher": "Edit|Write",
    "hooks": [{
      "type": "command",
      "command": "[ \"$(git branch --show-current)\" != \"main\" ] || { echo '{\"block\": true}' >&2; exit 2; }",
      "timeout": 5
    }]
  }]
}
```

**What this does:**
1. Triggers before Edit or Write tools
2. Checks current git branch
3. If on main, blocks the action (exit 2)
4. Shows error to user

### ✍️ Exercise 4.3: Hook Response Format

Hooks can return JSON:

```json
{
  "block": true,              // Block the action (PreToolUse only)
  "message": "Cannot edit on main branch",
  "feedback": "Switch to a feature branch first",
  "suppressOutput": false
}
```

**Exit codes:**
- `0` - Success
- `2` - Blocking error (stops the action)
- Other - Non-blocking error

### ✍️ Exercise 4.4: Skill Evaluation System (Advanced)

This is the most advanced hook - it auto-suggests skills!

```bash
# Read the skill evaluation hook
cat .claude/hooks/skill-eval.sh
cat .claude/hooks/skill-eval.js
cat .claude/hooks/skill-rules.json
```

**How it works:**
1. You submit a prompt
2. Hook analyzes your prompt
3. Checks for keywords, file paths, intent
4. Suggests relevant skills
5. Claude activates those skills

**Example:**

```
You: "Write a test for the login function"

Hook detects:
- Keyword: "test"
- Intent: "write.*test"
→ Activates: testing-patterns skill
```

### ✍️ Exercise 4.5: Create a Simple Hook

Let's create a hook that runs type-checking after TypeScript edits.

```bash
# Create a practice hooks directory
mkdir -p practice-hooks

# Create a simple hook config
cat > practice-hooks/typecheck-hook.json << 'EOF'
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "if [[ \"$TOOL_USE_INPUT\" == *.ts* ]]; then echo 'Running type check...'; npm run typecheck 2>&1 | head -20; fi",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
EOF
```

**What this does:**
- Runs after Edit or Write
- Checks if file is TypeScript
- Runs `npm run typecheck`
- Shows first 20 lines of output

### 📝 Phase 4 Checkpoint

**You should now understand:**
- ✅ Hooks run automatically at specific events
- ✅ PreToolUse hooks can block actions
- ✅ PostToolUse hooks run after operations complete
- ✅ Hooks return JSON to control behavior
- ✅ Skill evaluation hooks auto-suggest skills
- ✅ Exit code 2 blocks the action

**Test yourself:** What's the difference between PreToolUse and PostToolUse?

---

## Phase 5: Advanced Integration (60 minutes)

### 🎯 Goals
- Understand MCP servers
- Learn GitHub Actions integration
- See LSP in action
- Build a complete workflow

### 📚 Part A: MCP Servers (25 min)

MCP = **Model Context Protocol** - Connect Claude to external services.

#### Exercise 5.1: Read MCP Configuration

```bash
# Read the MCP config
cat .mcp.json
```

**What you'll see:**
- JIRA integration
- GitHub integration
- Linear, Slack, Notion, etc.

**Structure:**
```json
{
  "mcpServers": {
    "jira": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-jira"],
      "env": {
        "JIRA_HOST": "${JIRA_HOST}",
        "JIRA_EMAIL": "${JIRA_EMAIL}",
        "JIRA_API_TOKEN": "${JIRA_API_TOKEN}"
      }
    }
  }
}
```

#### Exercise 5.2: Understand MCP Use Cases

**With JIRA MCP:**
```
You: "Implement ticket PROJ-123"

Claude:
1. Fetches ticket from JIRA
2. Reads acceptance criteria
3. Implements feature
4. Updates ticket status
5. Creates PR linked to ticket
```

**Available MCP servers:**
- `@anthropic/mcp-jira` - JIRA
- `@anthropic/mcp-github` - GitHub
- `@anthropic/mcp-linear` - Linear
- `@anthropic/mcp-slack` - Slack
- `@anthropic/mcp-postgres` - PostgreSQL
- And many more...

### 📚 Part B: GitHub Actions (20 min)

#### Exercise 5.3: Read a GitHub Workflow

```bash
# Read the PR review workflow
cat .github/workflows/pr-claude-code-review.yml
```

**What it does:**
1. Triggers on PR creation
2. Runs Claude Code
3. Uses code-reviewer agent
4. Posts review comments

**Key concepts:**
- Uses `anthropics/claude-code-action@beta`
- Needs `ANTHROPIC_API_KEY` secret
- Can auto-review every PR

#### Exercise 5.4: Scheduled Workflows

```bash
# Read scheduled workflows
ls .github/workflows/scheduled-*
```

**Types:**
- **Weekly code quality** - Reviews random directories
- **Monthly docs sync** - Keeps docs aligned with code
- **Biweekly dependency audit** - Updates dependencies safely

### 📚 Part C: LSP Integration (15 min)

LSP = **Language Server Protocol** - Real-time code intelligence.

#### Exercise 5.5: Understand LSP Benefits

**Without LSP:**
Claude reads code as text.

**With LSP:**
- Claude sees type errors in real-time
- Can jump to definitions
- Gets hover information
- Sees diagnostics

**Enable in settings.json:**
```json
{
  "enabledPlugins": {
    "typescript-lsp@claude-plugins-official": true
  }
}
```

### ✍️ Exercise 5.6: Build a Complete Workflow

Let's put it all together! Design a workflow for a new feature.

**Scenario:** Add user registration feature

**Workflow:**
1. **Activate skills** (automatically via skill-eval hook)
   - User mentions "form" → formik-patterns activates
   - User mentions "test" → testing-patterns activates

2. **Use command** `/onboard implement user registration`
   - Explores codebase
   - Suggests approach

3. **Implement with skills**
   - formik-patterns guides form creation
   - react-ui-patterns ensures proper states
   - testing-patterns helps write tests

4. **Automated quality** (hooks)
   - Auto-format on save
   - Run tests on test file changes
   - Type-check after edits

5. **Code review** (agent)
   - Run code-reviewer agent
   - Check against standards

6. **Create PR** (command)
   - `/pr-summary` generates description
   - GitHub Action reviews automatically

### 📝 Phase 5 Checkpoint

**You should now understand:**
- ✅ MCP connects Claude to external services (JIRA, GitHub, etc.)
- ✅ GitHub Actions can run Claude Code automatically
- ✅ LSP provides real-time code intelligence
- ✅ You can combine skills, commands, agents, and hooks
- ✅ Complete workflows automate entire feature development

---

## 🎓 Graduation Project

Build a complete Claude Code setup for a todo app!

### Requirements:

1. **Create CLAUDE.md** with:
   - Stack info
   - Test commands
   - Code style rules

2. **Create 2 skills:**
   - `todo-patterns` - How to structure todos
   - `api-patterns` - How to call the API

3. **Create 1 command:**
   - `/add-feature` - Workflow to add new feature

4. **Create 1 agent:**
   - `todo-reviewer` - Reviews todo-specific code

5. **Setup 2 hooks:**
   - PreToolUse: Block edits on main branch
   - PostToolUse: Run linter after file edits

### Solution Template:

```bash
mkdir my-todo-app
cd my-todo-app

# Create structure
mkdir -p .claude/{skills,agents,commands,hooks}

# Create CLAUDE.md
cat > CLAUDE.md << 'EOF'
# Todo App

## Stack
- React + TypeScript
- REST API

## Commands
- Test: `npm test`
- Lint: `npm run lint`

## Rules
- All todos must have: id, text, completed, createdAt
- Use fetch for API calls
- Handle loading and error states
EOF

# Create skill
mkdir -p .claude/skills/todo-patterns
cat > .claude/skills/todo-patterns/SKILL.md << 'EOF'
---
name: todo-patterns
description: Todo data structure and API patterns. Use when working with todos, task lists, or todo operations.
---

# Todo Patterns

## Todo Structure

```typescript
interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: string;
}
```

## API Patterns

```typescript
// Fetch todos
const todos = await fetch('/api/todos').then(r => r.json());

// Create todo
await fetch('/api/todos', {
  method: 'POST',
  body: JSON.stringify({ text: 'New todo' })
});
```
EOF

# ... Continue with other requirements
```

---

## 📚 Additional Resources

### Official Docs
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [MCP Protocol](https://modelcontextprotocol.io/)

### In This Repo
- `README.md` - Complete reference
- `.claude/skills/README.md` - Skills overview
- `.claude/settings.md` - Hooks documentation

### Practice Projects
1. Start with a simple project (todo app)
2. Add skills one by one
3. Create your first command
4. Set up basic hooks
5. Build from there!

---

## ✅ Self-Assessment

After completing this plan, you should be able to:

- [ ] Explain what CLAUDE.md is and why it's useful
- [ ] Create a skill from scratch with proper frontmatter
- [ ] Write a custom slash command
- [ ] Build an agent with specific instructions
- [ ] Configure hooks for automation
- [ ] Understand when skills auto-activate
- [ ] Set up MCP servers for external integrations
- [ ] Design a complete workflow using all features
- [ ] Debug why a skill isn't activating
- [ ] Explain the difference between commands and agents

---

## 🚀 Next Steps

1. **Practice in this repo** - Try the exercises
2. **Apply to your project** - Start with CLAUDE.md and one skill
3. **Iterate** - Add more skills, commands, hooks as needed
4. **Share** - Help others learn!

---

## 💡 Pro Tips

1. **Start small** - Don't create 20 skills on day 1
2. **Iterate** - Add skills as pain points emerge
3. **Test** - See if skills activate correctly
4. **Document** - Write clear descriptions with keywords
5. **Reuse** - Borrow from this showcase repo!

---

## 🆘 Troubleshooting

**Skill not activating?**
- Check description has relevant keywords
- Try mentioning skill name directly
- Verify SKILL.md frontmatter is correct

**Hook not running?**
- Check matcher pattern
- Verify command syntax
- Check exit codes

**Command not found?**
- File must be `.md` in `.claude/commands/`
- Use correct slash syntax: `/command-name`

---

## 🎉 You Did It!

You're now ready to supercharge your coding with Claude Code!

Remember: The best way to learn is by doing. Start applying these concepts to your own projects today.

**Happy coding!** 🚀
