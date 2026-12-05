# 9. Uso de inteligência artificial

Uso de IA generativa pela dupla ao longo do trabalho, da análise do Memos à implementação da evolução proposta.

> **Princípio adotado:** resposta de IA não é evidência. Tudo o que veio da IA foi conferido no próprio repositório do Memos (código, commits, tags, issues e PRs), e todo código foi executado e testado por nós antes de entrar no fork.

## Ferramenta utilizada

Claude (Anthropic), usado pela dupla ao longo do trabalho.

## Objetivo

Usamos a IA como apoio em todas as etapas, dentro dos usos que o enunciado permite:

- **compreensão de código:** entender a estrutura do Memos, a API e o acesso ao banco;
- **pesquisa:** encontrar issues, PRs e commits que servissem de evidência;
- **geração de alternativas:** levantar opções de evolução para o software;
- **implementação e testes:** apoio na escrita do código e dos testes da funcionalidade de adiar memos;
- **revisão textual:** organizar e revisar os textos de cada seção;
- **compreensão de conceitos:** relacionar o que observamos com os processos vistos na disciplina.

## Principais prompts

Os pedidos feitos à IA foram, em geral, destes tipos:

- revisar se o que escrevemos sobre o Memos estava correto em relação ao repositório;
- encontrar evidências (issues, PRs, commits e arquivos) para requisitos, personas e evolução;
- sugerir funcionalidades que poderiam ser propostas como evolução;
- explicar passo a passo como implementar uma parte do código, para que nós fizéssemos as alterações;
- ajudar a resolver erros de compilação, testes e formatação;
- revisar a clareza e a organização dos textos.

## Resultados utilizados

- Correções e evidências nas seções de descoberta, processo e requisitos.
- Estrutura da proposta de evolução, do MVP e da análise de impacto, baseada em issues reais do projeto.
- Apoio na implementação do adiamento de memos e da página "Adiados", e nos testes em Go e TypeScript.
- Soluções para problemas do ambiente, como a geração de código pelo `buf` e o fim de linha do Windows.
- Rascunhos dos textos de implementação e de ética, revisados por nós.

## Resultados descartados

- Outras ideias de evolução sugeridas pela IA, que não escolhemos.
- Arquivos entregues prontos de uma vez: preferimos refazer cada um à mão, entendendo as mudanças.
- Comentários no código gerado.
- Sugestões que não batiam com o que encontramos no repositório.
- Comentários de revisão prontos: cada um escreveu os seus ao revisar o PR do outro.

## Como as informações foram verificadas

- Abrimos no GitHub as issues, PRs e commits citados e conferimos autor, datas e conteúdo.
- Conferimos no código do Memos os arquivos e trechos usados como evidência.
- Rodamos no nosso computador os testes (`go test` e `vitest`) e as verificações do projeto (`pnpm lint`).
- Testamos a funcionalidade com o Memos rodando localmente: o memo sumiu da linha do tempo, apareceu em "Adiados" e voltou sozinho na data (prints em `06-implementacao/telas`).
- Cada um revisou o PR do outro antes do merge.