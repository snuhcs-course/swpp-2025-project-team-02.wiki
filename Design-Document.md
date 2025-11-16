# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)

  - [2.1 System Architecture](#21-system-architecture)

    - [2.1.1 High-Level Architecture](#211-high-level-architecture)

  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-android-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
    - [2.2.3 DB Model](#223-db-model)

- [3. Testing Plan](#3-testing-plan)
  - [3.1 Client Unit & Integration Testing](#31-client-unit-&-integration-testing)
  - [3.2 Server Testing](#32-server-testing)
  - [3.3 Acceptance Testing](#33-acceptance-testing)

# 1. Document Revision History

| Version | Date       | Description              |
| ------- | ---------- | ------------------------ |
| Rev 1.0 | 2025-09-25 | Initial version          |
| Rev 1.1 | 2025-10-03 | Draft                    |
| Rev 1.2 | 2025-10-05 | Added Testing Plan       |
| Rev 2.0 | 2025-10-19 | Modify the Concepts      |
| Rev 3.0 | 2025-11-02 | Concretize               |
| Rev 4.0 | 2025-11-16 | Added Usability Feature  |![alt](url)

# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture
![High-Level Architecture](https://github.com/user-attachments/assets/40b15757-ade2-4a77-966b-6df9bf90e6b1)
Our project follows a client-server architecture with an Android client, Django REST backend, and external services. The Android client is built using Kotlin with **Google AR Core** for AR interactions and **Retrofit** for HTTP communication. The backend uses Django REST Framework with Python, handling fortune calculation, Saju analysis, and AI-powered content generation via OpenAI API. PostgreSQL (AWS RDS) serves as the main database, AWS S3 for image storage, and Redis for session management. Authentication is managed through Google OAuth2 with JWT tokens.

---

## 2.2. Class Diagrams and Data Models

### 2.2.1 Android Class Diagram

The following class diagram depicts the comprehensive Android architecture organized into distinct functional layers following MVVM (Model-View-ViewModel) pattern and clean architecture principles. The architecture is structured into multiple specialized components:

**Activities** (Application entry points)
- `MainActivity`: Primary entry point hosting main UI fragments, manages Google Sign-In client, coordinates session handling, and controls fragment navigation
- `AuthContainerActivity`: Dedicated authentication flow container managing signin and profile input fragments
- `IntroActivity`: Onboarding screen for first-time users with IntroPagerAdapter
- `VLMTestActivity`: Testing interface for SmolVLM vision-language model integration

**Auth Fragments** (Authentication and user management)
- `SignInFragment`: Handles Google OAuth sign-in flow with enhanced error handling
- `ProfileInputFragment`: Collects user profile and Saju birth data after authentication
- `ProfileFragment`: Shows user profile information with edit capabilities
- `ProfileEditFragment`: Enables profile modification through dedicated interface
- `ProfileEditDialogFragment`: Modal dialog for quick profile editing

**Main UI Fragments** (Core functionality)
- `HomeFragment`: Main dashboard with fortune cards and Chakra collection progress (uses FortuneViewModel, HomePageAdapter)
- `ARFragment`: AR camera experience with real-time object detection, 3D Chakra rendering, and VLM integration (manages ARRenderer, ARSessionManager)
- `TodayFortuneFragment`: Displays current day's fortune analysis with detailed Saju information
- `DetailAnalysisFragment`: Presents comprehensive Saju analysis with interactive elements
- `SettingsFragment`: Application settings and preferences management

**ViewModels** (State management and business logic)
- `FortuneViewModel`: Manages fortune data, Chakra collection state, loading states, error handling, and coordinates API calls for fortune retrieval

**API Layer** (Network communication)
- `RetrofitClient`: Singleton instance managing HTTP client configuration
- `ApiService`: Defines RESTful API endpoints (login, profile operations, fortune retrieval, image upload, etc.)
- `AuthInterceptor`: Intercepts requests to inject authentication tokens and handle token refresh

**Services** (Background operations)
- `FortunaFirebaseMessagingService`: Handles push notifications for daily fortune updates
- `S3UploadService`: Manages asynchronous photo uploads to AWS S3
- `NotificationManager`: Creates and displays local notifications

**Data Models** (Response and request DTOs)
- Response Models: `LoginResponse`, `UserProfile`, `FortuneResponse`, `FortuneData`, `TodayFortuneResponse`, `UploadResponse`, `ChakraReading`, `ElementPillar`, `FortuneScore`
- Request Models: `LoginRequest`

**UI Components** (Reusable views)
- `FortuneCardView`: Custom view displaying fortune card with animations
- `SajuPaljaView`: Renders individual Saju pillar (Four Pillars of Destiny)
- `TodaySajuPaljaView`: Today's specific Saju pillar display
- `HomePageAdapter`: ViewPager adapter for home screen navigation
- `HomeViewPagerAdapter`: Enhanced ViewPager adapter for home fragments
- `HomePagerAdapter`: Fragment state adapter for home page sections
- `IntroPagerAdapter`: ViewPager adapter for intro/onboarding screens
- `CustomToast`: Custom toast notification design for consistent UX

**AR & Rendering** (Augmented Reality)
- `ARRenderer`: Main AR rendering coordinator managing object detection and 3D overlays
- `ARSessionManager`: Manages ARCore session state and lifecycle
- `ARRenderingLogic`: Core rendering logic for AR elements and objects
- `ARCoreSessionLifecycle`: Manages ARCore session lifecycle events
- `PointCloudRender`: Renders environmental point clouds
- `LabelRender`: Displays labels for detected objects
- `ObjectRender`: Renders 3D objects in AR space
- `TextTextureCache`: Caches text textures for performance
- `YuvToRgbConverter`: Converts camera YUV frames to RGB

**Vision-Language Model (VLM)** (AI-powered image analysis)
- `SmolVLMManager`: Manages SmolVLM vision-language model integration with llama.cpp
- `VLMTestActivity`: Testing interface for VLM capabilities and performance evaluation
- `LLamaAndroid`: Android wrapper for llama.cpp native library

**ML Classification** (Object detection and mapping)
- `ObjectDetector`: Abstract interface for object detection
- `MLKitObjectDetector`: Implementation using Google ML Kit for real-time object detection
- `DetectedObjectResult`: Contains detection results (label, confidence, coordinates)
- `ElementMapper`: Maps detected objects to Chakra elements (earth, fire, metal, water, wood)
- `ImageUtils`: Utility functions for image processing
- `VertexUtils`: Utility functions for 3D vertex calculations
- `Constants`: Shared constants for classification system

**Utility Components** (Helper classes and managers)
- `PendingCollectionManager`: Manages pending element collections in SharedPreferences for session persistence
- `CustomToast`: Enhanced toast notifications with consistent styling
- Various Helper Classes: Camera permissions, display rotation, tracking state, snackbar helpers, and full-screen utilities


The diagram shows clear separation of concerns with dotted lines indicating dependencies through ViewModels, maintaining loose coupling between UI and data layers. The architecture supports testability, maintainability, and scalability through well-defined boundaries between presentation, domain, and data layers.

<img width="2021" height="1721" alt="android_class_diagram" src="https://github.com/user-attachments/assets/f73e8600-7a21-4433-9d3c-d50a93b7ddfc" />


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

## 3.1 Client Unit & Integration Testing

### Framework & Tools

- **JUnit 4** - Test runner and assertions
- **Robolectric** - Android unit testing without emulator
- **AndroidX Test** - Android testing utilities
- **Espresso** - UI testing framework
- **MockK** - Kotlin-first mocking (unit + Android tests)
- **Mockito** - Traditional Java mocking
- **MockWebServer** - HTTP client testing
- **Coroutines Test** - Async testing utilities
- **Navigation Testing** - Fragment navigation testing
- **Fragment Testing** - Fragment lifecycle testing
- **Architecture Testing** - LiveData/ViewModel testing

### Coverage Goals

- **Frontend**: 80%+ overall, excluding external VLM module(~600MB)


### Frontend Testing Strategy

1. Unit Tests (`/src/test/`)
**Framework**: Robolectric + MockK + JUnit 4
- **Purpose**: Test individual components in isolation
- **Scope**: ViewModels, utility classes, business logic
- **Mocking**: MockK for Kotlin-friendly mocking
- **Environment**: JVM-based (no emulator required)

2. Integration Tests (`/src/androidTest/`)
**Framework**: AndroidX Test + Espresso + MockK Android
- **Purpose**: Test component interactions and Android-specific behavior
- **Scope**: Activities, Fragments, UI interactions, Object Detection, VLM Mangament
- **Environment**: Real Android device/emulator

3. End-to-End Manual Tests (`/src/androidTest/aaa_e2e/`)
**Framework**: Espresso + ARCore testing. 
Since AR view and Anchoring, Rendering tasks is meaningful only in real camera preview and detecting real objects, Perform Manual Test performed in person for directly covering AR Rendering logic. In fact, extracted AR logic is automatically tested by ARRendererTest.kt and ARRendererLogicTest.kt
- **Purpose**: Test complete user workflows
- **Scope**: Full app scenarios, AR functionality
- **Priority**: Runs first alphabetically
- **Code**: `ARRendererE2ECoverageTest.kt`

4. VLM Tests
**Framework**

### Testing Result
```bash
./gradlew clean
./gradlew :app:testDebugUnitTest :app:connectedDebugAndroidTest :app:jacocoFullReport
open app/build/reports/index.html
```

- **Unit Test Coverage**: `jacocoTestReport`
- **Android Test Coverage**: `jacocoAndroidTestReport`
- **Combined Coverage**: `jacocoFullReport`
- **Output**: HTML, XML reports in `/build/reports/`

- Achieved 80% coverage
<img width="1187" height="400" alt="image" src="https://github.com/user-attachments/assets/ce09d3e4-f697-48da-899c-bcc0528ac71e" />

---

## 3.2 Server Testing

### Framework & Tools
- **Backend (Django)**: Django TestCase, pytest, unittest.mock, DRF Test Client, coverage.py


### Coverage Goals
- **Backend**: 80%+ overall (Model: 90%, Service: 85%, View: 75%)

### Backend Testing Strategy

CI/CD testing triggered by Github Pull Request(python-tests.yml)
- **Models**: User model, FortuneResult, ChakraImage CRUD and validation
- **Services**: FortuneService AI integration, Saju calculations, ImageService
- **Views/API**: Authentication endpoints, fortune generation, photo upload. Eliminate external dependency with mocking Google OAuth 2.0
- **Test Rules**: AAA pattern, Scenario-based, Reusing Helper Methods

### Testing Result
- Achieved 89% coverage (improved from previous 87%)
<img width="1354" height="3194" alt="Django code coverage" src="https://github.com/user-attachments/assets/db59f5f9-d6b0-42ca-b135-42f235c56e28" />

---

## 3.3 Acceptance Testing

### User Stories

1. **As a new user**, I want to sign up with Google OAuth and input my birth information (date, time, gender, nickname), so that I can receive personalized Saju-based fortune readings and missions
2. **As a registered user**, I want to view my daily fortune analysis and see which Chakras are deficient, so that I can understand what energy I need to collect today
3. **As a user on a Chakra collection mission**, I want to use AR camera with real-time object detection that displays 3D Chakra objects when appropriate items are detected, so that I can collect the deficient Chakras in an engaging way
4. **As a user collecting Chakras**, I want the system to automatically capture screenshots when I collect a Chakra, so that I can review these special moments later
5. **As a user tracking progress**, I want to view my Chakra collection progress and history with thumbnail previews of my collection moments, so that I can see which energies I've replenished and which I still need
6. **As a returning user**, I want to log in automatically with saved credentials and receive daily mission notifications, so that I can consistently engage with my fortune improvement journey
