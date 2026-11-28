# 📸 Caderno Visual de Comprovações (P3) — GridMart

> **Aluno:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Papel no Projeto:** Documentação Técnica, Arquitetura e Front-End  
> **Grupo:** G3 — Projeto GridMart (Sistema de Loja Autônoma)  
> **Repositórios Oficiais:**  
> - Frontend: [github.com/LucasHiratuca/gridmart-front](https://github.com/LucasHiratuca/gridmart-front)  
> - Backend API: [github.com/LucasHiratuca/gridmart-api](https://github.com/LucasHiratuca/gridmart-api)  

Este documento reúne todas as 10 capturas de tela oficiais que comprovam formalmente a autoria, as datas de entrega, a evolução técnica semanal, o alinhamento com o agente externo e a implementação técnica realizada individualmente por **Lucas Tetsuya Hiratuca** no projeto GridMart.

---

## 📌 Bloco 1 — Comprovação de Autoria e Histórico de Commits (GitHub)

### Print 1A — Histórico de Commits de Lucas no Backend (`gridmart-api`)
![Commits LucasHiratuca gridmart-api](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_commits_api.png)

* **Legenda / O que é:** Aba oficial de Commits do repositório `gridmart-api` filtrada pelo autor `LucasHiratuca`.
* **Identificadores:** Usuário `LucasHiratuca`, hashes `7b5c228`, `f9d10c4` e `f787f3f`.
* **Datas comprovadas:** 25 de Setembro de 2026 e 18 de Outubro de 2026.
* **Finalidade:** Comprova formalmente a autoria e a entrega contínua da documentação técnica e estruturação da API ao longo do semestre.

---

### Print 1B — Histórico de Commits de Lucas no Frontend (`gridmart-front`)
![Commits LucasHiratuca gridmart-front](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_commits_front.png)

* **Legenda / O que é:** Aba oficial de Commits do repositório `gridmart-front` filtrada pelo autor `LucasHiratuca`.
* **Identificadores:** Usuário `LucasHiratuca`, commits `e379cc8` (`07/11`) e `cac6a65` (`14/11`).
* **Datas comprovadas:** 07 de Novembro de 2026 e 14 de Novembro de 2026.
* **Finalidade:** Comprova a entrega das especificações do frontend, das novas telas administrativas e da ata executiva de acompanhamento do projeto.

---

## 📌 Bloco 2 — Evolução Semanal Documentada e Relatório de Reunião

### Print 2A — Primeira Versão da Arquitetura do Backend
![gridmart-api commit acfb983](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_1_api_acfb983.png)

* **Legenda / O que é:** Visualização no GitHub do commit `acfb983` (`18/09/2026` — `docs: primeira versão do readme`).
* **Conteúdo documentado:** Concepção arquitetural inicial da loja autônoma sem atendentes; definição da infraestrutura Edge na Cloudflare (Workers, banco relacional D1, Hono e Drizzle ORM); schema inicial e endpoints do módulo de produtos (`/products`).
* **Finalidade:** Demonstra a fundamentação técnica inicial do ecossistema.

---

### Print 2B — Entrega dos Módulos de Acesso, Vendas e Firmware IoT
![gridmart-api commit 7b5c228](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_2_api_7b5c228.png)

* **Legenda / O que é:** Seção "Novidades desta Semana" no commit `7b5c228` (`25/09/2026` — `docs: update do readme`).
* **Conteúdo documentado:** Documentação dos novos módulos de Acesso (`/access` com validação de CPF e fila `door_commands`), Vendas (`/sales` com Pix estático) e especificações do firmware `esp32/door_lock.ino`.
* **Finalidade:** Evidencia a evolução da integração entre software em nuvem e hardware.

---

### Print 2C — Reestruturação Recente e Diagrama do Banco de Dados
![gridmart-api commit f9d10c4](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_3_api_f9d10c4.png)

* **Legenda / O que é:** Seção "Novidades e Reestruturação Recente" no commit `f9d10c4` (`18/10/2026`).
* **Conteúdo documentado:** Refatoração de endpoints com a factory genérica `crud.ts`, auditoria de entradas/saídas no banco SQLite/D1 e Diagrama Entidade-Relacionamento oficial da API.
* **Finalidade:** Comprova maturidade na governança e modelagem de dados do sistema.

---

### Print 2D — Documentação e Arquitetura do Frontend Web
![gridmart-front commit e379cc8](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_4_front_e379cc8.png)

* **Legenda / O que é:** Documentação técnica do frontend no commit `e379cc8` (`07/11/2026`).
* **Conteúdo documentado:** Módulos de Grupos de Preço (`/admin/precos`) e Categorias (`/admin/categorias`), assistente guiado em 4 etapas, identidade visual centralizada e modernização da stack para React 19, Tailwind CSS v4 e Oxlint.
* **Finalidade:** Demonstra padronização e documentação detalhada das interfaces da loja.

---

### Print 2E — Relatório e Ata da Reunião de Acompanhamento
![gridmart-front commit cac6a65](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_5_front_cac6a65.png)

* **Legenda / O que é:** Relatório Executivo de Reunião no commit `cac6a65` (`14/11/2026`).
* **Conteúdo documentado:** Condução e registro oficial da reunião com o responsável pelo projeto. Demonstração de software funcional em produção na Cloudflare (Pix Mercado Pago, catálogo, controle de visitas) e mapeamento transparente da pendência de integração com o hardware ESP32.
* **Finalidade:** Comprova alinhamento executivo com o demandante externo e transparência sobre o status real da solução.

---

## 📌 Bloco 3 — Código-Fonte e Implementação Técnica (Entregas de Lucas)

### Print 3A — Arquitetura de Roteamento SPA e Rotas Protegidas (`src/App.tsx`)
![Roteamento SPA App.tsx](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_app.png)

* **Legenda / O que é:** Visualização no GitHub do arquivo `src/App.tsx` (`#L1–L52`).
* **Atividade desenvolvida por Lucas:** Estruturação da arquitetura de roteamento SPA utilizando `React Router v8`. Configuração do provedor TanStack Query v5, mapeamento das rotas públicas (`/`, `/totem`, `/acesso`) e estrutura de rotas aninhadas sob o layout administrativo (`/admin/produtos`, `/admin/categorias`, `/admin/precos`, `/admin/vendas`, `/admin/visitas`), além de rotas de redirecionamento global.
* **Finalidade:** Sustentação e navegação unificada de toda a aplicação web do GridMart.

---

### Print 3B — Camada Central de Comunicação HTTP e Sessão (`src/lib/api.ts`)
![Cliente HTTP api.ts](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_api.png)

* **Legenda / O que é:** Visualização no GitHub do arquivo `src/lib/api.ts` (`#L27–L85`).
* **Atividade desenvolvida por Lucas:** Implementação da camada central de comunicação com o backend na Cloudflare Workers (`API_BASE_URL`), tipagem estrita de requisições e respostas, gerenciamento e persistência de sessão de administração (`x-admin-token`) via `localStorage`, e classe padronizada `ApiError` para tratamento de erros.
* **Finalidade:** Comunicação desacoplada, segura e padronizada entre a interface SPA e as Cloudflare Workers.

---

### Print 3C — Infraestrutura de Build, Tooling e Deploy Serverless (`package.json`)
![Infraestrutura package.json](https://raw.githubusercontent.com/LucasHiratuca/gridmart-front/master/docs/images/p3_code_infra.png)

* **Legenda / O que é:** Visualização no GitHub do arquivo `package.json` e configuração de deploy (`public/_redirects`).
* **Atividade desenvolvida por Lucas:** Configuração e padronização dos scripts de build em Vite + React 19, checagem estática de qualidade com Oxlint, estruturação de dependências modernas (Tailwind CSS v4, Lucide, Radix UI) e arquivo `_redirects` para deploy no Cloudflare Pages com suporte a rotas SPA.
* **Finalidade:** Garantir pipeline de compilação rápida, controle de qualidade de código e deploy sem interrupções.
