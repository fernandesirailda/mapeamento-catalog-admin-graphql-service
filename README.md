# Golden Paths Discovery — catalog-admin-graphql-service

## Visão Geral

| Atributo | Valor |
|---|---|
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node.js / TypeScript |
| **Framework** | Apollo Server v5 + Express |
| **Protocolo** | GraphQL |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Porta** | 4000 |

Este serviço é o **BFF (Backend For Frontend)** do módulo Catalog Admin na plataforma BEES. Ele expõe uma API GraphQL que orquestra chamadas a múltiplos microserviços backend para gestão completa de **categorias**, **itens** e **configuração de stores/vendors**.

---

## Resumo da Classificação

| Classificação | Qtd | Endpoints |
|---|---|---|
| **Golden Path** | 8 | categories, category, createCategory, updateCategory, updateCategories, deleteCategory, itemsV2, stores, vendorsByStore |
| **Fluxo Secundário** | 3 | items (v1), categoriesByVendor, groups |
| **Operação Técnica** | 2 | /probe/liveness, /probe/readiness |
| **Total** | 13 | — |

---

## Golden Paths

### 1. Listar Categorias

| Campo | Valor |
|---|---|
| **Feature** | Listar Categorias |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `categories`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar a árvore completa de categorias do catálogo de um store/zone |
| **Regra de negócio** | Verifica permissão de país e vendor (hasCountryAndVendorPermission). Retorna categorias com traduções, filtra por grupo, ordena por sortOrder. Suporta filtro includeDisabled. |
| **Dependências** | Category API v3, User Metadata API (admin-portal-shared-bff), JWT Token |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Falha neste endpoint impede toda a navegação do catálogo admin. Verificação de permissão depende de 2 serviços distintos. |

---

### 2. Obter Categoria por ID

| Campo | Valor |
|---|---|
| **Feature** | Obter Categoria por ID |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `category`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Buscar detalhes completos de uma categoria específica incluindo itens, subcategorias e path |
| **Regra de negócio** | Busca categoria pelo ID via Category API. Resolve `categoryPath` recursivamente percorrendo a árvore de parents. Codifica `itemPlatformId` para cada item associado. |
| **Dependências** | Category API v3 |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Travessia recursiva de categoryPath gera N+1 requests (1 GET por nível de hierarquia). Sem limite de profundidade — risco de timeout em hierarquias profundas. |

---

### 3. Criar Categoria

| Campo | Valor |
|---|---|
| **Feature** | Criar Categoria |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Mutation `createCategory`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Criar novas categorias raiz ou subcategorias no catálogo |
| **Regra de negócio** | Valida nome (máx 100 chars) e traduções. Gerencia sortOrder automaticamente: categorias novas podem ser inseridas no topo (sortOrder=0, atualiza irmãos) ou no final (append). Suporta criação múltipla quando parentId é array — cria a mesma subcategoria em múltiplos parents. |
| **Dependências** | Category API v3 (GET all + POST create + PATCH update siblings) |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Ao inserir no topo, atualiza sortOrder de TODAS as categorias irmãs via chamadas individuais em Promise.all. Sem transação — falha parcial pode dessincronizar a ordenação do catálogo inteiro. |

---

### 4. Atualizar Categoria

| Campo | Valor |
|---|---|
| **Feature** | Atualizar Categoria |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Mutation `updateCategory`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Atualizar propriedades de uma categoria existente |
| **Regra de negócio** | Valida nome (máx 100 chars). Envia PATCH para Category API e em seguida GET para retornar dados atualizados. Suporta update de: nome, imagem, storeCategoryId, enabled, restricted, sortOrder, traduções, parentId, addedItems, updatedItems, removedItems. |
| **Dependências** | Category API v3 (PATCH + GET) |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Faz PATCH seguido de GET — risco de inconsistência em cenários de alta concorrência (update de outro usuário entre PATCH e GET). |

---

### 5. Atualizar Categorias em Lote

| Campo | Valor |
|---|---|
| **Feature** | Atualizar Categorias em Lote |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Mutation `updateCategories`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Atualizar múltiplas categorias simultaneamente (reordenação em massa) |
| **Regra de negócio** | Recebe array de CategoryUpdateInput e processa em paralelo via Promise.all. Retorna sucesso somente se todos os updates forem bem-sucedidos. |
| **Dependências** | Category API v3 (múltiplos PATCH) |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Sem validação de nome (diferente do updateCategory unitário). Falha parcial: se algum update falha, os anteriores já foram aplicados — sem rollback. Lógica de verificação de sucesso invertida (verifica `!result` como sucesso). |

---

### 6. Deletar Categoria

| Campo | Valor |
|---|---|
| **Feature** | Deletar Categoria |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Mutation `deleteCategory`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Deletar uma ou mais categorias do catálogo |
| **Regra de negócio** | Recebe array de IDs + country obrigatório. Valida que IDs não estão vazios. Chama DELETE na Category API com body contendo categoryIds. Trata erro 401 especificamente. |
| **Dependências** | Category API v3 (DELETE) |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Operação destrutiva sem soft-delete visível no GraphQL. Não verifica se categorias possuem itens ou subcategorias (itens órfãos). Usa `country` como parâmetro em vez de `zone` — inconsistência com demais mutations. |

---

### 7. Listar Items v2

| Campo | Valor |
|---|---|
| **Feature** | Listar Items v2 |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `itemsV2`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar itens do catálogo com paginação moderna (hasNext) |
| **Regra de negócio** | Versão melhorada do query items. Suporta busca por platformIds e por vendor. Enriquece itens com displayName do vendor via Map O(1). Retorna flag hasNext para paginação. Estratégia de query determinada pelo operationName (GetItems vs SearchAllItems). |
| **Dependências** | Item API v2, Vendor API v2 |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Sem verificação de permissão (diferente de categories/stores). Estratégia depende de operationName — cliente GraphQL precisa enviar nome de operação correto. Múltiplos vendors sem searchTerms lança MultipleSkuMultipleVendorError. |

---

### 8. Listar Stores

| Campo | Valor |
|---|---|
| **Feature** | Listar Stores |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `stores`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar stores disponíveis por zone/país |
| **Regra de negócio** | Lógica complexa de permissão com 4 caminhos: (1) VENDORS_ALL + COUNTRY_ALL → todas stores, (2) VENDORS_ALL + supportedCountries → stores do país, (3) Sem VENDORS_ALL → busca stores do usuário via User Metadata API, (4) Sem permissão → exception. Filtra por status aceitável (ACTIVE, INACTIVE, EXPERIMENTATION). Paginação recursiva para buscar todas as páginas. Tratamento especial ES↔IC. |
| **Dependências** | Store API v1, User Metadata API, JWT Token |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Lógica de permissão com múltiplos caminhos condicionais — difícil de testar exaustivamente. Paginação recursiva pode impactar performance com grande volume de stores. Chunk de storeIds controlado por env var LIMIT_STOREID_REQUEST. |

---

### 9. Listar Vendors por Store

| Campo | Valor |
|---|---|
| **Feature** | Listar Vendors por Store |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `vendorsByStore`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar vendors associados a uma store específica |
| **Regra de negócio** | Verifica permissão de país e vendor. Busca vendors pela Store API, enriquece com displayName do Vendor API. Fallback para vendorId como displayName quando dado não encontrado. |
| **Dependências** | Store API v1, Vendor API v2, User Metadata API, JWT Token |
| **Criticidade** | **Alta** |
| **Classificação** | **Golden Path** |
| **Observações/Riscos** | Depende de 3 APIs externas em sequência. Sem cache. Fallback de displayName para vendorId pode confundir usuário admin. |

---

## Fluxos Secundários

### 10. Listar Items (v1 — Legacy)

| Campo | Valor |
|---|---|
| **Feature** | Listar Items (v1) |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `items`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar itens com paginação por totalOfItems (versão legada) |
| **Regra de negócio** | Similar ao itemsV2 mas retorna totalOfItems (via Product Taxonomy Service GraphQL) em vez de hasNext. Depende de 3 serviços: Item API, Vendor API e Taxonomy Service. |
| **Dependências** | Item API v2, Vendor API v2, Product Taxonomy Service (GraphQL) |
| **Criticidade** | **Média** |
| **Classificação** | **Fluxo secundário** |
| **Observações/Riscos** | Versão legada — itemsV2 é recomendada. Depende do Taxonomy Service que é chamado via GraphQL inlined como string (fragilidade). |

---

### 11. Listar Categorias por Vendor

| Campo | Valor |
|---|---|
| **Feature** | Listar Categorias por Vendor |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `categoriesByVendor`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar categorias filtradas por IDs de vendors |
| **Regra de negócio** | Busca categorias associadas a vendorIds específicos com traduções e incluindo disabled. Cache TTL de 180 segundos. |
| **Dependências** | Category API v3 |
| **Criticidade** | **Média** |
| **Classificação** | **Fluxo secundário** |
| **Observações/Riscos** | Sem verificação de permissão (diferente do query categories principal). Possui cache — dados podem estar 3 minutos desatualizados. |

---

### 12. Listar Groups por Zone

| Campo | Valor |
|---|---|
| **Feature** | Listar Groups por Zone |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `POST /` (GraphQL Query `groups`) |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Listar tipos de grupo de categorias disponíveis por país |
| **Regra de negócio** | Retorna dados de configuração local (variável de ambiente GROUPS_BY_COUNTRY). Verificação de permissão por país. |
| **Dependências** | Env var GROUPS_BY_COUNTRY (dados locais, sem API externa) |
| **Criticidade** | **Baixa** |
| **Classificação** | **Fluxo secundário** |
| **Observações/Riscos** | Depende de variável de ambiente JSON — parsing falho na inicialização causa crash do serviço. Sem API externa, porém sem fallback se a env var não estiver configurada. |

---

## Operações Técnicas

### 13. Health Check — Liveness Probe

| Campo | Valor |
|---|---|
| **Feature** | Health Check - Liveness |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `GET /probe/liveness` |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Verificação de vida do container para Kubernetes |
| **Regra de negócio** | Retorna 200 OK incondicional. |
| **Dependências** | Nenhuma |
| **Criticidade** | **Média** |
| **Classificação** | **Operação técnica** |
| **Observações/Riscos** | Sem verificação real de saúde de dependências. |

---

### 14. Health Check — Readiness Probe

| Campo | Valor |
|---|---|
| **Feature** | Health Check - Readiness |
| **Repositório** | catalog-admin-graphql-service |
| **Linguagem** | Node / TypeScript |
| **Método + Path** | `GET /probe/readiness` |
| **App Name** | catalog-admin-graphql-service |
| **Ambientes** | SIT / UAT / PROD |
| **Objetivo** | Verificação de prontidão do container para receber tráfego |
| **Regra de negócio** | Retorna 200 OK incondicional (mesma implementação do liveness). |
| **Dependências** | Nenhuma |
| **Criticidade** | **Média** |
| **Classificação** | **Operação técnica** |
| **Observações/Riscos** | Implementação idêntica ao liveness — readiness deveria idealmente verificar conexão com dependências. |

---

## Tabela Consolidada

| # | Feature | Método + Path | Classificação | Criticidade | Dependências |
|---|---|---|---|---|---|
| 1 | Listar Categorias | POST / (Query `categories`) | **Golden Path** | Alta | Category API, User Metadata API, JWT |
| 2 | Obter Categoria por ID | POST / (Query `category`) | **Golden Path** | Alta | Category API |
| 3 | Criar Categoria | POST / (Mutation `createCategory`) | **Golden Path** | Alta | Category API |
| 4 | Atualizar Categoria | POST / (Mutation `updateCategory`) | **Golden Path** | Alta | Category API |
| 5 | Atualizar Categorias em Lote | POST / (Mutation `updateCategories`) | **Golden Path** | Alta | Category API |
| 6 | Deletar Categoria | POST / (Mutation `deleteCategory`) | **Golden Path** | Alta | Category API |
| 7 | Listar Items v2 | POST / (Query `itemsV2`) | **Golden Path** | Alta | Item API, Vendor API |
| 8 | Listar Stores | POST / (Query `stores`) | **Golden Path** | Alta | Store API, User Metadata API, JWT |
| 9 | Listar Vendors por Store | POST / (Query `vendorsByStore`) | **Golden Path** | Alta | Store API, Vendor API, User Metadata API, JWT |
| 10 | Listar Items (v1) | POST / (Query `items`) | Fluxo secundário | Média | Item API, Vendor API, Taxonomy Service |
| 11 | Categorias por Vendor | POST / (Query `categoriesByVendor`) | Fluxo secundário | Média | Category API |
| 12 | Groups por Zone | POST / (Query `groups`) | Fluxo secundário | Baixa | Local (env var) |
| 13 | Liveness Probe | GET /probe/liveness | Operação técnica | Média | Nenhuma |
| 14 | Readiness Probe | GET /probe/readiness | Operação técnica | Média | Nenhuma |

---

## Mapa de Dependências Externas

| Serviço | URL (env var) | Usado por | Protocolo |
|---|---|---|---|
| Category API v3 | `CATEGORY_URL` | categories, category, createCategory, updateCategory, updateCategories, deleteCategory, categoriesByVendor | REST |
| Item API v2 | `ITEM_URL` | items, itemsV2 | REST |
| Vendor API v2 | `VENDOR_URL` | items, itemsV2, vendorsByStore | REST |
| Store API v1 | `STORE_URL` | stores, vendorsByStore | REST |
| Product Taxonomy Service | `TAXONOMY_URL` | items (v1) | GraphQL |
| Admin Portal Shared BFF | `ADMIN_PORTAL_SHARED_URL` | stores, categories, vendorsByStore (via permission check) | REST |

---

## Riscos Arquiteturais Identificados

| Risco | Impacto | Endpoints Afetados |
|---|---|---|
| Manipulação de sortOrder sem transação | Dessincronização da ordenação do catálogo em falha parcial | createCategory, updateCategories |
| Travessia recursiva N+1 em categoryPath | Timeout/degradação de performance em hierarquias profundas | category (Query) |
| Probes sem verificação de dependências | Relatam healthy com serviços downstream fora | /probe/liveness, /probe/readiness |
| Validação de nome inconsistente | updateCategories não valida nome (100 chars), updateCategory sim | updateCategories |
| Ausência de permissão em queries de items | items e itemsV2 não verificam permissão de país/vendor | items, itemsV2 |
| GraphQL inline como string no Taxonomy Service | Fragilidade — não validado em compile time | items (v1) |
| Delete sem verificação de dependentes | Pode gerar itens e subcategorias órfãos | deleteCategory |

---

*Análise gerada em 12/05/2026 — QA Discovery de Golden Paths*
