---
name: skill-claude-md-builder
description: Gera um arquivo CLAUDE.md completo e personalizado para qualquer projeto. Use quando o usuario pedir para criar, gerar ou inicializar um CLAUDE.md, documentar um projeto para o Claude Code, configurar instrucoes de projeto para o agente, ou qualquer variacao de "cria um CLAUDE.md para meu projeto".
---

# CLAUDE.md Builder

Gera um CLAUDE.md eficaz para o projeto atual analisando a estrutura de arquivos, stack tecnologica, convencoes e contexto do repositorio.

## Processo

### 1. Analise o projeto

Antes de escrever, colete:

- **Stack**: linguagens, frameworks, gerenciadores de pacote (`package.json`, `pyproject.toml`, `go.mod`, etc.)
- **Estrutura**: diretorios principais, entry points, modulos
- **Comandos**: como buildar, testar, rodar lint, startar dev server
- **Convencoes**: estilo de codigo, naming, estrutura de commits
- **Contexto existente**: README, docs, CI configs (`.github/workflows/`)

Use Glob e Grep para explorar. Nao assuma — leia os arquivos.

### 2. Escreva o CLAUDE.md

Estrutura recomendada (adapte ao projeto):

```markdown
# [Nome do Projeto]

[1-2 frases descrevendo o que e o projeto e seu objetivo principal.]

## Comandos Essenciais

\`\`\`bash
# instalar dependencias
...

# rodar em dev
...

# build
...

# testes
...

# lint / format
...
\`\`\`

## Arquitetura

[Descricao breve da estrutura de diretorios e modulos principais. So o que nao e obvio pelo nome das pastas.]

## Convencoes

[Regras de estilo, naming, padroes de commit, estrutura de PRs — apenas o que diverge do padrao da linguagem/framework.]

## Contexto Importante

[Decisoes de arquitetura nao obvias, limitacoes conhecidas, integrações criticas, gotchas que um dev novo precisaria saber.]
```

### 3. Regras de qualidade

- **Seja especifico**: comandos reais, nao genericos ("npm run dev", nao "rode o servidor")
- **Sem o obvio**: nao documente o que qualquer dev ja sabe sobre o framework
- **Foque no "por que"**: convencoes sem motivo claro merecem uma linha de contexto
- **Mantenha curto**: o CLAUDE.md entra em todo contexto — cada linha tem custo
- **Salve em**: raiz do projeto (`./CLAUDE.md`) salvo instrucao contraria

### 4. Confirme antes de salvar

Mostre o rascunho ao usuario e pergunte se quer ajustes antes de escrever o arquivo.
