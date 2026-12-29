# Agent skills

Reusable instructions for coding agents, using the vendor-neutral Agent Skills
format. No vendor-specific tools or configuration are required by these skills.

## Skills

- [design-to-delivery](skills/design-to-delivery/SKILL.md): settle a design through
  interactive questions, document decisions, then implement one reviewed and
  locally checked commit at a time.

The workflow separates design approval from implementation. It preserves project
lint preferences, checks the actual CI commands locally, and pushes each commit
before starting the next increment when pushing is authorized.

## Install

```sh
npx skills@latest add MiguelX413/agent-skills --skill design-to-delivery
```

To preview the available skills without installing:

```sh
npx skills@latest add MiguelX413/agent-skills --list
```

To install from a local checkout, run this from a separate project directory:

```sh
npx skills@latest add /path/to/agent-skills --skill design-to-delivery
```

Add `--global` for a user-wide installation. The installer lets you choose
supported agents. You can also read or copy the skill directly into a compatible
agent's skill directory.

Example request:

> Use design-to-delivery to design this feature with me before implementing it.
> Record our decisions, then review, run CI checks locally, commit, and push each
> approved increment before starting the next one.

To update installed skills later:

```sh
npx skills@latest update
```

## Repository layout

```text
agent-skills/
├── README.md
├── LICENSE
└── skills/
    └── design-to-delivery/
        └── SKILL.md
```

The CLI discovers `skills/<name>/SKILL.md` directly. Each folder name matches the
skill's frontmatter `name`. Additional category folders can be introduced if the
collection grows. No npm package, `package.json`, or vendor-specific plugin
manifest is needed for installation from GitHub.

## Format and licensing

Each skill is a directory containing a `SKILL.md` with YAML metadata and Markdown
instructions. See the [Agent Skills specification](https://agentskills.io/specification)
and the [Skills CLI documentation](https://github.com/vercel-labs/skills).

Licensed under [AGPL-3.0](LICENSE).
