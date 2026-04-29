# Zotero MinerU Obsidian Paper Skill

Codex skill for ingesting Zotero papers into an Obsidian knowledge base using MinerU MCP.

## Install

Use Codex `skill-installer`:

```bash
scripts/install-skill-from-github.py --repo <user>/<repo> --path skills/zotero-mineru-obsidian-paper
```

Or install from a GitHub URL:

```bash
scripts/install-skill-from-github.py --url https://github.com/<user>/<repo>/tree/main/skills/zotero-mineru-obsidian-paper
```

Restart Codex after installation.

## Requirements

- Zotero MCP configured
- MinerU MCP or `mineru-open-mcp` available
- Obsidian MCP configured
- Local access to Zotero PDF attachments

## Usage

Trigger the skill in Codex:

```text
$zotero-mineru-obsidian-paper
```

The skill locates a Zotero paper, resolves its PDF attachment, converts the PDF with MinerU, preserves raw conversion artifacts under `raw/papers`, and creates linked Obsidian wiki/source notes.

