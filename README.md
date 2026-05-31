# Prompt Snakers — Prompt Snake

> Classic snake where food pieces are prompt fragments. Eat them in the right order to build a complete system prompt. Wrong order penalizes length. A meditation on prompt composition.

**Demo:** [https://georgezero.github.io/vibe-hackathon-alpha-team-06-prompt-snake](https://georgezero.github.io/vibe-hackathon-alpha-team-06-prompt-snake)
**Hackathon:** Vibe Hackathon 2025 · Team 06
**License:** MIT

## Team

- **Avery Martinez** — AI Engineer
- **Blake Anderson** — Frontend

## Installation

```bash
npm install
```

## Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

Or open `index.html` directly — no build step required for the base game.

## Build for Production

```bash
npm run build
```

Output goes to `dist/`.

## How to Play

Eat prompt fragments in order — build the perfect system prompt.

## Architecture

See [docs/architecture.md](docs/architecture.md) for full design notes.

## Agent Development Notes

See [AGENTS.md](AGENTS.md) for instructions on working with this repo using AI coding agents.

See [docs/prompts.md](docs/prompts.md) for the key prompts used during development.

## Known Limitations

Prompt fragment library is static (50 examples). No dynamic generation.

## Sample Data

See [sample-data/](sample-data/) for example game states and test fixtures.
