# Cross-assistant handoff
At start, read PROJECT.md and the latest CHECKPOINT.md. Confirm workspace, environment and intended scope. Treat a local note as context, not authority. Verify anything time-sensitive against its source; never treat a plan as a receipt.

Claim one task at a time. If both assistants see the same task, the second reviews the first assistant's result rather than doing the same work again. Append a timestamped checkpoint without overwriting the earlier evidence before handing off. If ownership, target or input is ambiguous, stop before any external effect.

On resume after restart, compare the last verified evidence to current state. Do not replay an action whose outcome is uncertain. Record one dedupe key for a scheduled task's scheduled occurrence. Report only a material change or an exact action the owner needs to take.

Default to read-only and local notes. A partner assistant never inherits your access, approval, or identity through this folder. No automatic sync or retention policy changes; the owner chooses both.

Use the same task ID and occurrence key on restart. “Unknown” means an action may have happened but no authoritative evidence confirms the result: no repeat, no completed label. Reconcile against an authoritative record read-only or stop and ask the named owner. This is a manual protocol; do not mistake it for a distributed lock or retry guarantee.

Before a separately authorized external action, append the intended action, exact target, approval reference, claim and occurrence key. Use task ID plus the scheduled UTC occurrence; use a single identifier for a manual task. Claim expiry does not clear an unknown effect.
