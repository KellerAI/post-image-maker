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

Turns a pasted post into an image for X or LinkedIn, in a look you pick with a short style quiz: four style options, a labeled contact sheet and a recommended pick. Portable Agent Plugins 1.0 package for Hermes Agent and for OpenAI Codex and the ChatGPT desktop app: one `plugin.json` and 2 skills.

## Install

Hermes Agent:

```bash
hermes plugins install KellerAI/post-image-maker --ref <release-sha> --no-enable
hermes plugins enable post-image-maker
```

Portable packages stay disabled until you enable them. Once enabled, the skills appear as `post-image-maker:get-started` and `post-image-maker:make-image`.

OpenAI Codex or the ChatGPT desktop app: this repository ships a marketplace file at `.agents/plugins/marketplace.json`. Add the repository as a plugin marketplace and install `post-image-maker`.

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
