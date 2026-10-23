# Avaliação da organização do código: Debinatos

**Nota: 7,5 / 10**

A arquitetura é boa e pensada. O que tira pontos são a duplicação na camada visual e alguns hooks e componentes grandes demais. Nenhum arquivo foi modificado.

Estado atual: o `tsc` passa sem erros, o ESLint mostra 0 erros e 7 avisos de acessibilidade, e os 45 testes passam. O Prettier aponta só [contato/page.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/contato/page.tsx) como fora do padrão. Observação: os scripts `npm run …` não rodam na sua máquina, porque o Node local é o 26 e o `devEngines` exige o 24. Rodei as ferramentas direto pelo `node_modules/.bin`.

## O que está bom

- **Camadas claras em `src/lib/`:** `domain/` (lógica pura), `server/` (com `server-only`), `state/`, `storage/`, `types/` e `constants/`. É fácil saber onde cada coisa fica.
- **Colocation por rota:** usa `_components/` e `_lib/` dentro de cada rota, e os componentes compartilhados ficam em `src/components/` separados por assunto (`layout`, `product`, `ui`).
- **Hooks separados da view:** o padrão `use-*.ts` + componente é aplicado de forma consistente.
- **Lógica de domínio pura e testada:** [cart.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/domain/cart.ts), [highlights.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/domain/highlights.ts) e [admin-input.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/domain/admin-input.ts) são funções sem React, fáceis de testar.
- **Server actions validam no servidor** e a autenticação está bem isolada em [auth.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/server/auth.ts).
- **Ferramentas e documentação:** ordenação de imports, Prettier, Makefile, migrações versionadas e um README muito completo.

## O que pode melhorar (por prioridade)

### 1. Duplicação de estilos (o maior problema)
- A classe do botão primário (`inline-flex … rounded-lg border border-brand bg-brand …`) aparece copiada em **13 arquivos**.
- O container de página (`mx-auto min-h-125 w-[calc(100%-36px)] max-w-310 …`) se repete em **8 arquivos**.
- Há **55 cores fixas** (`[#d7bbb0]`, `[#f0e8de]`, `[#b32217]`…), embora já exista `@theme` com tokens em [globals.css](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/globals.css).
- Dentro de [Admin.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_components/Admin.tsx), a classe do botão de aba se repete 3 vezes, a do `<th>` 5 vezes e a do `<td>` 5 vezes.

**Sugestão:** criar componentes `Button` (com variantes primary/secondary), `PageContainer`, `Tabs` e `DataTable` em `components/ui/`, e mover as cores para tokens (`--color-line-soft`, `--color-error`…).

### 2. Hooks que devolvem dados demais
- [use-product-editor.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_lib/use-product-editor.ts) tem 9 `useState` separados e devolve 25 campos. Por isso o [ProductEditor.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_components/ProductEditor.tsx) gasta 27 linhas só desestruturando.
- **Sugestão:** um único estado `form` (objeto ou `useReducer`) com `setField(name, value)`.
- O upload para o Cloudinary (montar o FormData, o `fetch`, tratar a resposta) está dentro do hook. Ficaria melhor numa função própria, por exemplo `lib/client/upload-image.ts`.

### 3. Validação e números mágicos duplicados entre cliente e servidor
- Os mesmos limites aparecem soltos em vários lugares: 5 fotos, 5 MB, `2147483647`, 100/40/150/2000 caracteres, estoque baixo `<= 3` e o `72` bytes da senha.
- Eles estão em [use-product-editor.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_lib/use-product-editor.ts), [admin-input.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/domain/admin-input.ts), [ProductEditor.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_components/ProductEditor.tsx) (nos `maxLength`) e [get-stats.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_lib/get-stats.ts).
- **Sugestão:** um `PRODUCT_LIMITS` em `lib/constants/`, reutilizado pelo formulário, pelo parser e pelo HTML. O cliente pode inclusive chamar o próprio `parseProductInput` em vez de repetir as regras.
- O mesmo vale para o lock `77120001` em [actions.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_lib/actions.ts) e para a validação de login escrita direto na action, que poderia ir para `domain/`, ao lado do `parseProductInput`.

### 4. Fluxo de dados centralizado demais no layout
- O [layout.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/layout.tsx) busca **todos** os produtos e os envia para um contexto no cliente. Isso vale em toda página, inclusive no admin, que ainda busca de novo com `getProducts(true)`.
- O catálogo e a página de produto são client components que leem desse contexto. Uma consequência: a página de produto tem título fixo ("Um pequeno encanto") e não consegue gerar metadata por produto.
- O [CatalogContent.tsx](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/components/providers/CatalogContent.tsx) usa uma lista fixa de pathnames para decidir quando mostrar o erro. Isso quebra fácil quando surgir uma rota nova.
- O `StoreContext` mistura carrinho e favoritos com o sistema de toast. Separar um `ToastContext` deixaria cada parte com uma responsabilidade só.

### 5. Inconsistências menores
- **Imports:** [use-store-state.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/lib/state/use-store-state.ts) e outros arquivos de `lib/` usam caminhos relativos (`../domain/cart`), enquanto o resto do projeto usa `@/`.
- **Nomes antigos:** `DemoBanner` ainda carrega o nome de "demo" depois da migração para `StoreState`. E o `CatalogContent` fica em `providers/`, mas não é um provider.
- **Páginas que só redirecionam:** `checkout`, `perfil` e `pedido/[id]` existem só para redirecionar. Isso caberia em `redirects` no `next.config.ts` (vale confirmar na doc do Next 16, que tem mudanças).
- **Tipo de retorno das actions:** `ActionResult = { error?; success? }` é frouxo, e a `authorizeImageUpload` retorna em outro formato. Uma união discriminada (`{ ok: true } | { ok: false; error }`) seria mais segura.
- **Lógica repetida em [use-highlights.ts](https://github.com/iweti/Debinatos/blob/67b1db7dcf0bd59832c3309f793c207a95977826/src/app/admin/_lib/use-highlights.ts):** o cálculo de "favoritos publicados" está escrito duas vezes. Poderia virar uma função em `domain/highlights.ts`.
- **Comentários:** alguns estão em inglês, outros em português.
- **Testes:** ficam todos em `src/lib/__tests__/`, até os que testam `app/admin/_lib/actions.ts`. Deixar os `*.test.ts` ao lado do arquivo testado facilitaria a navegação.
- **Pasta `.agents/skills/`:** são 28 arquivos versionados no repositório que não são código do projeto. Vale confirmar se devem mesmo estar no repo.

## Nota por critério

| Critério | Nota |
|---|---|
| Estrutura de pastas e camadas | 8,5 |
| Separação de responsabilidades | 7 |
| Reuso e duplicação (UI) | 5 |
| Tipagem e validação | 8 |
| Testes | 7 |
| Ferramentas e documentação | 9 |

Para subir a nota com o menor esforço: extrair os componentes de UI (item 1) e centralizar os limites (item 3). As duas coisas são mecânicas, de baixo risco, e tiram boa parte do ruído dos componentes maiores.
