# Pedro Van-Lume Viana

**Engenheiro de IA & Front-end** · Recife, Brasil (UTC−3) · Aberto a vagas remotas e projetos freelance

Construo produtos com IA de ponta a ponta: pipelines de RAG e sistemas multiagentes no back-end, e as interfaces em React/Next.js que as pessoas realmente usam. 5 anos colocando software em produção, de plataformas de petróleo a SaaS de saúde.

[Portfólio](vanlumedev.com) · [LinkedIn](https://linkedin.com/in/pedro-vanlume-0230551b9) · pedro.vvviana@gmail.com

`IA Generativa` `LLM` `RAG` `Agentes de IA` `Multiagentes` `LangChain` `LangGraph` `OpenAI` `MCP` `React` `Next.js` `TypeScript` `Angular` `Python` `FastAPI` `Node.js` `NestJS` `PostgreSQL` `pgvector` `Docker`

---

## O que eu construí

**Engenharia de IA**
- **Plataforma multiagente com RAG para petições trabalhistas**: orquestração com LangGraph, FastAPI + Pydantic, PostgreSQL + pgvector e front-end em Angular com contratos tipados compartilhados com o back-end. Migrei de funções serverless em Flask para um monólito modular em FastAPI ao perceber que a comunicação entre os agentes era coesa, não distribuída. Acelerei o processamento de documentos de 300 páginas (antes mais de 30 min) com chunking e embeddings em lote. *(projeto de cliente, sob NDA)*
- **Closer**: plataforma multiempresa de pré-atendimento no WhatsApp em que agentes de IA qualificam leads uma pergunta por vez e repassam para humanos com resumo. Responde só com a base de conhecimento aprovada, não recebe preços e passa para humano se falhar. Mede latência, tokens e custo por conversa. *Agentes em Python/FastAPI, NestJS, Vue 3, PostgreSQL, Gemini.*
- **LeveProMédico**: SaaS de saúde mental em que uma assistente de IA faz check-ins com pacientes entre as consultas e entrega ao médico resumos estruturados, métricas e alertas de crise em tempo real. *React 18, TypeScript, Redux Toolkit, Firebase, Stripe.*
- **Lume**: assistente de voz que roda no computador, com palavra de ativação, transcrição com Whisper na GPU e voz com Piper, sem chave de API; a resposta do LLM chega em streaming e é quebrada em frases para a fala começar rápido. *Electron, React, Python.*
- **Gerador de anúncios com IA e servidor MCP** que expõe o catálogo de produtos para agentes de IA, migrado de Express + SQLite para Next.js 16 serverless + Supabase. *OpenAI, Prisma, Zod.*
- **Time de agentes de desenvolvimento**: um orquestrador que delega para agentes especialistas (arquitetura, front-end, back-end, banco, QA, segurança, performance), empacotado como plugins e usado para construir uma plataforma completa de ponta a ponta.

**Engenharia front-end**
- **Engeman** (óleo e gás, 2025–2026): responsável pelo front-end de um sistema usado em 6 refinarias e 30 plataformas de petróleo. Mais de 5.000 usuários, pico de 500 sessões simultâneas, mais de 15 dos 22 módulos construídos do zero, 100% dos PRs de interface revisados.
- **O-Pitblast** (Portugal, 2022–2023): interface de um simulador 3D de mineração em time internacional, 100% em inglês. 70% de uma reescrita do zero entregue em 6 meses.
- Micro frontends (Module Federation, Native Federation), design systems versionados em monorepo, Jest + React Testing Library, PageSpeed 90+.
- Apps em produção com Next.js + Supabase: PWA de controle de qualidade com assinatura no touch e PDF gerado no servidor, sistema de gestão de obras com banco ajustado por teste de carga e comparador de consórcios alimentado por coletor em Playwright.

---

## Projetos públicos

A maior parte do trabalho com clientes está sob NDA. Estes são projetos próprios, abertos para mostrar arquitetura e prática.

| Projeto | O que é |
|---|---|
| [**FinanceAI**](https://github.com/PedroVViana/Agent-IA-RAG-finance) | Plataforma multiagente de análise financeira: FastAPI + LangGraph, RAG com ChromaDB, arquitetura em camadas, trilha de auditoria por execução, 104 testes. |
| [**FinApp**](https://github.com/PedroVViana/FinApp) | App de finanças pessoais em React + TypeScript com regras de segurança no Firebase Auth/Firestore, assistente financeiro com OpenAI e fila de sincronização offline. [Ver online](https://fin-app-two.vercel.app) |
| [**lib-devlume-pixel**](https://github.com/PedroVViana/lib-devlume-pixel) | Design system próprio em monorepo: biblioteca de componentes React + app de showcase. |
| [**Skills-Devlume**](https://github.com/PedroVViana/Skills-Devlume) | Meu processo de desenvolvimento de produto codificado em skills de agentes de IA: discovery, briefing com cliente e levantamento de requisitos, com handoff estruturado entre as etapas. |
| [**BarberFlow**](https://github.com/PedroVViana/barberflow-calendar) | Agendamento para barbearias: dashboards por perfil, disponibilidade semanal e bloqueios. [Ver online](https://barberflow-calendar.vercel.app) |

---

## Stack

**IA** · Python, FastAPI, Pydantic, LangChain, LangGraph, OpenAI API, Gemini, RAG, embeddings, pgvector, ChromaDB, MCP, engenharia de prompt
**Front-end** · React, Next.js, TypeScript, Angular, Vue 3, RxJS, Redux, Tailwind CSS, shadcn/ui, Vite
**Back-end e dados** · Node.js, NestJS, Java/Spring Boot, PostgreSQL, MongoDB, Supabase, Firebase, Prisma
**Arquitetura** · Micro frontends, design systems, monólito modular, Clean Architecture, MVVM
**Testes** · Jest, React Testing Library, Vitest, pytest
**DevOps** · Docker, GitHub Actions, Azure DevOps, Vercel

Estudando: fine-tuning de LLMs (LoRA/PEFT) e avaliação de respostas de LLM.

**Formação** · Bacharelado em Ciência da Computação, Wyden UniFBV (2019–2023) · Inglês B2
