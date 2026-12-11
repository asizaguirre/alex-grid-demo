# AlEx Grid — Demonstração gratuita

**Todos os seus deliveries gerenciados em um só lugar.**

O AlEx Grid é a plataforma multi-delivery com IA para comércios que vendem por iFood, Uber Eats, Rappi, 99Food, Keeta e entrega própria:

- **Hub de plataformas** — uma única conta por parceiro servindo múltiplas filiais
- **Cardápio unificado** — cadastro interno com publicação direta nos parceiros via API oficial
- **Produção & Estoque** — ficha técnica, consumo de insumos por venda/produção, custo e margem
- **Kanban de pedidos em tempo real** — WebSocket, atualização a cada 15 s
- **IA nativa** — LLM local (Ollama) + RAG vetorial, agentes editáveis por papel, otimização de preços e estudo de mercado
- **Menu público gamificado** — página compartilhável com atendimento por voz e texto
- **Assistente AIia** — configuração guiada, ajuda em todas as telas e respostas sobre os dados do comércio conectado
- **Todos os canais** — Web/PWA, Android, Desktop e CLI

> O objetivo do AlEx Grid é unificar todas as formas de entrega do comércio em um único lugar.
> As assinaturas e contratos com cada plataforma de delivery são de responsabilidade do contratante,
> que mantém suas contas de parceiro e conecta as credenciais na plataforma.

## ▶️ Experimente a demonstração

**https://asizaguirre.github.io/alex-grid-demo/**

A demonstração roda com dados fictícios, sem cadastro. Explore a interface completa.

## 💎 Planos e contratação

Monte sua cotação com custo mensal na página de planos:
**https://asizaguirre.github.io/alex-grid-demo/#/planos**

Escolha o plano e as opções e envie a solicitação pelo WhatsApp ou por e-mail.
Após a confirmação do pagamento, publicamos a plataforma com a identidade visual do seu comércio.

## 🔑 Solicitar acesso à plataforma

O acesso à plataforma é liberado pelo administrador após aprovação. Para solicitar, envie um e-mail para **asizaguirre@gmail.com** com:

- Nome do comércio e cidade
- Plataformas de entrega que você já utiliza
- Número de filiais
- Nome e telefone do responsável

## Arquitetura flexível de publicação

O mesmo sistema é publicado de várias formas, sem mudar o código — cada camada
(painel, servidor, banco e IA) é independente e se conecta por configuração:

- **Demonstração** (esta página): site estático gratuito, dados fictícios.
- **Produção leve** (já em operação): painel em CDN global
  (https://alex-grid.pages.dev), servidor e banco gerenciados, IA por API.
- **Produção dedicada**: servidor exclusivo com IA local e automações,
  publicado com a identidade visual do comércio.

Começa leve e migra para dedicado quando o volume pedir — mesmas telas,
mesmos dados, só muda a infraestrutura.

## Autor

**Alam Saldivar Izaguirre** — Tech Lead Java / Arquiteto de Software
[LinkedIn](https://www.linkedin.com/in/alam-saldivar-izaguirre-25943823/) · [GitHub](https://github.com/asizaguirre)
