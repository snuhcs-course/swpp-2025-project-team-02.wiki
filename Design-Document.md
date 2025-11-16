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

- `MainActivity`: Primary entry point hosting main UI fragments via bottom navigation, manages token validation, Google Sign-In client, ARCore session lifecycle, permission requests, and logout functionality
- `AuthContainerActivity`: Dedicated authentication flow container managing `SignInFragment` and `ProfileInputFragment` navigation
- `IntroActivity`: Onboarding screen for first-time users displaying intro pages via `ViewPager2` with dot indicators using `IntroPagerAdapter`
- `VLMTestActivity`: Testing interface for SmolVLM vision-language model with real-time camera image analysis and JSON classification output

**Auth & Onboarding Fragments** (Authentication and user management)

- `SignInFragment`: Handles Google OAuth sign-in flow with token exchange, backend verification, and profile status checking
- `ProfileInputFragment`: Collects user Saju birth data (date, time, gender, solar/lunar calendar type) after authentication
- `TutorialOverlayFragment`: Pokemon-style dialogue tutorial overlay with spotlight effect explaining app mechanics and AR element collection

**Main UI Fragments** (Core functionality)

- `HomeFragment`: Displays today's fortune loading and rendering via `FortuneCardView` (uses `FortuneViewModel`)
- `TodayFortuneFragment`: Complete daily fortune display with Saju paljas (Four Pillars), animated fortune cards with TTS integration, and tutorial triggers
- `DetailAnalysisFragment`: Comprehensive Saju analysis view showing user's Four Pillars breakdown with elemental readings
- `SajuGuideFragment`: Educational guide about the Saju system using `ViewPager2` with dot indicators
- `SettingsFragment`: Application settings and preferences management

**AR & Collection Fragments** (Augmented Reality gameplay)

- `ARFragment`: Core AR camera experience with real-time object detection pipeline, 3D Chakra/element rendering, VLM-powered classification, element collection logic, and UI overlays with bounding boxes
- `AtomFragment`: Calendar view displaying monthly element collection progress with completion tracking and day-by-day visualization

**User Profile Fragments**

- `ProfileFragment`: User profile display with edit, logout, and account deletion functionality
- `ProfileEditFragment`: Full-form profile modification (birth date, gender, calendar type, time units)
- `ProfileEditDialogFragment`: Modal dialog for quick profile editing operations

**Dialog Fragments**

- `ElementHistoryDialogFragment`: Dialog displaying element-specific collection history with `ElementHistoryAdapter`

**ViewModels** (State management and business logic)

- `FortuneViewModel`: Manages fortune data fetching, loading states, error handling using `LiveData` and coroutines; shared across `HomeFragment` and `TodayFortuneFragment`

**API Layer** (Network communication)

- `RetrofitClient`: Singleton managing Retrofit HTTP client with `HttpLoggingInterceptor` and `AuthInterceptor` configuration
- `ApiService`: Defines RESTful API endpoints for authentication, profile operations, fortune retrieval, element collection, image upload, and history queries
- `AuthInterceptor`: Intercepts requests to inject JWT Bearer tokens and handles 401 responses with automatic token refresh via `SharedPreferences`

**Services** (Background operations)

- `FortunaFirebaseMessagingService`: Handles incoming FCM push notifications, creates notification channels, and displays system notifications
- `S3UploadService`: Manages asynchronous photo uploads to AWS S3 via presigned URLs with retry logic and multi-format support (JPEG, PNG, WebP)
- `NotificationManager` (Custom): Manages FCM token generation, topic subscriptions, scheduled local notifications via `AlarmManager`, and `NotificationReceiver` BroadcastReceiver

**Data Models** (Response and request DTOs)

**Authentication Models:**
- `LoginRequest`, `LoginResponse`, `RefreshTokenRequest`, `RefreshTokenResponse`, `LogoutRequest`, `LogoutResponse`

**User Models:**
- `UserProfile`, `UpdateProfileRequest`, `UpdateProfileResponse`, `User`

**Fortune Models:**
- `TodayFortuneData`, `FortuneResponse`, `FortuneData`, `ChakraReading`, `DailyGuidance`, `ElementPillar`, `FortuneScore`

**Element Collection Models:**
- `CollectElementRequest`, `CollectElementResponse`, `CollectionStatus`, `CollectionStatusResponse`

**History Models:**
- `MonthlyHistoryResponse`, `MonthlyHistoryData`, `ElementHistoryResponse`, `ElementHistoryData`, `DayData`

**Upload Models:**
- `UploadUrlData`, `UploadResponse`, `ImageResponse`, `ImageData`

**UI Components** (Reusable views and adapters)

**Custom Views:**
- `FortuneCardView`: Custom `CardView` displaying daily fortune with TTS playback (Android native or OpenAI Realtime), element balance visualization, chakra readings, and toggleable detail mode
- `SajuPaljaView`: Renders Four Pillars of Destiny in 2x2 grid with hanja characters and element-specific colors
- `TodaySajuPaljaView`: Extended saju view with 2x4 table for daily fortune pillars (대운/세운/월운/일운)
- `SimpleMascotView`: Animated mascot character display for UI engagement
- `BoundingBoxOverlayView`: Draws 2D bounding boxes over detected objects in AR view
- `SpotlightOverlayView`: Circular spotlight effect for tutorial highlighting specific UI elements
- `CustomToast`: Custom toast notification design with styling for error/success messages

**Adapters:**
- `IntroPagerAdapter`: `ViewPager2` adapter for 5 intro tutorial pages with animations
- `HomePagerAdapter`: Fragment state adapter for home page sections
- `HomeViewPagerAdapter`: Alternative ViewPager adapter for home fragments
- `CalendarAdapter`: `GridLayout` adapter for monthly calendar display with element collection progress dots and completion checkmarks
- `ElementHistoryAdapter`: `RecyclerView` adapter for element-specific collection history

**Text-to-Speech (TTS) System**

- `TtsAdapter`: Abstract interface for TTS implementations enabling provider swapping
- `AndroidTtsAdapter`: Native Android `TextToSpeech` wrapper with customizable pitch/speed and Korean language support
- `OpenAiRealtimeTtsAdapter`: OpenAI Realtime API integration for high-quality TTS streaming
- `FortuneTtsManager`: Manages TTS playback state, view glow effects, single-active-text enforcement, and completion callbacks

**AR & Rendering** (Augmented Reality)

**Session Management:**
- `ARSessionManager`: Interface abstraction for ARCore session lifecycle, permission handling, and session configuration
- `ARCoreSessionLifecycle`: Implementation handling ARCore session exceptions and configuration

**Core Rendering:**
- `ARRenderer`: Main AR rendering coordinator implementing `SampleRender.Renderer`; manages object detection pipeline, anchor rendering, 3D animations, labeled AR objects, and VLM classification callbacks
- `ARRenderingLogic`: Encapsulates AR rendering logic including pose transformations and animation state machines
- `ObjectRender`: Renders 3D colored spheres with element-specific models/textures; implements jumping/rotating animations with distance-based scaling
- `PointCloudRender`: Renders environmental ARCore point clouds
- `LabelRender`: Text label rendering for element names above detected objects
- `TextTextureCache`: Caches rendered text as OpenGL textures for performance optimization
- `YuvToRgbConverter`: Converts ARCore camera frames from YUV420 to RGB for ML model input

**Sample Render Library (Google AR):**
- `SampleRender`: OpenGL ES 3.0 rendering engine managing shaders, meshes, textures, and frame rendering
- `Shader`: GLSL shader compilation and uniform management
- `Mesh`: 3D mesh vertex/index buffer management
- `Texture`: Texture loading and OpenGL texture object management
- `Framebuffer`: Off-screen rendering framebuffer
- `GpuBuffer`: GPU buffer abstraction
- `VertexBuffer`: Vertex buffer management
- `IndexBuffer`: Index buffer management
- `BackgroundRenderer`: Renders camera background in AR scenes
- `GLError`: OpenGL error checking utility

**AR Helpers:**
- `DisplayRotationHelper`: Handles device rotation and display matrix transformations
- `CameraPermissionHelper`: Camera permission request and checking
- `FullScreenHelper`: Fullscreen mode management
- `TrackingStateHelper`: ARCore tracking state handling
- `SnackbarHelper`: Snackbar UI feedback helper

**Vision-Language Model (VLM) Integration**

- `SmolVLMManager`: Singleton managing SmolVLM2 vision-language model via `llama.cpp`; handles model/mmproj loading from assets, image downscaling (64px target), streaming inference, and text generation using `Kotlin Flow`
- `VLMTestActivity`: Testing interface for VLM capabilities and performance evaluation
- `LLamaAndroid`: Android wrapper for `llama.cpp` native library providing JNI bindings

**ML Classification** (Object detection and element mapping)

**Detection Pipeline:**
- `ObjectDetector`: Abstract base class for object detection implementing YUV→RGB conversion utility
- `MLKitObjectDetector`: Fast bounding box detection using ML Kit's custom TFLite model (`model_metadata.tflite`); filters by object size constraints
- `VLMObjectDetector`: Hybrid detector combining ML Kit boxes with asynchronous VLM classification for element mapping (fire/water/metal/wood/land→Earth)
- `DetectedObjectResult`: Data class containing detection results (label, confidence, centerCoordinate, bounding box dimensions)

**Element Mapping:**
- `ElementMapper`: Maps detected labels to Chinese Five Elements (Fire, Metal, Earth, Wood, Water) with color codes, Korean names (불/금/흙/나무/물), hanja characters, and fuzzy matching for `class.txt` labels

**Utilities:**
- `ImageUtils` (classification): Image preprocessing utilities for ML model input
- `VertexUtils`: Coordinate transformation utilities for bounding box rotation

**Utility Components** (Helper classes and managers)

- `PendingCollectionManager`: Manages pending element collections in `SharedPreferences` for session persistence; ensures collection data survives AR session closure
- `CustomToast`: Enhanced toast notifications with consistent styling for error/success feedback
- `ImageUtils` (common): Image manipulation utilities including rotation, scaling, and format conversion

---
The diagram shows clear separation of concerns with dependencies flowing through ViewModels and service layers, maintaining loose coupling between UI and data layers. The architecture demonstrates:

1.  **AR Pipeline Integration:** `ARFragment` → `ARRenderer` → (`MLKitObjectDetector` + `VLMObjectDetector`) → `ElementMapper` → `ObjectRender` → `SampleRender`
2.  **Fortune Display Flow:** `FortuneViewModel` → `FortuneCardView` (with `FortuneTtsManager`) → `TodaySajuPaljaView`
3.  **Authentication Chain:** `SignInFragment` → `RetrofitClient` (with `AuthInterceptor`) → `MainActivity`
4.  **Collection System:** `ARFragment` (detects elements) → `PendingCollectionManager` → `S3UploadService` → `Api.collectElement()`
5.  **Notification Pipeline:** `FortunaFirebaseMessagingService` → `NotificationManager` → `NotificationReceiver` (`AlarmManager`)

The architecture supports testability, maintainability, and scalability through well-defined boundaries between presentation, domain, and data layers, with 76 total source files (61 Kotlin, 15 Java) organized across 11 main packages.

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
