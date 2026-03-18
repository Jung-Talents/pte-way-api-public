# PTE Way API - Project Overview

## Description

PTE Way API is the backend system powering the PTE Way platform — an online learning and exam preparation service for the PTE (Pearson Test of English) Academic examination. The platform provides students with practice tests, mock exams, sectional assessments, learning resources, and a token-based access system, delivered to a distinct audience from other PTE preparation brands.

> **PTE Way Note:** PTE Way is a separate brand targeting a different audience segment. Requirements should be reviewed and adjusted to reflect the specific audience, pricing model, and feature priorities for PTE Way.

---

## Tech Stack

| Concern | Technology |
|---|---|
| Framework | ASP.NET Core 8 Web API (C# 12) |
| Architecture | Clean Architecture (4-project solution) |
| ORM | Entity Framework Core 8 (Pomelo MySQL provider) |
| Database | MySQL 8 |
| Authentication | `Microsoft.AspNetCore.Authentication.JwtBearer` |
| Google OAuth | `Google.Apis.Auth` (`GoogleJsonWebSignature`) |
| Password Hashing | `BCrypt.Net-Next` |
| Validation | `FluentValidation` 11 |
| CQRS | `MediatR` 12 |
| Object Mapping | `AutoMapper` |
| Real-Time Chat | `SignalR` (`Microsoft.AspNetCore.SignalR`) |
| File Upload | `IFormFile` (built-in) |
| AWS S3 | `AWSSDK.S3` |
| Email | `MailKit` |
| Stripe Payments | `Stripe.net` |
| PayPal Payments | `IHttpClientFactory` (named HTTP client) |
| API Documentation | `Swashbuckle.AspNetCore` (Swagger/OpenAPI) |
| Logging | `Serilog` |
| Security Headers | `NWebsec.AspNetCore.Middleware` |
| Rate Limiting | `AspNetCoreRateLimit` |
| Configuration | `appsettings.{Environment}.json` + environment variables |
| Background Jobs | `BackgroundService` (hosted service) |
| Migrations | `dotnet ef migrations` (EF Core) |

---

## High-Level Architecture

```
Client Apps (Web / Mobile)
        |
        v
   [PTE Way API — ASP.NET Core 8]
   │
   ├── PteWay.API (Presentation Layer)
   │   ├── Controllers (HTTP route handling)
   │   ├── SignalR Hubs (real-time chat)
   │   ├── Middleware (exception handling, response envelope)
   │   └── Program.cs (DI, pipeline configuration)
   │
   ├── PteWay.Application (Use Case Layer)
   │   ├── MediatR Command/Query Handlers
   │   ├── DTOs & Request/Response models
   │   ├── FluentValidation validators
   │   └── Service interfaces (IStorageService, IEmailService, etc.)
   │
   ├── PteWay.Infrastructure (Infrastructure Layer)
   │   ├── EF Core DbContext + Migrations
   │   ├── Repository implementations
   │   ├── S3StorageService (AWSSDK.S3)
   │   ├── EmailService (MailKit)
   │   ├── StripePaymentService (Stripe.net)
   │   └── PayPalPaymentService (IHttpClientFactory)
   │
   └── PteWay.Domain (Domain Layer)
       ├── Entities (C# classes)
       └── Enums
        |
        v
   [MySQL 8 Database]
        |
   [External Services]
   ├── AWS S3 — File storage (profile images, chat media, documents)
   ├── Payment Gateway — Stripe (credit/debit card)
   ├── Payment Gateway — PayPal
   ├── Social Login — Google OAuth (Google.Apis.Auth)
   ├── Writing Assessment API (grammar/language checking)
   └── Email Service — SMTP via MailKit (transactional emails)
```

---

## Module Map

| Module                    | Purpose                                              |
| ------------------------- | ---------------------------------------------------- |
| Auth                      | JWT guard and token validation                       |
| Login                     | Email/password and social (Google) login             |
| Register                  | Account creation and email activation                |
| Logout                    | Session cleanup                                      |
| User                      | Profile management, tokens, dashboard                |
| Practice                  | Speaking, Writing, Reading, Listening practice       |
| Mock Test                 | Full mock exam simulation and scoring                |
| Sectional Test            | Section-specific tests and history                   |
| Test History              | Past test results and detailed reports               |
| Performance               | Progress tracking and performance analytics          |
| Cart                      | Shopping cart management                             |
| Shop                      | Token packages, deals, and pricing                   |
| Purchase                  | Purchased bundles and test access                    |
| PayPal                    | PayPal payment integration                           |
| Stripe                    | Stripe payment integration                           |
| Chat                      | Public group chat and direct messaging               |
| Media                     | YouTube video and learning content management        |
| File Storage              | File upload service (profile images, media)          |
| Institutional/B2B         | Institute management, partner program, affiliates    |

---

## Environments

| Environment | Purpose                                  | Config File |
| ----------- | ---------------------------------------- | ----------- |
| Production  | Live traffic — PTE Way production domain | `appsettings.Production.json` |
| Staging     | QA and UAT testing                       | `appsettings.Staging.json` |
| Development | Local development                        | `appsettings.Development.json` |

**Secrets management:**
- Development: `dotnet user-secrets` (never committed to git)
- Staging / Production: Environment variables (or AWS Secrets Manager)
- Secrets include: `Jwt:Secret`, `AWS:AccessKeyId`, `AWS:SecretAccessKey`, `Stripe:SecretKey`, `PayPal:ClientSecret`, `Google:ClientSecret`

---

## API Response Format

All API endpoints return a standardised response envelope:

```json
{
  "success": true,
  "message": "Operation completed",
  "data": {}
}
```

Error responses follow the same structure with `"success": false` and a descriptive `"message"`.

---

## Security Requirements

| Requirement        | Detail                                                              |
| ------------------ | ------------------------------------------------------------------- |
| Authentication     | JWT Bearer token required on all protected endpoints               |
| CORS               | Whitelist only PTE Way production and staging domains              |
| Rate Limiting      | Throttle requests per IP to protect against abuse                  |
| Input Validation   | All request bodies validated via DTOs with whitelist enforcement   |
| Security Headers   | HTTP security headers (CSP, X-Frame-Options, HSTS)                |
| Password Storage   | Passwords hashed with `BCrypt.Net-Next` before storage             |
| Transport Security | HTTPS enforced in all non-local environments                       |

---

## Key Business Concepts

| Concept          | Description                                                                 |
| ---------------- | --------------------------------------------------------------------------- |
| **Tokens**       | Credits used to access practice and mock tests. Earned daily or purchased. |
| **VIP Tokens**   | Time-based unlimited access tokens valid for a defined duration.            |
| **Mock Tests**   | Full-length PTE exam simulations covering all four sections.                |
| **Sectional Tests** | Focused tests for a single PTE section (Speaking, Writing, Reading, Listening). |
| **Practice Tests** | Skill-building exercises per question type, consumed individually.        |
| **Bundles / Deals** | Combo packages combining tokens and test access at discounted rates.     |
| **Institutes**   | Coaching centres or schools that manage groups of student users.            |
| **Affiliates**   | Users who earn commissions by referring new students to the platform.       |

---

## Feature Modules Summary

| Doc | Module |
|-----|--------|
| [01-authentication-user-management.md](01-authentication-user-management.md) | Auth, Login, Register, Logout, User |
| [02-pte-practice-testing.md](02-pte-practice-testing.md) | Practice, Mock Test, Sectional Test |
| [03-ecommerce-payments.md](03-ecommerce-payments.md) | Cart, Shop, Stripe, PayPal, Purchase |
| [04-chat-communication.md](04-chat-communication.md) | Chat, Broadcasts (SignalR + REST) |
| [05-test-history-performance.md](05-test-history-performance.md) | Test History, Performance Analytics |
| [06-institutional-partner-management.md](06-institutional-partner-management.md) | Institutes, Partners, Affiliates |
| [07-media-content-management.md](07-media-content-management.md) | Media, File Storage, Blog, CMS |
| [08-dotnet-architecture.md](08-dotnet-architecture.md) | Full .NET architecture reference |
