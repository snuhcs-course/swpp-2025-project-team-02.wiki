# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)

  - [2.1 System Architecture](#21-system-architecture)

    - [2.1.1 High-Level Architecture](#211-high-level-architecture)

  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-db-model)
    - [2.2.2 Backend Class Diagram](#222-db-model)
    - [2.2.3 DB Model](#223-db-model)

- [3. Testing Plan](#3-testing-plan)
  - [3.1 Unit Testing & Integration Testing](#31-unit-testing--integration-testing)
  - [3.2 Acceptance Testing](#32-acceptance-testing)

# 1. Document Revision History

| Version | Date       | Description              |
| ------- | ---------- | ------------------------ |
| Rev 1.0 | 2025-09-25 | Initial version          |
| Rev 1.1 | 2025-10-03 | Draft                    |
| Rev 1.2 | 2025-10-05 | Added Testing Plan       |
| Rev 2.0 | 2025-10-19 | Modify the Concepts      |

# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture

![High-Level Architecture](./design-document/high_level_system_arch.svg)

Our project follows a client-server architecture with an Android client, Django REST backend, and external services. The Android client is built using Kotlin with **Google AR Core** for AR interactions and **Retrofit** for HTTP communication. The backend uses Django REST Framework with Python, handling fortune calculation, Saju analysis, and AI-powered content generation via OpenAI API. PostgreSQL (AWS RDS) serves as the main database, AWS S3 for image storage, and Redis for session management. Authentication is managed through Google OAuth2 with JWT tokens.

---

## 2.2. Class Diagrams and Data Models

### 2.2.1 Android Class Diagram

The following class diagram depicts relationships and dependencies of activities, fragments, and data classes of the Android project. One thing to note is that activities and fragments are organized following the MVVM pattern, where `MainActivity` and `AuthContainerActivity` serve as entry points containing multiple fragments. The `ApiService` and `RetrofitClient` handle HTTP communication with the backend using Retrofit. Data classes are categorized into Auth & User classes (managing login and profile data), Image classes (handling photo uploads with metadata), and Fortune classes (storing Saju results and Chakra information). Dotted lines connecting fragments to data classes imply dependencies through ViewModel architecture, separating UI and data layers for better maintainability.

![fe_code_diagram](./design-document/fe_code_diagram.png)

### 2.2.2 Backend Class Diagram

The following class diagram illustrates the backend architecture built with Django REST Framework, organized into distinct layers following clean architecture principles. The architecture is structured into four main layers:

**Models Layer** (Data/Database entities)
- `User`: Custom user model extending Django's AbstractUser with additional fields for Saju data (birth dates, time units, Ganji characters, profile information, soft delete support with deleted_at field)
- `ChakraImage`: Stores uploaded photos with metadata (chakra type, GPS coordinates, device information, timestamps)
- `FortuneResult`: Stores generated fortune predictions (Gapja codes, fortune data in JSONB format, fortune scores, status tracking)
- `FortunaServiceConfiguration`: Configuration settings for fortune generation services
- `FortunaServiceUserAssignment`: Maps users to specific fortune service configurations

**Serializers Layer** (Data transformation)
- `UserSerializer`, `UserProfileSerializer`: Handle user data serialization for API responses
- `ChakraImageSerializer`: Manages photo upload data transformation
- `FortuneResultSerializer`: Converts fortune prediction data between JSON and model instances
- Additional serializers for authentication and profile management

**Services Layer** (Business logic)
- `FortunaService`: Core orchestration service coordinating all fortune-related operations
- `SajuCalculatorService`: Implements traditional Four Pillars of Destiny calculations (yearly, monthly, daily, hourly Ganji)
- `FortuneCalculator`: Generates personalized fortune predictions using Saju data and AI
- `ImageService`: Handles photo uploads, metadata extraction, and S3 storage integration
- `DaewoonService`: Calculates and manages Daewoon (大運, major life cycles) for long-term fortune analysis
- `TestFortuneOfflineService`: Provides offline testing capabilities for development

**Views Layer** (API endpoints)
- `UserViewSet`: RESTful endpoints for user management (registration, profile updates, soft delete)
- `ChakraImageViewSet`: Endpoints for photo upload and retrieval
- `FortuneResultViewSet`: Endpoints for fortune generation and history
- Authentication views handling Google OAuth2 flow and JWT token management

The diagram shows clear separation of concerns with dependency flow from Views → Serializers → Services → Models, ensuring maintainability and testability. Services encapsulate complex business logic, models define data structure, serializers manage API contracts, and views handle HTTP request/response cycles.

![be_code_diagram](./design-document/be_code_diagram.png)

### 2.2.3 DB Model

#### Complete Database Schema

This diagram shows the complete database schema centered around the `fortuna_users` table with its relationships to authentication groups and core service tables. The database design follows Django's authentication framework while extending it with custom fields for Fortuna's specific requirements.

**fortuna_users** (Main user table)
- **Authentication fields**: password (varchar128), username (varchar150), google_id (varchar100), email (varchar254)
- **User information**: first_name, last_name (varchar150), nickname (varchar20), gender (varchar1), profile_image (varchar500)
- **Status flags**: is_superuser, is_staff, is_active, is_profile_complete (all boolean)
- **Timestamps**: date_joined, created_at, updated_at, last_login, deleted_at (timestamp with time zone) - supports soft delete functionality
- **Saju calculation data**:
  - birth_date_lunar, birth_date_solar (date) - stores both lunar and solar calendar birthdates
  - birth_time_units (varchar10) - time of birth in traditional units
  - daily_ganji, hourly_ganji, monthly_ganji, yearly_ganji (varchar2) - Four Pillars of Destiny characters
  - solar_or_lunar (varchar10) - indicates which calendar system was used
- **Primary key**: id (bigint)

**auth_group** (Django authentication groups)
- name (varchar150) - group name
- id (integer) - primary key

**fortuna_users_groups** (Many-to-many junction table)
- user_id (bigint) - foreign key to fortuna_users
- group_id (integer) - foreign key to auth_group
- id (bigint) - primary key

**core_chakraimage** (Photo uploads with AR/metadata)
- image (varchar100) - image file path
- chakra_type (varchar50) - detected Chakra type (earth, fire, metal, water, wood)
- timestamp (timestamp with time zone) - when photo was taken
- latitude, longitude (double precision) - GPS coordinates
- device_make, device_model (varchar100) - device information
- created_at (timestamp with time zone) - record creation time
- user_id (bigint) - foreign key to fortuna_users
- date (date) - date of photo capture
- id (bigint) - primary key

**core_fortuneresult** (Generated fortune predictions)
- for_date (date) - date for which fortune is calculated
- gapja_code (integer) - Gapja calendar code
- gapja_name (varchar10) - Gapja name in Korean
- gapja_element (varchar5) - associated element
- fortune_data (jsonb) - detailed fortune content in JSON format
- fortune_score (jsonb) - fortune scores by category in JSON format
- status (varchar20) - processing status (pending, completed, failed)
- created_at, updated_at (timestamp with time zone) - record timestamps
- user_id (bigint) - foreign key to fortuna_users
- id (bigint) - primary key

![erd_fortuna_users](./design-document/erd_fortuna_users.png)

---

# 3. Testing Plan

## 3.1 Unit & Integration Testing

### Framework & Tools

- **Backend (Django)**: Django TestCase, pytest, coverage.py
- **Frontend (Android)**: JUnit, Espresso, Mockito

### Coverage Goals

- **Backend**: 80%+ overall (Model: 90%, Service: 85%, View: 75%)
- **Frontend**: 70%+ overall (ViewModel: 80%, UI: 60%)

### Backend Testing Strategy

- **Models**: User model, FortuneResult, ChakraImage CRUD and validation
- **Services**: FortuneService AI integration, Saju calculations, ImageService
- **Views/API**: Authentication endpoints, fortune generation, photo upload

### Frontend Testing Strategy

- **ViewModel**: FortuneViewModel state management, LiveData updates, error handling
- **Views**: Fragment lifecycle, navigation, API response rendering
- **Integration**: Retrofit API calls, authentication flow, camera-to-upload pipeline

---

## 3.2 Acceptance Testing

### User Stories

1. **As a new user**, I want to sign up with Google OAuth and input my birth information (date, time, gender, nickname), so that I can receive personalized Saju-based fortune readings and missions
2. **As a registered user**, I want to view my daily fortune analysis and see which Chakras are deficient, so that I can understand what energy I need to collect today
3. **As a user on a Chakra collection mission**, I want to use AR camera with real-time object detection that displays 3D Chakra objects when appropriate items are detected, so that I can collect the deficient Chakras in an engaging way
4. **As a user collecting Chakras**, I want the system to automatically capture screenshots when I collect a Chakra, so that I can review these special moments later
5. **As a user tracking progress**, I want to view my Chakra collection progress and history with thumbnail previews of my collection moments, so that I can see which energies I've replenished and which I still need
6. **As a returning user**, I want to log in automatically with saved credentials and receive daily mission notifications, so that I can consistently engage with my fortune improvement journey
