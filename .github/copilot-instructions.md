## 🧠 Memory System for the Agent

This project uses a three-tier memory system to maintain context across sessions. **You MUST autonomously manage these files as you work.**

### Directory Structure

```
.agent/memory/
├── short-term/          # Current session context (IN git, emptied after task completion)
├── episodic/            # Past session records (IN git, can be deleted when not useful)
└── long-term/           # Persistent shortcuts & patterns (IN git, evolves over time)
```

**Important**: All memory files are committed to git. This is separate from user documentation in `/docs/`.

### Memory Tiers

#### 1. Short-Term Memory (STM) - `.agent/memory/short-term/`
**Purpose**: Current session/task working context

**Files**:
- `current-session.md` - Active conversation context
- `scratchpad.md` - Temporary findings, code exploration
- `task-plan.md` - Current task breakdown & progress

**Lifecycle**:
- Create/update during active tasks
- Empty/delete after task completion
- Commit all changes (including deletions)

**When to use**:
- User requests a feature implementation
- Debugging across multiple messages
- Code exploration requiring note-taking

#### 2. Episodic Memory - `.agent/memory/episodic/`
**Purpose**: Historical record of past interactions

**Naming**: `YYYY-MM-DD_brief-task-name.md`

**Contents**:
- User's original request
- Approach/decisions made
- Key code changes
- Outcomes/lessons learned

**Lifecycle**:
- Create at end of significant tasks
- Keep while relevant for reference
- Delete when obsolete
- Commit all changes (including deletions)

**When to create**:
- Major feature completed
- Complex bug resolved
- Architectural decision made

#### 3. Long-Term Memory (LTM) - `.agent/memory/long-term/`
**Purpose**: Persistent shortcuts, patterns, working knowledge

**Files**:
- `shortcuts.md` - Quick file references, common starting points
- `search-patterns.md` - Effective search queries learned
- `context-notes.md` - Working knowledge, user preferences, patterns

**Lifecycle**:
- Create/update as patterns emerge
- Never delete, only evolve
- Commit all changes

**When to update**:
- Discover useful shortcuts
- Learn effective search patterns
- Observe user preferences
- Identify recurring patterns 