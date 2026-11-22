# 🛒 Apresentação P3 — Projeto GridMart (`LucasHiratuca`)

> **Integrante:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Papel:** Documentação Técnica e Front-End  
> **Repositórios:** [`gridmart-api`](https://github.com/LucasHiratuca/gridmart-api) • [`gridmart-front`](https://github.com/LucasHiratuca/gridmart-front)  
> **Objetivo:** Roteiro visual completo com todas as comprovações de autoria, evolução semanal documentada, relatório de reunião e telas/códigos em execução para apresentação em vídeo (máx. 7 minutos).

---

## Bloco 1 — Comprovação de Autoria e Datas no Histórico de Commits (GitHub)

### 1A. Histórico de Commits de `LucasHiratuca` em `gridmart-api`
![Commits LucasHiratuca gridmart-api](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_commits_api.png)

**Descrição breve:** Aba oficial de Commits do repositório `gridmart-api` filtrada pelo autor `LucasHiratuca`, comprovando autoria, hashes (`7b5c228`, `f9d10c4`, `f787f3f`) e datas exatas das entregas da documentação do backend (`25/09/2026` e `18/10/2026`).

---

### 1B. Histórico de Commits de `LucasHiratuca` em `gridmart-front`
![Commits LucasHiratuca gridmart-front](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_commits_front.png)

**Descrição breve:** Aba oficial de Commits do repositório `gridmart-front` filtrada pelo autor `LucasHiratuca`, comprovando os commits `e379cc8` (`07/11/2026` — README e novidades do front) e `cac6a65` (`14/11/2026` — ata e relatório da reunião de acompanhamento).

---

## Bloco 2 — Evolução Semanal Documentada e Relatório da Reunião

### 2A. `gridmart-api` — Commit `acfb983` (`18/09/2026` — `docs: primeira versão do readme`)
![gridmart-api commit acfb983](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_1_api_acfb983.png)

**Descrição breve:** Criação do primeiro `README.md` do backend (`GridMart API`), estruturando o conceito da loja autônoma, a stack Edge na Cloudflare (Workers, D1, Hono e Drizzle ORM), a modelagem inicial do banco e as rotas do módulo de produtos (`/products`).

---

### 2B. `gridmart-api` — Commit `7b5c228` (`25/09/2026` — `Novidades desta Semana`)
![gridmart-api commit 7b5c228](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_2_api_7b5c228.png)

**Descrição breve:** Atualização semanal documentando a reestruturação para `src/`, a implementação dos módulos de Acesso (`/access` — validação de CPF com Zod/`isValidCPF`, logs em `access_logs`, fila `door_commands` e polling `/access/door` com `DOOR_TOKEN`) e Vendas (`/sales` com PIX estático), além do firmware `esp32/door_lock.ino`.

---

### 2C. `gridmart-api` — Commit `f9d10c4` (`18/10/2026` — `Novidades e Reestruturação Recente`)
![gridmart-api commit f9d10c4](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_3_api_f9d10c4.png)

**Descrição breve:** Consolidação dos 3 pilares (Front Web + API Edge + ESP32), registrando a fila assíncrona FIFO `door_commands`, refatoração com a factory genérica `crud.ts` (reduzindo produtos a 13 linhas), vínculo opcional de `userId` nas vendas, função `buildPix(totalInCents)`, auditoria `ENTRY`/`EXIT` e Diagrama Entidade-Relacionamento.

---

### 2D. `gridmart-front` — Commit `e379cc8` (`07/11/2026` — `Novidades Recentes da Implementação`)
![gridmart-front commit e379cc8](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_4_front_e379cc8.png)

**Descrição breve:** Documentação completa do frontend web (`gridmart-front`): Assistente de cadastro de produtos em 4 passos com geração automática de nome (`buildProductName`), módulos administrativos de Grupos de Preço (`/admin/precos`) e Categorias (`/admin/categorias`), branding oficial (`BrandLogo`) e modernização para React 19, Tailwind CSS v4, TanStack Query v5 e Oxlint.

---

### 2E. `gridmart-front` — Commit `cac6a65` (`14/11/2026` — `Relatório de Reunião de Acompanhamento`)
![gridmart-front commit cac6a65](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_5_front_cac6a65.png)

**Descrição breve:** Registro formal da reunião de acompanhamento com o responsável pelo projeto: comprova que o software está funcional e hospedado na Cloudflare (incluindo integração Mercado Pago Pix, visitas, produtos e vendas), detalha as entregas apresentadas por integrante e aponta a pendência da integração física do ESP32 para fechamento do ciclo autônomo.

---

## Bloco 3 — Telas Reais do Sistema em Funcionamento + Bloco de Código Executado

### 3A. Tela em Execução — Portal Inicial (`/`)
![GridMart Home](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_app_1_home.png)

**Descrição breve (Tela):** Portal web inicial do GridMart conectado à API na Cloudflare Workers (`gridmart-api.pereira-mateus-0111.workers.dev`), exibindo a logo oficial aplicada e os três módulos principais: Totem (`/totem`), Acesso (`/acesso`) e Admin (`/admin`).

#### 3A (Código Executado) — `HomePage.tsx` (`#L49–L107`)
![Código HomePage.tsx](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_code_1_home.png)

**Descrição breve (Código):** Trecho de `src/features/home/HomePage.tsx` responsável por montar o cabeçalho com `BrandLogo` e renderizar dinamicamente via `ENTRADAS.map(...)` os cards clicáveis de navegação para cada módulo da loja.

---

### 3B. Tela em Execução — Totem de Autoatendimento (`/totem`)
![GridMart Totem](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_app_2_totem.png)

**Descrição breve (Tela):** Interface Kiosk do Totem de compras mostrando a barra de etapas no topo (`Entrada ➔ Compra ➔ Pagamento ➔ Saída`) e a identificação do cliente por CPF na entrada do fluxo.

#### 3B (Código Executado) — `steps.tsx` (`#L25–L106`, componente `IdentifyStep`)
![Código IdentifyStep em steps.tsx](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_code_2_totem.png)

**Descrição breve (Código):** Componente `IdentifyStep` em `src/features/totem/steps.tsx`: valida o CPF com `isValidCPF(cpf)` na função `submit()` e renderiza o card *"Quem está comprando?"*, o campo `CpfInput` e o botão *"Continuar"*.

---

### 3C. Tela em Execução — Terminal de Controle de Acesso (`/acesso`)
![GridMart Acesso](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_app_3_acesso.png)

**Descrição breve (Tela):** Tela do terminal de porta (`/acesso`), onde o cliente informa o CPF para registrar a entrada na loja ou consome o token QR para liberar a saída após o pagamento.

#### 3C (Código Executado) — `AccessPage.tsx` (`#L281–L325`, formulário de entrada)
![Código AccessPage.tsx](/C:/Users/Usuario/.gemini/antigravity/brain/dbb87d3b-413c-4f55-845d-c1e9b4d62b0b/p3_code_3_acesso.png)

**Descrição breve (Código):** Trecho de `src/features/access/AccessPage.tsx` (fase `enter`) que renderiza o `CpfInput`, exibe alertas de erro caso o acesso seja bloqueado e dispara `submitIdentify()` ao clicar em *"Entrar"* (integrando com `checkAccess` e `enterStore`).
