# EcoMerk2

[**English**](README.md) | [Español](README.es.md)

> Compare supermarket prices and get AI-powered shopping advice.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

## Overview

EcoMerk2 is a multiplatform Flutter application that helps households compare prices across Colombian supermarkets, track price changes and receive personalized savings advice. The experience is backed by a Spring Boot and PostgreSQL platform and an AI assistant named **EcoIA**.

This repository contains the mobile client. The user and authentication backend lives in [`ecomerk2-users-service`](https://github.com/jose-alejandro-loaiza-lopez/ecomerk2-users-service).

## Features

- Simultaneous price comparison across Éxito, Olímpica and Surtifamiliar.
- EcoIA assistant for recipes, savings tips and product comparisons.
- Price alerts when a product drops by at least 5%.
- Price history with trends and percentage changes.
- Favorites and shopping list synchronized with the backend.
- End-to-end encryption with RSA-2048 and AES-128-CBC.

## Tech Stack

- Flutter and Dart
- Spring Boot
- PostgreSQL
- OpenRouter
- RSA/AES encryption
- Docker

## Getting Started

### Requirements

- Flutter 3.x
- Dart 3.x
- A running EcoMerk2 backend (see the users service repository)

### Installation and run

```bash
flutter pub get
flutter run
```

### Tests

```bash
flutter test
```

### Backend

The API and database are documented in [`ecomerk2-users-service`](https://github.com/jose-alejandro-loaiza-lopez/ecomerk2-users-service). Configure the API base URL and environment variables before running the app.

## Authors

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

**Daniela Gutiérrez Gallego**

- GitHub: [@danielagutierrez-g](https://github.com/danielagutierrez-g)

**Ángel Julián Cuero Jiménez**

- GitHub: [@Angel-Cuero](https://github.com/Angel-Cuero)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
