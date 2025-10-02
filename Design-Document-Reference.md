# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)

  - [2.1 System Architecture](#21-system-architecture)

    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
    - [2.1.2 MVC Diagram](#212-mvc-diagram)

  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-db-model)
    - [2.2.2 Backend Class Diagram](#222-db-model)
    - [2.2.3 DB Model](#223-db-model)

# 1. Document Revision History

# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture

![High-Level Architecture](high_level_system_arch.svg)

Our project follows a client-server architecture with an Android client, Django REST backend, and external services. The Android client is built using Kotlin with **Google AR Core** for AR interactions and **Retrofit** for HTTP communication. The backend uses Django REST Framework with Python, handling fortune calculation, Saju analysis, and AI-powered content generation via OpenAI API. PostgreSQL (AWS RDS) serves as the main database, AWS S3 for image storage, and Redis for session management. Authentication is managed through Google OAuth2 with JWT tokens.

---

### 2.1.2 MVC Diagram

---

## 2.2. Class Diagrams and Data Models

### 2.2.1 Android Class Diagram

### 2.2.2 Backend Class Diagram

### 2.2.3 DB Model
