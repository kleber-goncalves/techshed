# CONTEXTO DE CONTINUIDADE — ARQUITETURA DO BACKEND TECHSHED

> **Documento de contexto para um novo chat/assistente.** Leia este arquivo antes de continuar o trabalho de arquitetura no repositório. Ele registra o estado analisado, as decisões acordadas e o plano proposto. Não representa uma implementação já realizada.

## 1. Objetivo deste documento

Evitar que uma nova conversa recomece a análise do zero ou confunda a arquitetura desejada com a arquitetura que já existe. Use este arquivo como ponto de partida, mas confirme o estado atual do GitHub antes de qualquer alteração: branches, commit, arquivos e dependências podem ter mudado.

## 2. Repositórios e referência de arquitetura

### Projeto que será reorganizado

- Repositório: `kleber-goncalves/techshed`
- Branch analisada: `feat/dashboard-admin`
- Commit analisado: `abb8f1eb8546e256c7258b56b1b9482f739824b2`
- Link da branch: <https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin>
- Stack observada: Next.js `16.1.2`, React `19.2.3`, Supabase JS `2.95.3`, Prisma `7.4.x`, PostgreSQL e JavaScript/JSX.

### Projeto usado como referência pelo usuário

- Repositório: `kleber-goncalves/community_library`
- Branch analisada: `main`
- Commit da árvore consultada: `bd2371091288e6182f7770efea7d6f7dda8a8792`
- Link: <https://github.com/kleber-goncalves/community_library/tree/main/src>
- Stack: Node.js + Express + SQLite.
- Organização ensinada/praticada pelo usuário: `routes → controller → service → repositories`, com `middlewares`, `schema` e `config`.

O usuário deseja manter esse modelo mental e essa separação explícita no TechShed, adaptando-o ao Next.js. Não insistir que controllers são desnecessários: reconhecer que os Route Handlers substituem a camada de roteamento do Express, mas controllers podem ser mantidos para separar a interface HTTP dos casos de uso.

## 3. Decisão arquitetural acordada como direção

Adotar uma arquitetura em camadas com organização por responsabilidade:

```text
Next.js Route Handler (app/api)
          ↓
Controller (coordenação HTTP)
          ↓
Service (caso de uso / regra de negócio)
          ↓
Repository (persistência via Prisma)
          ↓
PostgreSQL
```

Integrações externas, como Supabase Auth e Supabase Storage, devem ficar atrás de módulos/serviços de infraestrutura adequados. Validação, autenticação e autorização também devem ser reutilizáveis.

**Decisão importante para Next.js:** não criar uma segunda pasta `routes` dentro de `src/server`. O `src/app/api/**/route.js` já define as rotas HTTP. Cada Route Handler delega ao controller correspondente. Não copiar `express.Router()`, `req`, `res`, `next()` ou `router.use()` do Community Library.

### Estrutura-alvo inicial (proposta; ainda não implementada)

```text
src/
├── app/
│   ├── (login)/
│   ├── (privado)/
│   ├── (publico)/
│   └── api/                         # Rotas nativas do Next.js
│       ├── addresses/
│       ├── admin/
│       ├── cards/
│       ├── cart/
│       ├── catalogo/
│       ├── favorites/
│       ├── syncUser/
│       └── users/
│
├── server/                          # Código exclusivo do servidor
│   ├── config/                      # Clientes/configuração de infraestrutura
│   │   ├── prisma.js
│   │   ├── supabase.js
│   │   └── supabase-admin.js
│   ├── controllers/                 # Adaptadores HTTP por domínio
│   ├── services/                    # Regras de negócio/casos de uso
│   ├── repositories/                # Consultas e persistência
│   ├── middlewares/                 # Funções reutilizáveis de auth/role/validação
│   ├── schemas/                     # Schemas Zod de entrada
│   └── mappers/                     # Conversão DB ↔ DTO/formato de saída
│
├── components/                      # UI
├── contexts/                        # Estado/contextos React
├── hooks/                           # Hooks React/client-side
├── layout/                          # Componentes/layouts existentes
├── lib/                             # Utilitários e clientes HTTP do frontend
├── provider/
└── style/

prisma/                              # schema e migrations Prisma
supabase/                            # config e migrations Supabase/RLS
```

Não criar arquivos vazios para preencher a árvore. Criar uma camada somente quando existir lógica real para ela.

## 4. Estado real encontrado no TechShed

A árvore da branch analisada tinha 493 caminhos e incluía as áreas abaixo.

### 4.1 API Routes existentes

- `src/app/api/addresses/route.js`
- `src/app/api/addresses/[id]/route.js`
- `src/app/api/cards/route.js`
- `src/app/api/cards/[id]/route.js`
- `src/app/api/cart/route.js`
- `src/app/api/favorites/route.js`
- `src/app/api/catalogo/route.js`
- `src/app/api/catalogo/flat/route.js`
- `src/app/api/syncUser/route.js`
- `src/app/api/users/route.js`
- `src/app/api/users/[id]/route.js`
- `src/app/api/users/avatar/route.js`
- `src/app/api/admin/route.js`
- `src/app/api/admin/check/route.js`
- `src/app/api/admin/products/route.js`
- `src/app/api/admin/products/[id]/route.js`
- `src/app/api/admin/products/categories/route.js`
- `src/app/api/admin/uploads/route.js`

### 4.2 Auxiliares encontrados

- `src/lib/prisma/prisma.js`: instancia/configuração do Prisma.
- `src/lib/supabase/supabaseClient.js`: cliente Supabase com chave pública.
- `src/lib/supabase/supabaseAdmin.js`: cliente Supabase com Service Role; deve permanecer estritamente server-side.
- `src/lib/helpers/server/auth/adminAuth.js`: extrai Bearer token, valida usuário no Supabase, consulta o usuário no Prisma e verifica `role === "ADMIN"`.
- `src/lib/catalogo-db.js`: executa consultas Prisma e também mapeia dados do catálogo para o formato esperado pelo frontend.
- `src/lib/helpers/authHelper.js`: cliente HTTP frontend que chama `/api/syncUser`.
- `src/lib/helpers/api/*`, `src/lib/userApi.js`: clientes HTTP do frontend. Não são repositories do backend.
- `src/hooks/*`: hooks React para consumo de funcionalidades; não mover para `src/server`.

### 4.3 Modelo de dados

O `prisma/schema.prisma` analisado tinha modelos `User`, `Address`, `Card`, `Produto`, `ProdutoImagem`, `ProdutoVariante`, `ProdutoVarianteImagem`, `CartItem` e `Favorite`, além do enum `UserRole` (`CUSTOMER`, `ADMIN`).

### 4.4 Ausências confirmadas na árvore analisada

Não havia pastas dedicadas `src/server`, `controllers`, `services`, `repositories`, `middlewares` ou `schemas` no backend do TechShed. Existem responsabilidades equivalentes implementadas dentro de Route Handlers e helpers.

## 5. Avaliação técnica já realizada

### 5.1 Problema estrutural central

Vários arquivos `route.js` acumulam:

1. leitura da requisição e parâmetros;
2. autenticação/autorização;
3. validação/normalização de payload;
4. regras de negócio;
5. consultas e gravações Prisma;
6. integração com Supabase Storage;
7. tratamento de erros e respostas HTTP.

O exemplo mais evidente é `src/app/api/admin/products/route.js`, que contém normalização de dados, slug, imagens, variantes, regras e consultas Prisma. `src/app/api/admin/products/[id]/route.js` contém lógica extensa para atualização de produto, variantes, imagens e remoção de imagens antigas do Storage.

### 5.2 Repetição de autenticação

As rotas de endereços, cartões, carrinho e favoritos repetem extração do token e chamada `supabase.auth.getUser()`. O helper administrativo centraliza parte da verificação, mas não existe uma abstração comum suficientemente aplicada para usuário autenticado e administrador.

### 5.3 Mistura de responsabilidades no catálogo

`src/lib/catalogo-db.js` executa consultas Prisma e transforma a estrutura dos registros em payload de catálogo. Separar consulta e mapeamento melhora testes e deixa explícito o contrato de saída.

### 5.4 Pontos funcionais/de segurança a revisar durante a migração

- `useAuth.js` chama `POST /api/syncUser` após login. `syncUser/route.js` faz `upsert` com `update: {}` e não atualiza `role`.
- `src/app/api/admin/route.js` usa `ADMIN_EMAILS` para resolver a role e faz upsert com role, mas o fluxo de login analisado não chama essa rota. Existe risco de a promoção/configuração administrativa não ser aplicada no login.
- `src/app/api/users/[id]/route.js` atualiza email no PostgreSQL, sem sincronizar explicitamente a identidade no Supabase Auth; isso pode criar divergência entre os dois sistemas.
- `src/app/api/users/avatar/route.js` remove arquivo do Storage, mas a implementação consultada não limpa os campos `avatarUrl` e `avatarStoragePath` do registro Prisma após remoção.
- Upload de produto em `src/app/api/admin/uploads/route.js` deve receber validação de MIME/type, extensão confiável e tamanho máximo, alinhada à política de upload.
- `src/app/api/cards/[id]/route.js` acessava `params.id` sem `await`, enquanto o restante do projeto já usa parâmetros assíncronos. Conferir a compatibilidade com a versão Next.js antes de corrigir.
- A lógica de slug deve tratar concorrência: a restrição `unique` no banco é a garantia final; capturar Prisma `P2002` e devolver conflito apropriado.
- Não confiar em `userId`, role ou proprietário enviados pelo frontend. Derivar a identidade do token validado no backend.
- RLS não substitui as verificações das APIs. O nível de privilégio da conexão Prisma deve ser conhecido.

### 5.5 Documentação desatualizada

- `docs/arquitetura-backend.md` cobre um subconjunto de fluxos (syncUser, cartões, endereços e perfil) e não representa todos os módulos API atuais.
- `docs/autenticacao-rotas-rls.md` tem descrição de rotas e do papel administrativo que precisa ser confrontada com o código, em especial `syncUser` vs `/api/admin`.
- `docs/admin-dashboard-branch.md` instrui confirmar que `/api/syncUser` atualiza a role, mas o handler analisado não atualiza.
- `docs/estrutura-pasta-extenção.md` é uma árvore antiga gerada em 20/02/2026, não deve ser tomada como inventário atual.

## 6. Mapeamento inicial de módulos para as camadas

| Domínio | Route Handlers atuais | Controller | Service | Repository | Observações |
|---|---|---|---|---|---|
| Auth/sync | `/api/syncUser`, `/api/admin` | `auth.controller.js` | `auth.service.js` | `user.repository.js` | Resolver um único fluxo autoritativo; não manter duas rotas concorrentes de sincronização sem motivo. |
| Admin access | `/api/admin/check` | `admin.controller.js` ou controller de auth | `admin-auth.service.js` | `user.repository.js` | Reutilizar autenticação e autorização; 404 mascarado é decisão de resposta HTTP. |
| Users | `/api/users`, `/api/users/[id]`, `/api/users/avatar` | `user.controller.js` | `user.service.js` | `user.repository.js` | Separar perfil, administração de usuários e Storage quando necessário. |
| Products | `/api/admin/products`, `/api/admin/products/[id]`, `/categories` | `product.controller.js` | `product.service.js` | `product.repository.js` | Primeiro módulo recomendado para migração por complexidade. |
| Uploads | `/api/admin/uploads` | `upload.controller.js` ou `product.controller.js` | `storage.service.js` | Não necessariamente repository Prisma | Storage é serviço externo; não forçar repository sem persistência. |
| Catalog | `/api/catalogo`, `/api/catalogo/flat` | `catalog.controller.js` | `catalog.service.js` | `product.repository.js` | Reutilizar consultas de produtos e mapper. |
| Addresses | `/api/addresses`, `/api/addresses/[id]` | `address.controller.js` | `address.service.js` | `address.repository.js` | Sempre usar `user.id` autenticado como proprietário. |
| Cards | `/api/cards`, `/api/cards/[id]` | `card.controller.js` | `card.service.js` | `card.repository.js` | Persistir somente dados seguros; projeto armazena `last4`, não PAN completo. |
| Cart | `/api/cart` | `cart.controller.js` | `cart.service.js` | `cart.repository.js` | Preservar transação de substituição do carrinho. |
| Favorites | `/api/favorites` | `favorite.controller.js` | `favorite.service.js` | `favorite.repository.js` | Preservar deduplicação e transação. |

Nomes sugeridos no singular e com sufixos: `product.controller.js`, `product.service.js`, `product.repository.js`, `product.schema.js`. Manter uma convenção única em todo o projeto.

## 7. Regras de dependência (não inverter as camadas)

```text
app/api/route.js → server/controllers → server/services → server/repositories
                                      ↘ server/middlewares / server/schemas
server/repositories → server/config (Prisma)
server/services → integrações encapsuladas (ex.: storage service)
```

Regras:

- Route Handler: adaptador HTTP fino; não executar Prisma nem regra de negócio.
- Controller: interpretar Request/params, chamar auth/validation/service e construir Response. Não executar consultas Prisma.
- Service: regras de negócio, coordenação de transações e serviços externos. Não construir Response HTTP.
- Repository: acesso a dados com Prisma. Não conhecer Request, Response, headers ou status HTTP.
- Middleware/helper de auth: validar token Supabase e derivar usuário/role. Nunca aceitar role como verdade vinda do client.
- Schema: validar shape/tipos/formato de entrada. Regras que dependem de estado do banco ficam no service.
- Mapper: converter entidades/dados persistidos para DTOs/saídas. Não realizar chamadas HTTP.
- Config: criar instâncias únicas e validar env; `SUPABASE_SERVICE_ROLE_KEY` nunca pode ser importada em componentes client.

## 8. Como modelar o padrão Next.js + Controller

O Route Handler não usa Express `req`, `res`, `next` nem `Router`. Exemplo conceitual:

```js
// src/app/api/admin/products/route.js
import {
  listProductsController,
  createProductController,
} from "@/server/controllers/product.controller";

export async function GET(request) {
  return listProductsController(request);
}

export async function POST(request) {
  return createProductController(request);
}
```

Controller recebe `Request` e retorna `Response`:

```js
// src/server/controllers/product.controller.js
export async function createProductController(request) {
  const auth = await requireAdmin(request);
  if (auth.error) return auth.error;

  const payload = await request.json();
  const parsed = createProductSchema.safeParse(payload);
  if (!parsed.success) {
    return Response.json({ error: "Dados inválidos", details: parsed.error.flatten() }, { status: 400 });
  }

  try {
    const product = await createProductService(parsed.data);
    return Response.json(product, { status: 201 });
  } catch (error) {
    return mapProductErrorToResponse(error);
  }
}
```

Código apenas ilustrativo: antes de copiar, conferir schemas, tipos e contratos reais do módulo. Não criar controller que seja apenas um proxy inútil; ele deve concentrar a responsabilidade HTTP.

## 9. Estratégia de migração aprovada como proposta

Não realizar uma migração big-bang. Migrar um domínio de cada vez, sem alterar contratos HTTP ou o comportamento do frontend desnecessariamente.

### Etapa 0 — Preparação e baseline

1. Confirmar branch e commit atuais.
2. Criar branch específica para a refatoração (nome pode ser `refactor/backend-layered-architecture`, após autorização do usuário).
3. Registrar todos os endpoints, métodos, payloads, status e efeitos colaterais.
4. Executar `npm run lint` e `npm run build` para baseline, registrando falhas já existentes.
5. Criar/atualizar documento de arquitetura como plano, marcando claramente o que é atual e o que é futuro.

### Etapa 1 — Fundação

1. Definir a localização definitiva `src/server`.
2. Centralizar/configurar Prisma sem criar múltiplas instâncias.
3. Centralizar os dois clientes Supabase, distinguindo browser/server/admin.
4. Criar utilitários comuns de autenticação e autorização.
5. Definir padrão de erros e de validação.
6. Confirmar que service-role só é importada por código server-side.

### Etapa 2 — Primeiro módulo piloto: products/catalog

1. Extrair validação do produto para `schemas`.
2. Extrair consultas Prisma para `product.repository.js`.
3. Extrair regras (slug, variantes, imagens, estoque, atualização) para `product.service.js`.
4. Extrair resposta HTTP e códigos de status para `product.controller.js`.
5. Reduzir Route Handlers a delegação.
6. Separar mapper do catálogo.
7. Preservar contratos das APIs usados pelo frontend.
8. Validar CRUD, filtros, paginação, imagens, variantes, conflitos e autorização admin.

### Etapa 3 — Auth e users

1. Escolher um único fluxo confiável de sincronização Auth Supabase ↔ User Prisma.
2. Resolver `ADMIN_EMAILS`/role no backend com política segura e explícita.
3. Garantir que login/sincronização não promova usuário por dados recebidos do client.
4. Definir como mudanças de email são feitas no Supabase Auth e no perfil do banco.
5. Separar operações de perfil próprio das operações administrativas.
6. Corrigir exclusão/atualização de avatar com consistência entre Storage e PostgreSQL.

### Etapa 4 — Domains de conta

Migrar endereços, cartões, carrinho e favoritos, reutilizando auth, schemas e repositories. Preservar os filtros por `user.id` autenticado e operações transacionais existentes.

### Etapa 5 — Storage e hardening

Validar tamanho, MIME real, extensão, nomes e caminhos; evitar path injection; tratar falhas parciais entre Storage e DB; registrar operações relevantes sem gravar tokens ou dados sensíveis.

### Etapa 6 — Documentação e encerramento

Atualizar diagramas, inventário de endpoints, árvore de pastas, decisões arquiteturais e checklist. Rodar lint/build e testes disponíveis. Confirmar que todos os imports antigos foram removidos ou têm justificativa.

## 10. Critérios de aceitação para cada domínio migrado

- [ ] Todos os endpoints anteriores continuam disponíveis (salvo alteração aprovada).
- [ ] Métodos, formatos de payload e códigos de status são compatíveis com o frontend.
- [ ] Nenhum Route Handler executa Prisma diretamente.
- [ ] Nenhum controller contém regra de negócio extensa ou consulta Prisma.
- [ ] Services não importam `Request`, `Response` nem dependem de componentes React.
- [ ] Repositories não retornam `Response` nem conhecem HTTP.
- [ ] Autenticação e autorização ocorrem no backend.
- [ ] O proprietário dos dados vem do usuário validado, não do body.
- [ ] Schemas são aplicados nas entradas externas.
- [ ] Transações são preservadas onde operações precisam ser atômicas.
- [ ] Erros são tratados sem vazar stack, token, chaves ou detalhes internos.
- [ ] Lint/build e testes relevantes foram executados.
- [ ] Documentação e árvore de arquivos refletem o código real.

## 11. Instruções para a próxima conversa

1. Começar lendo este arquivo e o guia do usuário `GUIA_ARQUITETURA_BACKEND_TECHSHED.md`.
2. Confirmar no GitHub a branch/commit atuais de `kleber-goncalves/techshed`; não assumir que `abb8f1e` continua sendo HEAD.
3. Não repetir a análise inicial nem perguntar novamente qual padrão o usuário quer: a referência é `community_library` e a direção é MVC em camadas adaptado ao Next.js.
4. Não dizer que `services`, `controllers` ou `repositories` já existem no TechShed até verificar o repositório.
5. Não alterar o GitHub, criar branch, mover arquivos, abrir PR ou fazer merge sem pedido/autorização explícita do usuário.
6. Antes da implementação, apresentar/confirmar o plano de migração e preservar os endpoints/contratos atuais.
7. Fazer mudanças pequenas, por domínio, e validar depois de cada etapa.
8. Não copiar literalmente Express para Next.js: usar Route Handlers como rotas, `Request`/`Response` e controllers adaptados ao App Router.
9. Priorizar a correção de autenticação/sincronização e a migração piloto de produtos, sem misturar mudanças funcionais não relacionadas à refatoração.
10. Manter JavaScript/JSX; não converter para TypeScript sem pedido.

## 12. Links de referência

### TechShed

- [Branch analisada](https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin)
- [Árvore no commit analisado](https://github.com/kleber-goncalves/techshed/tree/abb8f1eb8546e256c7258b56b1b9482f739824b2)
- [Schema Prisma](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/prisma/schema.prisma)
- [Products API](https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin/src/app/api/admin/products)
- [Admin auth helper](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/src/lib/helpers/server/auth/adminAuth.js)
- [Documentação de backend atual](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/docs/arquitetura-backend.md)

### Community Library

- [Árvore src](https://github.com/kleber-goncalves/community_library/tree/main/src)
- [User routes](https://github.com/kleber-goncalves/community_library/blob/main/src/routes/userRoutes.js)
- [User controllers](https://github.com/kleber-goncalves/community_library/blob/main/src/controller/userControllers.js)
- [User services](https://github.com/kleber-goncalves/community_library/blob/main/src/service/userServices.js)
- [User repositories](https://github.com/kleber-goncalves/community_library/blob/main/src/repositories/userRepositories.js)

---

**Status deste documento:** contexto e plano de arquitetura. Nenhuma refatoração do backend foi executada ao produzir este arquivo.
