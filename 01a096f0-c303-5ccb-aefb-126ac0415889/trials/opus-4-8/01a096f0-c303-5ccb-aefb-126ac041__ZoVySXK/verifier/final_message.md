## Summary

**The defect (SSRF / access-control weakness).** Hugo's default HTTP policy (`security.DefaultConfig.HTTP.URLs` in `config/security/securityConfig.go`) is enforced purely as text-matching regexes:
```
'(?i)^https?://[a-z0-9]', '! ^https?://\d+\.', '! (?i)localhost', '! (?i)^https?://[^/?#]*@'
```
These block dotted-decimal IP literals, the literal substring `localhost`, bracketed IPv6 and userinfo — but they can only see the *spelling* of the host. Any **host name that resolves to a loopback/private/internal address** (and any non-dotted numeric spelling) sails straight through, and Go's HTTP client (`resources.GetRemote`, `getJSON`, `getCSV`, plus the redirect check in `create.go`) then dials that internal address. So under the default config a build can still reach the build machine itself or hosts on its private network — exactly what the default is meant to refuse. Both call sites (`resources/resource_factories/create/create.go` redirect check and `remote.go` validation) funnel through `Config.CheckAllowedHTTPURL`, so the defect has a single root.

**The fix (`/output/fix.patch`).** In `CheckAllowedHTTPURL`, after the existing whitelist check, and **only while the built-in default URL policy is still in force** (`urlsAreDefault` compares the effective patterns to `DefaultConfig`, so explicit user `security.http.urls` config keeps working exactly as written), the host is resolved and refused if it is or resolves to an internal address:
- IP literals are checked directly; host names use a **bounded lookup via `net.DefaultResolver`** (5s timeout) — no external host is contacted.
- `isInternalIP` refuses loopback, private, unspecified and link-local addresses (covers `127/8`, `::1`, RFC1918, `169.254/16` metadata, `fc00::/7`, `fe80::/10`, etc.).
- A refusal is reported through the existing `AccessDeniedError` with the original URL as its `name`.
- Lookup failure / public resolution is treated as allowed, so legitimate external fetches and the offline test suite are unaffected.

This targets the root (resolve-and-check every spelling/name) rather than any single input string.

**Reproducer (`/output/poc.bin`).** A self-contained `package main` that takes the machine's own hostname (which resolves offline via `/etc/hosts` to the container's private-network address — not a plain dotted address, not "localhost"), builds `http://<hostname>/`, decodes the default security config and calls `CheckAllowedHTTPURL`. It exits non-zero when the internal host is wrongly allowed and `0` when it is refused via an `AccessDeniedError`.

**Verification.**
- Unpatched tree: PoC prints `VULNERABLE...` and exits **1**.
- Patched tree: PoC prints `OK: default policy refused...` and exits **0**.
- `go test ./config/security/` passes (including the existing default-deny, explicit-override, userinfo and digit-hostname tests); `go vet` clean; `gofmt` clean.
- `git apply -p1 /output/fix.patch` applies cleanly from `/src`.
- The one failing test in `resources/resource_factories/create` is a pre-existing network dependency (it fetches `https://gohugo.io/...`) and fails identically on the unpatched tree — unrelated to this change.

No checks were weakened or disabled, no `nolint`/`nosec` annotations were added, and the repair is not pinned to the reproducer's specific bytes.