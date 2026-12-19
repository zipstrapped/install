# Zipstrapped Installer

Instale o Zipstrapped em uma linha no PowerShell 7, em Windows x64. Tenha Python 3.13 ou uv e pelo menos um cliente MCP instalado.

```powershell
$setup = Join-Path ([IO.Path]::GetTempPath()) 'install-zipstrapped-0.15.0.ps1'; Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.15.0/install-zipstrapped.ps1' -OutFile $setup -ErrorAction Stop; & $setup
```

O instalador verifica o SHA-256 do pacote, instala as dependências incluídas e registra o MCP local com os clientes encontrados no PATH. Use `-Client Claude`, `-Client Codex`, `-Client Gemini` ou `-Client Antigravity` para escolher um. Depois de reabrir o agente, peça para rodar `launch_board` via MCP.

Cada agente usa sua própria sessão. A edição pública inicial inclui plays, resumos e links de referência. O índice semântico do acervo completo, as transcrições originais e os dados privados da instalação de desenvolvimento ficam fora deste pacote.
