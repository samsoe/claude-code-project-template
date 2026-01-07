# Project Scratchpad

Use this file to document decisions, analysis, and important findings during development sessions. This helps maintain continuity across conversations and provides a record of why certain choices were made.

## Current Work

### [Date] - [Feature/Task Name]

**Status**: In Progress / Completed / Blocked

**Objective**:
[What are you trying to accomplish?]

**Decisions Made**:
- [Decision 1 and rationale]
- [Decision 2 and rationale]

**Key Findings**:
- [Important discovery about the codebase]
- [Performance consideration]
- [Security concern]

**Next Steps**:
- [ ] [Task 1]
- [ ] [Task 2]
- [ ] [Task 3]

**Blockers**:
- [Any blockers or open questions]

---

## Example Entry

### 2026-01-07 - User Authentication Implementation

**Status**: Completed

**Objective**:
Add JWT-based authentication to the API endpoints

**Decisions Made**:
- Used jsonwebtoken library instead of passport.js for simplicity
- Token expiration set to 24 hours with refresh token support
- Stored refresh tokens in Redis instead of database for performance
- Used bcrypt with 12 salt rounds for password hashing

**Key Findings**:
- Existing middleware structure in src/middleware/ follows a specific pattern
- Auth middleware should be placed at src/middleware/auth.ts for consistency
- Found unused authentication stub code in src/utils/old-auth.js that should be removed
- Security: All endpoints need rate limiting, not just auth endpoints

**Next Steps**:
- [x] Implement JWT generation and verification
- [x] Create auth middleware
- [x] Add refresh token endpoint
- [x] Update all protected routes
- [ ] Add rate limiting to all API endpoints (moved to separate task)
- [x] Write tests for auth flow

**Blockers**:
- None - all blockers resolved

**Notes**:
- Password reset flow will be handled in a separate PR
- Mobile app team needs the token format documented - added to API docs

---

## Branch Analysis

### feature/user-auth

**Files Modified**:
- src/middleware/auth.ts (new)
- src/routes/api.ts
- src/models/user.ts
- tests/auth.test.ts (new)

**Dependencies Added**:
- jsonwebtoken@9.0.2
- bcrypt@5.1.1

**Breaking Changes**:
- None - all new functionality

---

## Architecture Notes

### Authentication Flow
```
1. User logs in with email/password
2. Server validates credentials
3. Server generates JWT access token (24h) and refresh token (7d)
4. Client stores both tokens
5. Client sends access token in Authorization header
6. When access token expires, client uses refresh token to get new access token
7. Refresh tokens are rotated on each use for security
```

### Security Considerations
- Passwords never logged or exposed in responses
- JWT secret stored in environment variable
- Refresh tokens stored in Redis with automatic expiration
- Failed login attempts tracked for rate limiting
- CORS properly configured for production domains

---

## Context Management Notes

### When to Start Fresh
- Context reached 58% after implementing auth + tests
- Documented all findings here before starting new conversation
- Used `/resume` to return to this conversation for documentation updates

### Files to Keep in Context
- src/middleware/auth.ts
- src/routes/api.ts
- src/models/user.ts
- CLAUDE.md (for project conventions)

---

## Tips for Using This Scratchpad

1. **Update regularly**: Don't wait until the end to document
2. **Be specific**: Include file paths, line numbers, and code snippets
3. **Document rationale**: Explain *why* decisions were made
4. **Track blockers**: Make them visible so they don't get forgotten
5. **Link related work**: Reference PRs, issues, or other documentation
6. **Clean up periodically**: Archive old entries to separate files
7. **Use before context compaction**: Document everything important before starting fresh

## Templates

### Quick Decision Log
```
**[Date]**: Decided to [decision]. Rationale: [why]. Alternatives considered: [what else]. Impact: [who/what is affected].
```

### Bug Investigation
```
**Bug**: [description]
**Reproduction**: [steps]
**Root Cause**: [what's causing it]
**Fix**: [what was done]
**Prevention**: [how to avoid in future]
```

### Performance Optimization
```
**Issue**: [what's slow]
**Measurement**: [current performance]
**Changes**: [what was optimized]
**Result**: [new performance]
**Trade-offs**: [any downsides]
```
