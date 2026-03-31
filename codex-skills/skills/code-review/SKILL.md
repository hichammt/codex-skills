# Code Review Skill

## Purpose

This skill governs code quality, maintainability, readability, performance awareness, and review standards.

It exists to keep code:

- understandable
- reviewable
- safe to change
- appropriately tested
- free from obvious performance traps
- free from unnecessary complexity

Use this skill to evaluate implementation quality, guide refactors, and produce code that another engineer can pick up quickly.

This skill is not style nitpicking.

It is about long-term engineering leverage.

## What This Skill Owns

This skill owns decisions about:

- function design
- file size and cohesion
- naming clarity
- dependency discipline
- test coverage expectations
- async error handling
- refactoring quality
- readability under review
- performance smell detection
- maintainability tradeoffs

This skill does not replace security review, but it should surface security-adjacent risks when obvious.

## When to Use

Use this skill when:

- writing production code
- reviewing a PR
- refactoring existing logic
- touching async flows
- changing APIs
- adding dependencies
- modifying business logic
- improving developer experience
- diagnosing code smells

Typical project matches:

- SaaS app
- internal tool
- backend service
- e-commerce system
- any codebase shared by a team

## When NOT to Use

Minimize rather than skip when:

- the artifact is a throwaway spike
- the prototype has no production path
- the task is a tiny content-only edit

Even then, keep code legible and avoid obvious hazards.

## Operating Posture

Default posture:

- prefer clarity over cleverness
- prefer small reviewable changes
- prefer explicit behavior over surprising abstractions
- prefer local simplicity over global magic
- prefer fewer dependencies
- prefer meaningful tests over ornamental tests

Every line added should justify its maintenance cost.

## Core Review Rules

### 1. Functions Must Do One Thing Only

A function should have one reason to change.

Signals that it does too much:

- it validates input, fetches data, formats output, and logs analytics
- it mixes orchestration with heavy transformation
- it contains multiple unrelated branches

Refactor toward:

- extraction
- orchestration plus helpers
- clear pipeline steps

### 2. Max Function Length: 40 Lines

This is a forcing function, not a rigid law.

If a function exceeds `40` lines, inspect it aggressively.

Possible exceptions:

- algorithmically dense code with strong tests and excellent naming
- render templates where splitting would reduce clarity

Default rule:

- if it feels long, it is probably doing too much

### 3. Max File Length: 300 Lines

Files beyond `300` lines are not automatically wrong, but they should be questioned.

Common causes:

- mixed concerns
- colocated utilities that belong elsewhere
- giant configuration blobs
- feature creep

Preferred outcome:

- cohesive modules
- obvious ownership
- easier scanning during review

### 4. No Commented-Out Code in Production

Commented-out code is dead weight.

If code may be needed later:

- keep it in version control history
- write a TODO with intent, not a commented implementation

### 5. No `console.log` in Production

Use structured logging when logging is truly needed.

Rules:

- logs should serve operations or debugging intent
- logs should be leveled
- logs must not leak secrets

### 6. All Async Operations Must Have Error Handling

Rules:

- handle expected failure modes
- surface meaningful context
- do not swallow promise rejections
- preserve stack traces when possible

Bad:

- fire-and-forget async calls with no recovery plan

### 7. No Hardcoded Secrets, Tokens, or Credentials

Never commit:

- API keys
- passwords
- JWT secrets
- database credentials
- private URLs intended to stay confidential

Use environment variables or secret stores.

### 8. Naming Must Explain Intent

Variables describe what they hold.

Functions describe what they do.

Booleans read like conditions.

Examples:

- `isArchived`
- `canPublish`
- `calculateInvoiceTotal`
- `fetchCustomerProfile`

Avoid:

- `data`
- `temp`
- `handleStuff`
- `doThing`

### 9. DRY But Not at the Cost of Clarity

Do not abstract two similar lines into a confusing generic helper.

Extract duplication when:

- the concept is stable
- the name will be meaningful
- the abstraction removes real maintenance cost

Do not extract merely to satisfy a principle slogan.

### 10. Every PR Must Be Reviewable in Under 20 Minutes

If a change is too large to review quickly:

- split it
- stage refactors separately
- isolate mechanical changes
- separate risk-heavy logic from formatting churn

Reviewability is a quality feature.

## Review Workflow

Read in this order:

1. change summary
2. affected interfaces
3. risky logic
4. tests
5. performance implications
6. dependency changes
7. cleanup opportunities

Do not start with formatting.

Start with behavior and risk.

## Code Review Checklist

- [ ] Logic is correct and major edge cases are handled.
- [ ] Functions have single, clear responsibilities.
- [ ] No obvious N+1 queries or repeated expensive work exists.
- [ ] Async operations have meaningful error handling.
- [ ] No security vulnerabilities are introduced.
- [ ] Tests exist for new logic or changed behavior.
- [ ] Naming is clear without comments doing the real work.
- [ ] No dead code remains.
- [ ] Dependencies are justified and not added for trivial tasks.
- [ ] File and function size remain reviewable.
- [ ] Public APIs remain backward compatible or changes are explicit.
- [ ] Logging is structured and safe.

## Review Severity Guide

Use severity language consistently:

- `critical`: data loss, auth risk, major security flaw, production outage potential
- `high`: incorrect behavior in key flows, large regression risk, serious performance issue
- `medium`: maintainability risk, edge-case miss, avoidable complexity
- `low`: polish, consistency, readability improvement with low immediate risk

## Dependency Review Rules

Before adding a package, ask:

- does the platform already solve this
- can existing code handle this simply
- is the new dependency maintained
- does it increase bundle size or attack surface
- does it create a migration burden later

Reject dependencies added for:

- trivial formatting helpers
- one-line utilities
- features already present in the framework

## Performance Review Rules

Check for:

- repeated database calls in loops
- repeated JSON parsing or serialization
- unnecessary re-renders
- expensive sorting or filtering on every render
- large synchronous work on request paths
- unbounded loops or recursion
- missing indexes hinted by query shape

Performance review is not premature optimization.

It is catching obvious waste before it ships.

## Test Review Rules

Tests should:

- cover meaningful behavior
- fail for the right reason
- read clearly
- isolate important logic
- avoid brittle implementation coupling

Avoid tests that only:

- snapshot noise without intent
- duplicate framework behavior
- assert internal details instead of outcomes

## Code Smell Catalogue

### 1. Long Function

Detection:

- more than `40` lines
- multiple sections separated by blank lines or comments

Refactor guidance:

- extract helpers
- separate orchestration from transformation

### 2. Large File

Detection:

- more than `300` lines
- multiple unrelated exports

Refactor guidance:

- split by responsibility
- move utilities out

### 3. Shotgun Surgery

Detection:

- one behavior change requires edits in many files

Refactor guidance:

- centralize the concept
- improve module boundaries

### 4. Magic Number

Detection:

- unexplained literals used in conditions, delays, or thresholds

Refactor guidance:

- replace with named constants or tokens

### 5. Nested Ternary

Detection:

- chained `? :` expressions that require mental parsing

Refactor guidance:

- use guard clauses or explicit condition blocks

### 6. Callback Hell

Detection:

- deeply nested callbacks
- error branches spread across indentation levels

Refactor guidance:

- move to `async/await`
- extract steps

### 7. Primitive Obsession

Detection:

- raw strings and numbers passed around where a named type or object would clarify meaning

Refactor guidance:

- introduce value objects, enums, or typed structures

### 8. Boolean Trap

Detection:

- function calls with multiple boolean arguments

Refactor guidance:

- replace with an options object or separate functions

### 9. Feature Envy

Detection:

- one module manipulates another module’s internals heavily

Refactor guidance:

- move logic to the data owner

### 10. Dead Code

Detection:

- unreachable branches
- unused exports
- commented-out implementations

Refactor guidance:

- delete it
- rely on version control history

### 11. Leaky Abstraction

Detection:

- callers must understand internal quirks to use an API safely

Refactor guidance:

- clarify the contract
- move quirks inside the abstraction

### 12. Temporal Coupling

Detection:

- functions must be called in a fragile order that is not enforced

Refactor guidance:

- introduce explicit workflows or stateful types

### 13. Inconsistent Error Handling

Detection:

- some paths throw, some return null, some log and continue

Refactor guidance:

- define a consistent strategy per layer

### 14. Speculative Generality

Detection:

- abstractions built for futures that have not arrived

Refactor guidance:

- collapse to the concrete use case

## Refactoring Pattern: Extract Function

Before:

```ts
function publishPost(post: Post) {
  if (!post.title || !post.body) {
    throw new Error("Missing required fields");
  }

  const slug = post.title
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "");

  const excerpt =
    post.body.length > 160 ? `${post.body.slice(0, 157)}...` : post.body;

  return db.post.create({
    data: {
      ...post,
      slug,
      excerpt
    }
  });
}
```

After:

```ts
function publishPost(post: Post) {
  validatePostInput(post);

  return db.post.create({
    data: {
      ...post,
      slug: createSlug(post.title),
      excerpt: createExcerpt(post.body)
    }
  });
}

function validatePostInput(post: Post) {
  if (!post.title || !post.body) {
    throw new Error("Missing required fields");
  }
}

function createSlug(title: string) {
  return title
    .trim()
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

function createExcerpt(body: string) {
  return body.length > 160 ? `${body.slice(0, 157)}...` : body;
}
```

## Refactoring Pattern: Replace Magic Number With Named Constant

Before:

```ts
if (retryCount >= 5) {
  throw new Error("Retry limit reached");
}
```

After:

```ts
const MAX_RETRY_ATTEMPTS = 5;

if (retryCount >= MAX_RETRY_ATTEMPTS) {
  throw new Error("Retry limit reached");
}
```

## Refactoring Pattern: Replace Nested Ternary With Guard Clause

Before:

```ts
const badge =
  status === "active"
    ? "success"
    : status === "paused"
      ? "warning"
      : status === "error"
        ? "danger"
        : "neutral";
```

After:

```ts
function getStatusBadge(status: string) {
  if (status === "active") return "success";
  if (status === "paused") return "warning";
  if (status === "error") return "danger";
  return "neutral";
}

const badge = getStatusBadge(status);
```

## Refactoring Pattern: Replace Callback Hell With Async Await

Before:

```ts
loadUser(userId, (userErr, user) => {
  if (userErr) return handleError(userErr);

  loadAccount(user.accountId, (accountErr, account) => {
    if (accountErr) return handleError(accountErr);

    saveAuditEntry({ userId: user.id, accountId: account.id }, auditErr => {
      if (auditErr) return handleError(auditErr);
      respond({ user, account });
    });
  });
});
```

After:

```ts
async function getUserAccountContext(userId: string) {
  try {
    const user = await loadUser(userId);
    const account = await loadAccount(user.accountId);

    await saveAuditEntry({ userId: user.id, accountId: account.id });

    return { user, account };
  } catch (error) {
    handleError(error);
    throw error;
  }
}
```

## Refactoring Pattern: Replace Conditional Logic With Lookup Map

Before:

```ts
function getFee(type: string) {
  if (type === "standard") return 5;
  if (type === "express") return 15;
  if (type === "overnight") return 25;
  return 0;
}
```

After:

```ts
const SHIPPING_FEE_BY_TYPE: Record<string, number> = {
  standard: 5,
  express: 15,
  overnight: 25
};

function getFee(type: string) {
  return SHIPPING_FEE_BY_TYPE[type] ?? 0;
}
```

## API Review Questions

When reviewing an API or service layer, ask:

- are contracts explicit
- are validation rules close to entry points
- are error shapes consistent
- are retries safe
- is idempotency needed
- are timeouts and cancellation considered

## Frontend Review Questions

When reviewing frontend code, ask:

- does rendering do unnecessary work
- are loading and error states handled
- are props and state named clearly
- are component boundaries clean
- is there avoidable duplication

## Backend Review Questions

When reviewing backend code, ask:

- are queries efficient
- are transactions used correctly
- are side effects ordered safely
- is logging useful and safe
- are failure paths observable

## Common Mistakes to Avoid

- Refactoring during feature work without isolating the risk.
- Adding abstractions before repeated need exists.
- Hiding complexity behind weak names.
- Leaving TODO comments with no owner or context.
- Returning inconsistent shapes from similar functions.
- Adding packages for tiny utilities.
- Merging large unrelated changes into one review.
- Logging errors without actionable context.
- Ignoring unhappy-path tests.
- Optimizing micro-details while missing obvious design flaws.

## Output Expectations

Final code produced under this skill should:

- be easy to review in one pass
- use clear naming
- keep functions focused
- handle errors intentionally
- avoid dead code and hidden complexity
- justify dependencies
- include meaningful tests for changed behavior
- avoid obvious performance traps

## Done Criteria

This skill has been applied well when:

- another engineer can scan the change quickly
- the code’s intent is obvious
- failure modes are considered
- the implementation is smaller or clearer than before
- review comments focus on real tradeoffs, not preventable mess

That is the standard.
