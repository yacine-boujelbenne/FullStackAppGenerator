# StockPro

Full-stack Java/Spring Boot + Next.js application for stock and inventory management.

## Overview

StockPro is a complete generative platform that produces a full-stack application from a JSON application model. It consists of:

- **Backend**: Spring Boot 3.5.x with Java 17, generating JPA entities, DTOs, repositories, services, mappers, and REST controllers with method-level security
- **Frontend**: Next.js 14 (App Router) with TypeScript, generating CRUD interfaces, authentication, and dashboard layouts

The project is inspired by the original [stockpro](https://github.com/Mahmoud5777/stockpro) and targets the `stockpro-yacine` security/stock-management domain.

## Features

- Code generation from JSON entity schemas
- Full CRUD generation for backend (Spring Boot) and frontend (Next.js)
- JWT authentication with refresh token flow
- Role-based access control with method-level security
- Configurable security levels (low/medium/high)
- Template packs for frontend customization
- Entity relations (many-to-one, one-to-many)

## Quick Start

```bash
# Install dependencies
npm install

# Run the interactive wizard
npm run wizard

# Generate a full-stack application
npm run generate -- output-dir schemas output
```