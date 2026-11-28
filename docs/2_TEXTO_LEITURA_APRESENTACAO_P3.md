# 🎙️ Roteiro de Fala (P3) — GridMart

> **Aluno:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Grupo:** G3 | **Papel:** Documentação Técnica, Arquitetura e Infraestrutura Front-End  
> **Tempo total de fala:** ~4 minutos (ritmo natural, direto ao ponto).  
> **Como usar:** Conforme for falando, troque a tela na indicação **`👉 [MOSTRAR: ...]`**.

---

### 1. Introdução: Demanda, Solução e Meu Papel (~1 min)

"Olá, professor! Sou o **Lucas Tetsuya Hiratuca**, do grupo G3, e venho apresentar minha entrega individual da P3 no projeto **GridMart**.

O projeto nasceu de uma demanda real do nosso **agente externo** (o responsável pelo projeto): ele queria transformar uma loja de conveniência convencional em um **mercado 100% autônomo** (no modelo de *honest market*). O objetivo principal dele era viabilizar uma operação 24 horas por dia sem funcionários presenciais, reduzindo custos operacionais, mas garantindo segurança no controle de acesso e agilidade nas compras.

Para atender essa demanda, desenvolvemos o **GridMart**, que fecha todo o ciclo da loja autônoma:
1. **Controle de Acesso:** validação de CPF na porta para liberar a trava eletromagnética apenas para clientes autorizados;
2. **Autoatendimento:** totem interativo onde o cliente escaneia os produtos e acompanha o carrinho em tempo real;
3. **Pagamento Digital:** checkout integrado via Pix com a API do Mercado Pago, gerando cobrança imediata e confirmação automática;
4. **Saída Segura:** emissão de token temporizado de 25 segundos para acionar a porta na saída;
5. **Retaguarda Administrativa:** painel gerencial completo para controle de catálogo, grupos de preço, histórico de vendas e registro de acessos.

Dentro da equipe, meu papel teve **foco principal em Documentação Técnica e Arquitetura do Sistema**, com contribuição direta na **Infraestrutura do Front-End**:
- **Documentação e Arquitetura:** estruturei a documentação da API e do front, detalhando a stack na nuvem da Cloudflare (Workers, banco D1 e Drizzle ORM) e os diagramas do sistema;
- **Arquitetura de Front-End:** implementei a estrutura de roteamento do SPA com React Router v8, a camada central de cliente HTTP com persistência de token de sessão, e a esteira de build e deploy no Cloudflare Pages;
- **Alinhamento com o Agente Externo:** conduzi a introdução e apresentação geral do projeto na nossa reunião de acompanhamento, registrando a ata executiva e alinhando as próximas etapas."

---

### 2. Comprovação de Autoria no GitHub (~40 seg)

"Para comprovar minhas entregas com autoria e datas no versionamento oficial:

👉 **[MOSTRAR: Print 1A — Commits gridmart-api]**  
No repositório da API, filtrado pelo meu usuário **LucasHiratuca**, constam minhas entregas principais em **25 de setembro** e **18 de outubro**, documentando toda a base técnica do backend.

👉 **[MOSTRAR: Print 1B — Commits gridmart-front]**  
E no repositório do front-end, estão meus commits de **7 de novembro** (com as especificações da interface) e **14 de novembro** (onde registrei a ata executiva e o relatório da reunião com o demandante)."

---

### 3. Evolução Semanal Documentada (~1 min)

"Aqui mostro a evolução contínua do projeto registrada nos repositórios:

👉 **[MOSTRAR: Print 2A — Commit acfb983]**  
Em setembro, estruturei a primeira versão do README da API, definindo o conceito do GridMart e a arquitetura Edge na Cloudflare usando Hono, banco relacional D1 e Drizzle ORM.

👉 **[MOSTRAR: Print 2B — Commit 7b5c228]**  
Na semana seguinte, documentei a reestruturação dos módulos essenciais: o módulo de Acesso (com validação de CPF e fila de comandos da trava), o módulo de Vendas com Pix e os requisitos do firmware ESP32.

👉 **[MOSTRAR: Print 2C — Commit f9d10c4]**  
Em outubro, registrei a consolidação dos 3 pilares da solução: refatoração com a factory genérica de CRUD, auditoria de visitas no banco e o Diagrama Entidade-Relacionamento oficial.

👉 **[MOSTRAR: Print 2D — Commit e379cc8]**  
Em novembro, documentei a evolução do front-end: módulos de Categorias e Grupos de Preço, assistente de cadastro em 4 etapas, identidade visual centralizada e modernização da stack para React 19, Tailwind CSS v4 e Oxlint."

---

### 4. Reunião com Agente Externo e Status Atual (~50 seg)

"Seguindo a diretriz da P3 sobre o status real e a reunião com o demandante:

👉 **[MOSTRAR: Print 2E — Commit cac6a65 (Relatório da Reunião)]**  
Neste commit registrei formalmente a ata da reunião de acompanhamento que conduzi com o responsável pelo projeto.

Demonstramos que **toda a plataforma de software já está 100% desenvolvida e em produção na Cloudflare**, cobrindo o fluxo de compras, integração Pix com Mercado Pago, cadastro de produtos e controle de acessos.

Também apresentamos com total transparência a única pendência técnica: a ligação física do microcontrolador ESP32 na fechadura real da loja. O agente externo validou os avanços e aprovou o planejamento das próximas etapas."

---

### 5. Código-Fonte e Implementação Técnica (~50 seg)

"Para comprovar minha atuação prática no código-fonte, mostro a base arquitetural que desenvolvi no front-end:

👉 **[MOSTRAR: Print 3A — Roteamento em App.tsx]**  
Em `src/App.tsx`, estruturei todo o roteamento do SPA com React Router v8, isolando as páginas públicas e configurando as rotas aninhadas e protegidas do painel administrativo sob o `AdminLayout`.

👉 **[MOSTRAR: Print 3B — Cliente HTTP em api.ts]**  
Em `src/lib/api.ts`, implementei a camada central de comunicação com a API Cloudflare Workers: tipagem completa de rotas, persistência do token de sessão (`x-admin-token`) no `localStorage` e tratamento global de erros com a classe `ApiError`.

👉 **[MOSTRAR: Print 3C — Build e Deploy em package.json]**  
E em `package.json` junto com o `public/_redirects`, configurei os scripts de compilação em Vite + React 19, padronizei o linter de alta performance com Oxlint e defini as regras de rewrite SPA para deploy contínuo no Cloudflare Pages."

---

### 6. Conclusão (~20 seg)

"Dessa forma, comprovei o atendimento à demanda do agente externo, a solução do GridMart para a loja autônoma e todas as minhas atividades individuais de documentação, arquitetura, mediação executiva e infraestrutura de front-end, todas rastreadas no GitHub e com código em produção.

Muito obrigado, professor!"
