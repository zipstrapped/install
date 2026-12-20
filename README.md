# Zipstrapped 0.18.0

Zipstrapped helps solo founders find a first paying customer through organic posts. Your Claude, Codex or Gemini session turns founder case studies into a launch experiment, a task board and five private drafts. You review the exact post before publication. Post metrics inform the next experiment.

## Install on Windows x64

Open PowerShell 7 in **your product folder**. You need Python 3.13 x64 or uv and a signed-in client CLI on PATH. [Inspect the release](https://github.com/zipstrapped/install/releases/tag/v0.18.0) or run this line.

```powershell
$s=Join-Path ([IO.Path]::GetTempPath()) ('zipstrapped-'+[guid]::NewGuid()+'.ps1'); Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.18.0/install-zipstrapped.ps1' -OutFile $s -ErrorAction Stop; if ((Get-FileHash -LiteralPath $s).Hash -ne '9e0f2774de9776bdc339f0e970f9c900cc6366d7c6e674bd6c6c8ce1403f42e3'){throw 'Installer checksum mismatch'}; & $s
```

Restart your client and say **Launch my product**. During this first request, allow only `launch_my_product`, `configure_product` and `save_launch_drafts`. Review the product, audience and goal before sharing anything.

- The project MCP reads a public `zipstrapped.product.json` if present. Otherwise it looks at the start of the root README and public package name and description. These excerpts may reach your AI provider. Choose a folder with safe public information. For a private repo, use an empty directory and describe your product in chat or provide a public URL for your client's browser.
- If information is missing, the agent asks for the product. A brief inferred from the project is stored locally. The launch request stops with drafts for LinkedIn, X, Reddit, Bluesky and a YouTube script. Repeating the request reopens the saved campaign.
- Ask “Show my drafts” or open `%LOCALAPPDATA%\Zipstrapped\0.18.0\Iniciar.cmd` to review the board and edit copy. A different registered client can add its own edition until review begins. Each client works with its own edition.
- Add `-Project 'C:\my product'` for another folder, `-Pilot` for the Zipstrapped demo, `-Classic` for the research MCP or `-SkipRegistration` for the app alone. Select one CLI with `-Client Claude`, `-Client Codex`, `-Client Gemini` or `-Client Antigravity`. Gemini falls back to Antigravity (agy) when Gemini CLI is absent.
- By default, detected CLIs register the project server as `zipstrapped`. Existing registrations are kept. Check the path when upgrading. To replace an old registration, remove only its zipstrapped entry through your client, then rerun setup. Each version has a separate data folder. Back up your existing installation. No automatic history migration.

## From draft to live post

1. Ask your agent to show one draft with `review_launch`. Check claims, links and the destination. Edit in Studio if necessary. Edits invalidate the review identifier.
2. For X or LinkedIn, request publication explicitly in a browser-capable client. The agent checks the signed-in account and calls `request_publication`. Read the exact text and account in the separate Windows dialog. Only a human should authorize it. Declining or timing out releases nothing.
3. The agent uses its connected browser to submit once. It checks the live author, text and permalink before `confirm_publication`. The MCP validates the supplied evidence. It cannot independently inspect your browser. If an attempt is interrupted, reconcile the existing post before any retry. An uncertain post stays locked until checked. Use Studio to reopen only if you have established it was never sent.
4. Browser access, login, and permission to use a platform are prerequisites. With no browser, keep the drafts for manual use. This flow does not publish to Reddit, YouTube or Bluesky. No passwords, cookies or social API tokens are required by the project MCP. Platform automation may be restricted. Check the terms that apply to your account.

## Daily metrics and the next play

After a verified publication, ask “Track this post daily for 30 days”. Each schedule requires its own local confirmation. The first observation window starts today. Windows are UTC dates, with a maximum of 30 days including today.

- **Agent scheduler** — `schedule_metrics` returns a scoped routine for a client with a scheduler and a signed-in browser. The agent creates the routine and records its real ID with `confirm_metrics_schedule`. A pending request is inactive. Use `pause_metrics` and disable the corresponding client routine to stop early. Clients without scheduling support can use Chrome.
- **Optional Chrome collector** — Ask to connect the metrics browser. Approve the current-user native messaging host and load the installed `metrics-browser` folder via Load unpacked in Chrome's extension manager. Verify extension ID `ehejknfhoadnokjdiaeadcmajgffpgdo`. Return to the agent and request `schedule_metrics` with runner `chrome`. Pairing alone starts no campaign. The extension checks hourly while Chrome runs and opens background tabs only for due posts. Its read-only parser supports exact visible X counters and LinkedIn company analytics rows with matching activity IDs. For personal LinkedIn profiles use the agent scheduler. An exclamation badge indicates a failed check. Verify sign-in and page layout. Click the extension to retry. To remove it, ask for `connect_metrics_browser` with `disconnect=true`, then remove the extension.
- **Evidence** — `metrics_due` and `record_metrics` use the exact post and one observation per UTC day per job. Unavailable numbers remain unknown. Never equate impressions with leads or sales. A page change, login prompt or rounded count can prevent collection. Only provide attributed sales or qualified requests if actually observed.
- **Learning** — Ask “What should we test next?” The agent calls `launch_progress` and can save one private variant for the current evidence with `save_next_play`. Studio records the observations and proposals. The Chrome collector stores counters and a rule-based suggestion. Your agent writes new copy during its next run. Nothing automatically authorizes a new post.

## Optional public fact sheet

```json
{
  "name": "LessonDesk",
  "product": "A calendar for independent tutors",
  "audience": "Independent tutors managing recurring bookings",
  "goal": "Find the first paying customer through organic posts",
  "model": "saas",
  "language": "English",
  "self_launch": false
}
```

Choose `saas`, `app`, `dev`, `web`, `servico` or `fisico`. Your provider receives the brief, case notes and the drafts it writes. Subscription and usage limits apply. Local planning needs no separate API key.

## Signed catalog and updates

The installer verifies the ZIP and the two [multilingual E5 files](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) before building and testing the local search index. The bundled catalog has 848 sources, 767 plays and 436 variants. Sources include references pending review. It excludes raw transcripts, customer campaigns and private collections.

Setup checks for a newer signed catalog. While running, the app and MCP check GitHub every 30 minutes and verify updates using a pinned Ed25519 public key. These are data updates only. Search keeps the last valid catalog if a check fails. Set `ZIPSTRAPPED_OFFLINE=1` to disable catalog checks. Initial setup still downloads the search model. The classic MCP exposes `library_status` for diagnostics.

## Em português

Na pasta do produto, execute o comando no PowerShell 7, reabra o cliente e peça **Launch my product**. Confira os rascunhos no chat ou no Studio. Para publicar no LinkedIn ou X, o agente precisa de um navegador conectado e da sua aprovação na janela local para cada texto e conta. Depois de confirmar o link, peça a coleta diária pelo agendador do cliente ou pela extensão opcional. As próximas propostas ficam em rascunho.
