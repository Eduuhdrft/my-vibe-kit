# Antigravity Setup & Discovery Guide

`my-vibe-kit` follows the official Antigravity plugin and customization discovery layout.

## Option 1: Install as an Antigravity Plugin (Recommended)
From the Antigravity CLI or App:
```bash
agy plugin install https://github.com/Eduuhdrft/my-vibe-kit
agy plugin list
```
This automatically registers `skills/` and `agents/` across workspaces.

## Option 2: Global Discovery Manifest (All Local Workspaces)
Clone this repo once (e.g. `~/repos/my-vibe-kit`) and point your personal Antigravity config to it:

`~/.gemini/config/skills.json`:
```json
{
  "entries": [
    { "path": "/ABSOLUTE/PATH/TO/my-vibe-kit/skills" }
  ]
}
```

`~/.gemini/config/agents.json`:
```json
{
  "entries": [
    { "path": "/ABSOLUTE/PATH/TO/my-vibe-kit/agents" }
  ]
}
```
> Note: Antigravity does not expand `~` in manifest paths—use the full absolute path.

## Option 3: Per-Project Subset (`.agents/skills.json`)
Load only the skills relevant to a specific project to save even more customization budget:
```json
{
  "entries": [
    {
      "path": "/ABSOLUTE/PATH/TO/my-vibe-kit/skills",
      "include_only": [
        "nextjs-expert",
        "tailwind-design-system",
        "shadcn-specialist",
        "postgres-specialist",
        "playwright-e2e",
        "security-reviewer",
        "pr-generator"
      ]
    }
  ]
}
```

## Validating Changes
```bash
agy plugin validate ./my-vibe-kit
```
