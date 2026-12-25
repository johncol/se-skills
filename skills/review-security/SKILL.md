---
name: review-security
description: 'Review code changes for security: access control and tenant isolation, authentication, sessions, OAuth and JWT, injection and XSS, SSRF, redirects and webhooks, CORS and CSP, secrets and data exposure, cryptography, file uploads, race conditions and rate limits, dependencies and supply chain, containers and infrastructure as code, and LLM features. Use when asked to review security in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: security

Judge whether an attacker could use the change to read, change, or break something they should not. Good code checks every caller on the server, treats all outside input as hostile, exposes only what is needed, and fails closed.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at application code in any language, scripts, config, dependency manifests and lockfiles, CI workflows, Dockerfiles, and infrastructure as code. Removed lines count too: a deleted check can be the bug.
2. **Check what the repo uses** before suggesting anything:
   - Exposure: trace each suspect path before you flag it. Name the source an attacker controls, the sensitive operation it reaches, and the control that is missing. Look for that control in middleware, callers, and framework defaults first. If you cannot say who attacks, how, and what they gain, leave it out.
   - Versions: the frameworks, auth, crypto, and parsing libraries in the change; check their published advisories. Package manager gates: npm `min-release-age` 11.10, and install scripts blocked by default from 12.0 (`allowScripts` lists the exceptions); pnpm `minimumReleaseAge` 10.16; Yarn `npmMinimalAgeGate` 4.10.
   - Config: the existing auth middleware, permission helpers, validation schemas, sanitizers, HTTP client, secret store, and security headers. Suggest these before new ones.
   - Lint: which scanners run in CI (CodeQL, Semgrep, secret scanning, dependency audit, `eslint-plugin-security`, container or infrastructure scanners). Their silence does not prove that code is safe.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** an attacker can exploit it as written, or a secret is exposed. E.g. a record loaded by id with no owner check; an endpoint that changes data with no authentication; request input built into a query or shell command; unsanitized user HTML on a page; a server request to any URL the user sends; a real credential in code or a client bundle; a token accepted without verifying its signature; a new package that runs an unexpected install script.
- **P2:** needs another weakness to exploit, or a sensitive path lacks a standard defence. E.g. a session cookie without `HttpOnly`; no CSRF defence on a cookie-authenticated change; an open redirect; login or reset with no rate limit; password hashing below the minimums; tokens or personal data in logs; a production container that runs as root.
- **P3:** hardening with little direct risk. E.g. a missing `X-Content-Type-Options` header; a response that reveals the server version; a base image without a digest.

## Checklist

**Access control**
- Every endpoint, Server Function, resolver, job, and message handler checks who the caller is and what they may do, on the server. The default is to deny.
- Records are loaded with the owner or tenant in the query, not by id alone. Lists, exports, search, and nested resolvers apply the same filter.
- User, role, and tenant come from the session or verified token, never from the body, query, or a client header.
- Writes accept a fixed list of fields, so callers cannot set `role`, `ownerId`, or `price`.
- Sensitive values such as prices, totals, and discounts are computed on the server.
- State changes check that the caller may make that change (e.g. approve, refund).
- Caches of per-user data include the user or tenant in the key.
- Checks are not removed, reordered, or skipped on error by the change.

**Authentication and sessions**
- Session ids are random, change at login and privilege change, and are invalidated on the server at logout.
- Session cookies set `HttpOnly`, `Secure`, `SameSite`, and `Path=/`, with the `__Host-` prefix where possible.
- State changes never use `GET`. Requests authenticated by cookie check a CSRF token, or `Origin` or `Sec-Fetch-Site`; `SameSite` is not the only defence.
- JWT verification fixes the allowed algorithms, and checks the signature, `iss`, `aud`, and `exp`. Decoding a token is not verifying it.
- OAuth uses the authorization code flow with PKCE, an exact `redirect_uri` match, and verified `state` or `nonce`.
- Reset, invite, and one-time codes are random, single-use, short-lived, and stored hashed.
- Responses and timing do not reveal whether an account exists.
- Passwords are at least 15 characters when they are the only factor (8 with a second one), are checked against known leaked passwords, and have no composition rules or forced rotation.
- Tokens that grant access are not kept in `localStorage`.

**Injection**
- Database queries use parameters. Column names and sort order come from a fixed list. NoSQL filters get plain values, not objects from the request.
- Commands run with an argument array and no shell. Input cannot be read as an option (`--` before it).
- Templates, `eval`, and dynamic imports never take their source from user input.
- HTML from users or a CMS is sanitized before it is rendered, and user-supplied URLs allow only safe schemes. Data embedded in a `<script>` tag escapes `<`.
- File paths built from input are resolved and stay inside the base folder. Archive entries are checked the same way.
- Untrusted data is not deserialized into objects (`pickle`, unsafe YAML loaders, native serializers). XML parsers have external entities off.
- Merge and set helpers reject `__proto__`, `constructor`, and `prototype`.
- Line breaks are removed from input that goes into headers or plain-text logs.
- Input is validated on the server against a schema, whatever the client checks.

**Requests, redirects, and browser boundaries**
- Server requests to user-supplied URLs use a host allow-list. Without one, they block private, loopback, and link-local addresses after DNS lookup, and again on each redirect.
- Redirect targets are relative paths or allow-listed origins, and `//host` and backslash forms are rejected.
- Webhooks verify the signature over the raw body, reject old timestamps, and ignore repeated events.
- CORS uses an explicit list of origins. It never reflects any origin, or allows `null`, together with credentials.
- The CSP is not loosened with `unsafe-inline`, `unsafe-eval`, or wildcards. Pages with sensitive actions cannot be framed.
- `postMessage` receivers check `event.origin` exactly, and senders name the target origin.
- Third-party scripts are few, trusted, and have `integrity` when their version is fixed.
- Authenticated responses are not stored by shared caches (`Cache-Control: private` or `no-store`).

**Secrets, data exposure, and cryptography**
- No real credentials in code, tests, config, or docs. When you find one, report its type and location but never its value, and say that it must be rotated, because git history keeps it.
- Client bundles, public environment variables (`NEXT_PUBLIC_`, `VITE_`), and server-rendered state hold only public values.
- Responses return only the fields the caller needs, not whole database rows.
- Errors shown to users have no stack traces, queries, or internal paths. Logs, analytics, and URLs hold no secrets or personal data.
- Security tokens come from a cryptographic random source, never `Math.random()`. Secrets and signatures are compared in constant time.
- Passwords use Argon2id (at least 19 MiB and 2 iterations), scrypt (N=2^17, r=8, p=1), or, in older systems, bcrypt (cost 10 or more, and it reads only 72 bytes). PBKDF2-HMAC-SHA256 needs 600,000 iterations.
- Encryption uses AES-GCM or ChaCha20-Poly1305 with a fresh nonce for each message, and keys come from a secret store.
- TLS certificate checks are never turned off (`rejectUnauthorized: false`).

**Abuse, races, and limits**
- Login, reset, code checks, search, exports, email or SMS, and paid API calls have rate limits.
- Balances, stock, coupons, and one-time tokens are checked and changed in one atomic step, not read and then written. Payments and orders can be retried safely.
- Request size, page size, nesting depth, and query complexity have limits. Outbound calls have timeouts.
- User input does not reach a regular expression that can backtrack without limit, or an unbounded loop or allocation.
- Uploads check size and real file type, get a generated name, and are stored outside the web root. SVG and HTML uploads are not served from the app's own origin. Decompression has a size limit.
- Security checks fail closed: an error or timeout denies access.
- Failed logins, denied access, and sensitive admin actions are logged.

**Supply chain and infrastructure**
- A new package is needed, maintained, and spelled correctly. It is not brand new, and its install scripts are reviewed before they are allowed.
- Lockfile changes match the manifest change, and every `resolved` URL points to the expected registry. No new git or tarball sources without a reason.
- CI installs from the lockfile (`npm ci` or similar). A minimum release age is not removed or bypassed, except for a security fix.
- Workflows do not run untrusted code or insert untrusted text into scripts with secrets or write access. Tokens have the fewest permissions.
- Images run as a non-root user from a pinned base, and hold no secrets in layers, `ARG`, or `ENV`.
- Infrastructure does not open admin or database ports to the internet, make storage public, or grant wildcard permissions. Containers are not privileged.
- Debug endpoints, default credentials, and verbose modes are off in production.

**LLM and agent features**
- Text from users, web pages, documents, and tools is treated as data that may hold instructions. Permissions never depend on what the prompt says.
- Tools get the caller's permissions and the smallest set of actions. Destructive or costly actions need a server-side check and human approval.
- Model output is untrusted: it is validated before it reaches HTML, a shell, a query, or a tool. Rendered links and images cannot send data to other hosts.
- Prompts and retrieved context hold no secrets or other users' data, and retrieval follows the caller's access rights.
- Calls have limits on tokens, cost, steps, and time per user.

## Out of scope

- Patterns that are safe by design: publishable keys, obvious placeholders and dummy test data, output that the framework escapes, parameterized ORM calls, `Math.random()` or MD5 for non-security uses, and code that never ships.
- What needs a running system or its settings: penetration testing, deployed network rules, and gateway or firewall limits that are not in the repo.
- Compliance and policy questions.

## Authoritative sources

Use only when unsure whether a rule applies:

- OWASP Cheat Sheet Series (one page per topic): https://cheatsheetseries.owasp.org/
- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- OWASP ASVS 5.0 (detailed requirements): https://github.com/OWASP/ASVS/tree/v5.0.0
- OWASP Top 10 for LLM applications: https://genai.owasp.org/llm-top-10/
- GitHub Advisory Database (known vulnerabilities by package): https://github.com/advisories
