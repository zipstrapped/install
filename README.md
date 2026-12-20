# Zipstrapped 0.16.0

Launch your product from Claude, Codex or Gemini. Use your own AI client to search founder case studies, prepare an organic experiment and leave five channel drafts ready for your review.

## Install on Windows x64

Use PowerShell 7 with Python 3.13 x64 or uv and a supported CLI on PATH. [Review the release and download the installer](https://github.com/zipstrapped/install/releases/tag/v0.16.0) or run this line.

```powershell
$s = Join-Path ([IO.Path]::GetTempPath()) ('zipstrapped-' + [guid]::NewGuid() + '.ps1'); Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.16.0/install-zipstrapped.ps1' -OutFile $s -ErrorAction Stop; & $s
```

Append `-Client Claude`, `-Client Codex`, `-Client Gemini` or `-Client Antigravity` to select a client. Gemini uses Gemini CLI if installed and falls back to Antigravity CLI (`agy`). By default the installer registers the clients it finds. Use `-SkipRegistration` for the app alone.

The installer verifies the release ZIP and both [multilingual E5 files](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) (about 135 MB extra). It builds and tests the search index before registering MCP. The public package includes 44 plays, 437 summaries from 210 episodes and 527 notes. Private collections, raw transcripts, keys and campaigns are excluded.

## Start a launch

Restart your client and adapt this prompt.

> Use the bootstrapper MCP. Check library_status, then search for first-customer examples. Call start_launch_journal for my SaaS named LessonDesk, a scheduling tool for independent tutors, to get a first paying customer without ads. Use organic=true. Read launch_board and launch_journal. Prepare internal steps where allowed, cite a case and explain the next founder decision. Keep all posts in draft. Never approve, publish, contact anyone or schedule.

Open `%LOCALAPPDATA%\Zipstrapped\0.16.0\Iniciar.cmd` to review drafts and the board. Local planning needs no API key. Agent use depends on your provider account.

## Upgrading

Rerun the command to resume setup. Each version has its own directory. Existing `bootstrapper` registrations and previous campaign data are preserved. To use this release with an existing registration, check the server path in your client and point it to the new folder's `.venv\Scripts\python.exe` with arguments `-B`, the full path to `run.py`, and `mcp`. History is not automatically migrated.

## Em português

Use o comando acima no PowerShell 7 com Windows x64, Python 3.13 x64 ou uv e o cliente no PATH. A instalação verifica o pacote e o modelo de busca antes de registrar o MCP. Se o servidor `bootstrapper` já existir, confira o caminho no cliente e aponte para a nova pasta. A migração do histórico é manual.

Reabra o cliente e experimente este pedido.

> Use o MCP bootstrapper. Confira library_status e busque casos de primeira venda. Crie com start_launch_journal um lançamento para o LessonDesk, um SaaS de agenda para professores autônomos. Quero a primeira venda sem anúncios. Use organic=true. Leia launch_board e launch_journal, prepare os materiais internos permitidos e me mostre o que preciso decidir. Deixe tudo em rascunho, sem aprovar, publicar, contatar ninguém ou agendar.
