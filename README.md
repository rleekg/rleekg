# Arli Vuglizov

**Senior Backend PHP Developer · Bishkek, Kyrgyzstan · Remote**

I build PHP services for busy production systems. Over 15 years, I've worked on publishing, healthcare and travel platforms, led a core engineering team and managed a development department of up to 15 people.

At **Litnet (Kostyl Works)**, I work on book delivery, partner integrations and production reliability. I moved EPUB and MOBI generation out of mobile requests and into Kafka jobs so readers can check progress while large books are being prepared.

[Email](mailto:web.arli@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rleekg/) · [Telegram](https://t.me/rlee_kg)

## Code to explore

### [Laravel DDD — take-home assignment](https://github.com/rleekg/laravel_ddd)

I used this take-home assignment to demonstrate domain-driven design in Laravel 11 with a Vue 3 frontend. Start with the [balance aggregate](https://github.com/rleekg/laravel_ddd/blob/master/backend/app/Domain/Balance/Aggregates/UserBalance.php) and its [unit tests](https://github.com/rleekg/laravel_ddd/blob/master/backend/tests/Unit/UserBalanceTest.php) to see how failed withdrawals leave the balance unchanged.

GitHub Actions checks layer dependencies with Deptrac, runs PHPStan at level 9 and executes PHPUnit tests in parallel. It also checks code style with Pint and ESLint and builds the frontend with Vite.

[![CI](https://github.com/rleekg/laravel_ddd/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/rleekg/laravel_ddd/actions/workflows/ci.yml)
[Dependency rules](https://github.com/rleekg/laravel_ddd/blob/master/backend/deptrac.yaml) · [CI workflow](https://github.com/rleekg/laravel_ddd/blob/master/.github/workflows/ci.yml)

### Studio 15 open source

- [SailPlay PHP SDK](https://github.com/rleekg/sailplay-php) — a framework-independent loyalty API client. See the [tests](https://github.com/rleekg/sailplay-php/tree/main/tests) for request construction and serialization. [Upstream](https://github.com/15web/sailplay-php)
- [Symfony Starter Kit](https://github.com/rleekg/symfony-starter-kit) — a modular project template. My fork tracks an earlier Symfony 6.1 version. Compare its [dependency rules](https://github.com/rleekg/symfony-starter-kit/blob/main/backend/deptrac.yaml) with the [upstream project](https://github.com/15web/symfony-starter-kit).

## Selected production work

These are commercial projects with private source code.

- **Litnet** — restored a mobile API during an incident at roughly 20,000 requests per minute and documented the incident for the team.
- **Jrnys / Kinsyn** — led the core team at Your Next Agency. Integrated Claude through Amazon Bedrock to draft replies for clinicians. Used SQS, Symfony Messenger and Redis locks to coordinate pharmacy updates.
- **GetExperience** — built the Laravel booking API, implemented multilingual search with OpenSearch and integrated Stripe payments and refunds.
- **PravoTeh** — monitored document generation and delivery with VictoriaMetrics and Grafana so the team could distinguish queue backlogs from downstream delivery failures.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend | PHP 8, Yii2, Laravel, Symfony |
| Messaging and data | Kafka, RabbitMQ, SQS, MySQL, PostgreSQL, Redis, OpenSearch |
| Infrastructure | AWS, Docker, Kubernetes, GitLab CI, Grafana |
| Quality | PHPUnit, PHPStan, Deptrac, GitHub Actions |
