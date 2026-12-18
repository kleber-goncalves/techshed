# GUIA DIDÁTICO — ARQUITETURA DO BACKEND DO TECHSHED

## Do modelo do Community Library para uma arquitetura em camadas no Next.js

**Objetivo:** explicar como organizar o backend do TechShed usando a separação que você aprendeu no `community_library`: rotas, controllers, services, repositories, middlewares, schemas e configurações. O guia apresenta o estado encontrado, a arquitetura desejada, exemplos, diagramas, etapas de migração e checklists.

> **Importante:** este material é uma proposta arquitetural. Na branch `feat/dashboard-admin`, as pastas `controllers`, `services` e `repositories` ainda não estavam criadas. Os exemplos são modelos didáticos e precisam ser adaptados ao código real antes de serem usados.

---

# 1. Primeiro: de onde estamos partindo?

Você já possui um projeto de referência, o [Community Library](https://github.com/kleber-goncalves/community_library/tree/main/src), organizado em camadas:

```text
src/
├── config/
├── controller/
├── middlewares/
├── repositories/
├── routes/
├── schema/
└── service/
```

O fluxo que você aprendeu é:

```mermaid
flowchart TD
    A[Cliente HTTP] --> B[Routes]
    B --> C[Middlewares]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Repositories]
    F --> G[(Banco de dados)]
```

Cada camada tem uma responsabilidade. Essa divisão ajuda a evitar que o mesmo arquivo cuide da requisição, da regra de negócio e da consulta ao banco.

## 1.1 O que muda no TechShed?

O TechShed utiliza Next.js App Router, e o Community Library utiliza Express.

| Community Library | TechShed | Equivalência |
|---|---|---|
| `express.Router()` | `src/app/api/**/route.js` | Declaração das rotas HTTP |
| Controller Express (`req`, `res`) | Controller adaptado a `Request`/`Response` | Coordenação HTTP |
| Service | Service | Regra de negócio |
| Repository | Repository | Acesso aos dados |
| Middleware Express (`next()`) | Função de autenticação/autorização/validação chamada pelo fluxo | Proteção e validação |
| `config/database.js` | Configuração de Prisma/Supabase | Infraestrutura |
| Schema Zod | Schema Zod | Validação de entradas |

**Atenção:** não devemos copiar `Router()`, `router.use()`, `req`, `res` e `next()` para o Next.js. O Next já descobre rotas pelo sistema de arquivos e os Route Handlers recebem `Request` e retornam `Response`.

---

# 2. Como está o backend atual do TechShed?

Na branch analisada `feat/dashboard-admin`, commit `abb8f1eb8546e256c7258b56b1b9482f739824b2`, encontramos esta organização simplificada:

```text
src/
├── app/
│   └── api/                 # Route Handlers do Next.js
│       ├── addresses/
│       ├── admin/
│       ├── cards/
│       ├── cart/
│       ├── catalogo/
│       ├── favorites/
│       ├── syncUser/
│       └── users/
│
├── hooks/                   # Hooks React/client-side
├── lib/
│   ├── helpers/
│   │   ├── api/             # Clientes HTTP usados no frontend
│   │   ├── authHelper.js
│   │   └── server/auth/     # Autorização administrativa
│   ├── prisma/              # Cliente Prisma
│   ├── supabase/            # Clientes Supabase
│   ├── catalogo-db.js
│   └── userApi.js
│
├── components/
├── contexts/
├── layout/
└── style/

prisma/                      # Schema e migrations Prisma
supabase/                    # Configuração e migrations Supabase
```

## 2.1 O que já está bem encaminhado?

- As rotas estão separadas por recurso: usuários, endereços, cartões, carrinho, favoritos, catálogo e administração.
- O frontend possui hooks e clientes HTTP separados dos endpoints.
- O Prisma e os clientes Supabase estão em arquivos próprios.
- Existe um helper de autorização administrativa.
- Há migrations e schema Prisma versionados.

## 2.2 O que precisa evoluir?

- As rotas executam diretamente consultas Prisma.
- Autenticação é repetida em vários Route Handlers.
- Regras de negócio e normalização estão dentro dos endpoints.
- O catálogo combina consulta e transformação de dados.
- Não existe uma separação explícita e consistente entre controller, service e repository.

Isso não significa que o backend esteja inutilizável. Significa que, conforme as funcionalidades aumentam, fica mais difícil alterar, testar e reutilizar regras sem mexer nos endpoints.

---

# 3. A arquitetura que vamos adotar

A proposta é manter o padrão que você aprendeu, mas adaptá-lo ao Next.js.

```mermaid
flowchart TD
    A[Browser / Frontend] --> B[Next.js Route Handler]
    B --> C[Controller]
    C --> D[Autenticação e validação]
    D --> E[Service]
    E --> F[Repository]
    F --> G[(PostgreSQL via Prisma)]
    E --> H[Serviço de Storage]
    H --> I[(Supabase Storage)]
    D --> J[Supabase Auth]
```

## 3.1 Estrutura de diretórios proposta

```text
src/
├── app/
│   ├── (login)/
│   ├── (privado)/
│   ├── (publico)/
│   └── api/
│       ├── addresses/
│       ├── admin/
│       ├── cards/
│       ├── cart/
│       ├── catalogo/
│       ├── favorites/
│       ├── syncUser/
│       └── users/
│
├── server/
│   ├── config/
│   │   ├── prisma.js
│   │   ├── supabase.js
│   │   └── supabase-admin.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── admin.controller.js
│   │   ├── user.controller.js
│   │   ├── product.controller.js
│   │   ├── catalog.controller.js
│   │   ├── address.controller.js
│   │   ├── card.controller.js
│   │   ├── cart.controller.js
│   │   ├── favorite.controller.js
│   │   └── upload.controller.js
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── admin-auth.service.js
│   │   ├── user.service.js
│   │   ├── product.service.js
│   │   ├── catalog.service.js
│   │   ├── address.service.js
│   │   ├── card.service.js
│   │   ├── cart.service.js
│   │   ├── favorite.service.js
│   │   └── storage.service.js
│   │
│   ├── repositories/
│   │   ├── user.repository.js
│   │   ├── product.repository.js
│   │   ├── address.repository.js
│   │   ├── card.repository.js
│   │   ├── cart.repository.js
│   │   └── favorite.repository.js
│   │
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   ├── admin.middleware.js
│   │   └── validation.middleware.js
│   │
│   ├── schemas/
│   │   ├── user.schema.js
│   │   ├── product.schema.js
│   │   ├── address.schema.js
│   │   └── card.schema.js
│   │
│   └── mappers/
│       └── product.mapper.js
│
├── components/
├── contexts/
├── hooks/
├── layout/
├── lib/
├── provider/
└── style/

prisma/
supabase/
```

A árvore é uma referência, não uma ordem para criar todos os arquivos de imediato. Não crie arquivo vazio apenas para preencher a estrutura. Alguns módulos não precisarão de todos os tipos de camada.

## 3.2 Por que não criar `server/routes`?

Porque `src/app/api` já é o sistema de rotas do Next.js.

Exemplo:

```text
src/app/api/products/route.js       → /api/products
src/app/api/products/[id]/route.js → /api/products/:id
```

Criar `server/routes` para declarar os mesmos caminhos duplicaria a responsabilidade do framework. A camada `app/api` será a porta de entrada HTTP; o restante da arquitetura fica em `server`.

---

# 4. Entendendo cada camada

## 4.1 Route Handler — a porta de entrada

**Responsabilidade:** receber o método HTTP e encaminhar ao controller.

Ele não deve conter regras extensas, consultas Prisma ou manipulação complexa do Storage.

Exemplo conceitual:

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

Pense nele como a placa que direciona o pedido para o setor correto.

## 4.2 Controller — coordena a requisição

**Responsabilidade:** interpretar a requisição, executar autenticação/autorização necessária, validar a entrada, chamar o service e transformar o resultado em resposta HTTP.

O controller conhece HTTP (`Request`, `Response`, status 400, 401, 404, 201). Ele não deve conhecer detalhes de SQL ou executar Prisma.

Exemplo didático:

```js
// src/server/controllers/product.controller.js
import { createProductService } from "@/server/services/product.service";
import { requireAdmin } from "@/server/middlewares/admin.middleware";
import { createProductSchema } from "@/server/schemas/product.schema";

export async function createProductController(request) {
  const auth = await requireAdmin(request);
  if (auth.error) return auth.error;

  let body;
  try {
    body = await request.json();
  } catch {
    return Response.json({ error: "JSON inválido" }, { status: 400 });
  }

  const parsed = createProductSchema.safeParse(body);
  if (!parsed.success) {
    return Response.json(
      { error: "Dados inválidos", details: parsed.error.flatten() },
      { status: 400 },
    );
  }

  try {
    const product = await createProductService(parsed.data);
    return Response.json(product, { status: 201 });
  } catch (error) {
    // Em uma implementação completa, mapear erros conhecidos para status HTTP.
    console.error("Falha ao criar produto:", error);
    return Response.json({ error: "Não foi possível criar o produto" }, { status: 500 });
  }
}
```

> Exemplo ilustrativo: confirmar os nomes dos imports e os schemas reais durante a implementação. Não expor mensagens internas do Prisma diretamente ao navegador.

## 4.3 Service — regras de negócio

**Responsabilidade:** executar o caso de uso e decidir como a operação deve acontecer.

Exemplos de regras para produtos:

- não permitir nome vazio;
- normalizar o nome e gerar slug;
- verificar se o slug já existe;
- organizar imagens e variantes;
- controlar estoque e preço;
- decidir a ordem das operações entre banco e Storage;
- usar transação quando múltiplas gravações precisam ser atômicas.

Exemplo didático:

```js
// src/server/services/product.service.js
import productRepository from "@/server/repositories/product.repository";

export async function createProductService(input) {
  const baseSlug = slugify(input.slug || input.name);
  const slug = await productRepository.createAvailableSlug(baseSlug);

  const data = buildProductData({ ...input, slug });
  return productRepository.create(data);
}
```

`slugify` e `buildProductData` representam funções auxiliares que também precisariam ser implementadas. O exemplo demonstra a responsabilidade do service, não um arquivo pronto para produção.

O service não deve retornar `Response.json()`, escolher status HTTP ou acessar `request.headers`.

## 4.4 Repository — acesso aos dados

**Responsabilidade:** concentrar operações de persistência usando Prisma.

Exemplo didático:

```js
// src/server/repositories/product.repository.js
import prisma from "@/server/config/prisma";

const productRepository = {
  findBySlug(slug) {
    return prisma.produto.findUnique({ where: { slug } });
  },

  create(data) {
    return prisma.produto.create({ data });
  },

  findById(id) {
    return prisma.produto.findUnique({ where: { id } });
  },
};

export default productRepository;
```

Repository não sabe se a chamada veio de GET, POST ou de um painel. Ele apenas executa a operação de dados solicitada.

## 4.5 Middleware/helper — autenticação, autorização e validação

No Express você costuma usar `router.use(authMiddleware)`. No Next.js não há essa mesma cadeia de middleware por rota com `Router()`.

No TechShed, podemos criar funções reutilizáveis chamadas pelo controller (ou pelo Route Handler, dependendo da política definida):

```js
const auth = await requireAuthenticatedUser(request);
if (auth.error) return auth.error;

const admin = await requireAdmin(request);
if (admin.error) return admin.error;
```

Uma regra fundamental: o servidor valida o token Supabase e obtém `user.id`. O backend nunca deve confiar em `userId` ou `role` enviados livremente pelo frontend.

## 4.6 Schema — validação de entrada

O schema define o formato e os limites de dados aceitos. No TechShed, Zod pode validar strings, números, arrays, campos obrigatórios e formatos.

Exemplo didático:

```js
// src/server/schemas/product.schema.js
import { z } from "zod";

export const createProductSchema = z.object({
  name: z.string().trim().min(1).max(150),
  category: z.string().trim().min(1),
  catalogKey: z.string().trim().min(1),
  priceCents: z.number().int().nonnegative(),
  stock: z.number().int().nonnegative(),
});
```

A validação do schema verifica os dados de entrada. Regras que precisam consultar o banco, como verificar unicidade de slug, ficam no service/repository.

## 4.7 Config — infraestrutura

Centraliza a criação dos clientes. Não instanciar vários PrismaClient independentes em módulos diferentes.

No projeto, já existem configurações em `src/lib/prisma/prisma.js` e `src/lib/supabase/`. A migração deve reaproveitar e mover/importar essas instâncias com cuidado, sem duplicar clientes.

`SUPABASE_SERVICE_ROLE_KEY` é segredo privilegiado: nunca usar em componentes client, hooks de navegador ou arquivos importados pelo frontend.

## 4.8 Mapper — formato de saída

Um mapper converte a estrutura persistida no banco para o formato que a aplicação deve expor.

O atual `src/lib/catalogo-db.js` faz consultas e mapeamento. A intenção é separar:

```text
product.repository.js → retorna dados Prisma
product.mapper.js    → converte produto em DTO de catálogo
catalog.service.js   → coordena o caso de uso de catálogo
catalog.controller.js→ responde HTTP
```

---

# 5. Exemplo gráfico completo: criar um produto

```mermaid
sequenceDiagram
    participant UI as Admin UI
    participant API as route.js
    participant C as product.controller
    participant A as admin.middleware
    participant S as product.service
    participant R as product.repository
    participant DB as PostgreSQL/Prisma

    UI->>API: POST /api/admin/products + Bearer token
    API->>C: createProductController(request)
    C->>A: requireAdmin(request)
    A->>A: validar token no Supabase e role no banco
    A-->>C: usuário ADMIN autorizado
    C->>C: validar payload com Zod
    C->>S: createProductService(dados válidos)
    S->>R: verificar slug / gravar produto
    R->>DB: Prisma create/find
    DB-->>R: produto persistido
    R-->>S: produto
    S-->>C: resultado do caso de uso
    C-->>API: Response 201 + JSON
    API-->>UI: produto criado
```

## Passo a passo narrado

1. O administrador preenche o formulário.
2. O frontend envia a requisição para `/api/admin/products` com o token.
3. O Route Handler recebe POST e delega ao controller.
4. O controller pede ao helper que confirme se o usuário é administrador.
5. O controller valida o corpo com Zod.
6. O service aplica as regras de criação do produto.
7. O repository persiste os dados com Prisma.
8. O resultado volta ao controller.
9. O controller devolve HTTP 201.
10. A interface atualiza a listagem.

### Quem deve fazer o quê?

| Ação | Camada correta |
|---|---|
| Saber que o método é POST | Route Handler |
| Ler `request.json()` | Controller |
| Validar shape do body | Schema/Controller |
| Confirmar role ADMIN | Middleware/helper de autorização |
| Gerar slug e organizar variantes | Service |
| Verificar slug existente no banco | Repository (consulta) + Service (decisão) |
| Executar `prisma.produto.create()` | Repository |
| Retornar status 201 | Controller |

---

# 6. Exemplo de fluxo de leitura do catálogo

Uma leitura pública não precisa passar por autorização administrativa.

```mermaid
flowchart TD
    A[GET /api/catalogo] --> B[Route Handler]
    B --> C[catalog.controller]
    C --> D[catalog.service]
    D --> E[product.repository]
    E --> F[(PostgreSQL)]
    F --> E
    E --> D
    D --> G[product.mapper]
    G --> C
    C --> H[Response 200]
```

O repositório busca produtos ativos e suas relações. O mapper organiza os dados no formato esperado pelo catálogo. O service coordena a consulta e o controller responde.

O mapper não deve consultar o banco. O repository não deve preparar status HTTP.

---

# 7. O que vai para cada lugar no TechShed?

| Código/responsabilidade atual | Destino proposto | Por quê |
|---|---|---|
| Prisma dentro de `route.js` | `server/repositories/*.repository.js` | Isolar persistência. |
| Regras e normalização de produto | `server/services/product.service.js` | Concentrar caso de uso. |
| Respostas HTTP e códigos de status | `server/controllers/*.controller.js` | Centralizar contrato HTTP. |
| `adminAuth.js` | `server/middlewares/` e/ou `server/services/` | Separar autenticação/autorização reutilizável. |
| `catalogo-db.js` | repository + service + mapper | Separar consulta da conversão dos dados. |
| `supabaseAdmin` | `server/config/` | Proteger integração privilegiada server-side. |
| Schemas Zod (novos) | `server/schemas/` | Validar entradas por domínio. |
| `src/lib/helpers/api/*` | Manter no frontend | São clientes HTTP, não repositories. |
| Hooks React | Manter em `src/hooks/` ou junto da UI por domínio | São lógica de interface, não backend. |

---

# 8. Plano de migração em etapas

A migração deve ser gradual. Não mover tudo de uma vez.

## Etapa 0 — Preparação e fotografia do estado atual

- [ ] Confirmar branch e commit atuais.
- [ ] Criar branch exclusiva da refatoração, após autorização.
- [ ] Listar todos os endpoints e métodos HTTP.
- [ ] Registrar formato dos payloads e respostas.
- [ ] Registrar status HTTP e efeitos colaterais.
- [ ] Executar lint e build antes das mudanças.
- [ ] Verificar como o frontend consome cada endpoint.
- [ ] Criar um inventário do que será movido.

**Resultado esperado:** saber o que existe e ter uma referência para detectar regressões.

## Etapa 1 — Fundação do servidor

- [ ] Definir `src/server/` como código exclusivo do servidor.
- [ ] Organizar a configuração do Prisma em um único módulo.
- [ ] Organizar clientes Supabase (público/server/admin) sem duplicar instâncias.
- [ ] Garantir que código com Service Role nunca alcance o bundle client.
- [ ] Criar helper comum `requireAuthenticatedUser(request)`.
- [ ] Criar helper `requireAdmin(request)` baseado no usuário autenticado e role persistida.
- [ ] Definir formato padrão de erros.
- [ ] Definir convenção de nomes dos arquivos.

**Resultado esperado:** fundação reutilizável antes de migrar os recursos.

## Etapa 2 — Produtos e catálogo (módulo piloto)

Este é o melhor primeiro módulo porque contém lógica mais complexa e mostra o benefício das camadas.

- [ ] Criar `product.schema.js` para criação/atualização.
- [ ] Criar `product.repository.js` para consultas Prisma.
- [ ] Criar `product.service.js` para slug, imagens e variantes.
- [ ] Criar `product.controller.js` para entrada HTTP, auth, validação e respostas.
- [ ] Criar `product.mapper.js` para saída do catálogo.
- [ ] Reduzir `route.js` a delegação.
- [ ] Preservar paginação, filtros, ordenação e respostas atuais.
- [ ] Tratar conflito de slug (`P2002`) sem erro genérico.
- [ ] Preservar operações transacionais.
- [ ] Revisar remoção de imagens antigas no Storage.
- [ ] Testar como ADMIN e como CUSTOMER.

**Resultado esperado:** módulo piloto funcional e padrão aprovado para os próximos módulos.

## Etapa 3 — Auth e usuários

- [ ] Unificar o fluxo de sincronização Supabase Auth → tabela `User`.
- [ ] Resolver a divergência `/api/syncUser` versus `/api/admin`.
- [ ] Definir política segura de `ADMIN_EMAILS`.
- [ ] Garantir que role não possa ser definida pelo body do frontend.
- [ ] Separar atualização do próprio perfil da gestão administrativa de usuários.
- [ ] Definir fluxo correto para atualização de email no Supabase Auth e PostgreSQL.
- [ ] Corrigir consistência de remoção/atualização de avatar no Storage e banco.
- [ ] Validar cadastro, confirmação de email, login, logout e sessão.

**Resultado esperado:** identidade e perfil permanecem sincronizados; papéis são atribuídos no backend.

## Etapa 4 — Funcionalidades da conta

Migrar um recurso por vez:

### Endereços
- [ ] Autenticação comum centralizada.
- [ ] `address.schema.js`.
- [ ] Service e repository.
- [ ] Validar que cada operação filtra pelo `user.id` autenticado.

### Cartões
- [ ] Validar campos e datas de validade.
- [ ] Nunca armazenar número completo ou CVV.
- [ ] Preservar apenas os dados permitidos, como bandeira e últimos quatro dígitos.
- [ ] Aplicar propriedade do usuário no backend.

### Carrinho
- [ ] Preservar normalização de quantidade e variante.
- [ ] Preservar deduplicação.
- [ ] Preservar `$transaction` na substituição do carrinho.

### Favoritos
- [ ] Preservar deduplicação de IDs.
- [ ] Preservar `$transaction`.
- [ ] Garantir que a lista seja associada ao usuário autenticado.

## Etapa 5 — Upload e Storage

- [ ] Criar serviço de Storage.
- [ ] Validar tipo MIME e extensão com estratégia confiável.
- [ ] Definir tamanho máximo por tipo de arquivo.
- [ ] Gerar nomes de arquivo no servidor.
- [ ] Limitar o caminho ao usuário/produto autorizado.
- [ ] Tratar falhas parciais entre Storage e PostgreSQL.
- [ ] Não retornar mensagens internas ou credenciais do Supabase.
- [ ] Registrar operações relevantes sem registrar tokens.

## Etapa 6 — Testes, documentação e revisão

- [ ] Atualizar diagrama de arquitetura.
- [ ] Atualizar árvore de diretórios.
- [ ] Documentar cada endpoint e sua proteção.
- [ ] Atualizar docs de autenticação e painel admin.
- [ ] Executar lint.
- [ ] Executar build.
- [ ] Executar testes disponíveis.
- [ ] Fazer testes manuais de usuário comum e administrador.
- [ ] Revisar imports antigos e dependências circulares.
- [ ] Revisar exposição de variáveis secretas.
- [ ] Confirmar que o frontend continua funcionando.

---

# 9. Checklists de qualidade por camada

## Route Handler

- [ ] Está no caminho correto de `src/app/api`?
- [ ] Exporta o método HTTP correto (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)?
- [ ] Apenas delega para o controller?
- [ ] Não contém Prisma ou regra de negócio?
- [ ] Não importa código client-side?

## Controller

- [ ] Lê parâmetros e body com segurança?
- [ ] Faz autenticação/autorização quando necessário?
- [ ] Aplica o schema adequado?
- [ ] Chama o service correto?
- [ ] Retorna status HTTP coerente?
- [ ] Não executa consultas Prisma?
- [ ] Não contém regra de negócio extensa?
- [ ] Não vaza stack trace, token ou dados internos?

## Service

- [ ] Executa um caso de uso claro?
- [ ] Contém regras de negócio, e não regras HTTP?
- [ ] Não depende de Request/Response?
- [ ] Obtém identidade/permissões de uma fonte confiável?
- [ ] Coordena repositories e integrações quando necessário?
- [ ] Usa transação se há várias gravações que devem ser atômicas?
- [ ] Trata condições de corrida e conflitos conhecidos?

## Repository

- [ ] Centraliza consultas Prisma de um domínio?
- [ ] Não importa Next.js, React ou componentes?
- [ ] Não devolve Response HTTP?
- [ ] Não decide status 400/401/404/500?
- [ ] Não aplica regras de autorização usando dados não confiáveis?
- [ ] Retorna dados de persistência com contrato previsível?

## Schema/validação

- [ ] Valida todos os campos externos necessários?
- [ ] Impõe limites de tamanho e valores?
- [ ] Rejeita tipos inesperados?
- [ ] Diferencia create e update quando os campos são diferentes?
- [ ] Não substitui regras de negócio que dependem do banco?

## Segurança geral

- [ ] Token é validado no servidor?
- [ ] `user.id` vem do Supabase Auth validado?
- [ ] Usuário comum não consegue enviar `role: "ADMIN"`?
- [ ] Acesso aos registros filtra pelo dono correto?
- [ ] Rotas administrativas chamam a verificação de admin no backend?
- [ ] Service Role não é exposta no browser?
- [ ] Logs não incluem token, senha, CVV ou chaves?
- [ ] Uploads validam tipo, tamanho e destino?
- [ ] RLS é tratada como defesa adicional, não como substituta da autorização da API?

---

# 10. Problemas concretos encontrados para não esquecer

Estes itens foram identificados no código da branch analisada e precisam ser revalidados na branch atual antes de correção:

1. **Role administrativa:** `useAuth.js` chama `/api/syncUser`; o handler usa `update: {}` e não atualiza role. A lógica de `ADMIN_EMAILS` está em `/api/admin`, que não era chamado pelo fluxo normal de login observado.
2. **Email:** `PUT /api/users/[id]` atualiza o email no PostgreSQL, mas não sincroniza explicitamente a identidade no Supabase Auth.
3. **Avatar:** a exclusão de arquivo no Storage não limpa os campos de avatar do usuário no banco no código analisado.
4. **Upload de produto:** validar MIME/tamanho/extensão e caminho no endpoint admin de uploads.
5. **Cards `[id]`:** conferir `await params` em Next.js atual.
6. **Slug:** uma consulta prévia não evita concorrência; a restrição única do PostgreSQL precisa ser tratada.
7. **Documentação:** alguns documentos descrevem rotas e comportamento que não correspondem totalmente ao código atual.

Não misturar todas essas correções com uma refatoração de pastas. Priorizar por risco e criar mudanças pequenas, cada uma com validação.

---

# 11. Como saber se a arquitetura melhorou?

Use estes sinais concretos:

| Antes | Depois desejado |
|---|---|
| Route Handler lê body, valida, executa Prisma e responde | Route Handler delega; controller coordena HTTP |
| Regra de slug fica no endpoint | Regra de slug fica no service |
| Query Prisma espalhada nos endpoints | Query fica no repository |
| Cada rota reimplementa Bearer token | Helper comum valida a identidade |
| Catálogo consulta e transforma no mesmo módulo | Repository consulta; mapper transforma; service coordena |
| Regras não podem ser testadas sem HTTP | Services podem ser testados isoladamente |
| A alteração de uma regra afeta várias rotas | Regra centralizada e reutilizada |

A arquitetura não é melhor só porque tem mais diretórios. Ela é melhor quando as responsabilidades estão claras, a lógica é reutilizada e os fluxos ficam mais fáceis de testar e manter.

---

# 12. Glossário rápido

- **Endpoint:** endereço e método HTTP disponíveis para o cliente, como `GET /api/catalogo`.
- **Route Handler:** arquivo `route.js` do Next.js que recebe requisições HTTP.
- **Controller:** camada que coordena o fluxo HTTP e chama os serviços.
- **Service:** camada que executa regras de negócio/casos de uso.
- **Repository:** camada de persistência, responsável por consultar/gravar dados.
- **Middleware/helper:** função transversal, como autenticação, autorização ou validação.
- **Schema:** contrato de dados aceitos, por exemplo com Zod.
- **Mapper:** transforma estrutura interna em formato de saída.
- **DTO:** objeto de dados que a aplicação expõe ou recebe, sem necessariamente refletir toda a tabela do banco.
- **Infraestrutura:** dependências externas e configurações, como Prisma, Supabase e Storage.
- **RLS:** Row Level Security, políticas de segurança por linha no PostgreSQL/Supabase.
- **Transação:** conjunto de operações que devem ser confirmadas ou revertidas em conjunto.

---

# 13. Referências do código

## TechShed

- [Branch `feat/dashboard-admin`](https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin)
- [Schema Prisma](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/prisma/schema.prisma)
- [API de produtos admin](https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin/src/app/api/admin/products)
- [API de usuários](https://github.com/kleber-goncalves/techshed/tree/feat/dashboard-admin/src/app/api/users)
- [Helper de autorização admin](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/src/lib/helpers/server/auth/adminAuth.js)
- [Catálogo atual](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/src/lib/catalogo-db.js)
- [Documentação de autenticação e RLS](https://github.com/kleber-goncalves/techshed/blob/feat/dashboard-admin/docs/autenticacao-rotas-rls.md)

## Community Library — exemplo estudado

- [Estrutura src](https://github.com/kleber-goncalves/community_library/tree/main/src)
- [Routes](https://github.com/kleber-goncalves/community_library/tree/main/src/routes)
- [Controllers](https://github.com/kleber-goncalves/community_library/tree/main/src/controller)
- [Services](https://github.com/kleber-goncalves/community_library/tree/main/src/service)
- [Repositories](https://github.com/kleber-goncalves/community_library/tree/main/src/repositories)
- [Middlewares](https://github.com/kleber-goncalves/community_library/tree/main/src/middlewares)
- [Schemas](https://github.com/kleber-goncalves/community_library/tree/main/src/schema)

## Documentação Next.js

- [Route Handlers — Next.js](https://nextjs.org/docs/app/api-reference/file-conventions/route)

---

# 14. Resumo para fixar

Lembre-se deste fluxo:

```text
ROUTE HANDLER → CONTROLLER → SERVICE → REPOSITORY → DATABASE
                      ↑          ↑
                HTTP/Response   Regras de negócio
```

- Route Handler: **por onde a requisição entra**.
- Controller: **coordena a requisição e a resposta**.
- Service: **decide como o caso de uso deve funcionar**.
- Repository: **conversa com o banco**.
- Database: **armazena os dados**.

No TechShed, vamos preservar essa forma de pensar, usando `src/app/api` para as rotas próprias do Next.js e `src/server` para as camadas internas. A migração deve ser incremental, com contratos preservados e validação a cada domínio.

**Estado ao criar este guia:** análise e planejamento concluídos; a refatoração do backend ainda não foi aplicada.
