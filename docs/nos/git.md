<!-- Gerado por `npm run docs:nodes` a partir de src/web/docs/node_docs. Não edite à mão. -->

# Git

> Atualiza a branch do item, envia ou abre o PR

## O que faz

Executa uma ação de git na branch do item: atualiza com a base, envia a branch ou abre o PR. O resultado traz o link do PR e o nome da branch.

## Quando usar

- Para abrir o PR depois que o código foi revisado e testado.

## Entradas

| Porta | Nome técnico | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- | --- |
| Item atual | `item` | `workItem` | sim | O item cuja branch recebe a ação. |
| Texto do PR | `body` | `text` | não | Opcional. O texto usado na descrição do PR. |

## Saídas

| Porta | Nome técnico | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- | --- |
| Resultado | `result` | `json` | sim | O link do PR, a branch e os detalhes da ação. |

## Campos

### Ação (`action`)

O que fazer com a branch do item.

- Opções:
  - `rebase` — Rebase: Atualiza a branch com a base. A base é buscada no host, com a credencial do GitHub do projeto; o rebase roda no worktree do item. Se o rebase parar em conflitos, um agente resolve; se falhar por outro motivo (a base não pôde ser buscada, o worktree tem mudanças), o nó falha com a mensagem do git.
  - `push` — Push: Envia a branch para o GitHub.
  - `open_pr` — Abrir PR: Faz push e abre o PR.

### Branch base (`baseBranch`)

A branch de onde o item parte e para onde o PR aponta.

- Padrão: Vazio (usa a do projeto)

### Rascunho (`draft`)

Abre o PR como rascunho.

- Padrão: Desligado

### Texto do PR vem de (`bodyFrom`)

O dado usado como descrição do PR, como o resumo do Reviewer ligado em Texto do PR. Escolha no seletor; os textos aparecem primeiro.

- Padrão: Vazio (texto padrão)

## Exemplos

### Abrir PR em rascunho

Abre o PR como rascunho, com o resumo do Dev como descrição.

```json
{
  "action": "open_pr",
  "draft": true
}
```

## Erros comuns

- Abrir o PR antes de rodar os testes.

## Relacionados

- [Aprovação humana](gate.md)
- [Saída](output.md)
