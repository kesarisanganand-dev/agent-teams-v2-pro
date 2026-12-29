# Security Policy & Hardening Notes

Agent Teams v2.5 Pro mitigates the local control-plane and permission-bypass vulnerabilities identified in `777genius/agent-teams-ai` (through v2.17.10):

1. **Loopback-Only Authenticated Control Plane (CVE-2026-116228 & CVE-2026-110953)**
   - The local HTTP server binds strictly to loopback (`127.0.0.1` / `localhost` / `::1`).
   - Every route requires an ephemeral CSPRNG Bearer token verified with constant-time `hmac.compare_digest`.
   - Credentials are never written to world-readable local JSON discovery files.

2. **Fail-Closed Permissions**
   - `skip_permissions` defaults to `False` (`safe_require_approval`) when omitted or `None`.
   - Bypass mode requires both explicit policy opt-in (`allow_bypass=True`) and a verified approval token.

3. **Workspace Path Jail & Diff/Secret Guard**
   - Working directories are strictly jailed inside the repository root.
   - Pre-merge checks enforce per-agent `owns_paths` globs and block common API keys or private keys.
