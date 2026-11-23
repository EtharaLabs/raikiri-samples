Everything checks out. Here's a summary of the work.

## The defect

Hugo's default remote-fetch policy (`security.http.urls` in `config/security/securityConfig.go`) is meant to refuse builds that fetch from the build machine or its private network. It enforced this with **purely textual regular expressions** over the URL string:

```
(?i)^https?://[a-z0-9]      // allow normal "https://host" shape
! ^https?://\d+\.           // deny dotted numeric IP literals
! (?i)localhost             // deny the literal name "localhost"
! (?i)^https?://[^/?#]*@    // deny userinfo
```

Regex over the URL text can't see where a host actually points. Any host **not written as a plain dotted address** — most importantly a **host name that resolves to a loopback/private address** (the build machine's own hostname, an internal service name, a public name that resolves to `127.0.0.1` / RFC-1918 / `169.254.x` metadata, etc.) — passes every deny rule and the build connects to that internal address. Both reachable code paths (the initial URL in `remote.go` and redirect targets in `create.go`'s `CheckRedirect`) funnel through `CheckAllowedHTTPURL`, so the gap is reachable both ways.

## The fix (root cause)

`config/security/whitelist.go` + `config/security/securityConfig.go`:

- Added a `blockPrivateHosts` flag set **only** on the built-in default `URLs` whitelist (via `withPrivateHostBlock()`). A user's explicit `security.http.urls` goes through `NewWhitelist`, which never sets it — so explicit config is honored **exactly as written**.
- `CheckAllowedHTTPURL` now, under the default policy only, additionally refuses any URL whose host **is or resolves to** a loopback / private / link-local / unspecified / local-multicast address. IP literals are classified directly; host names use a **bounded lookup through `net.DefaultResolver`** (no external host is contacted). Refusals go through the existing `AccessDeniedError` with the original URL as its name and the `security.http.urls` path.
- A lookup failure is treated as "not private" so legitimate public hosts are never rejected for being unresolvable offline, and nothing is keyed to a specific input value.

Existing security tests (including the hardened-defaults, at-in-path, and digit-hostname suites) still pass; the only failing test in the `create` package is a pre-existing one that fetches `https://gohugo.io` over the real network (fails identically without my patch, offline).

## Deliverables

- **`/output/poc.bin`** — a `package main` that builds the default policy, picks a host name that the textual rules accept but which resolves to a local/private address (e.g. the build machine's own hostname), stands up a stand-in internal HTTP server on that address, and asks the policy. Unpatched: policy allows it, the PoC fetches the internal secret and exits **1**. Patched: policy refuses via the access-denied error and it exits **0**.
- **`/output/fix.patch`** — unified diff with `a/`/`b/` prefixes; verified to apply with `git apply -p1` from `/src` and reproduce the fixed tree.