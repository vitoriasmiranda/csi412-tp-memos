# Diagramas UML — Memos

Este documento apresenta os diagramas utilizados para representar a estrutura e o comportamento do **Memos**, uma aplicação de código aberto para criação e organização de notas.

Os diagramas foram elaborados a partir da análise do código-fonte, da estrutura de pacotes e do comportamento observado durante a execução do sistema.

## Sumário

1. [Diagrama de contexto](#1-diagrama-de-contexto)
2. [Diagrama de classes](#2-diagrama-de-classes)
3. [Diagrama de pacotes](#3-diagrama-de-pacotes)
4. [Diagrama de atividades](#4-diagrama-de-atividades)
5. [Diagrama de sequência](#5-diagrama-de-sequência)

## 1. Diagrama de contexto

O diagrama de contexto apresenta o limite do sistema Memos, os atores externos e as principais funcionalidades acessadas por cada ator.

- **Usuário:** cria, edita, exclui, visualiza, filtra, importa e exporta memos.
- **Visitante:** visualiza memos públicos.
- **Administrador:** gerencia usuários, configura a instância e administra integrações.

![Diagrama de contexto do Memos](imagens/diagrama-contexto.png)

## 2. Diagrama de classes

O diagrama de classes representa as principais entidades do domínio e os relacionamentos entre elas.

As classes centrais são `User`, `Memo` e `Space`. Também são representados o conteúdo estruturado do memo (`MemoPayload`), os membros dos espaços (`SpaceMember`), anexos, reações e relações entre memos.

![Diagrama de classes do Memos](imagens/diagrama-classes.png)

## 3. Diagrama de pacotes

O diagrama de pacotes apresenta a organização arquitetural do projeto e as dependências entre seus principais módulos.

Ele destaca:

- frontend React;
- backend e regras de negócio;
- contratos Protobuf e OpenAPI;
- camada de persistência;
- implementações para SQLite, MySQL e PostgreSQL;
- processamento de Markdown e filtros;
- provedores externos de inteligência artificial, identidade e armazenamento.

As setas tracejadas representam dependências entre os pacotes.

![Diagrama de pacotes do Memos](imagens/diagrama-pacotes.png)

## 4. Diagrama de atividades

O diagrama de atividades representa o fluxo de criação de um memo contendo a tag `#pesquisa`.

O fluxo começa com a escrita e o salvamento do memo. Em seguida, o sistema valida os dados, extrai a tag, salva o memo com seu payload, atualiza as estatísticas e apresenta a tag na interface. O losango representa a decisão relacionada à validade do memo.

![Diagrama de atividades da criação de um memo com tag](imagens/diagrama-atividade-tag.png)

## 5. Diagrama de sequência

O diagrama de sequência detalha a troca de mensagens durante a criação de um memo com a tag `#pesquisa`.

O cenário envolve o usuário, o editor, a API, o processamento de Markdown, a persistência, o cache gerenciado pelo React Query e a seção que exibe as tags.

Após o salvamento, as estatísticas são invalidadas e consultadas novamente para que a tag apareça na interface.

![Diagrama de sequência da criação de um memo com tag](imagens/diagrama-sequencia-tag.png)

## Correspondências com o código

Alguns elementos concretos que fundamentam os diagramas são:

| Elemento dos diagramas | Localização no projeto |
| --- | --- |
| Entidades `User`, `Memo`, `Space` e demais estruturas | `store/` |
| Serviços responsáveis pelas operações da API | `server/api/` ou `server/api/v1/` |
| Extração de tags e propriedades do Markdown | `core/memopayload/` e `markdown/` |
| Componentes React e editor de memos | `web/src/components/` |
| Consultas e cache do frontend | `web/src/hooks/` |
| Contratos da API | `proto/api/` |
| Persistência em diferentes bancos de dados | `store/db/sqlite/`, `store/db/mysql/` e `store/db/postgres/` |

---

Os arquivos foram modelados no Draw.io.
