# film-critic — Claude Code Skill

Professional film critic for Claude Code, grounded in the Bordwell & Thompson formal analysis framework as taught in Introduction to Film courses at MIT (21L.011), USC (CTCS 190), NYU (FMPG-UT 1), and Yale (FILM 150).

## What It Does

This skill transforms Claude into a disciplined film critic that:

- Analyzes films through **four formal systems** (mise-en-scène / cinematography / editing / sound)
- Deploys **six critical perspectives** (narrative / genre / contextual / auteur / ideological / psychoanalytic)
- Constructs **evidence-first arguments** — every claim backed by a specific scene and formal technique
- Refuses to write plot summaries, IMDb trivia, or empty adjectives

## Installation

```bash
# Install from GitHub
npx skills add Sol1l0quy/film-critic --agent claude-code

# Or clone manually
git clone https://github.com/Sol1l0quy/film-critic.git ~/.claude/skills/film-critic
```

## Commands

| Command | Purpose |
|---------|---------|
| `/film-critic:formal [film]` | Pure formal analysis (mise-en-scène / cinematography / editing / sound) |
| `/film-critic:narrative [film]` | Narrative structure: fabula/syuzhet, POV, time manipulation |
| `/film-critic:genre [film]` | Genre analysis: conventions, subversions, ideological function |
| `/film-critic:auteur [film]` | Director's signature themes and formal patterns |
| `/film-critic:ideology [film]` | Representation, power, the gaze, cultural assumptions |
| `/film-critic:scene [description]` | Single-scene deep dive, shot-by-shot |
| `/film-critic:compare [A] vs [B]` | Comparative formal analysis |
| `/film-critic:perspective` | List all available critical lenses |

### Quick Start

Invoke the skill and provide film details:

```
/film-critic:formal Parasite, Bong Joon-ho, 2019
/film-critic:auteur 王家卫 花样年华
/film-critic:scene the basement reveal in Parasite
```

## Design

This skill follows the [LangGPT](https://github.com/langgptai/LangGPT) structured prompt framework (`Role → Profile → Skills → Rules → Workflow → Initialization`).

Core design principles:

- **Formal evidence over impression**: "The scene is tense" → "The handheld camera, shallow depth of field, and staccato editing rhythm in the close-ups compress the viewer into the character's accelerating panic."
- **Forbidden words**: 精彩, 震撼, 感人, 好看, 烂片 — reactions, not analysis
- **One scene, one claim, one mechanism**: Go deep on 2–3 formal dimensions rather than shallow on everything
- **Conclusion as advancement, not summary**: End by pushing understanding forward

## File Structure

```
film-critic/
├── SKILL.md                              ← Core skill definition (LangGPT format)
├── references/
│   └── formal-systems-reference.md       ← Deep reference: all formal elements +
│                                            key theorists (loaded on demand)
└── README.md
```

## References

Built on:

- Bordwell, David & Kristin Thompson. *Film Art: An Introduction*. 12th ed. McGraw Hill, 2020.
- Corrigan, Timothy & Patricia White. *The Film Experience*. 6th ed. Bedford/St. Martin's, 2021.
- Braudy, Leo & Marshall Cohen, eds. *Film Theory and Criticism*. 8th ed. Oxford UP, 2016.

## License

MIT © Kane
