# MinerU Open MCP Fallback

Use this reference only when MinerU MCP conversion is required but no direct `mcp__mineru__...` tool namespace is visible.

## Discovery

1. Use `tool_search` for MinerU-related tools first.
2. If no callable MinerU tool is exposed, inspect Codex MCP configuration only enough to confirm the server command, usually `uvx mineru-open-mcp`.
3. Never print or copy MinerU API tokens, authorization headers, signed download URLs, or other secrets.

## Invocation

Prefer the installed MCP server command instead of reimplementing OCR/conversion.

Typical checks:

```powershell
uvx mineru-open-mcp --help
```

If network or sandbox restrictions block `uvx`, request escalation with a narrow justification.

When driving the server manually, use an MCP/FastMCP stdio client, list tools, then call `parse_documents` with:

- the PDF path or containing folder as the source
- the raw paper folder as the output directory
- OCR/language options only when the user or paper requires them

## Path Handling

MinerU Open MCP may fail or mangle paths containing non-ASCII characters. If that happens:

1. Create the final ASCII slug folder under the Obsidian vault, such as `raw/papers/<ascii-slug>/`.
2. Copy the Zotero PDF into that folder with an ASCII filename.
3. Run `parse_documents` using that copied PDF or folder.
4. Keep the copied PDF as part of the raw archive.

## Asset Completeness

Some MCP responses save only Markdown even when the full MinerU result also contains images, layout JSON, and a zip URL. If the Markdown references `images/...`, ensure those image files exist in the raw folder.

If an SDK/full response is available, download or extract the full result into the raw folder, but do not preserve signed temporary URLs in notes or final messages.

Always include the `parse_documents` response `message` field verbatim in the final response.

