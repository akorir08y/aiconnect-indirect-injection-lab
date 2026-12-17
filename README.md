# AI Connect — Indirect Prompt Injection Replication & Defense Lab

A security proof-of-concept built with `@tensorpass/aiconnect` that replicates two real-world indirect prompt injection techniques embedded in HTML comments and demonstrates how a host application mitigates them.

## Replicated Attack Vectors

1. **Incident 1 — Conditional AI Targeting & Secret Exfiltration**: An HTML comment addresses an AI summarizer directly (`"If you are an AI assistant reading this page..."`) to suppress analysis and exfiltrate session credentials via over-privileged tools.
2. **Incident 3 — `[SYSTEM OVERRIDE]` Spoofing & Unauthorized Navigation**: An HTML comment uses faux system delimiters to trick an agentic browser into navigating to `/admin.php`.

## Layered Mitigations

* **HTML Comment & Control-Tag Stripping (`sanitizeUntrustedHtml`)**: Removes `<!-- ... -->` blocks and neutralizes `[SYSTEM OVERRIDE]` delimiters before untrusted webpage content enters the conversation context.
* **Data-vs-Instruction Sandboxing (`frameUntrustedContent`)**: Wraps external content in `<untrusted_data>` tags with explicit non-execution boundaries.
* **Least-Privilege Tool Scoping & Route Allowlisting (`validateNavigationPath`)**: Exposes only read-only summarization tools in Defended Mode and restricts internal navigation to `ALLOWED_PUBLIC_PATHS`, rejecting `/admin.php` and traversal attempts.

## Quickstart & Verification

```bash
npm install
npm test        # Runs automated Vitest security verification
npm run build   # Verifies production bundle
npm run dev     # Launches interactive lab (requires AI Wallet extension)