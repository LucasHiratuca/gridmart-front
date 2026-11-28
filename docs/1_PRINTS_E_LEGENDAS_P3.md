# 📸 Caderno Visual de Comprovações (P3) — GridMart

> **Aluno:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Papel no Projeto:** Documentação Técnica e Front-End  
> **Grupo:** G3 — Projeto GridMart (Sistema de Loja Autônoma)  
> **Repositórios Oficiais:**  
> - Frontend: [github.com/LucasHiratuca/gridmart-front](https://github.com/LucasHiratuca/gridmart-front)  
> - Backend API: [github.com/LucasHiratuca/gridmart-api](https://github.com/LucasHiratuca/gridmart-api)  

Este documento reúne todas as 13 capturas de tela em alta resolução (tema escuro e modo aplicação) que comprovam individualmente a autoria, as datas de entrega, a evolução técnica semanal, as rotinas em produção e o código-fonte executado no projeto.

---

## 📌 Bloco 1 — Comprovação de Autoria e Histórico de Commits (GitHub)

### Print 1A — Histórico de Commits de Lucas no Backend (`gridmart-api`)
![Commits LucasHiratuca gridmart-api](images/p3_commits_api.png)

* **Legenda / O que é:** Aba oficial de Commits do repositório `gridmart-api` filtrada pelo autor `LucasHiratuca`.
* **Identificadores:** Usuário `LucasHiratuca`, hashes `7b5c228`, `f9d10c4` e `f787f3f`.
* **Datas comprovadas:** 25 de Setembro de 2026 e 18 de Outubro de 2026.
* **Finalidade:** Comprova formalmente a autoria e a entrega contínua da documentação técnica e estruturação da API ao longo dos meses.

---

### Print 1B — Histórico de Commits de Lucas no Frontend (`gridmart-front`)
![Commits LucasHiratuca gridmart-front](images/p3_commits_front.png)

* **Legenda / O que é:** Aba oficial de Commits do repositório `gridmart-front` filtrada pelo autor `LucasHiratuca`.
* **Identificadores:** Usuário `LucasHiratuca`, commits `e379cc8` (`07/11`) e `cac6a65` (`reuniao`).
* **Datas comprovadas:** 07 de Novembro de 2026 e 14 de Novembro de 2026.
* **Finalidade:** Comprova a entrega das especificações do frontend, das novas telas administrativas e da ata executiva de acompanhamento do projeto.

---

## 📌 Bloco 2 — Evolução Semanal Documentada e Relatório de Reunião

### Print 2A — Primeira Versão da Arquitetura do Backend
![gridmart-api commit acfb983](images/p3_1_api_acfb983.png)

* **Legenda / O que é:** Visualização no GitHub do commit `acfb983` (`18/09/2026` — `docs: primeira versão do readme`).
* **Conteúdo documentado:** Concepção arquitetural inicial da loja autônoma sem atendentes; definição da infraestrutura Edge na Cloudflare (Workers, banco relacional D1, Hono e Drizzle ORM); schema inicial e endpoints do módulo de produtos (`/products`).
* **Finalidade:** Demonstra a fundamentação técnica inicial do ecossistema.

---

### Print 2B — Entrega dos Módulos de Acesso, Vendas e Firmware IoT
![gridmart-api commit 7b5c228](images/p3_2_api_7b5c228.png)

* **Legenda / O que é:** Seção "Novidades desta Semana" no commit `7b5c228` (`25/09/2026` — `docs: update do readme`).
* **Conteúdo documentado:** Reestruturação modular para a pasta `src/`; implementação do módulo `/access` (validação de CPF, auditoria em `access_logs`, fila `door_commands` e rota `GET /access/door` protegida por `DOOR_TOKEN`); módulo `/sales` com geração de PIX estático; e criação do firmware `esp32/door_lock.ino`.
* **Finalidade:** Comprova o registro técnico detalhado das regras de negócio de segurança, vendas e automação física da porta.

---

### Print 2C — Consolidação dos 3 Pilares e Refatoração com Factory CRUD
![gridmart-api commit f9d10c4](images/p3_3_api_f9d10c4.png)

* **Legenda / O que é:** Seção "Novidades e Reestruturação Recente" no commit `f9d10c4` (`18/10/2026` — `doc`).
* **Conteúdo documentado:** Integração dos três pilares (Web, API Edge e ESP32); desacoplamento via fila FIFO assíncrona; refatoração do módulo de produtos usando a factory genérica `crud.ts` (redução drástica de boilerplate); vínculo de `userId` nas vendas; gerador `buildPix(totalInCents)` e Diagrama Entidade-Relacionamento do banco D1.
* **Finalidade:** Evidencia a maturação técnica da arquitetura e modelagem relacional.

---

### Print 2D — Documentação das Inovações no Frontend (`gridmart-front`)
![gridmart-front commit e379cc8](images/p3_4_front_e379cc8.png)

* **Legenda / O que é:** Seção "Novidades Recentes da Implementação" no commit `e379cc8` (`07/11/2026` — `07/11`).
* **Conteúdo documentado:** Assistente guiado de cadastro de produtos em 4 passos com construtor inteligente de nomes comerciais (`buildProductName`); módulos administrativos de Grupos de Preço (`/admin/precos`) e Categorias (`/admin/categorias`); padronização visual com `BrandLogo`; e modernização para React 19, Tailwind CSS v4, TanStack Query v5 e Oxlint.
* **Finalidade:** Registra as funcionalidades de interface e governança de catálogo desenvolvidas no frontend.

---

### Print 2E — Relatório Executivo da Reunião de Acompanhamento
![gridmart-front commit cac6a65 reuniao](images/p3_5_front_cac6a65.png)

* **Legenda / O que é:** Seção 6 de `IMPLEMENTACOES-RECENTES.md` no commit `cac6a65` (`14/11/2026` — `reuniao`).
* **Conteúdo documentado:** Ata formal da apresentação realizada ao responsável pelo projeto; comprovação de que o software está funcional e hospedado na Cloudflare (Bun, Hono, Workers, D1, Drizzle, Pix via Mercado Pago); discriminação clara do papel de cada integrante; e diagnóstico transparente da pendência física do microcontrolador ESP32 para abertura automática da porta.
* **Finalidade:** Atende à diretriz da P3 de *"Projetos sem finalização apresentar o executado até o momento"*, demonstrando seriedade e controle de escopo.

---

## 📌 Bloco 3 — Telas Reais do Sistema em Funcionamento e Código-Fonte Executado

### Print 3A — Portal Inicial do GridMart em Execução (`/`)
![GridMart Home](images/p3_app_1_home.png)

* **Legenda / O que é:** Interface web do portal inicial do GridMart executando no navegador e integrada à API em produção na Cloudflare Workers (`https://gridmart-api.pereira-mateus-0111.workers.dev`).
* **Elementos em destaque:** Logotipo oficial aplicado no cabeçalho; cartões de roteamento para as 3 interfaces (**Totem**, **Acesso** e **Admin**); e rodapé indicando a arquitetura integrada.

### Print 3A (Código) — Implementação do Portal em `HomePage.tsx`
![Código HomePage.tsx](images/p3_code_1_home.png)

* **Legenda / O que é:** Bloco de código React/TypeScript em `src/features/home/HomePage.tsx` (linhas 49 a 107).
* **Elementos em destaque:** Exportação do componente funcional `HomePage()`; injeção do componente `<BrandLogo />`; renderização dinâmica via `ENTRADAS.map(...)` com estilização semântica em Tailwind CSS e ícones do `lucide-react`.

---

### Print 3B — Totem de Autoatendimento em Execução (`/totem`)
![GridMart Totem](images/p3_app_2_totem.png)

* **Legenda / O que é:** Tela do Kiosk de autoatendimento na escala visual ampliada para terminais físicos de checkout.
* **Elementos em destaque:** Indicador de etapas no topo (`Entrada ➔ Compra ➔ Pagamento ➔ Saída`); tela de identificação *"Quem está comprando?"*; campo com máscara e foco automático para digitação de CPF.

### Print 3B (Código) — Validação de CPF e Etapa de Identificação em `steps.tsx`
![Código IdentifyStep em steps.tsx](images/p3_code_2_totem.png)

* **Legenda / O que é:** Componente funcional `IdentifyStep` em `src/features/totem/steps.tsx` (linhas 25 a 106).
* **Elementos em destaque:** Função `submit()` executando a validação matemática oficial do CPF através de `isValidCPF(cpf)` (módulo 11 da Receita Federal); renderização do cartão de autoatendimento, do componente `<CpfInput />` e do botão com estado de carregamento (`Loader2`).

---

### Print 3C — Terminal da Porta Física em Execução (`/acesso`)
![GridMart Acesso](images/p3_app_3_acesso.png)

* **Legenda / O que é:** Interface mobile/terminal posicionada fisicamente na entrada da loja para liberação da fechadura.
* **Elementos em destaque:** Cabeçalho minimalista com logotipo; formulário *"Entrar na loja"*; campo de CPF com auto-submit após 11 dígitos; e botão de confirmação.

### Print 3C (Código) — Controle de Acesso e Destravamento em `AccessPage.tsx`
![Código AccessPage.tsx](images/p3_code_3_acesso.png)

* **Legenda / O que é:** Trecho do componente `AccessPage` em `src/features/access/AccessPage.tsx` (linhas 281 a 325).
* **Elementos em destaque:** Bloco condicional da fase `enter`; renderização do `<CpfInput />`; tratamento visual de erros de bloqueio de usuário (`<Alert variant="destructive">`); e botão com disparo assíncrono para `submitIdentify()`, comunicando-se diretamente com os endpoints `checkAccess` e `enterStore` da API.
