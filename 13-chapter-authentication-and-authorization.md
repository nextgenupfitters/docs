# Chapter 13 — Authentication & Authorization

> This chapter is the end-to-end technical reference for how identity works on the platform:
> how users sign up and log in (including via Google), how JWTs are issued and validated, how
> password reset is handled, what the three roles can do, and how the Next.js client stores
> the token, gates routes, and attaches credentials to every API call.

**Audience:** Engineers maintaining the auth surface; security reviewers auditing the token
and session model.
**Prerequisites:** [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md)
for the `?task=` routing and response envelope; [Chapter 10 — Frontend Application & Routing](10-chapter-frontend-application-and-routing.md)
for the route map. For the *business* view of who-can-do-what, read
[Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) first.
**In this chapter:**
- The auth surface: the six `auth.php` tasks and what each does
- Credential handling: `password_hash`/`password_verify`, Google ID-token verification
- JWT issuance & validation (HS256, claims, TTL, suspended-user block)
- Password reset (hashed token, 1h expiry, deliberately vague response)
- The three roles and where authorization is enforced
- The client side: token storage, the edge middleware, and how `api.ts` forwards the JWT
- Runbook: promote a user to engineer/admin

---

## 1. Architecture at a glance

Authentication spans both repositories. The backend (`builder-backend`) owns the source of
truth — the `users` table, password hashing, and JWT signing. The frontend (`builder`) is a
**stateless bearer**: it holds the issued token in the browser, presents it on every request,
and gates routes at the edge purely on the token's *presence*.

```mermaid
flowchart LR
    subgraph Client["Frontend (builder)"]
        Form["Auth page<br/>login / signup / forgot"]
        Ctx["AuthContext.tsx<br/>token + user cache"]
        MW["middleware.ts<br/>edge route gate"]
        API["api.ts<br/>attaches Bearer"]
    end
    subgraph Server["Backend (builder-backend)"]
        EP["auth.php<br/>?task=…"]
        Usr["User.class.php<br/>hash / JWT / verify"]
        DB[("users<br/>password_resets")]
    end
    Form --> Ctx
    Ctx -->|"fetch auth.php"| EP
    MW -. "reads ng_auth cookie" .-> Ctx
    API -->|"Bearer <jwt>"| EP
    EP --> Usr
    Usr --> DB
```

> **Note — where the trust boundary sits.** Only the backend verifies a token's signature.
> The middleware checks that a cookie *exists*, not that it is valid (`src/middleware.ts:44`);
> any protected data is re-authorized server-side by `verifyUser()` on every request. The edge
> gate is a UX redirect, not a security control. This is flagged in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 2. The auth surface — `auth.php`

All authentication tasks are routed through a single endpoint,
`builder-backend/api/v1/auth.php`, dispatched on `?task=` via a `switch`
(`builder-backend/api/v1/auth.php:26`). The request body is the JSON decoded once in
`init.php` into `$jsonInput` (`builder-backend/init.php:9`), and `$USCl` is the shared `User`
instance constructed there (`builder-backend/init.php:36`). Responses use the
`Output::json` envelope (`builder-backend/libs/Output.class.php:29`).

### 2.1 Endpoint reference

| Task | Auth required? | Inputs (JSON body) | Purpose | Source |
|------|----------------|--------------------|---------|--------|
| `signup` | No | `email*`, `password*`, `firstname`, `lastname`, `role` | Register a user, return user + token | `auth.php:29` |
| `login` | No | `email*`, `password*` | Email/password login, return user + token | `auth.php:53` |
| `google_login` | No | `id_token*` | Login or auto-register via a Google ID token | `auth.php:67` |
| `forgot_password` | No | `email*` | Issue a reset token; always returns 200 | `auth.php:80` |
| `reset_password` | No | `email*`, `token*`, `password*` | Set a new password using the emailed token | `auth.php:93` |
| `verify_token` | Yes (Bearer header) | — | Validate the current token; return the user (whoami) | `auth.php:113` |

`*` = required; the endpoint returns HTTP 422 when a required field is missing
(`auth.php:36`, `:57`, `:70`, `:83`, `:98`). An unknown or empty `task` returns 404
(`auth.php:120`).

> **Note — status codes are intentional.** `login` and `google_login` return **401** on
> failure (`auth.php:62`, `:75`); `signup` returns **201** on success and 400 on failure
> (`auth.php:48`); `forgot_password` *always* returns **200** by design (`auth.php:88`,
> see §5).

---

## 3. Signup & login

All credential logic lives in `builder-backend/libs/User.class.php`. The class documents the
three roles and required env keys at the top (`User.class.php:12`).

### 3.1 Signup

`signup()` normalizes the email, validates it, enforces a 6-character minimum password,
constrains `role` to the allowed set, rejects duplicates, then persists the row with a hashed
password (`User.class.php:49`):

```php
$role = in_array($role, ['user', 'engineer', 'admin'], true) ? $role : 'user';
// ...
"INSERT INTO users
    (firstname, lastname, email, password_hash, role, status, created_at, updated_at)
 VALUES (?, ?, ?, ?, ?, 'active', NOW(), NOW())",
[ trim($firstname), trim($lastname), $email,
  password_hash($password, PASSWORD_DEFAULT), $role ]
```
— `builder-backend/libs/User.class.php:67`, `:80`

Passwords are hashed with PHP's `password_hash($password, PASSWORD_DEFAULT)`
(`User.class.php:88`), which uses bcrypt and embeds the salt/cost in the stored string. If
`firstname` is omitted, the email local-part is used as a fallback (`User.class.php:75`). On
success the response carries both the sanitized user and a freshly issued JWT
(`User.class.php:96`).

> **Warning — `role` is client-supplied at signup.** `auth.php` forwards the request body's
> `role` straight into `signup()` (`auth.php:34`, `:45`), and `signup()` accepts any value in
> `['user','engineer','admin']`. Nothing prevents a caller from self-registering as
> `engineer` or `admin` by posting `{"role":"admin"}`. The frontend signup form sends
> `role: "user"` (`src/context/AuthContext.tsx:219`), but the API itself does not enforce
> that. This is a privilege-escalation hole; see the runbook in §8 for the intended promotion
> path and [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md) for the hardening note.

### 3.2 Login

`login()` looks up the user by email, rejects with a generic `Invalid credentials` message
whether the user is missing or the password is wrong (avoiding account enumeration), blocks
suspended accounts, then stamps the login time and issues a token (`User.class.php:114`):

```php
if (!password_verify($password, $user['password_hash'])) {
    return $this->err('Invalid credentials');
}
if ($user['status'] !== 'active') {
    return $this->err('Your account is suspended. Please contact support.');
}
$this->touchLastLogin((int) $user['id']);
```
— `builder-backend/libs/User.class.php:128`

`touchLastLogin()` updates `last_login_at` (`User.class.php:454`). Both signup and login pass
the user through `sanitizeUser()`, which strips `password_hash` and `google_id` before the row
is returned to the client (`User.class.php:437`).

### 3.3 Google login / auto-registration

`googleLogin($idToken)` verifies a Google **ID token** server-side and then either logs in an
existing user or auto-registers a new one (`User.class.php:161`). Verification calls Google's
`tokeninfo` endpoint and additionally checks the token's `aud` claim matches the configured
`GOOGLE_CLIENT_ID` (`User.class.php:466`):

```php
$url  = 'https://oauth2.googleapis.com/tokeninfo?id_token=' . urlencode($idToken);
// ...
if (!empty($clientId) && ($payload['aud'] ?? '') !== $clientId) {
    return null;   // audience mismatch — reject
}
```
— `builder-backend/libs/User.class.php:469`, `:485`

If the email is unknown, a new row is inserted with `google_id`, `avatar`, role `'user'`, and
status `'active'` — no password hash (`User.class.php:194`). If the user exists, a missing
`google_id`/`avatar` is back-filled (`User.class.php:204`), and a suspended account is blocked
(`User.class.php:212`). Note that a Google-only account has an empty `password_hash`, which
`login()` explicitly guards against (`User.class.php:124`).

> **Note — Google login is backend-only today.** The `google_login` task and `googleLogin()`
> are implemented, but the frontend has no Google sign-in button wired to it — `AuthContext`
> only calls `login` and `signup` (`src/context/AuthContext.tsx:188`, `:221`). The OAuth
> code→ID-token exchange the docblock describes (`User.class.php:155`) must be added on the
> client before this path is reachable. Tracked in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

> **Warning — verification uses `@file_get_contents`.** `verifyGoogleToken` fetches the
> tokeninfo URL with `@file_get_contents` and a 5s timeout (`User.class.php:472`). This depends
> on `allow_url_fopen` and silently returns `null` on any network error, which surfaces to the
> client as "Invalid or expired Google token" (`User.class.php:172`). Prefer cURL or the
> official Google client library for production. Noted in Chapter 16.

---

## 4. JWT issuance & validation

The platform uses the `firebase/php-jwt` library (`use Firebase\JWT\JWT` / `Key` at
`User.class.php:5`). Tokens are signed **HS256** with the symmetric secret from the
`JWT_SECRET` env var, and live for **24 hours** (`User.class.php:24`):

```php
private string $jwtAlgo = 'HS256';
private int    $jwtTtl  = 86400;   // 24 hours (seconds)
// ...
$this->jwtSecret = getenv('JWT_SECRET') ?: 'change_me_in_env';
```
— `builder-backend/libs/User.class.php:25`, `:33`

> **Warning — fallback secret.** If `JWT_SECRET` is unset, the secret defaults to the literal
> string `change_me_in_env` (`User.class.php:33`). A deployment that forgets the env var will
> sign tokens with a publicly known secret, allowing arbitrary token forgery. Always set
> `JWT_SECRET` in production; see [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 4.1 Claims

`generateToken()` builds a five-claim payload (`User.class.php:331`):

| Claim | Type | Meaning | Source |
|-------|------|---------|--------|
| `sub` | int | User id (subject) | `User.class.php:334` |
| `email` | string | User email | `User.class.php:335` |
| `role` | string | `user` \| `engineer` \| `admin` | `User.class.php:336` |
| `iat` | int (epoch) | Issued-at timestamp | `User.class.php:337` |
| `exp` | int (epoch) | Expiry — `iat + 86400` unless overridden | `User.class.php:338` |

The token is opaque to the client; the frontend never decodes it (the cookie value is used
only as a presence flag — §6.2).

### 4.2 Validation: `verifyToken` and `verifyUser`

`verifyToken()` is the low-level check: it decodes against the secret/algo and returns the
payload, catching any library exception (expired, bad signature, malformed) as a failure
(`User.class.php:348`):

```php
$decoded = JWT::decode($jwt, new Key($this->jwtSecret, $this->jwtAlgo));
return ['success' => true, 'data' => (array) $decoded];
```
— `builder-backend/libs/User.class.php:351`

`verifyUser()` is the **request-level guard** every protected endpoint calls. It extracts the
Bearer token from the `Authorization` header (via `getallheaders()`, falling back to
`$_SERVER['HTTP_AUTHORIZATION']`), verifies it, then re-loads the user from the DB and
**re-checks status** so a token issued before suspension stops working immediately
(`User.class.php:366`):

```php
if (!empty($bearerToken) || preg_match('/^Bearer\s+(.+)$/i', $authHeader, $m)) {
    $bearerToken = $bearerToken ?: $m[1];
}
// ...verifyToken()...
$user = $this->getUserById((int) ($payload['sub'] ?? 0));
if (!$user || $user['status'] !== 'active') {
    return ['success' => false, 'auth' => false,
            'message' => 'Account not found or suspended', 'code' => 401];
}
```
— `builder-backend/libs/User.class.php:377`, `:394`

On success it returns the authoritative `sub`, `email`, `role`, and sanitized `user`
(`User.class.php:398`). Crucially, every failure path sets **`auth => false`**
(`User.class.php:382`, `:388`, `:395`) — the exact flag the frontend listens for to trigger a
forced logout (§6.3).

### 4.3 The login → protected-request sequence

```mermaid
sequenceDiagram
    participant U as User
    participant FE as AuthContext (client)
    participant EP as auth.php
    participant Usr as User.class.php
    participant API as Protected endpoint
    participant LS as localStorage + cookie

    U->>FE: submit email + password
    FE->>EP: POST auth.php?task=login
    EP->>Usr: login(email, password)
    Usr->>Usr: password_verify + status check
    Usr->>Usr: generateToken(user)  %% HS256, 24h
    Usr-->>EP: { user, token }
    EP-->>FE: 200 { data: { user, token } }
    FE->>LS: store token (localStorage + ng_auth cookie), cache ng_user

    Note over U,API: later — a protected request
    U->>API: open /dashboard/orders
    FE->>API: GET orders.php (Authorization: Bearer <jwt>)
    API->>Usr: verifyUser() reads Bearer header
    Usr->>Usr: verifyToken + reload user + status check
    Usr-->>API: { auth:true, sub, role }
    API-->>FE: 200 data  (or 401 { auth:false } → forced logout)
```

---

## 5. Password reset

The reset flow is a two-step, hashed-token exchange backed by a `password_resets` table.

`requestPasswordReset($email)` is **deliberately vague**: it returns the same 200 response
whether or not the email exists, so an attacker cannot enumerate accounts
(`User.class.php:240`):

```php
$vague = [
    'success' => true,
    'message' => 'If an account exists with this email, a reset link has been sent',
];
// ...invalid email or unknown user → return $vague silently...
$token     = bin2hex(random_bytes(32));        // raw token (emailed)
$tokenHash = hash('sha256', $token);           // only the hash is stored
$expiresAt = date('Y-m-d H:i:s', time() + $this->resetTtl);  // resetTtl = 3600 (1h)
```
— `builder-backend/libs/User.class.php:243`, `:257`

Key properties:
- The raw token is **never stored** — only its SHA-256 hash goes into `password_resets.token_hash`
  (`User.class.php:258`, `:267`).
- Tokens expire after **1 hour** (`resetTtl = 3600`, `User.class.php:27`).
- Any prior unused token for the email is invalidated first (`UPDATE … SET used = 1`,
  `User.class.php:262`).
- The email is sent via `sendPasswordResetEmail()`, which builds a link from `APP_WEBSITE` and
  calls `@mail()` — flagged as a TODO to replace with a real mailer (`User.class.php:273`,
  `:496`).
- In non-production environments only, the raw token is echoed back as `data.dev_token` so the
  flow can be tested without email (`User.class.php:277`):

```php
$extra = (getenv('ENV') !== 'PROD') ? ['dev_token' => $token] : [];
```
— `builder-backend/libs/User.class.php:277`

`resetPassword($email, $token, $newPassword)` re-hashes the supplied token, finds a matching
**unused, unexpired** record, marks it used, and writes the new bcrypt hash
(`User.class.php:285`):

```php
$record = $this->db->fetch(
    "SELECT * FROM password_resets
      WHERE email = ? AND token_hash = ? AND used = 0 AND expires_at > NOW()
      ORDER BY created_at DESC LIMIT 1",
    [$email, $tokenHash]
);
if (!$record) { return $this->err('Invalid or expired reset link'); }
// ...mark used, then UPDATE users SET password_hash = ...
```
— `builder-backend/libs/User.class.php:295`, `:315`

> **Note — client wiring is partial.** The frontend "forgot password" view calls
> `requestPasswordReset` (`src/app/(auth)/auth/page.tsx:256`, via `src/lib/api.ts:403`), but
> there is no client page that submits `reset_password` to actually set the new password. The
> confirm step is reachable only by posting to the endpoint directly. Tracked in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 6. The client side

### 6.1 Token storage — `AuthContext`

`AuthContext` is the single owner of client-side auth state
(`src/context/AuthContext.tsx:151`). On a successful login or signup it `persist()`s the token
to **three** places (`src/context/AuthContext.tsx:173`):

| Store | Key | Read by | Source |
|-------|-----|---------|--------|
| `localStorage` | `token` | `api.ts` (Bearer header) | `AuthContext.tsx:78`, `:174` |
| `localStorage` | `ng_user` | `AuthContext` hydration (cached profile) | `AuthContext.tsx:79`, `:175` |
| Cookie | `ng_auth` | `middleware.ts` (edge gate) | `AuthContext.tsx:80`, `:176` |

The cookie value **is** the raw JWT, written `SameSite=Lax`, 30-day expiry
(`AuthContext.tsx:87`). On mount the provider rehydrates from `localStorage` and re-sets the
cookie, clearing all three if the cached JSON is corrupt (`AuthContext.tsx:157`). The user
object is normalized through `buildUser()`, which derives display fields such as `name` and an
`agencyCode` from the email domain (`AuthContext.tsx:106`).

> **Warning — token in `localStorage`.** Storing the JWT in `localStorage` exposes it to any
> XSS on the origin. The mirrored `ng_auth` cookie is **not** `HttpOnly` (it is set from JS,
> `AuthContext.tsx:90`), so it is equally script-readable. This is a known trade-off for the
> edge-middleware pattern; see [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

`login()` accepts both the new object form `login({email,password})` and the legacy positional
form `login(email, password)` for backward compatibility (`AuthContext.tsx:182`). `useAuth()`
deliberately does **not** throw outside a provider — it returns a no-op default context to
avoid blank-page crashes in route groups that lack the provider (`AuthContext.tsx:291`).

### 6.2 Edge route gating — `middleware.ts`

The Next.js middleware gates routes at the edge purely on cookie presence
(`src/middleware.ts:36`):

```ts
const cookie          = request.cookies.get("ng_auth");
const isAuthenticated = Boolean(cookie?.value);
const isProtected = PROTECTED_PREFIXES.some(p => pathname.startsWith(p));
if (isProtected && !isAuthenticated) {
    const loginUrl = new URL("/auth", request.url);
    loginUrl.searchParams.set("redirect", pathname);
    return NextResponse.redirect(loginUrl);
}
```
— `src/middleware.ts:44`

Protected prefixes are `/dashboard`, `/orders`, `/track`, `/fleet`, `/engineer`, `/builder`,
`/settings` (`src/middleware.ts:21`); authenticated users hitting `/auth` are bounced to
`/dashboard` (`src/middleware.ts:56`). The matcher excludes static assets and `/api`
(`src/middleware.ts:65`).

> **Warning — presence, not validity.** The middleware does **not** verify the JWT signature
> or expiry; the source comments even sketch the `jose` `jwtVerify()` call that would do so
> (`src/middleware.ts:42`). A user with an expired-but-present cookie passes the edge gate and
> is only stopped when the backend's `verifyUser()` rejects the request. The middleware also
> does **no role gating** — `/engineer` is reachable by any authenticated cookie holder; the
> role check happens server-side in `jobs.php` (§7).

### 6.3 Attaching the token — `api.ts`

The shared request helper attaches the Bearer token from `localStorage` to every non-public
call, and watches responses for the backend's `auth:false` flag
(`src/lib/api.ts:160`):

```ts
if (!isPublic) {
    const token = getToken();              // localStorage "token"
    if (token) headers["Authorization"] = `Bearer ${token}`;
}
// ...
if (data.auth === false && typeof window !== "undefined") {
    window.dispatchEvent(new CustomEvent("ng:auth-expired"));
}
```
— `src/lib/api.ts:171`, `:185`

The auth wrappers (`authLogin`, `authSignup`, `requestPasswordReset`) pass `public: true` so
no token is attached (`src/lib/api.ts:388`). When any protected response carries
`auth:false` — the exact flag `verifyUser()` sets on every failure (§4.2) — `api.ts` fires the
`ng:auth-expired` DOM event, and `AuthContext` listens for it to force a logout and redirect to
`/auth` (`src/context/AuthContext.tsx:259`):

```ts
useEffect(() => {
    const handleAuthExpired = () => logout();
    window.addEventListener("ng:auth-expired", handleAuthExpired);
    return () => window.removeEventListener("ng:auth-expired", handleAuthExpired);
}, [logout]);
```
— `src/context/AuthContext.tsx:259`

`logout()` clears all three stores and hard-navigates to `/auth` (`AuthContext.tsx:252`).

---

## 7. Roles & authorization

There are exactly three roles, enforced as a string column on `users.role` and carried in the
JWT `role` claim: **`user`** (customer), **`engineer`**, and **`admin`**
(`builder-backend/libs/User.class.php:12`, `:67`).

Authorization is **not** centralized — each protected endpoint reads `$auth['data']['role']`
from `verifyUser()` and enforces its own rule:

| Surface | Who may access | Enforcement | Source |
|---------|----------------|-------------|--------|
| `auth.php` (all tasks) | Anyone (public) / Bearer for `verify_token` | none / `verifyUser()` | `auth.php:113` |
| `orders.php` (all but `stages`) | Any authenticated role | `verifyUser()` guard | `orders.php:35` |
| `orders.php?task=set_status` | `admin` only | `if ($role !== 'admin')` → 403 | `orders.php:134` |
| `orders.php` ownership | Customers scoped to own rows; admin/engineer see all | `$ownerCheck = … ? 0 : $userId` | `orders.php:80`, `:101` |
| `jobs.php` (all tasks) | `engineer` or `admin` | `if (!in_array($role, ['engineer','admin']))` → 403 | `jobs.php:43` |
| `dashboard.php` | Any authenticated role; data scoped by role | role passed to `Dashboard` methods | `dashboard.php:36` |

A representative gate (the admin-only status override):

```php
case 'set_status':
    if ($role !== 'admin') {
        Output::json(['success' => false, 'message' => 'Admins only'], 403);
    }
```
— `builder-backend/api/v1/orders.php:133`

Ownership is enforced by passing `0` (meaning "no owner filter") for privileged roles and the
caller's `userId` for customers, so a customer can only act on their own orders
(`orders.php:80`, `:101`). The full actor × capability matrix lives in
[Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md); this
table is the technical summary of where each rule is implemented.

> **Warning — no role hierarchy abstraction.** Each endpoint re-implements its own
> `in_array(...)` / `=== 'admin'` check. There is no central middleware or policy layer, so a
> new endpoint that forgets the guard is open to any authenticated user. Treat the
> per-endpoint `verifyUser()` + role check as a required boilerplate; see Chapter 16.

---

## 8. Runbook — promote a user to engineer or admin

> **Runbook:** Change a user's role. Roles are a plain `role` column on the `users` table
> (`user` | `engineer` | `admin`); the JWT embeds whatever value the row holds at login time.

There is **no admin UI or API task** for changing roles today — `auth.php` accepts a `role`
only at signup (§3.1), and no `update_role` task exists. Promotion is therefore a direct
database operation.

1. **Confirm the user and current role.** Find the row by email:
   ```sql
   SELECT id, email, role, status FROM users WHERE email = 'engineer@agency.gov';
   ```
2. **Update the role** to one of the three allowed values:
   ```sql
   UPDATE users SET role = 'engineer', updated_at = NOW() WHERE email = 'engineer@agency.gov';
   ```
   Use `'admin'` for an administrator. The value must be exactly `user`, `engineer`, or
   `admin` — these are the only values `signup()` and the role checks recognize
   (`User.class.php:67`, `jobs.php:43`).
3. **Have the user re-authenticate.** The role is baked into the JWT at issue time
   (`User.class.php:336`); an already-issued token keeps its old role until it expires (24h) or
   the user logs in again. To take effect immediately, the user must log out and back in (or
   wait for token expiry). `verifyUser()` reloads the user row but trusts the token's `role`
   claim for authorization, so a stale token retains the stale role until reissued.
4. **Verify.** As the promoted engineer, confirm `/dashboard/engineer` loads and
   `jobs.php?task=available` returns 200 rather than 403 (`jobs.php:43`).

> **Warning — privilege escalation at signup.** Because `signup` honors a client-supplied
> `role` (§3.1), the *intended* promotion path (DB-only, admin-controlled) is undermined by
> the public API. Until the signup endpoint hard-codes `role = 'user'` server-side, treat the
> open `role` parameter as a security gap (Chapter 16).

---

## See also
**Why this exists →** [Chapter 01 — Actors, Roles & Permissions](01-chapter-actors-roles-and-permissions.md) — the business definition of the three actors and the full capability matrix this chapter implements.

- [Chapter 09 — Backend Architecture & API Reference](09-chapter-backend-architecture-and-api-reference.md) — the `?task=` routing, request lifecycle, and `Output` envelope that `auth.php` rides on.
- [Chapter 10 — Frontend Application & Routing](10-chapter-frontend-application-and-routing.md) — the route map, navigation shell, and where `AuthContext`/`middleware`/`api.ts` sit in the app.
- [Chapter 14 — Integrations](14-chapter-integrations.md) — Google OAuth and the password-reset email path in operational detail.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the security and half-built items flagged here (signup `role`, JWT fallback secret, edge presence-only gate, unwired Google login and reset-confirm).
