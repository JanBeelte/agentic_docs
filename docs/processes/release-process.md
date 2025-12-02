# Release Process

This document describes the process for releasing new versions of the application following semantic versioning.

## Release Types

### Major Release (v2.0.0)

- **When**: Breaking changes, major architectural changes, API incompatibilities
- **Process**:
  1. Create release branch from `develop`: `release/v2.0.0`
  2. Final testing and bug fixes
  3. Update all documentation
  4. Create migration guide
  5. Merge to `main` and tag `v2.0.0`
  6. Deploy to production
  7. Merge back to `develop`

### Minor Release (v1.1.0)

- **When**: New features, backwards-compatible changes
- **Process**:
  1. Create release branch: `release/v1.1.0`
  2. Final testing
  3. Update CHANGELOG
  4. Merge to `main` and tag
  5. Deploy to production
  6. Merge back to `develop`

### Patch Release (v1.0.1)

- **When**: Bug fixes, security patches
- **Process**:
  1. Create hotfix branch from `main`: `hotfix/v1.0.1`
  2. Fix issue and test
  3. Update CHANGELOG
  4. Merge to `main` and tag
  5. Deploy immediately
  6. Merge to `develop`

## Release Checklist

### Pre-Release

- [ ] All tests passing (`npm test`)
- [ ] Code review completed and approved
- [ ] Documentation updated (README, API docs)
- [ ] CHANGELOG.md updated with all changes
- [ ] Version numbers updated in `package.json` (frontend and backend)
- [ ] Database migrations tested
- [ ] Breaking changes documented
- [ ] Migration guide created (if major release)
- [ ] Release notes drafted

### Release

- [ ] Create release branch from `develop`
- [ ] Run full test suite
- [ ] Build artifacts (`npm run build`)
- [ ] Deploy to staging environment
- [ ] Staging verification (smoke tests)
- [ ] Get stakeholder approval
- [ ] Merge release branch to `main`
- [ ] Create git tag (`git tag v1.2.3`)
- [ ] Push tag (`git push origin v1.2.3`)
- [ ] Deploy to production
- [ ] Run database migrations in production
- [ ] Production verification (health checks, smoke tests)

### Post-Release

- [ ] Monitor application metrics (first 30 minutes)
- [ ] Monitor error rates and logs
- [ ] Verify critical functionality
- [ ] Update release notes in GitHub
- [ ] Communicate release to team/users
- [ ] Merge release branch back to `develop`
- [ ] Archive release branch
- [ ] Schedule post-release review

## Version Bumping

### Automated Version Bumping

```bash
# Using npm version (recommended)
npm version patch  # 1.0.0 -> 1.0.1
npm version minor  # 1.0.0 -> 1.1.0
npm version major  # 1.0.0 -> 2.0.0
```

### Manual Version Bumping

Update version in:
- `frontend/package.json`
- `backend/package.json`
- `CHANGELOG.md` (add new version section)

### Version Storage

Versions are stored in:
- `package.json` files (both frontend and backend)
- Git tags (created during release)
- `CHANGELOG.md` (release history)

## Release Process Steps

### 1. Prepare Release Branch

```bash
# Update develop
git checkout develop
git pull origin develop

# Create release branch
git checkout -b release/v1.2.0

# Update version
npm version minor --no-git-tag-version
# Or manually edit package.json
```

### 2. Final Testing

```bash
# Run all tests
npm test

# Run E2E tests
npm run test:e2e

# Build and test locally
npm run build
npm run start
```

### 3. Update Documentation

- Update `CHANGELOG.md` with all changes
- Update `README.md` if needed
- Update API documentation
- Create migration guide if breaking changes

### 4. Deploy to Staging

```bash
# CI/CD will deploy on merge to develop
# Or manually:
git push origin release/v1.2.0
# Merge to develop triggers staging deployment
```

### 5. Production Deployment

```bash
# Merge to main
git checkout main
git merge release/v1.2.0
git push origin main

# Create and push tag
git tag v1.2.0
git push origin v1.2.0

# CI/CD deploys automatically
# Or trigger manual deployment
```

### 6. Post-Deployment

```bash
# Merge back to develop
git checkout develop
git merge release/v1.2.0
git push origin develop

# Delete release branch
git branch -d release/v1.2.0
git push origin --delete release/v1.2.0
```

## Rollback Plan

### Automatic Rollback

CI/CD automatically rolls back if:
- Health check fails after deployment
- Error rate exceeds threshold
- Response time degrades significantly

### Manual Rollback

1. **Identify Bad Deployment**
   ```bash
   git log --oneline
   git tag -l
   ```

2. **Revert Code**
   ```bash
   # Option 1: Revert commit
   git revert <commit-hash>
   git push origin main
   
   # Option 2: Deploy previous tag
   git checkout v1.2.0
   # Deploy this version
   ```

3. **Database Rollback**
   ```bash
   # If migration needs rollback
   npx prisma migrate resolve --rolled-back <migration-name>
   # Or restore from backup
   ```

4. **Verify Rollback**
   - Check health endpoints
   - Verify functionality
   - Monitor metrics

## Release Notes

### Format

```markdown
## [1.2.0] - 2024-01-15

### Added
- New user dashboard
- Search functionality
- Dark mode support

### Changed
- Improved API response times
- Updated authentication flow

### Fixed
- Fixed login redirect issue
- Resolved memory leak in post processing

### Security
- Updated dependencies with security patches
```

### Generation

Release notes are generated from:
- `CHANGELOG.md` entries
- GitHub PR titles and descriptions
- Commit messages (conventional commits)

### Distribution

- GitHub Release page
- Email to users (for major releases)
- In-app notification
- Blog post (for major releases)

## Hotfix Process

For critical production issues:

1. **Create Hotfix Branch**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/critical-bug-fix
   ```

2. **Fix and Test**
   - Fix the issue
   - Write test
   - Test locally

3. **Deploy**
   ```bash
   # Merge to main
   git checkout main
   git merge hotfix/critical-bug-fix
   git tag v1.0.1
   git push origin main --tags
   ```

4. **Merge to Develop**
   ```bash
   git checkout develop
   git merge hotfix/critical-bug-fix
   git push origin develop
   ```

## For AI Agents

When preparing releases:
- Follow semantic versioning strictly
- Update version in both frontend and backend `package.json`
- Update `CHANGELOG.md` with all changes since last release
- Test thoroughly in staging before production
- Create git tags for all releases
- Document breaking changes clearly
- Create migration guides for major releases
- Verify database migrations work correctly
- Monitor application after deployment
- Communicate releases to stakeholders
- Keep release notes user-friendly and clear

