# 🎙️ Roteiro de Fala (P3) — GridMart

> **Aluno:** Lucas Tetsuya Hiratuca (`LucasHiratuca`)  
> **Grupo:** G3 | **Papel:** Documentação Técnica, Arquitetura e Front-End  
> **Tempo total de fala:** ~4 a 5 minutos (ritmo natural, direto ao ponto).  
> **Como usar:** Conforme for falando, troque a tela na indicação **`👉 [MOSTRAR: ...]`**.

---

### 1. Introdução: Demanda, Solução e Meu Papel (~1 min)

"Olá, professor! Sou o **Lucas Tetsuya Hiratuca**, do grupo G3, e venho apresentar minha entrega individual da P3 no projeto **GridMart**.

O projeto nasceu de uma dor real do nosso **agente externo** (o responsável pelo projeto): ele queria transformar uma loja convencional em um **mercado 100% autônomo** (estilo *honest market*). A meta era funcionar 24 horas por dia sem atendentes presenciais para cortar custos, mas mantendo a segurança contra furtos e calotes.

Para resolver isso, criamos o **GridMart**, que fecha todo o ciclo de compras:
1. **Entrada:** o cliente digita o CPF e a porta só destrava se ele estiver liberado no sistema;
2. **Compra:** no Totem, ele mesmo escaneia os produtos e vê o carrinho em tempo real;
3. **Pagamento:** gera na hora o QR Code Pix integrado ao Mercado Pago com baixa automática;
4. **Saída:** recebe um token temporizado de 25 segundos para abrir a porta ao sair;
5. **Gestão:** um painel completo para o lojista cadastrar produtos, ver vendas e checar acessos.

Dentro da equipe, minhas **principais atividades** foram:
- **Documentação e Arquitetura:** estruturei os contratos da nossa API na Cloudflare e modelei o banco de dados;
- **Front-End:** desenvolvi o Portal Inicial, o validador oficial de CPF do Totem e a tela de Acesso na porta;
- **Alinhamento com o Agente Externo:** conduzi a apresentação do projeto na nossa reunião de acompanhamento e escrevi a ata oficial."

---

### 2. Comprovação de Autoria no GitHub (~40 seg)

"Para comprovar minhas entregas com datas e autoria, mostro os históricos de commits no GitHub:

👉 **[MOSTRAR: Print 1A — Commits gridmart-api]**  
No repositório da API, filtrado pelo meu usuário **LucasHiratuca**, dá para ver minhas entregas principais em **25 de setembro** e **18 de outubro**, documentando toda a base do backend.

👉 **[MOSTRAR: Print 1B — Commits gridmart-front]**  
E no repositório do front-end, estão meus commits em **7 de novembro** (documentando as novas telas) e **14 de novembro** (com o relatório executivo da reunião)."

---

### 3. Evolução Semanal Documentada (~1 min 15 seg)

"Aqui mostro a evolução do projeto semana a semana:

👉 **[MOSTRAR: Print 2A — Commit acfb983]**  
Em setembro, estruturei a primeira versão da API na Cloudflare usando Hono e banco D1 com Drizzle ORM.

👉 **[MOSTRAR: Print 2B — Commit 7b5c228]**  
Na semana seguinte, detalhei os módulos essenciais: o de Acesso (com validação de CPF e fila de comandos da porta) e o de Vendas com Pix, além do código do ESP32 para a fechadura.

👉 **[MOSTRAR: Print 2C — Commit f9d10c4]**  
Em outubro, integrei Front, API e IoT. Refatorei o módulo de produtos eliminando código duplicado e desenhei o Diagrama do banco de dados.

👉 **[MOSTRAR: Print 2D — Commit e379cc8]**  
Em novembro, registrei as melhorias do front-end: cadastro de produtos em 4 etapas com gerador automático de nomes, grupos de preço e a nova identidade visual."

---

### 4. Reunião e Status Atual do Projeto (~50 seg)

"Seguindo a orientação da P3 sobre o andamento real do projeto:

👉 **[MOSTRAR: Print 2E — Commit cac6a65 (Relatório da Reunião)]**  
Neste commit registrei a ata da reunião com o agente externo.  
Deixamos claro que **todo o software já está 100% pronto e rodando na nuvem da Cloudflare**, com Pix no Mercado Pago e controle de estoque e visitas funcionando.

E, com total transparência, apontamos a única pendência para o ciclo físico completo: ligar o microcontrolador ESP32 na fechadura real da porta. O agente externo acompanhou tudo e aprovou as próximas etapas."

---

### 5. Sistema em Execução e Código-Fonte (~1 min)

"Para comprovar o funcionamento prático, mostro as telas que implementei junto com o código:

👉 **[MOSTRAR: Print 3A — Portal Inicial]**  
O portal do GridMart rodando no navegador, dando acesso ao Totem, à Porta e ao Admin.

👉 **[MOSTRAR: Print 3A (Código) — HomePage.tsx]**  
O código correspondente em React com Tailwind CSS e a logo oficial da loja.

👉 **[MOSTRAR: Print 3B — Totem Kiosk]**  
A tela do Totem no caixa, guiando o cliente desde o CPF até a saída.

👉 **[MOSTRAR: Print 3B (Código) — steps.tsx]**  
O código onde implementei a validação matemática oficial do CPF antes de liberar a compra.

👉 **[MOSTRAR: Print 3C — Terminal da Porta]**  
A tela que fica na entrada da loja física para o cliente se identificar.

👉 **[MOSTRAR: Print 3C (Código) — AccessPage.tsx]**  
E a chamada assíncrona que envia o CPF para a API destravar a porta e abrir a visita."

---

### 6. Conclusão (~20 seg)

"Assim, comprovei a demanda do agente externo, como o GridMart atende o comércio autônomo e todas as minhas atividades de documentação, arquitetura e front-end com histórico no GitHub e telas reais.

Muito obrigado, professor!"
