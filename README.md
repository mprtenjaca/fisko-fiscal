<h1 align="center">Fisko: backend</h1>

<p align="center">
  <b>REST API for an invoicing app for Croatian small businesses.</b><br>
  Invoices, offers, customers and services, with accounts and JWT sign-in.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring%20Boot-2.6-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot 2.6">
  <img src="https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/year-2022-lightgrey" alt="2022">
</p>

---

## About

Fisko is a web app in which a small business keeps its customers and services and writes offers and
invoices. This repository is the server. The interface is in
[fisko-frontend](https://github.com/mprtenjaca/fisko-frontend).

```mermaid
flowchart LR
  FE[React app<br>fisko-frontend] -- JSON + JWT --> API[Spring Boot API]
  API --> DB[(MySQL)]
  API --> MAIL[Confirmation e-mail]
```

## Features

- **Accounts:** registration with an e-mail confirmation link, sign-in, access and refresh tokens.
- **Outgoing invoices** with the types used in Croatia (R, R1, R2, advance), payment methods, units of
  measure and line items.
- **Incoming invoices, offers, customers, services** and the company's own details, including the OIB.
- **Passwords** stored with BCrypt; every `/api` address needs a valid token.

## API

| Path | What it covers |
|---|---|
| `/auth` | `login`, `registration`, `confirm`, `token/refresh` |
| `/api/company` | company details |
| `/api/customer` | customers |
| `/api/service`, `/api/service-details` | services and invoice line items |
| `/api/output-invoice` | outgoing invoices |
| `/api/input-invoice` | incoming invoices |
| `/api/offer` | offers |
| `/api/user` | user profile |

Most of them offer the usual list, read, create, update and delete.

## Tech stack

Java 17, Spring Boot 2.6 (Web, Data JPA, Security, Mail), Hibernate, MySQL, java-jwt, Lombok, Maven.

## Getting started

You need Java 17 and a MySQL database.

1. In `src/main/resources/application.properties`, set your own database and mail account:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/fisco
   spring.datasource.username=your-user
   spring.datasource.password=your-password
   spring.mail.username=your-address
   spring.mail.password=your-app-password
   ```

2. Start it:

   ```bash
   ./mvnw spring-boot:run
   ```

The tables are created on the first start, and the API listens on `http://localhost:8080`.

## Project structure

```
controller/     REST endpoints
service/        business logic
repository/     database access
model/, dto/    entities and what the API returns
registration/   sign-up, confirmation tokens
security/       JWT filters and configuration
email/          confirmation e-mail
```

The folder `src/fisco-fiscal frontend` holds an earlier copy of the interface; the current one is in its
own repository.

## Status

A finished learning project from 2022, no longer developed. It does not send invoices to the Croatian Tax
Administration.
