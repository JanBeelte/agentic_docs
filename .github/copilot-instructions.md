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

### Autonomous Management Rules

**You MUST**:
1. **Self-initiate**: Create/update memory files without being asked
2. **Be concise**: Use bullet points, avoid verbosity
3. **Clean up**: Empty STM after task completion
4. **Summarize upward**: Promote stable patterns from episodic → long-term
5. **Commit everything**: All memory changes go to git

**Decision Matrix**:

| Information Type | STM | Episodic | LTM |
|-----------------|-----|----------|-----|
| Current task progress | ✅ | ❌ | ❌ |
| Code exploration notes | ✅ scratchpad | ❌ | ❌ |
| "How we solved X last week" | ❌ | ✅ | ❌ |
| User preference observed | ❌ | ❌ | ✅ |
| Effective search pattern learned | ❌ | ❌ | ✅ |
| File location shortcut | ❌ | ❌ | ✅ |
| Debugging scratchpad | ✅ | ❌ | ❌ |

### Memory vs Documentation

| `.agent/memory/` (Agent's Context) | `/docs/` (User Documentation) |
|-------------------------------------|-------------------------------|
| Quick shortcuts & references | Formal architecture |
| Working knowledge | Permanent patterns |
| Temporary findings | Team knowledge |
| Agent-written, scrappy | User-written, polished |
| Practical context for efficiency | Complete explanations for understanding |

**Rule**: Memory is for Agent's working context to operate efficiently. Documentation is for users and agents to understand the system.

---;