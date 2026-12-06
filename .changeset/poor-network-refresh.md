---
"@ex-machina/opencode-anthropic-auth": patch
---

Don't block an Anthropic refresh token after failures that never reached Anthropic. DNS lookup failures and refused or unreachable connects happen before the request is dispatched, so the token cannot have been consumed: they are retried a bounded number of times and reported undispatched, and no longer brick the credential for the life of the process when the network flakes. Genuinely ambiguous failures (timeouts awaiting a response, resets, 5xx, malformed success bodies) still use the token exactly once and block it, as before.
