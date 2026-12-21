# Financial Manager

Aplicação de gestão financeira pessoal e compartilhada: carteiras, transações, cartões de crédito com faturas, metas de economia, recorrências e relatórios. Projeto de portfólio, feito para praticar uma API Node.js bem estruturada em módulos, com um frontend React consumindo essa API.

## Stack

| | |
|---|---|
| API | Node.js, TypeScript, Fastify 5, Prisma 7, PostgreSQL, Redis, JWT, Zod, tsyringe |
| UI | React 19, Vite, TypeScript, Tailwind CSS, React Router 7, Recharts |
| Testes | Vitest |
| CI | GitHub Actions (build, lint e testes em PR e push) |

## Funcionalidades

- Autenticação com JWT e refresh token, com limite de requisições e cabeçalhos de segurança.
- Carteiras, categorias e transações, com centros de custo e perfis (pessoal e organização).
- Cartões de crédito com faturas e vínculo de transações à fatura.
- Metas de economia, recorrências e notificações.
- Controle de pessoas (quem deve e quem recebe) com status de pagamento.
- Relatórios com exportação em Excel e PDF.
- Documentação interativa da API via Swagger.

## Estrutura

```
financial-manager-api/   API em módulos por domínio (controller, service, repository, dto)
financial-manager-ui/    Interface web em React
```

Módulos da API: `auth`, `wallets`, `transactions`, `categories`, `cost-centers`, `credit-cards`, `savings-goals`, `recurrences`, `people`, `organizations`, `profile`, `notifications` e `reports`.

## Decisões de arquitetura

- Organização por módulo de domínio, cada um com suas camadas e contratos de repositório.
- Injeção de dependências com tsyringe, para trocar implementações nos testes.
- Validação de entrada com Zod e respostas padronizadas em uma classe base.
- Cache em Redis para leituras frequentes.
- Migrations versionadas com Prisma.

## Como rodar

Cada pasta tem seu próprio `docker-compose.yml` e `.env.example`. Copie o exemplo para `.env`, ajuste os valores e suba:

```bash
cd financial-manager-api && cp .env.example .env && docker compose up
cd financial-manager-ui  && cp .env.example .env && npm install && npm run dev
```

Testes da API:

```bash
cd financial-manager-api && npm test
```
