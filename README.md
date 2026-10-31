# HOVORA agent skills

Ready-made skills and MCP configuration that let your AI agent configure and operate your HOVORA cabinet. Release 0.0.23. MCP server: `https://hovora.ai/api/v1/mcp`.

| Folder | Client | Instructions |
|---|---|---|
| `claude/` | Claude Code / Claude Desktop / claude.ai | `claude/INSTALL.md` |
| `codex/` | Codex CLI | `codex/INSTALL.md` |
| `cursor/` | Cursor | `cursor/INSTALL.md` |
| `gemini/` | Gemini CLI and Antigravity | `gemini/INSTALL.md` |
| `grok/` | Grok CLI | `grok/INSTALL.md` |

Every bundle uses the environment variable `HOVORA_API_KEY` — a key is never stored in these files. Create a key in the cabinet (Settings → AI automation (API / MCP)).

One-command install (replace `claude` with `codex`, `cursor`, `gemini`, `grok` or `all`):

```bash
curl -fsSL https://hovora.ai/api/v1/automation/install.sh | bash -s -- --client claude
```
```powershell
irm https://hovora.ai/api/v1/automation/install.ps1 -OutFile $env:TEMP\hovora-install.ps1; powershell -ExecutionPolicy Bypass -File $env:TEMP\hovora-install.ps1 -Client claude
```

Per-client downloads: https://hovora.ai/api/v1/automation/skills/claude.zip · https://hovora.ai/api/v1/automation/skills/codex.zip · https://hovora.ai/api/v1/automation/skills/cursor.zip · https://hovora.ai/api/v1/automation/skills/gemini.zip · https://hovora.ai/api/v1/automation/skills/grok.zip

Docs: https://docs.hovora.ai/api-mcp/overview

## Українською

Готові скіли та MCP-конфігурація, щоб ваш AI-агент налаштовував кабінет HOVORA і працював у ньому. Реліз 0.0.23. MCP-сервер: `https://hovora.ai/api/v1/mcp`.

У всіх наборах використовується змінна оточення `HOVORA_API_KEY` — ключ у цих файлах не зберігається. Створіть ключ у кабінеті (Налаштування → AI-автоматизація (API / MCP)). Інструкції — у `<клієнт>/INSTALL.md`; встановлення однією командою — вище.
