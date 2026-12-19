# Zipstrapped 0.15.1

Instale em Windows x64 pelo PowerShell 7. Tenha Python 3.13 x64 ou uv e pelo menos um cliente MCP no PATH.

```powershell
$setup = Join-Path ([IO.Path]::GetTempPath()) 'install-zipstrapped-0.15.1.ps1'; Invoke-WebRequest 'https://github.com/zipstrapped/install/releases/download/v0.15.1/install-zipstrapped.ps1' -OutFile $setup -ErrorAction Stop; & $setup
```

O instalador verifica o pacote do GitHub e baixa dois arquivos do [modelo multilíngue E5](https://huggingface.co/intfloat/multilingual-e5-small/tree/614241f622f53c4eeff9890bdc4f31cfecc418b3) do Hugging Face, cerca de 135 MB adicionais. Verifica o SHA-256 dos dois e gera o índice local dos resumos públicos antes de registrar o MCP. A versão inclui resumos e links de referência. As transcrições completas e os bancos privados ficam fora do pacote.

## Crie seu primeiro plano

Abra `%LOCALAPPDATA%\Zipstrapped\0.15.1\Iniciar.cmd` e descreva o produto, o público e a meta. O planejamento local funciona sem chave de API. Os textos gerados ficam em rascunho para revisão.

Para trabalhar pelo seu agente, reabra o cliente e peça “Use o servidor bootstrapper para buscar exemplos de primeira venda com semantic_search e gerar um experimento com build_plan para meu SaaS de agenda para professores”. O cliente usa sua própria sessão.

## Opções e recuperação

Acrescente `-Client Claude`, `-Client Codex`, `-Client Gemini` ou `-Client Antigravity` ao final do comando para escolher um cliente. Use `-SkipRegistration` se só quiser a aplicação local. O padrão registra os clientes encontrados e preserva servidores já configurados com o nome `bootstrapper`.

Se o download falhar ou o índice estiver danificado, repita o comando. Ele verifica os arquivos já baixados e reaproveita os vetores válidos. A instalação usa uma pasta por versão. Quem já usava a 0.15.0 mantém os dados e a configuração anterior. Para usar a nova versão com um MCP já registrado, confira o caminho do servidor no cliente e aponte-o para a nova pasta. A migração do histórico não é automática.
