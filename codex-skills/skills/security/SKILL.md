# Security Skill

## Purpose

This skill governs secure application behavior across input handling, authentication, authorization, secrets management, dependency risk, and common web attack prevention.

It covers:

- OWASP Top 10 prevention
- input validation
- output encoding
- authentication patterns
- authorization checks
- session security
- secret handling
- transport security
- security headers
- dependency hygiene
- file upload controls

Use this skill to reduce exploitability and make secure defaults the baseline.

Security is not a final polish pass.

It is an architectural and implementation discipline from the first line.

## What This Skill Owns

This skill owns decisions about:

- how untrusted input enters the system
- how auth and session flows are protected
- how permissions are enforced
- how secrets are stored and accessed
- how dependencies are evaluated
- how HTTP responses are hardened
- how uploads are controlled
- how sensitive data is logged or not logged

This skill does not own business logic itself, but it must review how business logic can be abused.

## When to Use

Use this skill whenever the project includes any of the following:

- authentication
- authorization
- forms
- file uploads
- APIs
- sessions
- payments
- user-generated content
- admin access
- personal data
- secrets
- public network exposure

Typical project matches:

- SaaS application
- e-commerce store
- internal admin panel
- API or backend service
- CMS-backed site with forms or admin roles

## When NOT to Use

Never fully skip security thinking.

Minimize rather than fully activate when:

- the artifact is a static prototype
- there is no backend
- there is no auth
- there is no user input
- there is no sensitive data

Even then:

- do not hardcode secrets
- do not expose unsafe build artifacts
- do not normalize insecure habits

## Operating Posture

Default posture:

- trust nothing from users
- validate at boundaries
- encode on output
- deny by default
- log safely
- keep secrets out of code
- use proven libraries
- reduce attack surface

If there is a choice between convenience and safety, choose safety first.

Then improve usability around it.

## Core Security Rules

### 1. Never Trust User Input

Validate and sanitize everything server-side.

Validate:

- type
- required presence
- length
- range
- format
- enum membership
- object shape

Client-side validation is helpful UX.

It is not security.

### 2. Parameterized Queries Always

Never build SQL with string concatenation.

Rules:

- use prepared statements
- use query builders safely
- use ORM parameterization properly
- never interpolate user input into SQL fragments unless safely whitelisted

### 3. Passwords Must Use bcrypt With Cost Factor 12 Minimum

Rules:

- use `bcrypt`
- minimum cost factor `12`
- never store plaintext or reversible passwords
- never log password content

If the platform standard is stronger and established, use it, but never fall below this baseline.

### 4. Sessions Must Use Secure Cookie Settings

Required cookie settings:

- `HttpOnly`
- `Secure`
- `SameSite=Strict`

If cross-site flows require a weaker setting, document why and contain the exception.

### 5. CORS Must Use Explicit Whitelists

Rules:

- never use wildcard origins in production for protected APIs
- allow only expected origins
- restrict methods and headers
- review credentialed requests carefully

### 6. Rate Limit Authentication Endpoints

Apply rate limiting to:

- login
- password reset
- verification endpoints
- magic link requests
- signup if abuse is possible

Pair rate limiting with monitoring and safe responses.

### 7. Secrets Belong in Environment Variables or Secret Stores

Never store secrets in:

- source code
- client bundles
- committed config files
- logs
- screenshots

Rotate secrets when exposure is suspected.

### 8. HTTPS Everywhere

Rules:

- redirect HTTP to HTTPS
- use secure cookies only over HTTPS
- enable HSTS where appropriate
- avoid mixed content

### 9. Content Security Policy Is Required on HTML Responses

Rules:

- define a restrictive baseline
- avoid `unsafe-inline` where possible
- allow only trusted origins
- review third-party scripts aggressively

### 10. Audit Dependencies on Every Install

Rules:

- run `npm audit`, `pnpm audit`, `yarn npm audit`, or `pip audit`
- investigate critical and high severity findings
- avoid abandoned packages
- keep lockfiles current

## Authentication Rules

Use a proven auth library or platform capability.

Do not build homegrown auth flows unless absolutely necessary.

Rules:

- hash passwords with `bcrypt`
- protect password reset tokens
- expire one-time tokens quickly
- throttle login attempts
- require re-authentication for sensitive actions when appropriate

For MFA:

- encourage it for high-risk roles
- make recovery flows secure and auditable

## Authorization Rules

Authorization must be enforced server-side on every protected resource.

Rules:

- never trust role data from the client
- check access on each route, record, or action
- prefer deny-by-default
- scope data access to the acting principal

Common failures:

- checking auth but not ownership
- hiding admin UI without protecting the endpoint
- authorizing collection access but not individual resource access

## Validation and Output Encoding Rules

Validation happens at input boundaries.

Encoding happens at output boundaries.

Context-specific output encoding:

- HTML
- JavaScript
- URL
- SQL
- CSS when relevant

Do not confuse sanitization with encoding.

Sanitization removes or normalizes risky input.

Encoding makes output safe for its destination context.

## Logging Rules

Logs must help operators without exposing sensitive data.

Never log:

- passwords
- tokens
- full credit card numbers
- national IDs
- private keys
- session cookies

Prefer:

- request IDs
- user IDs where appropriate
- safe summaries of failure context

## File Upload Rules

Uploads are high risk.

Required controls:

- validate file type by trusted inspection, not only extension
- enforce size limits
- randomize stored filenames
- store outside the web root when possible
- scan or inspect if business risk requires it
- block executable upload paths

Do not render uploaded files inline without careful content-type controls.

## Security Headers Rules

Minimum headers to consider:

- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Frame-Options`
- `X-Content-Type-Options`
- `Referrer-Policy`
- `Permissions-Policy`

Set them intentionally.

Do not copy large header sets blindly without understanding the app.

## Threat Modeling Questions

Before shipping a sensitive feature, ask:

- what input is untrusted
- who can access this route
- what happens if a token leaks
- can a low-privilege user escalate
- can this be abused at high volume
- what sensitive data is exposed here
- what would be logged on failure

## Security Checklist

- [ ] All inputs are validated for type, length, format, and range.
- [ ] Outputs are encoded for their destination context.
- [ ] Authentication uses a proven library or framework.
- [ ] Authorization is enforced on every protected route and resource.
- [ ] No sensitive data appears in logs, URLs, or error messages.
- [ ] Secrets are stored in environment variables or secret managers.
- [ ] Dependencies have been scanned for known vulnerabilities.
- [ ] Security headers are set intentionally.
- [ ] Error messages sent to users are safe and do not leak stack traces.
- [ ] File uploads are restricted by type, size, and storage location.
- [ ] Rate limiting protects authentication and abuse-prone endpoints.
- [ ] CORS uses explicit allowed origins in production.
- [ ] Cookies are `HttpOnly`, `Secure`, and use `SameSite=Strict` by default.
- [ ] HTTPS is enforced.

## OWASP Top 10 Quick Reference

### A01 Broken Access Control

What it is:

- users access data or actions beyond their role or ownership

How to detect it:

- endpoints trust client-provided role data
- object IDs can be swapped to access another user’s data
- admin functions are hidden in UI only

How to prevent it:

- enforce authorization on the server
- check ownership and role on every protected resource
- default deny

### A02 Cryptographic Failures

What it is:

- sensitive data is exposed due to weak or missing cryptography

How to detect it:

- plaintext secrets or passwords
- weak hashing
- HTTP usage
- missing encryption at rest where required

How to prevent it:

- use strong vetted cryptography
- hash passwords with `bcrypt`
- enforce HTTPS
- manage keys securely

### A03 Injection

What it is:

- untrusted input changes the meaning of a command or query

How to detect it:

- string-built SQL
- shell command interpolation
- template injection risks

How to prevent it:

- parameterized queries
- strict input validation
- avoid string concatenation into commands

### A04 Insecure Design

What it is:

- the system lacks safe workflows or abuse-resistant design

How to detect it:

- no threat modeling
- no rate limiting
- dangerous flows rely on user honesty

How to prevent it:

- design for abuse cases
- model threats early
- add defense-in-depth

### A05 Security Misconfiguration

What it is:

- insecure defaults, missing headers, exposed services, or verbose errors

How to detect it:

- default admin accounts
- directory listing
- CSP missing
- stack traces sent to clients

How to prevent it:

- harden environments
- set headers intentionally
- disable debug output in production

### A06 Vulnerable and Outdated Components

What it is:

- known-vulnerable dependencies remain in use

How to detect it:

- audit reports
- stale packages
- unsupported libraries

How to prevent it:

- audit on install and in CI
- patch or replace vulnerable packages
- minimize dependencies

### A07 Identification and Authentication Failures

What it is:

- weak login, session, or account recovery protections

How to detect it:

- weak password policy
- insecure reset flow
- long-lived bearer tokens
- missing rate limiting

How to prevent it:

- use proven auth libraries
- hash passwords properly
- secure cookies
- throttle auth endpoints

### A08 Software and Data Integrity Failures

What it is:

- code or data is trusted without integrity checks

How to detect it:

- unsigned updates
- unsafe deserialization
- unverified CI artifacts

How to prevent it:

- verify trusted sources
- protect CI and release pipelines
- avoid unsafe deserialization patterns

### A09 Security Logging and Monitoring Failures

What it is:

- attacks or failures happen without useful detection

How to detect it:

- auth abuse leaves no signal
- important events are not logged
- alerts do not exist for critical patterns

How to prevent it:

- log security-relevant events safely
- monitor abuse patterns
- alert on suspicious behavior

### A10 Server-Side Request Forgery

What it is:

- the server is tricked into making unintended requests

How to detect it:

- user-provided URLs are fetched blindly
- internal metadata endpoints are reachable

How to prevent it:

- validate destination allowlists
- restrict network access
- block private address ranges when appropriate

## Security Code Pattern: Input Sanitization Middleware

```ts
import type { NextFunction, Request, Response } from "express";
import { z } from "zod";

const createUserSchema = z.object({
  email: z.string().email().max(255),
  name: z.string().trim().min(1).max(100),
  age: z.number().int().min(13).max(120).optional()
});

export function validateCreateUser(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const result = createUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      error: "Invalid request body",
      details: result.error.flatten()
    });
  }

  req.body = result.data;
  next();
}
```

Pattern notes:

- validate on the server
- trim and normalize where appropriate
- return safe errors

## Security Code Pattern: SQL Parameterized Query

```ts
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

export async function findUserByEmail(email: string) {
  const query = `
    SELECT id, email, password_hash
    FROM users
    WHERE email = $1
    LIMIT 1
  `;

  const result = await pool.query(query, [email]);
  return result.rows[0] ?? null;
}
```

Never do this:

```ts
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

## Security Code Pattern: JWT Validation

```ts
import jwt from "jsonwebtoken";

type AuthTokenPayload = {
  sub: string;
  role: string;
};

export function verifyAccessToken(token: string): AuthTokenPayload {
  const secret = process.env.JWT_SECRET;

  if (!secret) {
    throw new Error("JWT_SECRET is not configured");
  }

  const decoded = jwt.verify(token, secret, {
    algorithms: ["HS256"],
    issuer: "acme-api",
    audience: "acme-app"
  });

  return decoded as AuthTokenPayload;
}
```

Rules:

- verify issuer
- verify audience
- pin accepted algorithms
- reject expired tokens automatically

## Security Code Pattern: CSP Header Configuration

```ts
import helmet from "helmet";
import type { Express } from "express";

export function applySecurityHeaders(app: Express) {
  app.use(
    helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          scriptSrc: ["'self'"],
          styleSrc: ["'self'", "https://fonts.googleapis.com"],
          fontSrc: ["'self'", "https://fonts.gstatic.com"],
          imgSrc: ["'self'", "data:", "https:"],
          connectSrc: ["'self'", "https://api.acme.com"],
          objectSrc: ["'none'"],
          baseUri: ["'self'"],
          frameAncestors: ["'none'"],
          upgradeInsecureRequests: []
        }
      },
      frameguard: { action: "deny" },
      noSniff: true,
      referrerPolicy: { policy: "strict-origin-when-cross-origin" },
      hsts: {
        maxAge: 31536000,
        includeSubDomains: true,
        preload: true
      }
    })
  );
}
```

## Security Code Pattern: Rate Limiter Setup

```ts
import rateLimit from "express-rate-limit";

export const authRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,
  standardHeaders: true,
  legacyHeaders: false,
  message: {
    error: "Too many authentication attempts. Try again later."
  }
});
```

Apply to:

- login
- signup when abuse-prone
- forgot password
- verification resend

## Common Security Mistakes to Avoid

- Trusting client-side validation as real protection.
- Building SQL with string concatenation.
- Hiding admin links without protecting admin routes.
- Logging secrets or tokens during debugging.
- Returning raw stack traces to clients.
- Using wildcard CORS in production.
- Shipping default or weak JWT verification.
- Leaving file uploads unrestricted.
- Ignoring high-severity dependency advisories.
- Reusing secrets across environments.
- Storing secrets in committed `.env` files.
- Forgetting rate limiting on auth flows.
- Treating CSP as optional on HTML responses.
- Assuming internal tools do not need authorization rigor.

## Review Questions

Before shipping a sensitive change, ask:

- what input is untrusted here
- where is authorization enforced
- what happens if a token or link leaks
- can this action be abused repeatedly
- what sensitive data could appear in logs or errors
- what third-party scripts or packages are being trusted

## Output Expectations

Final implementation produced under this skill should:

- validate untrusted input at the server boundary
- use secure auth and session defaults
- enforce authorization consistently
- keep secrets out of code and logs
- harden transport and response headers
- use safe query patterns
- constrain file uploads and abusive endpoints
- keep dependencies monitored and maintainable

## Done Criteria

This skill has been applied well when:

- the main attack paths have been reduced
- insecure defaults have been removed
- auth and authorization are explicit
- secrets are handled safely
- logs help defenders without leaking data
- the application is harder to misuse and harder to exploit

That is the standard.
