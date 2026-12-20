# Zipstrapped 0.16.2

Launch your product from Claude, Codex or Gemini. Use your own AI client to search founder case studies, prepare an organic experiment and leave five channel drafts ready for your review.

## Install on Windows x64

Use PowerShell 7 with Python 3.13 x64 or uv and a supported CLI on PATH. [Review the release and download the installer](https://github.com/zipstrapped/install/releases/tag/v0.16.2) or run this line.

```powershell
$s = Join-Path ([IO.Path]::GetTempPath()) ('zipstrapped-' + [guid]::NewGuid() + '.ps1'); Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.16.2/install-zipstrapped.ps1' -OutFile $s -ErrorAction Stop; & $s
```

Append `-Client Claude`, `-Client Codex`, `-Client Gemini` or `-Client Antigravity` to select a client. Gemini uses Gemini CLI if installed and falls back to Antigravity CLI (`agy`). By default the installer registers the clients it finds. Use `-SkipRegistration` for the app alone.

The installer verifies the release ZIP and both [multilingual E5 files](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) (about 135 MB extra). It builds and tests the search index before registering MCP. The signed starter catalog covers 848 sources, 767 plays and 436 variants. It includes public case summaries and links with timestamps where available. Some sources have a title and link pending review. Private collections, raw transcripts, keys and campaigns are excluded.

## Automatic catalog updates

The installer checks for newer approved plays. While open, the app and MCP check GitHub every 30 minutes. The public data file is verified with a pinned Ed25519 public key before the local index switches to the new revision. Updates do not install code, spend AI credits or upload your searches, documents or company information. If a download or validation fails, search continues with the last valid copy. Set `ZIPSTRAPPED_OFFLINE=1` to disable the catalog check. Compare `public_revision` from `library_status` across machines.

## Start a launch

Restart your client and adapt this prompt.

> Use the bootstrapper MCP. Check library_status, then search for first-customer examples. Call start_launch_journal for my SaaS named LessonDesk, a scheduling tool for independent tutors, to get a first paying customer without ads. Use organic=true. Read launch_board and launch_journal. Check both next_action and task_start for an available agent_tool. Prepare only the local materials they offer. Reread the journal and board, cite a case and explain the next founder decision. Keep all posts in draft. Never approve, publish, contact anyone or schedule.

Open `%LOCALAPPDATA%\Zipstrapped\0.16.2\Iniciar.cmd` to review drafts and the board. Local planning needs no API key. Agent use depends on your provider account.

## Upgrading

Use 0.16.2 or later for launches with the expanded catalog. This version fixes the first-plan error “Sem registros para esta combinação” and preserves source links without assigning a sales outcome to an unmeasured play.

Rerun the command to resume setup. Each version has its own directory. Existing `bootstrapper` registrations and previous campaign data are preserved. To use this release with an existing registration, check the server path in your client and point it to the new folder's `.venv\Scripts\python.exe` with arguments `-B`, the full path to `run.py`, and `mcp`. History is not automatically migrated.

## Em português

Use o comando acima no PowerShell 7 com Windows x64, Python 3.13 x64 ou uv e o cliente no PATH. A instalação verifica o pacote e o modelo de busca antes de registrar o MCP. Se o servidor `bootstrapper` já existir, confira o caminho no cliente e aponte para a nova pasta. A migração do histórico é manual.

A partir da 0.16.2, o app e o MCP recebem atualizações assinadas de dados a cada 30 minutos enquanto estão abertos. A busca continua disponível offline com a última edição válida. O catálogo inicial inclui 848 fontes, 767 plays e 436 variantes. As transcrições integrais e os dados pessoais da instalação ficam fora da distribuição. Para conferir a revisão em uso, consulte `public_revision` em `library_status`.

Reabra o cliente e experimente este pedido.

> Use o MCP bootstrapper. Confira library_status e busque casos de primeira venda. Crie com start_launch_journal um lançamento para o LessonDesk, um SaaS de agenda para professores autônomos. Quero a primeira venda sem anúncios. Use organic=true. Leia launch_board e launch_journal. Confira se next_action e task_start indicam alguma agent_tool. Prepare apenas os materiais internos permitidos. Releia o diário e o quadro e me mostre o que preciso decidir. Deixe tudo em rascunho, sem aprovar, publicar, contatar ninguém ou agendar.
