# KPayment - Architecture Case Study

> Public case study of work completed during an 8-week internship at Kobenzo Wallet (April-June 2026). No proprietary application source code is published in this repository.

## Context

K-Payment was an existing mobile cryptocurrency application with a React Native frontend and a Ruby on Rails backend. My internship work focused on adding an independent market-analysis service, restoring a usable local development environment, migrating/stabilising infrastructure and helping prepare the application for Android distribution.

This repository documents the architecture and the work at a high level. It is intentionally not an operational runbook and does not expose credentials, private configuration, production URLs or proprietary code.

## Main Contributions

### 1. FastAPI market-analysis service

I developed and integrated a Python/FastAPI service used by the Rails backend to produce market-analysis signals.

The service combined:

- public market data from Binance;
- technical indicators including RSI, MACD and Bollinger Bands;
- RSS-based cryptocurrency news analysis;
- a combined signal and confidence score;
- JSON responses consumed by the main backend.

A key architectural constraint was to keep the service independent from the application database. Rails remained responsible for authentication, business logic and persistence.

### 2. Service integration

The production request flow was:

```text
React Native mobile app
        |
        v
Ruby on Rails API
  - authentication
  - business logic
  - persistence
        |
        v
FastAPI analysis service
  - market data
  - indicators
  - RSS analysis
        |
        v
Ruby on Rails API
  - formats response
  - stores application data when required
        |
        v
React Native mobile app
```

FastAPI did **not** connect directly to PostgreSQL.

### 3. Infrastructure migration and stabilisation

I contributed to moving the application stack away from an unusable legacy AWS setup and restoring a deployable environment on Render.

The final internship environment included:

- Rails backend deployed on Render;
- FastAPI service deployed separately;
- PostgreSQL database migrated to Render;
- environment configuration restored;
- reproducible local backend setup using Docker;
- database import/migrations validated;
- application/backend integration tested.

### 4. Application and Android work

Beyond the backend service, the internship involved work across the existing React Native application and deployment chain, including:

- integration of the market-analysis feature in the mobile application;
- debugging dependency/build issues in the legacy React Native project;
- authentication and frontend/backend integration troubleshooting;
- analysis-history integration;
- third-party integration work;
- multilingual application work;
- Android build and Play Console preparation.

## Technology Stack

```text
Mobile            React Native
Backend           Ruby on Rails
Analysis service  Python · FastAPI
Database          PostgreSQL
Data              Binance public API · pandas-ta · RSS feeds
Infra             Render · Docker · Git/GitHub
Auth              JWT-based application authentication
```

## What I Learned

This internship gave me practical experience working inside an existing application rather than starting from a blank project. The main challenges were understanding legacy architecture, integrating a new service without bypassing the main backend, restoring broken development/deployment paths, debugging across several technologies and validating changes in a real application environment.

## Scope and Confidentiality

This case study intentionally excludes:

- proprietary source code;
- credentials and API secrets;
- private database contents;
- internal production URLs;
- customer/user data;
- detailed operational access procedures.

The goal is to demonstrate the technical scope of the internship without reproducing Kobenzo's private application repository.

---

**Internship:** Kobenzo Wallet, April-June 2026  
**Role:** Software development intern, backend/API/deployment focus
