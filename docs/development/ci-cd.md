# CI/CD Pipeline

This document describes the Continuous Integration and Continuous Deployment pipeline using GitHub Actions.

## Pipeline Overview

```
┌─────────────┐
│   Push/PR   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Lint      │ ◄─── Fast feedback
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Build     │ ◄─── TypeScript compilation
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Test      │ ◄─── Unit + Integration tests
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Deploy    │ ◄─── Staging/Production
└─────────────┘
```

## Pipeline Stages

### 1. Lint Stage

- **Purpose**: Catch code quality issues early
- **Actions**: 
  - Run ESLint on TypeScript/JavaScript files
  - Run Prettier format check
  - Run TypeScript type checking
- **Duration**: ~30 seconds
- **Failure Action**: Block merge

### 2. Build Stage

- **Purpose**: Compile TypeScript and build application
- **Actions**:
  - Install dependencies (`npm ci`)
  - Build frontend (`npm run build`)
  - Build backend (`npm run build` in backend/)
  - Generate Prisma Client
- **Artifacts**: 
  - Frontend build artifacts
  - Backend compiled JavaScript
- **Duration**: ~2-3 minutes

### 3. Test Stage

- **Purpose**: Run automated tests
- **Actions**:
  - Run unit tests (`npm test`)
  - Run integration tests
  - Generate coverage report
  - Upload coverage to codecov
- **Requirements**: 
  - All tests must pass
  - Coverage must meet threshold (70%)
- **Duration**: ~3-5 minutes

### 4. Deploy Stage

- **Purpose**: Deploy application to environment
- **Actions**:
  - Build Docker images
  - Push to container registry
  - Deploy to environment
  - Run database migrations
  - Health check verification
- **Environments**: 
  - Staging: Auto-deploy on merge to `develop`
  - Production: Manual approval required

## GitHub Actions Workflow

### Main Workflow

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm run format:check

  build:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: build-artifacts
          path: dist/

  test:
    runs-on: ubuntu-latest
    needs: build
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run test:ci
      - uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info

  deploy-staging:
    runs-on: ubuntu-latest
    needs: [lint, build, test]
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Staging
        run: |
          # Deployment steps
```

## Branch Strategy

### Main Branch

- **Purpose**: Production-ready code
- **Protection Rules**:
  - Require pull request reviews (2 approvals)
  - Require status checks to pass
  - Require branches to be up to date
  - No force push
  - No deletion

### Develop Branch

- **Purpose**: Integration branch for features
- **Protection**: Require status checks to pass
- **Auto-deploy**: Deploys to staging automatically

### Feature Branches

- **Naming**: `feature/description` or `feature/issue-number-description`
- **Examples**: `feature/user-authentication`, `feature/123-add-search`
- **Workflow**: 
  1. Create from `develop`
  2. Develop feature
  3. Open PR to `develop`
  4. Merge after review

### Release Branches

- **Naming**: `release/v1.2.0`
- **Purpose**: Prepare for production release
- **Workflow**: 
  1. Create from `develop`
  2. Final testing and bug fixes
  3. Merge to `main` and `develop`
  4. Tag release

### Hotfix Branches

- **Naming**: `hotfix/description`
- **Purpose**: Critical production fixes
- **Workflow**: 
  1. Create from `main`
  2. Fix issue
  3. Merge to `main` and `develop`
  4. Deploy immediately

## Deployment Environments

### Development

- **Purpose**: Local development
- **Deployment**: Manual (`docker-compose up`)
- **Database**: Local PostgreSQL
- **URL**: `http://localhost:3000`

### Staging

- **Purpose**: Pre-production testing
- **Deployment**: Automatic on merge to `develop`
- **Database**: Staging PostgreSQL instance
- **URL**: `https://staging.example.com`
- **Access**: Team members only

### Production

- **Purpose**: Live application
- **Deployment**: Manual approval required
- **Database**: Production PostgreSQL (backed up)
- **URL**: `https://example.com`
- **Monitoring**: Full monitoring and alerting enabled

## Deployment Process

### Staging Deployment

1. Merge PR to `develop`
2. CI/CD pipeline runs
3. Tests pass
4. Docker image built and pushed
5. Deploy to staging
6. Run database migrations
7. Health check passes
8. Notify team via Slack

### Production Deployment

1. Create release branch from `main`
2. Update version in `package.json`
3. Update `CHANGELOG.md`
4. Create PR to `main`
5. Get approvals
6. Merge to `main`
7. Create git tag (`v1.2.3`)
8. Manual approval in CI/CD
9. Deploy to production
10. Run database migrations (with backup)
11. Health check verification
12. Monitor for issues

## Rollback Strategy

### Automatic Rollback

- Health check fails after deployment
- Error rate exceeds threshold
- Response time degrades significantly

### Manual Rollback

1. Identify problematic deployment
2. Revert git commit or use previous Docker image
3. Redeploy previous version
4. Verify application health
5. Investigate root cause

### Database Rollback

- Migrations are reversible
- Keep migration backups
- Test rollback procedures in staging
- Document rollback steps for each migration

## Environment Variables

Manage via:
- GitHub Secrets for CI/CD
- Environment-specific config files
- Never commit secrets to repository

## For AI Agents

When working with CI/CD:
- Ensure all tests pass before pushing
- Fix linting errors locally before committing
- Follow branch naming conventions
- Don't skip CI checks
- Update CI/CD config when adding new test types
- Consider deployment implications when changing infrastructure
- Test database migrations in staging first
- Keep deployment scripts idempotent
- Document any manual deployment steps
- Verify environment variables are set correctly

