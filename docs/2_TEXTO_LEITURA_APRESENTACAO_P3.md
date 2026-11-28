# 🎙️ Roteiro de Fala para Leitura em Vídeo (P3) — GridMart

> **Aluno:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Grupo:** G3 — Projeto GridMart  
> **Função:** Documentação Técnica, Modelagem de Arquitetura e Front-End  
> **Tempo estimado de fala:** 5 minutos e 45 segundos a 6 minutos e 20 segundos (margem segura dentro do limite máximo de 7 minutos).  
> **Dica de gravação:** Deixe os prints do arquivo `1_PRINTS_E_LEGENDAS_P3.md` abertos na ordem (ou compartilhe a janela correspondente) e alterne a imagem na tela sempre que encontrar a indicação **`👉 [MOSTRAR NA TELA: ...]`**.

---

### [0:00 - 1:15] Introdução: O Projeto, a Demanda do Agente Externo e Minhas Atividades

"Olá, professor! Tudo bem?  
Meu nome é **Lucas Tetsuya Hiratuca**, sou integrante do grupo G3 no Projeto Integrador e venho apresentar minha avaliação individual da P3 do projeto **GridMart**.

Para contextualizar nossa entrega, começo explicando a demanda trazida pelo nosso **agente externo**, o responsável pelo projeto. A necessidade dele era modernizar uma operação de comércio convencional e transformá-la em uma **loja física 100% autônoma** — no conceito de *micromarket* ou *honest market*. O objetivo principal era viabilizar o funcionamento contínuo, 24 horas por dia, eliminando a dependência de atendentes humanos presenciais, mas mantendo um controle rigoroso de segurança contra acessos indevidos e inadimplência.

Para solucionar essa demanda, o **GridMart** foi desenvolvido para cobrir todo o ciclo da loja autônoma de ponta a ponta:
1. **Na entrada**, o sistema faz a identificação e triagem do cliente por CPF, liberando a porta física apenas para usuários cadastrados e ativos;
2. **Dentro da loja**, o cliente utiliza o Totem de autoatendimento para escanear os códigos de barra dos produtos e acompanhar o carrinho em tempo real;
3. **No pagamento**, a venda é processada instantaneamente com geração de QR Code Pix integrado à API do **Mercado Pago**;
4. **Na saída**, um token temporizado de segurança de 25 segundos libera a trava física da porta;
5. E, para a gestão do agente externo, estruturamos um **Painel Administrativo completo**, com cadastro guiado de produtos em 4 etapas, grupos de preço, controle de clientes, histórico de vendas e logs de auditoria da porta.

Dentro desse escopo, as **minhas atividades individuais no projeto** se concentraram em três frentes centrais:
- Primeiro, na **Documentação Técnica e Modelagem de Arquitetura**, especificando os contratos da nossa API Edge na Cloudflare, a modelagem relacional do banco de dados D1 e as regras de segurança e auditoria;
- Segundo, no desenvolvimento de **Front-End**, atuando na construção das telas do Portal Inicial, no leitor e validador oficial de CPF do Totem e na interface do Terminal de Acesso à porta;
- E terceiro, no **alinhamento contínuo com o agente externo**, conduzindo a introdução da nossa reunião de acompanhamento, moderando a pauta e redigindo a ata executiva que formalizou o andamento do projeto e o mapeamento de pendências."

---

### [1:15 - 2:05] Comprovação de Autoria e Histórico de Commits no GitHub

"Apresentado o contexto da demanda e o meu papel, passo a comprovar visualmente a autoria e as datas de entrega de cada uma dessas atividades através do histórico oficial de commits no GitHub.

👉 **[MOSTRAR NA TELA: Print 1A — Commits no repositório gridmart-api]**  
Aqui na tela de commits do backend `gridmart-api`, filtrada pelo meu usuário **LucasHiratuca**, é possível verificar a datação dos meus commits principais nos dias **25 de Setembro** e **18 de Outubro**, com os hashes correspondentes, comprovando a estruturação contínua da documentação da API e modelagem do banco.

👉 **[MOSTRAR NA TELA: Print 1B — Commits no repositório gridmart-front]**  
Já no repositório do frontend `gridmart-front`, temos os meus commits nos dias **07 de Novembro** e **14 de Novembro**, com o hash `e379cc8`, onde documentei as inovações visuais e administrativas da aplicação, e o commit `cac6a65`, onde consolidei o relatório executivo da reunião de acompanhamento com o responsável pelo projeto."

---

### [2:05 - 3:25] Evolução Técnica Semanal Documentada

"Avançando para a comprovação de como essas soluções foram especificadas semana a semana:

👉 **[MOSTRAR NA TELA: Print 2A — Commit acfb983 (18/09/2026)]**  
No primeiro commit do backend, em setembro, documentei a concepção inicial do GridMart: a arquitetura Edge serverless hospedada na Cloudflare utilizando **Hono**, banco relacional distribuído **Cloudflare D1** com **Drizzle ORM**, e os primeiros contratos de rotas para o módulo de produtos.

👉 **[MOSTRAR NA TELA: Print 2B — Commit 7b5c228 (25/09/2026)]**  
Na semana seguinte, detalhei a reestruturação da API e a implementação de dois módulos centrais solicitados pelo agente externo: o **Módulo de Acesso**, responsável por validar o CPF, registrar auditoria em banco e gerenciar a fila assíncrona de comandos da porta consumida pelo ESP32 com token de segurança; e o **Módulo de Vendas**, responsável pelo cálculo dos pedidos e geração de Pix. Também registrei a criação do firmware Arduino para o microcontrolador da fechadura.

👉 **[MOSTRAR NA TELA: Print 2C — Commit f9d10c4 (18/10/2026)]**  
Em outubro, consolidei a arquitetura integrada dos três pilares: Front, API e IoT. Documentei a refatoração do módulo de produtos com a factory genérica `crud.ts`, que reduziu drasticamente o código repetitivo, o vínculo de comprador nas vendas, e estruturei o Diagrama Entidade-Relacionamento do banco de dados.

👉 **[MOSTRAR NA TELA: Print 2D — Commit e379cc8 (07/11/2026)]**  
Em novembro, no frontend, documentei as funcionalidades de alto impacto entregues: o assistente guiado de cadastro de produtos em 4 etapas com gerador automático de nomes comerciais, os novos módulos administrativos de grupos de preço e categorias, a padronização da identidade visual e a modernização para React 19 com TanStack Query."

---

### [3:25 - 4:25] Relatório Executivo da Reunião e Alinhamento com o Agente Externo

"Seguindo a orientação da P3 para projetos com etapas em andamento, apresento agora a comprovação do alinhamento formal realizado com o nosso agente externo:

👉 **[MOSTRAR NA TELA: Print 2E — Commit cac6a65 (14/11/2026 - IMPLEMENTACOES-RECENTES.md)]**  
Este commit registra a ata oficial da reunião de acompanhamento que apresentei ao responsável pelo projeto.  
Nela, deixamos formalmente registrado que **toda a estrutura de software já está 100% desenvolvida, funcional e hospedada em produção na Cloudflare**, com a API gerenciando clientes, visitas, produtos, vendas e o Pix integrado ao **Mercado Pago**.

Ao mesmo tempo, mantivemos total transparência ao diagnosticar o ponto que ainda precisa ser integrado para o ciclo físico completo: a comunicação com o microcontrolador ESP32 para abertura automática da porta física. Esse alinhamento de escopo, com as 5 próximas etapas definidas, garantiu que o agente externo acompanhasse com clareza a evolução do projeto."

---

### [4:25 - 5:45] Comprovação do Sistema em Funcionamento e Código-Fonte

"Para comprovar que o sistema que documentei e ajudei a construir realmente existe, funciona e possui código de qualidade, trago as telas reais da aplicação integrada com os blocos de código correspondentes:

👉 **[MOSTRAR NA TELA: Print 3A — Portal Inicial (/)]**  
Esta é a tela inicial do GridMart rodando no navegador e consumindo nossa API em produção na Cloudflare Workers. Ela oferece acesso rápido aos três módulos solicitados pelo agente externo: Totem, Controle de Acesso e Painel Administrativo.

👉 **[MOSTRAR NA TELA: Print 3A (Código) — HomePage.tsx]**  
E aqui vemos o código-fonte que executa essa tela em `HomePage.tsx`. Destaque para a aplicação do nosso componente oficial `BrandLogo` e a renderização dinâmica dos cartões com Tailwind CSS.

👉 **[MOSTRAR NA TELA: Print 3B — Totem de Autoatendimento (/totem)]**  
Aqui está o Totem de compras em escala Kiosk de autoatendimento, exibindo as quatro etapas do fluxo: Entrada, Compra, Pagamento e Saída, começando pela identificação do cliente.

👉 **[MOSTRAR NA TELA: Print 3B (Código) — steps.tsx (IdentifyStep)]**  
No código de `steps.tsx`, vemos a função `submit()` executando a validação matemática de CPF pelo algoritmo oficial da Receita Federal antes de enviar para a API, além da interface do leitor de autoatendimento.

👉 **[MOSTRAR NA TELA: Print 3C — Terminal de Acesso (/acesso)]**  
Aqui temos o terminal de acesso da porta, onde o cliente digita o CPF na entrada para acionar a liberação física da fechadura.

👉 **[MOSTRAR NA TELA: Print 3C (Código) — AccessPage.tsx]**  
E no código de `AccessPage.tsx`, vemos o tratamento do formulário, as mensagens de validação e o acionamento assíncrono dos métodos `checkAccess` e `enterStore`, que destravam a porta e abrem a visita do cliente no banco de dados."

---

### [5:45 - 6:15] Conclusão

"Com isso, concluo minha apresentação da P3.  
Pude demonstrar com clareza a demanda do agente externo, como o GridMart soluciona a operação de um micromercado autônomo e todas as minhas atividades individuais em documentação técnica, modelagem de arquitetura e desenvolvimento front-end, comprovadas pelo GitHub e pelo sistema em funcionamento.

Muito obrigado pela atenção, professor, e fico à disposição para qualquer dúvida!"
