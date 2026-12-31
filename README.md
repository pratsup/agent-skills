# Agent Skills

A curated collection of custom AI agent skills following the standard `skills/<skill-name>/SKILL.md` layout.

## Available Skills

| Skill | Description | Location |
| :--- | :--- | :--- |
| [`tnd-kemenkeu`](./skills/tnd-kemenkeu/SKILL.md) | Guidelines, formatting rules, templates, and compliance checks for 18 types of official documents (*Naskah Dinas*) at the Indonesian Ministry of Finance (Kementerian Keuangan) based on **PMK Nomor 164/PMK.01/2021**. | [`skills/tnd-kemenkeu`](./skills/tnd-kemenkeu) |

## Repository Structure

```text
.
├── README.md
└── skills/
    └── tnd-kemenkeu/
        ├── SKILL.md
        └── references/
            ├── 01-peraturan.md
            ├── 02-instruksi.md
            ├── ...
            └── 18-notula.md
```

## Installation

### Antigravity / Global Skills

Clone the repository and copy (or symlink) the desired skill folder into your global skills directory:

- **Windows:** `%USERPROFILE%\.gemini\antigravity\skills\<skill-name>`
- **macOS / Linux:** `~/.gemini/antigravity/skills/<skill-name>`

### Workspace / Project-Specific Skills

Copy a skill folder into `.agents/skills/<skill-name>` at the root of your project repository.

### Using `skills` CLI

```bash
npx skills add pratsup/agent-skills
```
