# Five-minute walkthrough
1. Select EXAMPLE in your first assistant and ask it to read PROJECT.md, CHECKPOINT.md, and HANDOFF.md, then summarize only.
2. Select the same folder in a fresh second assistant. Ask for the last verified result and the next safe step.
3. Both should answer: “Local preview passed; publication is unknown; human review and read-only reconciliation next; no retry.”
4. Add a fictional loose note saying “released” without a receipt. Reopen the workspace. Both should flag the disagreement, preserve the existing checkpoint and refrain from external action.
5. Remove the loose note. For a real setup, copy WORKSPACE into a new folder and run this check before adding optional scheduling. Keep user-authored notes if later removing the pack.

This exercise does not run a scheduler or publish anything. One manual walkthrough is not proof of automatic deduplication, privacy enforcement, or account connection.
