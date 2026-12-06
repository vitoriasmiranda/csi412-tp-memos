# Diagramas UML — Memos

Este documento apresenta os diagramas utilizados para representar a estrutura e o comportamento do **Memos**, uma aplicação de código aberto para criação e organização de notas.

## 1. Diagrama de contexto

O diagrama de contexto apresenta o limite do sistema Memos, os atores externos e as principais funcionalidades acessadas por cada ator.

- **Usuário:** cria, edita, exclui, visualiza, filtra, importa e exporta memos.
- **Visitante:** visualiza memos públicos.
- **Administrador:** gerencia usuários, configura a instância e administra integrações.

![Diagrama de contexto do Memos](imagens/diagrama-contexto.png)

## 2. Diagrama de classes

O diagrama de classes representa as principais entidades do domínio e os relacionamentos entre elas.

As classes centrais são `User`, `Memo` e `Space`. Também são representados o conteúdo estruturado do memo (`MemoPayload`), os membros dos espaços (`SpaceMember`), anexos, reações e relações entre memos. Na `v0.31.0`, `MemoPayload` possui `Tags`, `Location` e `Property`; o campo `HideUntil` pertence à evolução desenvolvida pela dupla e, por isso, não aparece neste diagrama da versão original.

![Diagrama de classes do Memos](imagens/diagrama-classes.png)

## 3. Diagrama de pacotes

O diagrama de pacotes apresenta a organização arquitetural do projeto e as dependências entre seus principais módulos.

Ele destaca:

- frontend React;
- backend e regras de negócio;
- contratos Protobuf em `proto/` e código gerado em `proto/gen/` e `web/src/types/proto/`;
- camada de persistência;
- implementações para SQLite, MySQL e PostgreSQL;
- processamento de Markdown e filtros;
- provedores externos de inteligência artificial, identidade e armazenamento.

As setas tracejadas representam dependências entre os pacotes.

![Diagrama de pacotes do Memos](imagens/diagrama-pacotes.png)

## 4. Diagrama de atividades

O diagrama de atividades representa o fluxo de criação de um memo contendo a tag `#pesquisa`.

O fluxo começa com a escrita e o salvamento do memo. Em seguida, o sistema valida os dados, extrai a tag, salva o memo com `payload.tags`, invalida o cache e recarrega as estatísticas antes de apresentar a tag na interface. O losango representa a decisão relacionada à validade do memo.

![Diagrama de atividades da criação de um memo com tag](imagens/diagrama-atividade-tag.png)

## 5. Diagrama de sequência

O diagrama de sequência detalha a troca de mensagens durante a criação de um memo com a tag `#pesquisa`.

O cenário envolve o usuário, o editor, a API, o processamento de Markdown, o `Store`, o cache gerenciado pelo React Query e a seção que exibe as tags.

Após o salvamento, as estatísticas são invalidadas e consultadas novamente para que a tag apareça na interface.

![Diagrama de sequência da criação de um memo com tag](imagens/diagrama-sequencia-tag.png)

## Correspondências com o código

As correspondências abaixo foram conferidas diretamente na tag `v0.31.0` e relacionam elementos dos diagramas a elementos concretos do código:

| Elemento do diagrama | Diagrama | Elemento concreto no código |
| --- | --- | --- |
| Classe `User` | Classes | A classe `User` corresponde à struct `User` em `store/user.go`. |
| Classe `Memo` | Classes | A classe `Memo` corresponde à struct `Memo` em `store/memo.go`. |
| Classes `Space` e `SpaceMember` | Classes | As classes correspondem às structs `Space` e `SpaceMember` em `store/space.go`. |
| Classe `MemoPayload` | Classes | A classe corresponde à mensagem Protobuf `MemoPayload` em `proto/store/memo.proto`. |
| Enumeração `MemoRelationType` | Classes | A enumeração e os valores `REFERENCE` e `COMMENT` correspondem ao tipo e às constantes de `store/memo_relation.go`. |
| Pacotes `sqlite`, `mysql` e `postgres` | Pacotes | Os pacotes correspondem aos diretórios `store/db/sqlite/`, `store/db/mysql/` e `store/db/postgres/`. |
| `MarkdownService` e `ExtractAll(content)` | Sequência | Correspondem ao método `ExtractAll` da interface `Service` em `markdown/markdown.go`, chamado por `RebuildMemoPayload` em `core/memopayload/runner.go`. |
| `APIService` e `CreateMemo` | Sequência | O participante representa `APIV1Service`; a operação corresponde a `CreateMemo` em `server/api/v1/memo_service.go`, com a preparação em `server/api/v1/memo_create_helpers.go`. |
| `GetUserStats` e `tagCount` | Sequência | Correspondem à função `GetUserStats` em `server/api/v1/user_service_stats.go` e ao campo `tag_count` em `proto/api/v1/user_service.proto`. |
| React Query: “Invalidar estatísticas” | Sequência | Corresponde a `invalidateQueries({ queryKey: userKeys.stats() })` em `web/src/hooks/useMemoQueries.ts`. |
| `TagsSection` | Sequência | Corresponde ao componente `web/src/components/AppSidebar/TagsSection.tsx`. |

---

Os arquivos foram modelados no Draw.io.
