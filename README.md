<img src=".github/branding/tidal-swing-wave.png" alt="Tidal Swing wave" width="80" height="80">

# Dot + Duet Desktop Pack

**Switch assistants without starting over.**

Give two desktop AI assistants one local project folder for decisions, verified checkpoints, and the next safe step. Resume after a restart without guessing what shipped or repeating an action with an unknown outcome.

**[Download the free ZIP](https://github.com/tidalswing/dot-duet-desktop-pack/releases/download/v0.2.0/Dot-Duet-Desktop-Pack-0.2.0.zip) ·** Try a five-minute handoff: unzip the pack, open [the fictional example](EXAMPLE/PROJECT.md), and follow the [handoff walkthrough](SMOKE-TEST.md). No account, app installation, background service, or Quotient required to use the templates.

## What you get
- A blank [project workspace](WORKSPACE/PROJECT.md) and a filled-in synthetic example.
- A [checkpoint](WORKSPACE/CHECKPOINT.md) that separates a plan, a verified outcome, and an uncertain action.
- Optional [Codex](adapters/AGENTS.md.example) and [Claude Code](adapters/CLAUDE.md.example) project guidance. Manual handoff works without either adapter.
- An [optional Quotient integration proposal](QUOTIENT.md). The standalone pack does not change a native app or update feed.

## Use it on a real project
Copy WORKSPACE into a project folder you control. In both assistants, select only that folder. Use their own permission controls and authorize each account connection separately. Start with this prompt: “Read PROJECT.md, CHECKPOINT.md, and HANDOFF.md. Tell me the last verified outcome, anything still unknown, and the next authorized step. Don't change anything.” Only install a project adapter if it doesn't replace existing guidance.

The folder is local storage, not a promise of local inference. A hosted assistant can receive files you share with it. Review whether Desktop or Documents sync to iCloud, Dropbox, or a shared repository. Review plugin access, indexing and provider settings first. Keep credentials, raw transcripts and unrelated client records out. “Duet” labels the second collaborator; this pack does not connect or modify a specific Duet product. Scheduling and duplicate protection are workflow conventions, not enforced features in this preview.

## How it fits with Quotient

Use the templates on their own. For teams that want a paid [Quotient](https://quotient.technology/) setup, the same checkpoint can guide handoffs between assistants. No integration is bundled.

**Built by [Tidal Swing](https://tidalswing.ai/).**

[MIT License](LICENSE). The pack is free to use and adapt.

Explore the [Tidal Swing open-source library](https://github.com/tidalswing).
