# Data Models

## Overview

This document defines the core data models for the system. The architecture uses a hybrid storage approach:
- **Postgres**: Structured, queryable data (projects, features, dependencies)
- **File System**: Large text outputs, context files, images

---

## Core Entities

### 1. Project

Represents a software project being managed by the system.

**Storage**: Postgres table + metadata files

**Fields**
- `Id` (UUID, Primary Key) - Unique identifier
- `Name` (String, Required) - Display name for the project
- `Path` (String, Required) - Absolute filesystem path to project directory
- `CreatedAt` (DateTime, Required) - When project was added
- `LastOpened` (DateTime, Optional) - Last time project was accessed
- `IsFavorite` (Boolean, Default: false) - User-pinned favorite
- `Icon` (String, Optional) - Icon identifier (e.g., "Rocket", "Code")
- `CustomIconPath` (String, Optional) - Path to custom icon image

**Relationships**
- One-to-Many: Features (a project has many features)

**Example Data**
```
Id: 550e8400-e29b-41d4-a716-446655440000
Name: "My Web App"
Path: "/Users/john/projects/my-web-app"
CreatedAt: 2026-01-28T10:00:00Z
LastOpened: 2026-01-28T14:30:00Z
IsFavorite: true
Icon: "Rocket"
CustomIconPath: null
```

---

### 2. Feature

Represents a single development task or ticket. Features move through workflow states on the Kanban board.

**Storage**: Postgres table + output files in `.agentforge/features/{id}/`

**Fields**
- `Id` (UUID, Primary Key) - Unique identifier
- `ProjectId` (UUID, Foreign Key, Required) - Parent project
- `Title` (String, Optional) - Short feature title
- `Description` (String, Required) - Detailed description of what to build
- `Status` (String, Required, Default: "backlog") - Current workflow state
- `Priority` (Integer, Default: 0) - Execution priority (higher = sooner)
- `BranchName` (String, Optional) - Git branch name for this feature
- `ModelId` (String, Optional) - AI model to use (e.g., "claude-sonnet")
- `CreatedAt` (DateTime, Required) - When feature was created
- `StartedAt` (DateTime, Optional) - When implementation began
- `CompletedAt` (DateTime, Optional) - When implementation finished
- `Summary` (String, Optional) - Brief summary of what was done
- `Error` (String, Optional) - Error message if execution failed

**Relationships**
- Many-to-One: Project (a feature belongs to one project)
- One-to-Many: Dependencies (a feature can depend on other features)
- One-to-One: PlanSpec (optional plan for complex features)

**Status Values**
- `backlog` - Not started, waiting to be picked up
- `in_progress` - Currently being implemented by agent
- `waiting_approval` - Implementation complete, needs user review
- `verified` - User-approved and ready to merge
- `completed` - Finished and archived
- `failed` - Execution failed with errors

**Example Data**
```
Id: 660e8400-e29b-41d4-a716-446655440001
ProjectId: 550e8400-e29b-41d4-a716-446655440000
Title: "User Authentication"
Description: "Implement JWT-based authentication with login and signup endpoints"
Status: "in_progress"
Priority: 10
BranchName: "feature/user-auth"
ModelId: "claude-sonnet"
CreatedAt: 2026-01-28T10:00:00Z
StartedAt: 2026-01-28T11:00:00Z
CompletedAt: null
Summary: null
Error: null
```

**Associated Files**
```
{projectPath}/.agentforge/features/660e8400-e29b-41d4-a716-446655440001/
├── agent-output.md     # Human-readable execution summary
└── raw-output.jsonl    # Raw JSONL events from CLI (optional, for debugging)
```

---

### 3. FeatureDependency

Represents a dependency relationship between features. Feature A cannot start until Feature B is completed.

**Storage**: Postgres table (junction table)

**Fields**
- `FeatureId` (UUID, Foreign Key, Required) - Feature that has the dependency
- `DependsOnFeatureId` (UUID, Foreign Key, Required) - Feature that must complete first

**Relationships**
- Many-to-One: Feature (via FeatureId)
- Many-to-One: Feature (via DependsOnFeatureId)

**Composite Primary Key**: (FeatureId, DependsOnFeatureId)

**Example Data**
```
FeatureId: 770e8400-e29b-41d4-a716-446655440002
DependsOnFeatureId: 660e8400-e29b-41d4-a716-446655440001

Interpretation: Feature 770... cannot start until Feature 660... is completed
```

**Dependency Graph Example**
```
Feature A (User Auth) → Feature B (Protected Routes) → Feature C (User Dashboard)
                     ↘ Feature D (Password Reset)
```

---

### 4. PlanSpec

Represents an AI-generated implementation plan for a feature. Used for complex features that require upfront planning.

**Storage**: Postgres table

**Fields**
- `Id` (UUID, Primary Key) - Unique identifier
- `FeatureId` (UUID, Foreign Key, Required) - Parent feature
- `Status` (String, Required) - Plan lifecycle state
- `Content` (Text, Optional) - Markdown-formatted plan
- `Version` (Integer, Required, Default: 1) - Plan version number
- `GeneratedAt` (DateTime, Optional) - When plan was generated
- `ApprovedAt` (DateTime, Optional) - When user approved the plan
- `TasksCompleted` (Integer, Optional) - Number of tasks finished
- `TasksTotal` (Integer, Optional) - Total number of tasks in plan

**Relationships**
- One-to-One: Feature (a feature has at most one active plan)

**Status Values**
- `pending` - Plan not yet generated
- `generating` - AI is currently creating the plan
- `generated` - Plan ready for user review
- `approved` - User approved, ready to execute
- `rejected` - User rejected, feature goes back to backlog

**Example Data**
```
Id: 880e8400-e29b-41d4-a716-446655440003
FeatureId: 660e8400-e29b-41d4-a716-446655440001
Status: "approved"
Content: "## Implementation Plan\n\n1. Create User model\n2. Add JWT middleware..."
Version: 1
GeneratedAt: 2026-01-28T10:30:00Z
ApprovedAt: 2026-01-28T10:35:00Z
TasksCompleted: 2
TasksTotal: 5
```

---

## Settings Models

### 5. GlobalSettings

User-wide settings that apply across all projects.

**Storage**: JSON file at `~/.agentforge/settings.json`

**Fields**
- `Version` (Integer, Required) - Settings schema version
- `SetupComplete` (Boolean, Default: false) - Whether setup wizard is finished
- `IsFirstRun` (Boolean, Default: true) - First time application is run
- `Theme` (String, Default: "dark") - UI theme (dark, light, system)
- `MaxConcurrency` (Integer, Default: 1) - Max parallel feature executions
- `DefaultModel` (String, Default: "claude-sonnet") - Default AI model
- `CurrentProjectId` (UUID, Optional) - Last opened project

**Example Data**
```
{
  "Version": 1,
  "SetupComplete": true,
  "IsFirstRun": false,
  "Theme": "dark",
  "MaxConcurrency": 2,
  "DefaultModel": "claude-sonnet",
  "CurrentProjectId": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

### 6. ProjectSettings

Project-specific settings that override global defaults.

**Storage**: JSON file at `{projectPath}/.agentforge/settings.json`

**Fields**
- `Version` (Integer, Required) - Settings schema version
- `Theme` (String, Optional) - Project-specific theme override
- `UseWorktrees` (Boolean, Default: false) - Enable git worktree isolation
- `AutoModeEnabled` (Boolean, Default: false) - Enable autonomous execution
- `MaxConcurrentAgents` (Integer, Optional) - Override global concurrency

**Example Data**
```
{
  "Version": 1,
  "Theme": "light",
  "UseWorktrees": false,
  "AutoModeEnabled": false,
  "MaxConcurrentAgents": 1
}
```

---

## Runtime Models (Not Persisted)

### 7. CliStatus

Runtime status of a CLI tool (Claude, Cursor, GitHub).

**Storage**: None (computed on-demand)

**Fields**
- `Installed` (Boolean) - Whether CLI is installed on system
- `Authenticated` (Boolean) - Whether CLI is authenticated
- `Version` (String, Optional) - CLI version string
- `Path` (String, Optional) - Absolute path to CLI executable
- `User` (String, Optional) - Authenticated username (for GitHub CLI)

**Example Data**
```
{
  "Installed": true,
  "Authenticated": true,
  "Version": "1.5.2",
  "Path": "/usr/local/bin/claude",
  "User": null
}
```

---

### 8. AgentMessage

Represents a single message or event from the AI agent during execution.

**Storage**: None (streamed in real-time)

**Fields**
- `Type` (String) - Event type (text, tool_use, tool_result, error)
- `Content` (String) - Message content
- `Timestamp` (DateTime) - When message was received

**Example Data**
```
{
  "Type": "text",
  "Content": "I'll start by creating the User model...",
  "Timestamp": "2026-01-28T11:05:23Z"
}
```

---

## Database Schema Diagram

```
┌─────────────────────────┐
│       Projects          │
├─────────────────────────┤
│ Id (PK)                 │
│ Name                    │
│ Path                    │
│ CreatedAt               │
│ LastOpened              │
│ IsFavorite              │
│ Icon                    │
│ CustomIconPath          │
└───────────┬─────────────┘
            │
            │ 1:N
            │
┌───────────▼─────────────┐
│       Features          │
├─────────────────────────┤
│ Id (PK)                 │
│ ProjectId (FK)          │◄─────┐
│ Title                   │      │
│ Description             │      │
│ Status                  │      │ N:N (dependencies)
│ Priority                │      │
│ BranchName              │      │
│ ModelId                 │      │
│ CreatedAt               │      │
│ StartedAt               │      │
│ CompletedAt             │      │
│ Summary                 │      │
│ Error                   │      │
└───────────┬─────────────┘      │
            │                    │
            │ 1:1                │
            │                    │
┌───────────▼─────────────┐      │
│      PlanSpecs          │      │
├─────────────────────────┤      │
│ Id (PK)                 │      │
│ FeatureId (FK)          │      │
│ Status                  │      │
│ Content                 │      │
│ Version                 │      │
│ GeneratedAt             │      │
│ ApprovedAt              │      │
│ TasksCompleted          │      │
│ TasksTotal              │      │
└─────────────────────────┘      │
                                 │
┌─────────────────────────────┐  │
│   FeatureDependencies       │  │
├─────────────────────────────┤  │
│ FeatureId (FK, PK)          │──┘
│ DependsOnFeatureId (FK, PK) │──┐
└─────────────────────────────┘  │
                                 │
                                 └─ (self-reference to Features)
```

---

## Data Validation Rules

### Project
- `Name`: 1-100 characters, non-empty
- `Path`: Must be absolute path, must exist on filesystem
- `Icon`: If provided, must be valid Lucide icon name

### Feature
- `Description`: Non-empty, 1-5000 characters
- `Status`: Must be one of: backlog, in_progress, waiting_approval, verified, completed, failed
- `Priority`: Integer, -1000 to 1000
- `BranchName`: If provided, valid git branch name format
- `ModelId`: If provided, must be supported model (claude-sonnet, claude-opus, cursor-claude-sonnet, etc.)

### FeatureDependency
- No circular dependencies (Feature A → Feature B → Feature A is invalid)
- Cannot depend on self (FeatureId != DependsOnFeatureId)
- Both features must belong to same project

### PlanSpec
- `Content`: If status is "generated" or "approved", content must not be empty
- `TasksCompleted`: Must be <= TasksTotal
- `ApprovedAt`: Can only be set if status is "approved"

---

## Migration Strategy

### Initial Setup
1. Create Postgres database
2. Run Entity Framework migrations to create tables
3. Create global settings file with defaults
4. Setup wizard helps user configure CLI authentication

### Data Versioning
- GlobalSettings has `Version` field for schema evolution
- ProjectSettings has `Version` field for schema evolution
- Database migrations handle schema changes
- Backward compatibility: Read old versions, write new versions

### Future Enhancements
- **AuditLogs table**: Track all changes to features
- **Users table**: Multi-user support
- **Teams table**: Collaboration features
- **FeatureComments table**: Discussion threads
- **Attachments table**: Images, files attached to features
