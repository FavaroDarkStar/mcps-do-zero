# mcps-do-zero

Projeto de estudos da pós-graduação em **Engenharia de Software com IA Aplicada** (UniPDS), disciplina **Model Context Protocol (MCP)**, **módulo 4**.

No material da disciplina, este módulo é a Unidade 4, *CypherSuite MCP: desenvolvendo servidores MCP do zero*. O ponto de partida foi o template da aula. O que está neste repositório é o servidor concluído em aula: tools, resource, prompt, testes com um cliente MCP e uso no editor.

## O que o servidor faz

Servidor MCP local, em stdio, que cifra e decifra texto com AES-256-CBC.

| Capacidade | Nome | Descrição |
|---|---|---|
| Tool | `encrypt_message` | Cifra um texto com uma passphrase |
| Tool | `decrypt_message` | Decifra um texto cifrado com a mesma passphrase |
| Resource | `encryption://info` | Descreve o algoritmo, a derivação da chave e o formato da saída |
| Prompt | `encrypt_message_prompt` | Pede ao agente para cifrar uma mensagem usando a tool |

### Como a criptografia funciona

- **Algoritmo:** AES-256-CBC
- **Derivação da chave:** `scrypt(passphrase, salt fixo, 32)`. Qualquer passphrase vira uma chave de 32 bytes
- **Formato:** `<IV em hex>:<ciphertext em hex>`. Guarde a string inteira para decifrar
- **IV:** 16 bytes aleatórios a cada cifragem. A mesma mensagem cifrada duas vezes produz saídas diferentes

## Requisitos

- Node.js v24.14.0 (campo `engines` do `package.json`)
- O TypeScript roda direto no Node, sem etapa de build

## Instalação

```bash
npm install
```

## Usar no Cursor

A configuração do projeto já está em `.cursor/mcp.json`. Abra a pasta `05-mcps-do-zero-template` como workspace. Em **Customize → MCPs**, o servidor `ciphersuite-mcp` deve aparecer ligado.

No chat do agente:

```text
Encripte a mensagem "Hello, World!" com a chave "my-secret-key"
```

```text
Descriptografe esta mensagem: <iv>:<ciphertext> com a chave "my-secret-key"
```

```text
Mostre o resource encryption://info
```

Os imports do SDK usam o sufixo `.js` (`@modelcontextprotocol/sdk/server/stdio.js`). O mapa de exports do pacote não completa essa extensão, e o Node não a inventa.

## Usar no VS Code

A aula também conecta o servidor pelo Copilot Chat. Crie `.vscode/mcp.json` na raiz do projeto:

```json
{
  "servers": {
    "ciphersuite-mcp": {
      "command": "node",
      "args": [
        "--experimental-strip-types",
        "CAMINHO_ABSOLUTO_DO_PROJETO/src/index.ts"
      ]
    }
  }
}
```

Recarregue a janela e use o chat em modo Agent com os mesmos pedidos acima.

## MCP Inspector

```bash
npm run mcp:inspect
```

Abre o inspector em `http://localhost:5173`, já conectado ao servidor, para exercitar tools, resources e prompts.

## Testes

```bash
npm test
```

```bash
npm run test:dev
```

O cliente de teste sobe o servidor por stdio. A suíte cobre:

- cifrar uma mensagem
- decifrar com a mesma passphrase e obter o texto original
- listar o resource `encryption://info`
- buscar o prompt `encrypt_message_prompt`

## Estrutura

```text
.cursor/mcp.json    configuração do servidor no Cursor
src/index.ts        sobe o servidor no transporte stdio
src/mcp.ts          tools, resource e prompt
src/service.ts      AES-256-CBC com scrypt
tests/helpers.ts    cliente MCP usado nos testes
tests/mcp.test.ts   testes das tools, do resource e do prompt
```

## Scripts

| Script | Descrição |
|---|---|
| `npm start` | Sobe o servidor (uso pelos clientes MCP) |
| `npm run dev` | Sobe com watch e inspector do Node |
| `npm test` | Roda os testes uma vez |
| `npm run test:dev` | Roda os testes em watch, com debugger |
| `npm run mcp:inspect` | Abre o MCP Inspector |
