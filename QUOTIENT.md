# Optional Quotient integration proposal
Reuse this identical versioned pack in an optional Setup Studio card or “Import setup pack” action. Keep the app updater and pack installation separate: a customer app update can display the card, but must not apply the pack. No Quotient entitlement should be required for opening or using the standalone ZIP.

Import should preview every file, reject absolute paths, parent traversal, symlinks, duplicates, and unsupported versions, and copy only into an explicitly selected new project folder. Never overwrite existing notes or import private profiles. Show a receipt with the pack version, digest, destination, files written, and anything skipped and allow pack removal or rollback without deleting customer-authored notes. Confirm archive integrity through the existing trusted distribution channel.

Customer release gates: test standalone with no Quotient, clean signed install, upgrade from a currently supported customer build, pack opt-in/import and refusal, no change to existing notes, and uninstall/rollback. Do not add the pack to a live feed before passing those checks. This document is a design, not an implemented importer.
