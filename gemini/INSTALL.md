# HOVORA for Gemini CLI and Antigravity — installation

## 1. Create an API key and keep it in the environment

The organization owner creates the key in the cabinet: Settings → AI automation (API / MCP). Pick the narrowest preset that does the job ("View only" if the agent only needs to look). The key is shown once. Put it into the environment variable `HOVORA_API_KEY`; never paste it into chat, files or commits.

```bash
export HOVORA_API_KEY='<your-key>'   # macOS / Linux: put it in ~/.zshrc or ~/.bashrc
```
```powershell
$k = Read-Host 'HOVORA API key' -AsSecureString; [Environment]::SetEnvironmentVariable('HOVORA_API_KEY', [Net.NetworkCredential]::new('', $k).Password, 'User')   # Windows: hidden input; open a new terminal afterwards
```
Simpler but visible in the console history: `setx HOVORA_API_KEY "<your-key>"`.

## 2. Install with one command

One command: downloads this bundle from https://hovora.ai, installs the skill and registers the MCP server. Add `--dry-run` to see the plan without changing anything, `--no-mcp` to install only the skill.

```bash
curl -fsSL https://hovora.ai/api/v1/automation/install.sh | bash -s -- --client gemini
```

```powershell
irm https://hovora.ai/api/v1/automation/install.ps1 -OutFile $env:TEMP\hovora-install.ps1; powershell -ExecutionPolicy Bypass -File $env:TEMP\hovora-install.ps1 -Client gemini
```

## 3. Manual installation

**Gemini CLI.** Register the MCP server (the key is read from the environment):
```bash
gemini mcp add --transport http -s user hovora https://hovora.ai/api/v1/mcp -H 'Authorization: Bearer ${HOVORA_API_KEY}'
```
Alternative: `-H "Authorization: Bearer $HOVORA_API_KEY"` stores the expanded key in `~/.gemini/settings.json`.
Install the skill into `~/.gemini/skills/hovora`:
Run from the unpacked bundle folder:
```bash
mkdir -p ~/.gemini/skills/hovora && cp -R skills/hovora/. ~/.gemini/skills/hovora/
```
```powershell
New-Item -ItemType Directory -Force $env:USERPROFILE\.gemini\skills\hovora | Out-Null; Copy-Item -Recurse -Force skills\hovora\* $env:USERPROFILE\.gemini\skills\hovora\
```
Or install this folder as an extension (it carries the MCP config, `GEMINI.md` and the skill; do not combine it with the two steps above):
```bash
gemini extensions install https://github.com/Rolandval/hovora-agent-skills
# or: copy this folder to ~/.gemini/extensions/hovora
```

**Antigravity.** It does not expand variables. Merge the `hovora` entry of `antigravity/mcp_config.json` into your Antigravity MCP config (usually `~/.gemini/antigravity/mcp_config.json`, or Manage MCP servers → View raw config) and replace `<HOVORA_API_KEY>` with your key locally. Never commit or share that file. Skill folder: `~/.gemini/antigravity/skills/hovora`.

## 4. Verify

Check the connection: `gemini mcp list` should show `hovora` as connected.
If it fails with 401, the variable is not visible to the process that started the client: export `HOVORA_API_KEY` in that shell and restart the client.
Then ask the agent: "Call hovora_whoami". Without MCP:
```bash
curl -sS -H "Authorization: Bearer $HOVORA_API_KEY" https://hovora.ai/api/v1/automation/whoami
```

## Security notes

- Use one key per agent, the narrowest scopes, an expiry date and an IP allowlist for servers. Revoke keys you no longer use in the cabinet.
- Commands that take the key as an argument make it briefly visible in the process list and may store it in the CLI's config; prefer the environment-variable forms above.
- Docs: https://docs.hovora.ai/api-mcp/overview · https://docs.hovora.ai/api-mcp/agent-skills

---

# HOVORA для Gemini CLI and Antigravity — встановлення

## 1. Створіть API-ключ і тримайте його в оточенні

Власник організації створює ключ у кабінеті: Налаштування → AI-автоматизація (API / MCP). Оберіть найвужчий пресет, якого вистачає («Лише перегляд», якщо агенту досить дивитись). Ключ показується один раз. Збережіть його у змінній оточення `HOVORA_API_KEY`; не вставляйте у чат, файли чи коміти.

```bash
export HOVORA_API_KEY='<your-key>'   # macOS / Linux: put it in ~/.zshrc or ~/.bashrc
```
```powershell
$k = Read-Host 'HOVORA API key' -AsSecureString; [Environment]::SetEnvironmentVariable('HOVORA_API_KEY', [Net.NetworkCredential]::new('', $k).Password, 'User')   # Windows: hidden input; open a new terminal afterwards
```
Простіше, але видно в історії консолі: `setx HOVORA_API_KEY "<your-key>"`.

## 2. Встановлення однією командою

Одна команда: завантажує цей набір з https://hovora.ai, ставить скіл і підключає MCP-сервер. `--dry-run` показує план без змін, `--no-mcp` ставить лише скіл.

```bash
curl -fsSL https://hovora.ai/api/v1/automation/install.sh | bash -s -- --client gemini
```

```powershell
irm https://hovora.ai/api/v1/automation/install.ps1 -OutFile $env:TEMP\hovora-install.ps1; powershell -ExecutionPolicy Bypass -File $env:TEMP\hovora-install.ps1 -Client gemini
```

## 3. Ручне встановлення

**Gemini CLI.** Підключіть MCP-сервер (ключ береться з оточення):
```bash
gemini mcp add --transport http -s user hovora https://hovora.ai/api/v1/mcp -H 'Authorization: Bearer ${HOVORA_API_KEY}'
```
Альтернатива: `-H "Authorization: Bearer $HOVORA_API_KEY"` збереже розгорнутий ключ у `~/.gemini/settings.json`.
Встановіть скіл у `~/.gemini/skills/hovora`:
Виконайте в розпакованій теці набору:
```bash
mkdir -p ~/.gemini/skills/hovora && cp -R skills/hovora/. ~/.gemini/skills/hovora/
```
```powershell
New-Item -ItemType Directory -Force $env:USERPROFILE\.gemini\skills\hovora | Out-Null; Copy-Item -Recurse -Force skills\hovora\* $env:USERPROFILE\.gemini\skills\hovora\
```
Або встановіть цю теку як розширення (воно містить MCP-конфіг, `GEMINI.md` і скіл; не поєднуйте з двома кроками вище):
```bash
gemini extensions install https://github.com/Rolandval/hovora-agent-skills
# or: copy this folder to ~/.gemini/extensions/hovora
```

**Antigravity.** Він не розгортає змінні. Додайте запис `hovora` з `antigravity/mcp_config.json` у MCP-конфіг Antigravity (зазвичай `~/.gemini/antigravity/mcp_config.json` або Manage MCP servers → View raw config) і замініть `<HOVORA_API_KEY>` на ваш ключ лише локально. Не комітьте й не передавайте цей файл. Тека скілів: `~/.gemini/antigravity/skills/hovora`.

## 4. Перевірка

Перевірте з'єднання: `gemini mcp list` має показати `hovora` підключеним.
Якщо є 401 — змінна не видима процесу, що запустив клієнт: експортуйте `HOVORA_API_KEY` у цій оболонці й перезапустіть клієнт.
Потім попросіть агента: «Виклич hovora_whoami». Без MCP:
```bash
curl -sS -H "Authorization: Bearer $HOVORA_API_KEY" https://hovora.ai/api/v1/automation/whoami
```

## Примітки щодо безпеки

- Один ключ на агента, найвужчі scopes, строк дії та IP-allowlist для серверів. Непотрібні ключі відкликайте в кабінеті.
- Команди, що приймають ключ аргументом, на мить показують його в списку процесів і можуть зберегти в конфігу CLI; віддавайте перевагу формам зі змінною оточення вище.
- Документація: https://docs.hovora.ai/api-mcp/overview · https://docs.hovora.ai/api-mcp/agent-skills
