# Guia de estudo: Claude e Claude Code

Resumo em português feito por um estudante de Análise e Desenvolvimento de Sistemas.
Projeto **não oficial**. Consultado em 01/01/2027; os comandos podem mudar com o tempo.

## O que é

- **Claude:** assistente de IA da Anthropic, usado pelo site ou aplicativo.
- **Claude Code:** ferramenta que trabalha dentro do seu projeto: lê arquivos, edita código e roda comandos.

> O Claude Code **não está incluído no plano gratuito**. É preciso um plano pago (como o Pro) ou uma conta Console (API).

## Instalação no Windows (PowerShell)

```powershell
irm https://claude.ai/install.ps1 | iex
```

Depois, entre na pasta do projeto e digite `claude`.

## Comandos no terminal

| Comando | O que faz |
|---|---|
| `claude` | abre uma conversa |
| `claude "explique este projeto"` | abre já com uma pergunta |
| `claude -p "explique esta função"` | responde e sai (bom para scripts) |
| `claude -c` | continua a última conversa da pasta |
| `claude -r` | escolhe uma conversa antiga para retomar |
| `claude update` | atualiza o programa |

## Comandos dentro da conversa

| Comando | O que faz |
|---|---|
| `/help` | mostra a ajuda |
| `/init` | cria o arquivo `CLAUDE.md` com informações do projeto |
| `/memory` | vê e edita os arquivos `CLAUDE.md` |
| `/clear` | começa uma conversa do zero |
| `/compact` | resume a conversa para liberar espaço |
| `/model` | troca o modelo |
| `/permissions` | define o que o Claude pode fazer |
| `/code-review` | revisa as mudanças do código |
| `/mcp` | conecta ferramentas externas |

Digite `/` para ver a lista disponível na sua versão.

## O que dá para automatizar

- **Estudos:** explicar código linha por linha e criar exercícios.
- **Código:** corrigir erros, escrever testes e revisar mudanças.
- **Documentação:** criar README e comentários.
- **Git:** escrever mensagens de commit.
- **Arquivos:** analisar logs e organizar dados.

### Exemplo: explicar um arquivo de erro

No PowerShell:

```powershell
Get-Content erro.log | claude -p "Explique este erro em portugues e sugira a correcao"
```

## Cuidados

- Revise o que a IA gerar antes de usar: ela pode errar.
- Nunca envie senhas, chaves ou dados pessoais.
- Leia cada pedido de permissão antes de aprovar.

## Fontes

- [Instalação](https://code.claude.com/docs/en/setup)
- [Referência da linha de comando](https://code.claude.com/docs/en/cli-reference)
- [Comandos](https://code.claude.com/docs/en/commands)
- [Resumo de comandos](https://support.claude.com/en/articles/14553413-claude-code-cheatsheet)
