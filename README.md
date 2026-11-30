<h1 align="center">DemoCredit</h1>

<p align="center"><b>Wallet and lending API for a mobile micro-lending app. Borrowers fund, transfer and withdraw money, request loans against offers, and repay. Every new user is screened against the Lendsqr Adjutor Karma blacklist.</b></p>

<p align="center">
  <img src="./diagrams/bounded-context.jpg" alt="DemoCredit bounded contexts" width="820"/>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white">
  <img alt="Knex" src="https://img.shields.io/badge/Knex.js-D26B38">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
  <img alt="Jest" src="https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white">
</p>

<p align="center">
  📘 <a href="https://documenter.getpostman.com/view/24186009/2sAXxWZoxP"><b>API documentation (Postman)</b></a>
  &nbsp;·&nbsp; Hosted API: currently offline (the Railway deployment was retired)
</p>

## The problem

Lending products need a reliable money ledger underneath them: wallets that can't go negative, transfers that stay consistent, and loan disbursement and repayment flows that are auditable. They also have to keep known bad actors out at onboarding. DemoCredit implements that core as a cleanly layered TypeScript service.

## Features

- **Onboarding with a risk check**: registration calls the **Lendsqr Adjutor Karma** API, and blacklisted emails are rejected
- **Event-driven wallet creation**: a `UserCreated` domain event automatically provisions the user's wallet
- **Wallet operations**: deposit, withdraw, peer-to-peer transfer and transaction history
- **Loans**: admins publish loan offers, borrowers request against an offer, and admins approve or reject. Loan transactions and repayments update balances through domain events
- **Auth**: JWT access tokens with sessions held in Redis, plus route-level `ensureAuthenticated` middleware

## API at a glance

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/register` · `POST /auth/login` |
| Wallet | `GET /wallet` · `POST /wallet/deposit` · `POST /wallet/withdraw` · `POST /wallet/transfer` · `GET /transactions` |
| Loans | `GET/POST /loans/offers` · `GET /loans/offers/:offerId` · `POST /loans/request` · `GET /loans` · `GET /loans/:loanId` · `POST /loans/:loanId/approve` · `POST /loans/:loanId/reject` · `GET /loans/:loanId/transactions` |

Full request and response examples are in the [Postman documentation](https://documenter.getpostman.com/view/24186009/2sAXxWZoxP).

<p align="center">
  <img src="./docs/screenshots/api-docs.png" alt="DemoCredit API documentation in Postman" width="820"/>
</p>

## Registration flow

```mermaid
sequenceDiagram
  participant C as Client
  participant API as DemoCredit API
  participant K as Adjutor Karma
  participant DB as MySQL
  participant EV as Domain events
  C->>API: POST /auth/register
  API->>K: Is this email blacklisted?
  alt blacklisted
    K-->>API: match found
    API-->>C: error: onboarding refused
  else clean
    K-->>API: no match
    API->>DB: insert user
    API->>EV: dispatch UserCreated
    EV->>DB: create wallet (balance 0)
    API-->>C: 201 created
  end
```

## Architecture

DemoCredit uses **Clean Architecture** and **Domain-Driven Design**. Domain logic has no dependency on Express, Knex or Redis; infrastructure is plugged in through repository interfaces and a composition root.

![Clean Architecture](https://user-images.githubusercontent.com/6892666/66703014-dc540e80-ecdb-11e9-81ac-9cc24e28f8c3.png)

**User subdomain** covers authentication and wallets.
- Domain: `User` aggregate root, `UserEmail` value object, `UserCreated` event
- Application: register, login and wallet use cases
- Adapters: `IUserRepo`, implemented by `KnexUserRepo`

**Loan subdomain** covers offers and loans.
- Domain: `Loan`, `LoanOffer`
- Application: create, request, approve and reject loan use cases
- Adapters: `ILoanRepo`, implemented by `KnexLoanRepo`

```
src/
├── modules/
│   ├── user/   # domain, useCases, repos, mappers, dtos, subscriptions, infra/http
│   └── loan/   # domain, useCases, repos, mappers, dtos, subscriptions, infra/http
└── shared/     # core (Result, Guard), domain events, composition root, http, persistence
db/migrations/  # Knex migrations
tests/          # end-to-end (acceptance) tests
```

### Data model

Five tables: `users`, `wallets`, `loan_offers`, `loans` and `transactions`. Each user has exactly one wallet. Transactions link to a user and optionally to a loan. Loan requests are made against offers that only admins can post.

![ER Diagram](./diagrams/erdiagram.png)

## Running locally

Prerequisites: Node.js 18+ and Docker (or hosted MySQL and Redis).

```bash
git clone https://github.com/prosper20/democredit-backend.git
cd democredit-backend
npm install
```

Create a `.env` file:

```env
NODE_ENV=development
PORT=3000
APP_SECRET=change-me

DB_HOST=127.0.0.1
DB_USER=democredit
DB_PASS=democredit
DB_NAME=democredit

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_URL=redis://127.0.0.1:6379
REDIS_PASS=

KARMA_URL=https://adjutor.lendsqr.com/v2/verification/karma
KARMA_API_KEY=your-adjutor-api-key
```

```bash
docker-compose up -d   # MySQL + Redis
npm run dev            # runs migrations, then starts http://localhost:3000
```

## Tests

```bash
npm run test:unit    # domain and unit tests
npm run test:infra   # Redis and infrastructure tests
npm run test:e2e     # end-to-end auth flow against a running stack
```

## Author

**Bobson Prosper Paebi** · [GitHub](https://github.com/prosper20) · [LinkedIn](https://www.linkedin.com/in/bobson-prosper-paebi)
