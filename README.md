# 🧠 GaiaRadar AI

> Intelligent Commercial Intelligence Platform for Real Estate Professionals

![Version](https://img.shields.io/badge/version-0.1-blue)
![Status](https://img.shields.io/badge/status-development-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

# 📖 Sobre o Projeto

GaiaRadar AI é uma plataforma de Inteligência Artificial desenvolvida para transformar a forma como os consultores imobiliários encontram oportunidades de negócio.

O objetivo não é apenas gerir contactos.

O objetivo é descobrir oportunidades antes da concorrência, organizar informação, aprender com os resultados e apoiar diariamente a tomada de decisão.

A plataforma foi inicialmente concebida para a **Gaiaviva Mediação Imobiliária**, mas está preparada para evoluir para um produto SaaS destinado ao mercado imobiliário.

---

# 🎯 Objetivos

O GaiaRadar AI foi criado para responder diariamente às seguintes perguntas:

- Quem devo contactar hoje?
- Que oportunidades têm maior potencial?
- Onde devo investir o meu tempo?
- Qual o melhor follow-up para cada cliente?
- O que está a acontecer no mercado da minha zona?

---

# 🚀 Funcionalidades Planeadas

## Dashboard Inteligente

- Indicadores em tempo real
- Agenda diária
- Oportunidades prioritárias
- Follow-up automático
- Estatísticas comerciais

---

## CRM Inteligente

- Gestão de clientes
- Gestão de leads
- Histórico completo
- Notas
- Documentos
- Pipeline Comercial

---

## Motor de Inteligência Artificial

- Classificação de oportunidades
- Resumos automáticos
- Sugestões de ação
- Aprendizagem contínua
- Pesquisa inteligente

---

## Radar Comercial

O Radar analisa informação proveniente de fontes configuradas e do próprio CRM para ajudar a identificar oportunidades.

O sistema atribui uma prioridade com base em regras de negócio e modelos de IA.

---

## Agenda

- Tarefas
- Reuniões
- Chamadas
- Follow-up
- Notificações

---

## Relatórios

- Diário
- Semanal
- Mensal
- Anual

---

# 🏗 Arquitetura

```
                        Internet
                            │
                            ▼
                  Integrações Autorizadas
                            │
                            ▼
                      Backend (FastAPI)
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
   Motor IA             PostgreSQL        Automações
(OpenAI API)            + pgvector            n8n
         └──────────────────┼──────────────────┘
                            ▼
                   Frontend (Next.js)
                            │
                            ▼
                        Utilizador
```

---

# 🛠 Stack Tecnológica

## Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

## Backend

- Python
- FastAPI
- SQLAlchemy

## Base de Dados

- PostgreSQL
- pgvector

## IA

- OpenAI API

## Autenticação

- Supabase Auth

## Automatizações

- n8n

## Deploy

- Vercel
- Railway
- Supabase

---

# 📂 Estrutura do Projeto

```
GaiaRadar-AI

backend/

frontend/

database/

ai/

docker/

tests/

docs/

automation/

README.md

LICENSE
```

---

# 📚 Documentação

A documentação técnica encontra-se na pasta **docs/**.

Inclui:

- PROJECT.md
- ROADMAP.md
- DATABASE.md
- API.md
- AI_ENGINE.md
- BACKEND.md
- FRONTEND.md
- SECURITY.md
- DEPLOY.md

---

# 📈 Roadmap

## Sprint 1

- Estrutura do projeto
- README
- Base de Dados
- Docker
- Arquitetura

---

## Sprint 2

Backend

---

## Sprint 3

Frontend

---

## Sprint 4

Motor IA

---

## Sprint 5

Deploy

---

# 🔒 Segurança

O projeto segue princípios de desenvolvimento seguro:

- HTTPS
- JWT
- Encriptação de passwords
- Logs
- Auditoria
- Controlo de permissões

---

# 📄 Licença

MIT License

---

# 👩 Product Owner

Alexandra Pinto

Gaiaviva Mediação Imobiliária

---

# 👨‍💻 Arquitetura

Projeto desenvolvido com foco em escalabilidade, Inteligência Artificial e automação comercial.
