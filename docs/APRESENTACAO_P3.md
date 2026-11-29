# 🛒 Apresentação P3 — Projeto GridMart (`LucasHiratuca`)

> **Integrante:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Papel:** Documentação Técnica, Arquitetura e Front-End  
> **Repositórios:** [`gridmart-api`](https://github.com/LucasHiratuca/gridmart-api) • [`gridmart-front`](https://github.com/LucasHiratuca/gridmart-front)  
> **Objetivo:** Caderno oficial de comprovações de autoria, evolução semanal documentada, relatório de reunião e código-fonte implementado por Lucas para apresentação individual (P3).

---

## Bloco 1 — Comprovação de Autoria e Datas no Histórico de Commits (GitHub)

### 1A. Histórico de Commits de `LucasHiratuca` em `gridmart-api`
![Commits LucasHiratuca gridmart-api](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_commits_api.png)

**Descrição breve:** Aba oficial de Commits do repositório `gridmart-api` filtrada pelo autor `LucasHiratuca`, comprovando autoria, hashes (`7b5c228`, `f9d10c4`, `f787f3f`) e datas exatas das entregas da documentação do backend (`25/09/2026` e `18/10/2026`).

---

### 1B. Histórico de Commits de `LucasHiratuca` em `gridmart-front`
![Commits LucasHiratuca gridmart-front](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_commits_front.png)

**Descrição breve:** Aba oficial de Commits do repositório `gridmart-front` filtrada pelo autor `LucasHiratuca`, comprovando os commits `e379cc8` (`07/11/2026` — README e novidades do front) e `cac6a65` (`14/11/2026` — ata e relatório da reunião de acompanhamento).

---

## Bloco 2 — Evolução Semanal Documentada e Relatório da Reunião

### 2A. `gridmart-api` — Commit `acfb983` (`18/09/2026` — `docs: primeira versão do readme`)
![gridmart-api commit acfb983](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_1_api_acfb983.png)

**Descrição breve:** Criação do primeiro `README.md` do backend (`GridMart API`), estruturando o conceito da loja autônoma, a stack Edge na Cloudflare (Workers, D1, Hono e Drizzle ORM), a modelagem inicial do banco e as rotas do módulo de produtos (`/products`).

---

### 2B. `gridmart-api` — Commit `7b5c228` (`25/09/2026` — `Novidades desta Semana`)
![gridmart-api commit 7b5c228](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_2_api_7b5c228.png)

**Descrição breve:** Atualização semanal documentando a reestruturação para `src/`, a implementação dos módulos de Acesso (`/access` — validação de CPF com Zod/`isValidCPF`, logs em `access_logs`, fila `door_commands` e polling `/access/door` com `DOOR_TOKEN`) e Vendas (`/sales` com PIX estático), além do firmware `esp32/door_lock.ino`.

---

### 2C. `gridmart-api` — Commit `f9d10c4` (`18/10/2026` — `Novidades e Reestruturação Recente`)
![gridmart-api commit f9d10c4](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_3_api_f9d10c4.png)

**Descrição breve:** Consolidação dos 3 pilares (Front Web + API Edge + ESP32), registrando a fila assíncrona FIFO `door_commands`, refatoração com a factory genérica `crud.ts` (reduzindo produtos a 13 linhas), vínculo opcional de `userId` nas vendas, função `buildPix(totalInCents)`, auditoria `ENTRY`/`EXIT` e Diagrama Entidade-Relacionamento.

---

### 2D. `gridmart-front` — Commit `e379cc8` (`07/11/2026` — `Novidades Recentes da Implementação`)
![gridmart-front commit e379cc8](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_4_front_e379cc8.png)

**Descrição breve:** Documentação completa do frontend web (`gridmart-front`): Assistente de cadastro de produtos em 4 passos com geração automática de nome (`buildProductName`), módulos administrativos de Grupos de Preço (`/admin/precos`) e Categorias (`/admin/categorias`), branding oficial (`BrandLogo`) e modernização para React 19, Tailwind CSS v4, TanStack Query v5 e Oxlint.

---

### 2E. `gridmart-front` — Commit `cac6a65` (`14/11/2026` — `Relatório de Reunião de Acompanhamento`)
![gridmart-front commit cac6a65](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_5_front_cac6a65.png)

**Descrição breve:** Registro formal da reunião de acompanhamento com o responsável pelo projeto: comprova que o software está funcional e hospedado na Cloudflare (incluindo integração Mercado Pago Pix, visitas, produtos e vendas), detalha as entregas apresentadas por integrante e aponta a pendência da integração física do ESP32 para fechamento do ciclo autônomo.

---

## Bloco 3 — Código-Fonte e Implementação Técnica (Entregas de Lucas)

### 3A. Arquitetura de Roteamento SPA e Rotas Protegidas (`src/App.tsx`)
![Roteamento SPA App.tsx](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_app.png)

**Descrição breve:** Card de código de `front/src/App.tsx` (`linhas 26 a 52`): Configuração do roteador aninhado com React Router v8, registrando sob autenticação as páginas públicas (`/`, `/totem`, `/acesso`) e o painel administrativo (`/admin/produtos`, `/admin/categorias`, `/admin/precos`, `/admin/vendas`, etc.), integrando o `QueryClientProvider` e container de notificações Sonner.

---

### 3B. Camada Central de Comunicação HTTP e Sessão (`src/lib/api.ts`)
![Cliente HTTP api.ts](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_api.png)

**Descrição breve:** Card de código de `front/src/lib/api.ts` (`linhas 67 a 92`): Função genérica `request<T>`, tipagem com `RequestOptions`, injeção automática do cabeçalho `x-admin-token` com sessão salva no `localStorage` e integração segura com a `API_BASE_URL`.

---

### 3C. Infraestrutura de Build, Tooling e Deploy Serverless (`package.json`)
![Infraestrutura package.json](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_infra.png)

**Descrição breve:** Card de código de `front/package.json` (`linhas 6 a 27`): Estruturação da esteira de compilação em `package.json` e `public/_redirects`: scripts de build otimizados com Vite + React 19, checagem rápida com Oxlint e regras de rewrite SPA para deploy contínuo no Cloudflare Pages.
