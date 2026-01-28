# Full Vision Specification

## Product Overview

An autonomous software development and code review platform that leverages AI agents to implement features and review code changes. The platform provides a Kanban-based workflow where users create feature tickets, and AI agents autonomously implement them in isolated git environments.

---

## Core Value Propositions

### For Individual Developers
- **Accelerate development**: AI agents handle routine implementation tasks
- **Focus on architecture**: Spend time on design, let AI handle coding
- **Reduce context switching**: Features execute autonomously in background
- **Built-in code review**: AI reviews your changes before merge

### For Teams
- **Consistent code quality**: AI enforces standards across all features
- **Knowledge sharing**: Context files capture team conventions
- **Parallel development**: Multiple features execute simultaneously
- **Audit trail**: Complete history of all AI-generated changes

---

## Core Capabilities

### 1. Autonomous Development

**Feature Management**
- Kanban board interface with drag-and-drop
- Three default columns: Backlog, In Progress, Done
- Customizable pipeline stages (e.g., Code Review, Testing, Verified)
- Feature cards show title, description, priority, status
- Dependency visualization (features can depend on other features)

**AI Agent Execution**
- Agents read feature description and context files
- Execute in isolated git worktree (sandboxed environment)
- Stream real-time output to user
- Save execution summary to markdown file
- Update feature status automatically on completion

**Planning Phase (Optional)**
- AI generates implementation plan before coding
- User reviews and can edit the plan
- Approve/reject workflow
- Plan includes task breakdown and acceptance criteria
- Tracks progress: tasks completed vs total tasks

**Multi-Model Support**
- Claude Code CLI (claude-sonnet, claude-opus, claude-haiku)
- Cursor CLI (cursor-claude-sonnet, etc.)
- OpenAI via Codex CLI
- Custom providers via API key fallback
- Per-feature model selection

**Dependency Resolution**
- Topological sort ensures correct execution order
- Blocked features show dependency badge
- Visual dependency graph (future)
- Auto-mode respects dependencies

---

### 2. Code Review

**Import and Analyze**
- Import pull requests from GitHub via `gh` CLI
- Import local git diffs for review
- AI analyzes all changed files
- Identifies patterns, anti-patterns, potential bugs

**Review Categories**
- **Security**: SQL injection, XSS, authentication issues
- **Performance**: N+1 queries, inefficient algorithms
- **Style**: Naming conventions, code organization
- **Best Practices**: SOLID principles, design patterns
- **Testing**: Missing tests, edge cases not covered

**Review Output**
- Findings grouped by severity (critical, high, medium, low)
- File and line number references
- Suggested fixes or improvements
- Explanation of why it's an issue
- Links to documentation or examples

**Integration**
- Post review comments directly to GitHub PR
- Create review summary markdown file
- Track review status (pending, in progress, completed)
- Re-run review after changes

---

### 3. CLI-First Authentication

**Zero Configuration Philosophy**
- No API keys required for most users
- Leverages existing developer CLI authentication
- Seamless integration with daily workflow

**Supported CLIs**
- **Claude Code CLI**: Uses `claude login` authentication
- **Cursor CLI**: Uses existing Cursor subscription
- **GitHub CLI**: Uses `gh auth login` for all git operations
- **Codex CLI**: Uses `codex login` authentication

**Detection and Verification**
- Setup wizard checks for CLI installation
- Verifies authentication status
- Shows install commands if CLI missing
- Displays authenticated user information
- Refresh button to re-check status

**Fallback Strategy**
- Optional API key storage for each provider
- Stored securely in local credentials file
- Only used if CLI not available or not authenticated
- User can choose preferred authentication method

---

### 4. Git Integration

**Worktree Isolation**
- Each feature executes in separate git worktree
- Worktree path: `.agentforge-worktrees/{branchName}/`
- Main repository remains untouched during execution
- Prevents conflicts from parallel feature development
- Easy cleanup: delete worktree after merge

**Branch Management**
- Automatic branch creation for each feature
- Branch naming: user-configurable pattern (e.g., `feature/{title}`)
- Track which features are assigned to which branches
- Worktree panel shows all active worktrees

**Pull Request Creation**
- Create PR via GitHub CLI after feature completion
- Auto-populate title and description from feature
- Link PR to feature for tracking
- View PR status in feature card

**Merge Strategy**
- User approves merge after review
- Automatic cleanup of worktree after merge
- Feature moved to "Completed" column
- Synced to project specification document

---

### 5. Security and Sandboxing

**Container Execution (Future)**
- Docker container per feature execution
- Isolated network namespace
- Read-only base image with code mounted
- Resource limits (CPU, memory, disk I/O)

**Audit Logging**
- Track all agent actions (files read, commands executed)
- Timestamped event log
- Searchable and filterable
- Export to JSON for compliance

**Permission System (Future)**
- User approval required for:
  - Network requests outside allowed domains
  - File operations outside project directory
  - Destructive git operations (force push, hard reset)
  - Installation of new dependencies

**Safety Guardrails**
- Never commit secrets (detect API keys, passwords)
- Validate git operations before execution
- Block dangerous commands by default
- User can override with confirmation

---

### 6. Context Management

**Context Files**
- Stored in `{project}/.agentforge/context/`
- Automatically loaded before agent execution
- Provide project-specific instructions to AI

**Standard Context Files**
- `CLAUDE.md`: General project instructions
- `CODE_QUALITY.md`: Code standards and conventions
- `API_GUIDELINES.md`: API design patterns
- `TESTING.md`: Testing requirements

**Memory System (Future)**
- Agents can create memory files during execution
- Memories stored in `.agentforge/context/memory/`
- Relevant memories loaded based on task similarity
- Helps agents learn project patterns over time

**Context Loading Strategy**
- All context files loaded into system prompt
- Feature description appended as user message
- Plan (if approved) included in context
- Total context size monitored to stay within limits

---

### 7. Multi-Project Support

**Project Organization**
- Global project list with favorites
- Recently opened projects
- Search and filter projects
- Project icons and custom branding

**Per-Project Settings**
- Override global theme and fonts
- Custom AI model preferences
- Worktree configuration
- Auto-mode settings
- Context file overrides

**Project Templates**
- Quick-start templates for common stacks
- React, Vue, Node.js, Python, .NET, etc.
- Pre-configured context files
- Example features to demonstrate workflow

**Project Initialization**
- Creates `.agentforge/` directory structure
- Initializes git if needed
- Copies template files
- Sets up recommended context files

---

### 8. Auto Mode

**Continuous Autonomous Execution**
- Automatically pick next feature from backlog
- Execute features in priority order
- Respect dependencies (blocked features skipped)
- Run in background, notify user on completion

**Concurrency Control**
- Max parallel executions configurable (1-10)
- Per-project or global limit
- Prevents resource exhaustion
- Queue visualization

**Failure Handling**
- Retry failed features with exponential backoff
- Pause auto-mode after 3 consecutive failures
- Notify user of failures
- Capture error logs for debugging

**Recovery and State**
- Persist execution state to disk
- Resume auto-mode after application restart
- Handle rate limits gracefully
- Automatic quota detection and backoff

---

## User Journey

### First-Time Setup

1. **Welcome Screen**
   - Brief introduction to the platform
   - "Get Started" button

2. **Theme Selection**
   - Choose from light, dark, or system theme
   - Preview themes in real-time

3. **CLI Verification**
   - Check Claude Code CLI installation and authentication
   - Check GitHub CLI installation and authentication
   - Show install commands if missing
   - Display authenticated user for each CLI
   - Skip button for optional CLIs

4. **Project Dashboard**
   - Welcome message with "Create Your First Project" card
   - Quick setup vs Interactive mode options

### Creating a Project

1. **Project Setup Options**
   - **Quick Setup**: Create from template or blank project
   - **Interactive Mode**: AI-guided project initialization

2. **Project Configuration**
   - Enter project name
   - Select project path (folder browser)
   - Choose template (optional)
   - Select default AI model

3. **Project Initialized**
   - Creates `.agentforge/` directory
   - Initializes git if needed
   - Copies context templates
   - Navigates to Kanban board

### Creating and Executing a Feature

1. **Add Feature**
   - Click "Add Feature" button (or press N shortcut)
   - Enter title (optional, auto-generated if empty)
   - Enter description (required, detailed explanation)
   - Select AI model (default: project default)
   - Assign to branch (optional)
   - Set priority (optional)

2. **Feature Appears on Board**
   - New card appears in Backlog column
   - Shows title, description preview, priority badge

3. **Execute Feature (Manual)**
   - Click "Implement" button on card
   - Agent execution modal opens
   - Real-time output streams to modal
   - Progress indicator shows status
   - User can cancel execution at any time

4. **Execution Complete**
   - Feature moved to "Waiting Approval" column
   - Agent output saved to file
   - User can view full output
   - User can send follow-up instructions

5. **Verify Feature**
   - User reviews changes in IDE
   - Tests changes locally
   - Clicks "Verify" button to approve
   - Feature moved to "Verified" column

6. **Complete Feature**
   - Click "Complete" button
   - Feature moved to "Completed" column
   - Optionally create PR via GitHub CLI
   - Synced to project specification

### Using Auto Mode

1. **Enable Auto Mode**
   - Toggle "Auto Mode" switch in header
   - Configure concurrency (default: 1)
   - Confirm activation

2. **Autonomous Execution**
   - Auto mode picks highest priority feature from backlog
   - Checks dependencies are satisfied
   - Executes feature automatically
   - User receives notification on completion

3. **Plan Approval (If Required)**
   - Auto mode generates plan
   - Notification: "Plan ready for review"
   - User reviews plan in modal
   - Approve → execution continues
   - Reject → feature returns to backlog

4. **Monitor Progress**
   - Dashboard shows running features
   - Progress bars for each active feature
   - Real-time output available on demand
   - Pause/resume auto mode at any time

### Code Review Workflow

1. **Import Pull Request**
   - Click "Review Code" button
   - Enter GitHub PR URL or select from list
   - AI fetches PR details and changes

2. **AI Analysis**
   - AI analyzes all changed files
   - Identifies issues by category
   - Progress bar shows analysis status

3. **Review Results**
   - Findings grouped by severity
   - Each finding shows:
     - File and line number
     - Issue description
     - Suggested fix
     - Severity level
   - Filter by severity or category

4. **Take Action**
   - Post findings as PR comments
   - Create review summary file
   - Approve or request changes
   - Re-run review after updates

---

## Technology Stack

### Frontend
- React 19 with TypeScript
- Vite for build and dev server
- Zustand for state management
- TanStack Router for routing
- Tailwind CSS for styling
- @dnd-kit for drag-and-drop
- SignalR client for real-time events
- Lucide React for icons

### Backend
- ASP.NET Core 10 Web API
- SignalR for WebSocket communication
- Entity Framework Core for ORM
- .NET Hosted Services for background workers
- Serilog for structured logging

### Database
- PostgreSQL 17
- Relational schema for projects, features, dependencies
- JSONB columns for flexible metadata

### Infrastructure
- Docker Compose for local development
- Docker containers for agent execution (future)
- GitHub CLI for all git operations
- LibGit2Sharp for git worktree management

### AI Integration
- Claude Code CLI (primary)
- Cursor CLI (secondary)
- Codex CLI (OpenAI)
- Anthropic SDK (fallback)
- Custom provider support

---

## Differentiators from Existing Tools

### vs GitHub Copilot
- **Autonomous execution**: Copilot assists, we implement entire features
- **Kanban workflow**: Visual task management vs inline suggestions
- **Context-aware**: Loads project conventions, not just file context
- **Multi-model**: Support for Claude, Cursor, not just OpenAI

### vs Automaker (Inspiration)
- **.NET backend**: Modern, performant, enterprise-ready
- **Postgres database**: Better concurrency, querying, transactions
- **Code review**: Built-in review capability (Automaker focuses on development)
- **Enhanced CLI integration**: More robust CLI detection and fallbacks

### vs Cursor
- **Autonomous workflow**: Features execute without constant user input
- **Kanban board**: Visual progress tracking
- **Dependency management**: Handle complex feature relationships
- **Code review**: Dedicated review mode for PRs

### vs Claude Code CLI
- **Visual interface**: GUI for non-technical users
- **Project management**: Multi-project, task tracking
- **Auto mode**: Continuous autonomous execution
- **Team collaboration**: Shared context, conventions

---

## Success Metrics

### User Adoption
- Number of projects created
- Features executed per week
- Active users per month
- Retention rate (7-day, 30-day)

### Productivity
- Time to implement feature (AI vs manual)
- Features completed per week
- Auto mode usage rate
- User satisfaction scores

### Quality
- Code review findings per PR
- Security issues detected
- Test coverage improvements
- Bug rate reduction

### Technical
- Agent execution success rate
- Average execution time per feature
- System uptime and reliability
- API response times

---

## Roadmap

### Phase 1: MVP (Months 1-2)
- Basic Kanban board
- Manual feature execution
- Claude CLI integration
- Project management
- Setup wizard

### Phase 2: Enhanced Features (Months 3-4)
- Auto mode
- Plan approval workflow
- Cursor CLI integration
- Dependency resolution
- Worktree isolation

### Phase 3: Code Review (Months 5-6)
- PR import from GitHub
- AI-powered code analysis
- Security scanning
- Review comment posting
- Re-review capability

### Phase 4: Collaboration (Months 7-9)
- Multi-user support
- Team projects
- Shared context files
- Review assignments
- Activity feed

### Phase 5: Enterprise (Months 10-12)
- SSO integration
- Advanced security (sandboxing)
- Audit compliance
- On-premise deployment
- Advanced analytics

---

## Open Questions and Future Considerations

### Technical
- How to handle very large codebases (context limits)?
- Best strategy for multi-language projects?
- How to integrate with existing CI/CD pipelines?
- Support for monorepos vs multi-repo?

### Product
- Pricing model for commercial version?
- How to handle breaking changes in AI models?
- Support for custom AI models (local LLMs)?
- Integration with Jira, Linear, etc.?

### User Experience
- Mobile app for monitoring (future)?
- VS Code extension for quick access?
- Slack/Discord notifications?
- Email digests of completed features?

### Security
- How to prevent malicious prompts?
- Handling of proprietary code?
- Data privacy for team features?
- Compliance certifications needed?
