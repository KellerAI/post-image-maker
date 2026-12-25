# Post Image Maker

[![CI](https://github.com/KellerAI/post-image-maker/actions/workflows/ci.yml/badge.svg)](https://github.com/KellerAI/post-image-maker/actions/workflows/ci.yml)

Four image options for every post you paste.

```text
You:   (pastes a post about a lesson learned) LinkedIn.
Agent: Post type: personal story. On-image text: "I shipped it too early. Here is what broke." (no figures added)
       Options A to D on one contact sheet, 1200x627 each. Recommended: B, because the headline stays readable at feed size.
       Checked each image for misspellings and contrast; re-rolled C once. Nothing is posted or uploaded.
```

Illustrative transcript, not a recorded run. A recorded demo replaces it before the first release.

Turns a pasted post into an image for X or LinkedIn, in a look you pick with a short style quiz: four style options, a labeled contact sheet and a recommended pick. Portable Agent Plugins 1.0 package for Hermes Agent and for OpenAI Codex and the ChatGPT desktop app: a root `plugin.json` and two skills. The Claude Directory manifest is in `.claude-plugin/plugin.json`.

## Install

Install lines pin the release payload commit. It holds every file the plugin loads; the `v0.1.0` tag adds only this pin to the README and the changelog.

Hermes Agent:

```bash
hermes plugins install KellerAI/post-image-maker --ref 167a7c922add29688d59da299f1c5aae83169ac0 --no-enable
hermes plugins enable post-image-maker
```

Portable packages stay disabled until you enable them, and enabling takes effect on your next session. Hermes namespaces portable skills by plugin. On Hermes 0.22 they load as `agent-plugin-post-image-maker-fdb55a40:get-started`, `agent-plugin-post-image-maker-fdb55a40:make-image`.

OpenAI Codex:

```bash
codex plugin marketplace add KellerAI/post-image-maker --ref 167a7c922add29688d59da299f1c5aae83169ac0
codex plugin add post-image-maker@kellerai-post-image-maker
```

`codex plugin add` enables the plugin when it installs it. `codex plugin remove post-image-maker@kellerai-post-image-maker` uninstalls it and keeps the marketplace. Skills load in Codex as `post-image-maker:get-started`, `post-image-maker:make-image`. The ChatGPT desktop app reads the same `.agents/plugins/marketplace.json` format according to OpenAI's plugin documentation; it has not been tested separately here.

Tested on 2026-11-26 with Hermes Agent 0.22.0 and Codex 0.166.0: pinned install, `hermes plugins validate` and `doctor`, and the Codex marketplace listing. Skill loading and enable/disable were verified on the sibling plugin `weekly-bot-upgrade-reviewer`, which has the same package layout; they were not repeated here.

## Skills

| Skill | Use it when |
|---|---|
| `get-started` | You have just enabled the plugin. It runs a five-question style quiz and makes your first set of options. |
| `make-image` | You paste a post and want an image for X or LinkedIn with four options, a contact sheet and a recommended pick. |

## What it needs

- An image-generation tool from the host. Without one, the plugin delivers on-image text, a layout spec and a prompt for each option, and says no image was made.


## What it does not do

- It does not post, schedule or upload anything.
- It does not put invented figures, quotes or clients on an image, and does not use real people's likenesses or third-party logos.
- It does not spend credits without your approval.

## Disclosure

- Image generation uses your host's own tool, which may use your credits; the plugin estimates and asks first. The plugin ships no scripts.
- No network calls of its own and no telemetry.
- Model calls are your host's own; the plugin adds none.
- Skills only: no tools, hooks, MCP servers, scripts, compiled binaries, stored credentials or telemetry.

## Privacy, Support, and Claude Directory

Post Image Maker complies with [Anthropic Software Directory Policy Section 1.E](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy). This skills-only plugin runs locally inside your assistant, makes zero network calls to KellerAI servers, and collects zero conversation or prompt data. Your assistant and its image-generation tool handle requests under their own privacy policies.

- [Support](https://kellerai.io/contact)
- [Privacy Policy](https://kellerai.io/privacy)

## Honest limits

- AI image text can be misspelled or garbled; keep on-image text short and check it. Expect an occasional re-roll.
- Options reflect the post and your quiz answers only. A look that won before can still miss.
- Generic, non-identifying illustration only.
- The approval rule is an instruction to the model, not an enforced lock. Your host's approval settings are what actually block an unapproved action.

## Measured evaluation

No measured results yet. `evals/cases.md` lists the scenarios each release is scored on. Results, including failures, are published here per release.

## Development

```bash
python -m unittest discover -s tests -v
python scripts/check_plugin.py
```

Standard library only; no install needed. See `AGENTS.md`.

## License and credit

Apache-2.0. See `LICENSE` and `NOTICE`.

Built by KellerAI (https://kellerai.io). KellerAI on X: [@KellerAI_KAI](https://x.com/kellerai_kai) · Jonathan Bowe, Co-Founder & COO, on X: [@KellerAI_COO](https://x.com/KellerAI_COO) · LinkedIn: https://www.linkedin.com/in/jonathan-bowe-kellerai

KellerAI is not affiliated with or endorsed by Nous Research, xAI or OpenAI.
