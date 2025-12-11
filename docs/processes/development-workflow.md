# Development Workflow

This document describes the development workflow and processes for the TypeScript/React application.

## Getting Started

### Prerequisites

- **Node.js**: v18+ (use nvm to manage versions)
- **npm**: v9+ (comes with Node.js)
- **SQLite**: Latest version (local file-based)
- **Git**: Latest version
- **Docker**: v20+ (for local development)
- **VS Code**: Recommended IDE with extensions

### Required VS Code Extensions

- ESLint
- Prettier
- TypeScript and JavaScript Language Features
- Prisma
- GitLens

### Initial Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/org/repo.git
   cd repo
   ```

2. **Install Dependencies**
   ```bash
   # Frontend
   cd frontend
   npm install
   
   # Backend
   cd ../backend
   npm install
   ```

3. **Setup Environment Variables**
   ```bash
   # Copy example env files
   cp .env.example .env
   # Edit .env with your local configuration
   ```

4. **Setup Database**
   ```bash
   # SQLite is file-based, no Docker needed
   # Database file will be created automatically
   
   # Run migrations
   cd backend
   npx prisma migrate dev
   npx prisma generate
   ```

5. **Start Development Servers**
   ```bash
   # Terminal 1: Backend
   cd backend
   npm run dev
   
   # Terminal 2: Frontend
   cd frontend
   npm run dev
   ```

6. **Verify Setup**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:4000
   - API Docs: http://localhost:4000/api-docs

## Development Process

### Feature Development

1. **Planning**
   - Create issue in GitHub
   - Discuss approach with team
   - Break down into smaller tasks
   - Estimate effort

2. **Branch Creation**
   ```bash
   # Update develop branch
   git checkout develop
   git pull origin develop
   
   # Create feature branch
   git checkout -b feature/user-authentication
   # or
   git checkout -b feature/123-add-search-feature
   ```

3. **Development**
   - Write code following coding standards
   - Write tests as you develop
   - Commit frequently with clear messages
   - Keep commits focused and atomic

4. **Testing**
   - Run tests locally: `npm test`
   - Check linting: `npm run lint`
   - Test manually in browser
   - Ensure all tests pass

5. **Code Review**
   - Push branch to remote
   - Create Pull Request to `develop`
   - Request reviews from team members
   - Address review feedback

6. **Merge**
   - Get at least 2 approvals
   - Ensure CI/CD passes
   - Squash and merge (or merge commit)
   - Delete feature branch

### Bug Fixes

1. **Identify Bug**
   - Reproduce the issue
   - Document steps to reproduce
   - Check if issue already exists

2. **Create Branch**
   ```bash
   git checkout -b fix/login-error-handling
   ```

3. **Fix and Test**
   - Write failing test first (if applicable)
   - Fix the bug
   - Verify fix works
   - Add regression test

4. **Submit PR**
   - Create PR to `develop`
   - Link to issue
   - Get review and merge

### Hotfixes

1. **Create Hotfix Branch from main**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/critical-security-fix
   ```

2. **Fix Issue**
   - Apply fix
   - Test thoroughly
   - Update tests

3. **Merge to Both Branches**
   - Merge to `main` first
   - Merge to `develop`
   - Tag release

## Code Review Guidelines

### Review Criteria

- **Functionality**: Does it work as intended?
- **Code Quality**: Is code clean and maintainable?
- **Tests**: Are there adequate tests?
- **Performance**: Any performance concerns?
- **Security**: Any security vulnerabilities?
- **Documentation**: Is code documented?
- **Style**: Does it follow style guide?

### Review Process

1. **Author Responsibilities**
   - Write clear PR description
   - Link related issues
   - Request specific reviewers
   - Respond to feedback promptly
   - Keep PR focused (one feature/fix)

2. **Reviewer Responsibilities**
   - Review within 24 hours
   - Provide constructive feedback
   - Approve or request changes
   - Test the changes if possible

3. **Approval Requirements**
   - At least 2 approvals for features
   - At least 1 approval for bug fixes
   - CI/CD must pass
   - No blocking comments

## Commit Conventions

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

### Examples

```bash
# Feature
feat(auth): add JWT authentication

Implement JWT-based authentication with refresh tokens.
Add login and register endpoints.

Closes #123

# Bug fix
fix(api): handle null user in getUserById

Return 404 instead of 500 when user not found.

Fixes #456

# Refactor
refactor(components): extract Button component

Move Button component to shared components directory
for better reusability.

# Documentation
docs(readme): update setup instructions

Add Docker setup instructions and environment
variable configuration.
```

## Branch Management

### Branch Naming Conventions

- **Features**: `feature/description` or `feature/issue-number-description`
- **Bug Fixes**: `fix/description` or `fix/issue-number-description`
- **Hotfixes**: `hotfix/description`
- **Releases**: `release/v1.2.0`
- **Docs**: `docs/description`

### Branch Lifecycle

1. **Create**: From `develop` (or `main` for hotfixes)
2. **Develop**: Make commits, push regularly
3. **Review**: Create PR, get approvals
4. **Merge**: Merge to target branch
5. **Delete**: Delete branch after merge

### Branch Protection Rules

- `main`: Protected, requires PR and approvals
- `develop`: Protected, requires PR
- Feature branches: No protection

## Daily Workflow

### Morning Routine

1. Pull latest changes: `git pull origin develop`
2. Check for updates: `npm install` if needed
3. Run tests: `npm test`
4. Check for issues assigned to you

### During Development

1. Create feature branch
2. Make small, focused commits
3. Run tests frequently
4. Push regularly to backup work
5. Create draft PR early for feedback

### End of Day

1. Commit and push all work
2. Update PR if needed
3. Document any blockers
4. Update task status

## For AI Agents

When developing features:
- Always start from `develop` branch (except hotfixes)
- Use descriptive branch names following conventions
- Write clear commit messages using conventional commits
- Run tests and linting before pushing
- Create PRs early for early feedback
- Keep PRs focused (one feature/fix per PR)
- Write tests for new features
- Update documentation when needed
- Follow code review feedback
- Ensure CI/CD passes before merging
- Delete branches after merge

