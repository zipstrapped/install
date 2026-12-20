# Zipstrapped 0.17.0

Turn a founder case study into a launch experiment and five private drafts. Your own Claude, Codex or Gemini session writes the copy. Zipstrapped saves the plan and tracks the experiment on your Windows machine.

## Install on Windows x64

Use PowerShell 7, Python 3.13 x64 or uv, and at least one supported CLI on PATH. Sign in to your AI client. [Inspect the release](https://github.com/zipstrapped/install/releases/tag/v0.17.0) or run this single line.

```powershell
$s=Join-Path ([IO.Path]::GetTempPath()) ('zipstrapped-'+[guid]::NewGuid()+'.ps1'); Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.17.0/install-zipstrapped.ps1' -OutFile $s -ErrorAction Stop; if ((Get-FileHash -LiteralPath $s).Hash -ne '43f6b017677102dcdd1ded3954a2ce098d0d0c6304a141553294ec6137a3df59'){throw 'Installer checksum mismatch'}; & $s
```

Restart your client and say **Launch my product**. The default pilot uses Zipstrapped's public product description, so you can see how the tool plans its own launch. If asked for permission, the project MCP needs only `launch_my_product` and `save_launch_drafts`. It has no tools to approve, schedule or publish. Other tools in your client have their own permissions.

Open `%LOCALAPPDATA%\Zipstrapped\0.17.0\Iniciar.cmd` to review the experiment and the LinkedIn, X, Reddit, Bluesky and YouTube drafts. YouTube gets a script. Check factual claims before sharing. Repeating the request returns your receipt. Another registered client can add an edition until founder review starts.

## Choose your product and client

- To start with your own product, create a public fact sheet named `zipstrapped.product.json` in your project directory. Append `-Project 'C:\path to your project'` to the command before the first install.
- Append `-Client Claude`, `-Client Codex`, `-Client Gemini` or `-Client Antigravity` to select a client. Gemini uses Gemini CLI if installed and otherwise uses Antigravity CLI (`agy`). The default registers detected clients.
- Append `-Classic` for the full `bootstrapper` MCP or `-SkipRegistration` for the app alone. The project MCP is named `zipstrapped`. Existing registrations are preserved. Check the registered path when upgrading or changing projects. Versions have separate data directories. Campaign history is not automatically migrated.

Example fact sheet for your own project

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

Choose a model from `saas`, `app`, `dev`, `web`, `servico` or `fisico`. The selected provider receives product facts, case notes and the text it writes. Keep credentials and personal data out of the fact sheet. Provider account limits apply. Local planning does not require a separate API key.

## Signed catalog and updates

The installer verifies the ZIP and the two [multilingual E5 files](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) before building and testing the local search index. The bundled catalog has 848 sources, 767 plays and 436 variants. Sources include references pending review. It excludes raw transcripts, customer campaigns and private collections.

Setup checks for a newer signed catalog. While running, the app and MCP check GitHub every 30 minutes and verify updates using a pinned Ed25519 public key. These are data updates only. Search keeps the last valid catalog if a check fails. Set `ZIPSTRAPPED_OFFLINE=1` to disable catalog checks. Initial setup still downloads the search model. The classic MCP exposes `library_status` for diagnostics.

## Em português

Execute o comando no PowerShell 7, reabra o cliente e peça **Launch my product**. O piloto usa a ficha pública do Zipstrapped. Para começar com o seu produto, adicione `-Project 'C:\pasta do produto'` ao fim do comando na primeira instalação e use a ficha do exemplo acima. O provedor de IA recebe a ficha e escreve os textos. O plano e os rascunhos ficam salvos localmente. Revise cada versão na aba Canais. O MCP do projeto não aprova, agenda nem publica.
