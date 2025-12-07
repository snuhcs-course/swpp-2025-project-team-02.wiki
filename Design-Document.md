# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)

  - [2.1 System Architecture](#21-system-architecture)

    - [2.1.1 High-Level Architecture](#211-high-level-architecture)
    - [2.1.2 Object Detection and AR Pipeline](#212-object-detection-and-ar-pipeline)

  - [2.2 Class Diagrams and Data Models](#22-class-diagrams-and-data-models)
    - [2.2.1 Android Class Diagram](#221-android-class-diagram)
    - [2.2.2 Backend Class Diagram](#222-backend-class-diagram)
    - [2.2.3 DB Model](#223-db-model)

- [3. Technical Specification](#3-technical-specification)
  - [3.1 On-device VLM](#31-on-device-vlm)
  - [3.2 Google ARCore](#32-google-arcore)

- [4. Testing Plan](#4-testing-plan)
  - [4.1 Client Testing](#41-client-testing)
  - [4.2 Server Testing](#42-server-testing)
  - [4.3 Acceptance Testing](#43-acceptance-testing)

# 1. Document Revision History

| Version | Date       | Description              |
| ------- | ---------- | ------------------------ |
| Rev 1.0 | 2025-09-25 | Initial version          |
| Rev 1.1 | 2025-10-03 | Draft                    |
| Rev 1.2 | 2025-10-05 | Added Testing Plan       |
| Rev 2.0 | 2025-10-19 | Modify the Concepts      |
| Rev 3.0 | 2025-11-02 | Concretize               |
| Rev 4.0 | 2025-11-16 | Added Usability Feature  |
| Rev 5.0 | 2025-11-27 | Comprehensive codebase sync - Updated class diagrams, AR/VLM pipeline, testing plan |
| Rev 6.0 | 2025-11-30 | Added TTS system, 6-page onboarding, completion celebration, Gemini image generation, date-based fortune API, ARFragment cache invalidation on quest completion |
| Rev 7.0 | 2025-12-07 | Updated bug fix, User experience Improvement, Finalize Document |


# 2. System Design

## 2.1 System Architecture

### 2.1.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph Android["📱 Android Client (Kotlin)"]
        UI[MainActivity / Fragments]
        VM[ViewModels]
        Repo[Repositories]
        AR[ARCore + VLM]
        Retrofit[Retrofit HTTP Client]
    end

    subgraph Backend["🖥️ Django Backend (Python)"]
        DRF[Django REST Framework]
        Views[ViewSets & Serializers]
        Services[FortuneService / ImageService]
        Tasks[ThreadPoolExecutor Tasks]
        Models[User / FortuneResult / ChakraImage]
    end

    subgraph External["☁️ External Services"]
        OAuth[Google OAuth2]
        OpenAI[OpenAI API<br/>GPT-4o / Realtime TTS]
        Gemini[Google Gemini API<br/>2.5 Flash Image]
        S3[AWS S3 / MinIO]
        RDS[(PostgreSQL RDS)]
    end

    UI --> VM --> Repo --> Retrofit
    AR --> Repo
    Retrofit <-->|JWT Auth| DRF
    DRF --> Views --> Services
    Services --> Tasks
    Services --> Models
    Models --> RDS
    Services --> OpenAI
    Services --> S3
    DRF <-->|OAuth| OAuth
```

Our project follows a client-server architecture with an Android client, Django REST backend, and external services. The Android client is built using Kotlin with **Google ARCore** for AR interactions and **Retrofit** for HTTP communication. The backend uses Django REST Framework with Python, handling fortune calculation, Saju analysis, and AI-powered content generation via **OpenAI API** (GPT-4o for fortune text, Realtime API for TTS) and **Google Gemini API** (2.5 Flash for 4-panel comic image generation). PostgreSQL (AWS RDS) serves as the main database, AWS S3 (MinIO compatible) for image storage, and ThreadPoolExecutor for async task processing. Authentication is managed through Google OAuth2 with JWT tokens (SimpleJWT).

### 2.1.2 Object Detection and AR Pipeline

Our application integrates a sophisticated on-device Vision-Language Model (VLM) with an AR rendering pipeline to create an interactive experience. This process is divided into two main stages: (1) the preparation and deployment of the VLM onto the Android device, and (2) the real-time pipeline that uses this model to detect objects and render 3D assets in AR.

<img width="1150" height="853" alt="image" src="https://github.com/user-attachments/assets/ffa11b08-79d5-4624-9b27-7ccbed6d9a81" />
<img width="1612" height="865" alt="image" src="https://github.com/user-attachments/assets/fa8948e3-0a1a-44bb-b752-ca7188f5fa01" />


**VLM Model Preparation Pipeline:**
```mermaid
flowchart LR
    subgraph Training["Model Training"]
        A[SmolVLM2-500M] --> B[LoRA Fine-tuning]
        C[COCO Dataset] --> D[GPT-4o Labels]
        D --> B
        B --> E[smolvlm_element_descriptive_q8.gguf<br/>436.8MB Q8]
    end

    subgraph Deployment["On-Device Deployment"]
        E --> F[llama.cpp]
        G[mmproj 108.8MB] --> F
        F --> H[libllama.so<br/>ARM64]
        H --> I[LLamaAndroid.kt<br/>JNI Bridge]
        I --> J[SmolVLMManager<br/>Kotlin Flow]
    end
```

**Runtime Detection & AR Rendering Pipeline:**
```mermaid
flowchart TB
    subgraph Input["User Input"]
        A[Press & Hold Scan<br/>0.3s-3s] --> B[Size Selection<br/>30%-100%]
    end

    subgraph Detection["Object Detection"]
        B --> C[ARCore Camera Frame<br/>YUV Format]
        C --> D[YuvToRgbConverter]
        D --> E[VLMObjectDetector<br/>Center Crop]
        E --> F[64px Downscale]
        F --> G[SmolVLMManager]
    end

    subgraph Classification["VLM Classification"]
        G --> H{Element?}
        H -->|fire| I1[🔥 Fire]
        H -->|water| I2[💧 Water]
        H -->|wood| I3[🌳 Wood]
        H -->|metal| I4[⚪ Metal]
        H -->|earth| I5[🟤 Earth]
    end

    subgraph Mapping["Element Mapping"]
        I1 & I2 & I3 & I4 & I5 --> J[ElementMapper<br/>Multi-Strategy]
        J --> K[Korean Names<br/>火水木金土]
        J --> L[Colors & Textures]
    end

    subgraph Rendering["AR Rendering - Composite Pattern"]
        L --> M[ARCore Anchor<br/>1.5m distance]
        M --> N[CompositeRenderer]
        N --> O[BackgroundComponent]
        N --> P[PointCloudComponent]
        N --> Q[ObjectRendererComponent]
        Q --> R[ObjectRender<br/>Jump/Rotate Animation]
        R --> S[OpenGL ES 3.0<br/>3D Sphere Display]
    end

    subgraph Collection["Element Collection"]
        S --> T[User Tap Sphere]
        T --> U[S3 Photo Upload]
        U --> V[API: /chakra/collect/]
    end
```


#### 1. On-Device VLM Preparation and Deployment

To run the VLM efficiently on-device, a specific fine-tuning and compilation process is used, as illustrated in the "Inside Your phone" diagram.

**Model Fine-Tuning:**
* **Baseline Model:** We start with a baseline VLM (`SmolVLM2-500M-Video-Instruct`) sourced from Hugging Face.
* **Custom Dataset:** A self-made instruction-tuning dataset is constructed using the COCO dataset and GPT-4o to generate relevant labels and instructions for Five Elements classification.
* **Tuning:** The baseline model is fine-tuned using PyTorch with LoRA (Low-Rank Adaptation). This process, tracked via Weights & Biases (W&B), creates our specialized, element-classification VLM.

**On-Device Deployment:**
* **Core Model:** The fine-tuned model (`smolvlm_element_descriptive_q8.gguf`, 436.8MB, Q8 quantization) runs via **llama.cpp**, a high-performance C++ implementation.
* **Vision Encoder:** Multimodal projector (`mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf`, 108.8MB) handles image embedding.
* **Compilation:** The **Android NDK** (Native Development Kit) compiles the C++ code into a native shared library (`libllama.so`) optimized for the **ARM64** architecture.
* **JNI Bridge:** A **Java Native Interface (JNI)** wrapper (`LLamaAndroid.kt`) is created to bridge the gap, allowing the native library to be called from Kotlin/Java code.
* **Image Optimization:** Images are downscaled to 64px on shorter side (16x faster than 256px) before VLM inference.
* **Streaming Inference:** Token generation uses Kotlin Flow for real-time streaming results.

#### 2. Runtime Detection and AR Rendering

Once the VLM is loaded, the "Inside Your phone 2" diagram illustrates the real-time operational flow that combines ML, VLM, and AR.

1.  **2D Object Detection (Configurable):** The system uses a **Factory Pattern** (`ConfigurableDetectorFactory`) to switch between ML Kit (fast bounding box detection with custom TFLite model `model_metadata.tflite`) and VLM-based detection at runtime.
2.  **VLM Classification (SmolVLM):** The `VLMObjectDetector` crops a center circle (30%-100% configurable) from the camera frame and feeds it to `SmolVLMManager`. The VLM classifies objects into Five Elements (fire, water, wood, metal, earth) with the prompt: "Classify this image into one of these elements: water, land, fire, wood, metal."
3.  **Element Mapping:** `ElementMapper` uses multi-strategy matching (direct VLM match → class.txt lookup → fuzzy match → partial word match) to map detection labels to Element enums with Korean names (火/水/木/金/土), colors, and hanja characters.
4.  **3D Spatial Anchoring (ARCore):** **ARCore** creates anchors at the detected object's position using camera frame coordinates and configurable distance (default 1.5m).
5.  **3D Model Rendering (Composite Pattern):** The rendering pipeline uses **Composite Design Pattern** (`RenderComponent` → `CompositeRenderer` → `ObjectRendererComponent`) to manage layered rendering. **OpenGL ES 3.0** renders element-specific 3D models with textures and animations (jumping/rotating) via `ObjectRender`. Distance-based scaling ensures readability at various depths.

---

## 2.2. Class Diagrams and Data Models

### 2.2.1 Android Class Diagram

The following class diagram depicts the comprehensive Android architecture organized into distinct functional layers following MVVM (Model-View-ViewModel) pattern and clean architecture principles. The architecture is structured into multiple specialized components across **85 source files (70 Kotlin, 15 Java)**:

**Activities** (3 Application entry points)

- `MainActivity`: Primary entry point hosting main UI fragments via bottom navigation (Home, Guide, AR, Atom, Profile tabs), manages token validation, Google Sign-In client, ARCore session lifecycle, permission requests, and logout functionality
- `AuthContainerActivity`: Dedicated authentication flow container managing `SignInFragment` and `ProfileInputFragment` navigation
- `IntroActivity`: 6-page onboarding flow for first-time users displaying intro pages via `ViewPager2` with dot indicators (1/6, 2/6, etc.) using `IntroPagerAdapter`. Includes page-specific animations (rotate_clockwise on page 4, fade_animation) and skip button

**Auth & Onboarding Fragments** (Authentication and user management)

- `SignInFragment`: Handles Google OAuth sign-in flow with token exchange, backend verification, and profile status checking
- `ProfileInputFragment`: 4-step wizard form for capturing user birth date (solar/lunar), time (십이시), gender, and nickname during signup. **Nickname validation**: Max 6 characters with real-time InputFilter and auto-hiding error message ("닉네임은 최대 6자까지 입력 가능합니다"). Dark theme spinners for date/time selection
- `ProfileEditFragment`: Full-form profile modification (birth date, gender, calendar type, time units) with dark theme styling and validation
- `TutorialOverlayFragment`: Pokemon-style dialogue tutorial overlay (5-dialogue sequence) with mascot character. Uses `SpotlightOverlayView` for circular highlighting of UI elements (fortune card, element balance, score). Tracks state via "has_seen_home_tutorial" SharedPreferences flag
- `SajuGuideNudgeOverlayFragment`: **NEW** - Shows during fortune generation to guide users to Saju Guide. 3-step dialogue sequence. Buttons: "나중에" (Later), "가이드 보기" (View Guide). Tracks via "has_seen_saju_guide_nudge" flag
- `SajuGuideWalkthroughOverlayFragment`: **NEW** - 6-page walkthrough synchronized with SajuGuideFragment's ViewPager2. Explains: 사주 → 일주 → 천간/지지 → 오행 → 사주팔자+운기 → 개운. Tracks via "has_completed_saju_guide_walkthrough" flag
- `ElementCollectionNudgeOverlayFragment`: Element collection incentive nudge with 3-dialogue sequence. Shows after fortune generated and Saju Guide viewed. Buttons: "나중에" (Later), "기운 보충하기" (Collect Elements). Tracks via "has_seen_element_collection_nudge" flag

**Main UI Fragments** (Core functionality - 9 fragments)

- `HomeFragment`: Home tab - displays today's fortune summary and loading state via `FortuneViewModel`
- `TodayFortuneFragment`: Complete daily fortune display with Saju Palza (Four Pillars), animated fortune cards with TTS integration, fortune image URL. **Separated tutorial buttons**: "📖 사주 가이드" (navigates to SajuGuideFragment with walkthrough) and "🎯 개운 튜토리얼" (replays AR tutorial). Methods: `navigateToSajuGuideWithWalkthrough()`, `resetTutorials()`
- `DetailAnalysisFragment`: Comprehensive Saju analysis view showing user's Four Pillars breakdown with elemental readings
- `SajuGuideFragment`: Educational 6-page guide about the Saju system using `ViewPager2` with dot indicators. Integrates with `SajuGuideWalkthroughOverlayFragment` for first-time guided walkthrough. Checks `start_saju_walkthrough` navigation argument
- `SettingsFragment`: Application settings and preferences management

**AR & Collection Fragments** (Augmented Reality gameplay)

- `ARFragment`: Core AR camera experience with configurable object detection pipeline (VLM/MLKit), press-and-hold scan with size selection (30%-100%), 3D element sphere rendering, VLM-powered classification with async callbacks, element collection logic with sound effects, and `BoundingBoxOverlayView` for visual feedback. **Gamified messaging**: "몬스터 출현! 클릭하여 수집해보세요!" (Monster appeared! Click to collect!). **Quest Completion**: When 5 elements collected, triggers `FortuneViewModel.refreshFortuneData()` to invalidate cache and fetch updated fortune image (celebration image from backend).
- `AtomFragment`: Calendar view displaying monthly element collection progress with completion tracking, day-by-day visualization, and monthly summarization table

**User Profile Fragments**

- `ProfileFragment`: User profile display showing nickname, birth info (Saju details), accumulated Chakra collection statistics, with edit, logout, and account deletion functionality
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

**Data Models** (30+ Response and request DTOs)

**Authentication Models:**
- `LoginRequest`, `LoginResponse`, `RefreshTokenRequest`, `RefreshTokenResponse`, `LogoutRequest`, `LogoutResponse`

**User Models:**
- `UserProfile` (complete profile with Saju birth data, ganji pillars, timestamps), `UpdateProfileRequest`, `UpdateProfileResponse`, `User`

**Fortune Models:**
- `TodayFortuneResponse`, `TodayFortuneData`, `TodayFortune` (with fortune image URL), `FortuneResponse`, `FortuneData`, `Fortune`, `DailyGuidance` (best time, key advice, lucky colors/directions), `ChakraReading` (element reading with strength score), `FortuneScore` (entropy score and element distribution), `ElementPillar`, `StemBranchDetail` (Korean name, element, color, yin-yang, animal), `ElementDistribution`

**Element Collection Models:**
- `NeededElementResponse`, `NeededElementData`, `CollectElementRequest`, `CollectElementResponse`, `CollectionStatusResponse`, `CollectionStatusData`, `CollectionStatus`, `CollectionItem`, `CollectedElements`

**History Models:**
- `TodayProgressResponse`, `TodayProgressData`, `MonthlyHistoryResponse`, `MonthlyHistoryData`, `DayData`, `SummaryData`, `ElementHistoryResponse`, `ElementHistoryData`, `ElementHistoryDay`

**Upload Models:**
- `UploadUrlData` (presigned S3 URL details), `UploadResponse`, `UploadData`, `ImageResponse`, `ImageData`, `ImageItem`

**Server Response Wrapper:**
- `ServerResponse<T>` - Abstract base class for wrapped API responses

**UI Components** (Reusable views and adapters)

**Custom Views:**
- `FortuneCardView`: Custom `CardView` displaying daily fortune with TTS playback (Android native or OpenAI Realtime), element balance visualization, chakra readings, and toggleable detail mode. **Completion Celebration**: When 5 elements collected (`currentCount >= TARGET_COLLECTION_COUNT`), displays "✨기운을 모두 채웠어요!✨" with golden styling, bonus score calculation (+4 points per element), and pre-generated completion image
- `SajuPaljaView`: Renders Four Pillars of Destiny in 2x2 grid with hanja characters and element-specific colors
- `TodaySajuPaljaView`: Extended saju view with 2x4 table for daily fortune pillars (대운/세운/월운/일운)
- `SimpleMascotView`: Animated mascot character display for UI engagement
- `BoundingBoxOverlayView`: Draws 2D bounding boxes over detected objects in AR view
- `SpotlightOverlayView`: Circular spotlight effect for tutorial highlighting specific UI elements
- `CustomToast`: Custom toast notification design with styling for error/success messages

**Adapters:**
- `IntroPagerAdapter`: `ViewPager2` adapter for 6 intro tutorial pages with animations (IntroPage1-6ViewHolder with data binding)
- `HomePagerAdapter`: Fragment state adapter for home page sections
- `HomeViewPagerAdapter`: Alternative ViewPager adapter for home fragments
- `CalendarAdapter`: `GridLayout` adapter for monthly calendar display with element collection progress dots and completion checkmarks
- `ElementHistoryAdapter`: `RecyclerView` adapter for element-specific collection history

**Text-to-Speech (TTS) System**

- `TtsAdapter`: Abstract interface for TTS implementations enabling provider swapping
- `AndroidTtsAdapter`: Native Android `TextToSpeech` wrapper with customizable pitch/speed and Korean language support
- `OpenAiRealtimeTtsAdapter`: OpenAI Realtime API integration for high-quality TTS streaming
- `FortuneTtsManager`: Manages TTS playback state, view glow effects, single-active-text enforcement, and completion callbacks

**AR & Rendering** (Augmented Reality - Composite Pattern)

**Session Management:**
- `ARSessionManager`: Interface abstraction for ARCore session lifecycle, permission handling, and session configuration
- `ARCoreSessionLifecycleHelper`: Implementation handling ARCore session exceptions, configuration (autofocus, depth mode, camera resolution selection)

**Rendering Components (Composite Design Pattern):**
- `RenderComponent`: Abstract base class for rendering components (Composite pattern interface)
- `CompositeRenderer`: Composite container managing multiple child renderer components with layered rendering
- `BackgroundRendererComponent`: Renders camera background in AR scene (leaf node)
- `ObjectRendererComponent`: Component wrapper for 3D object rendering (leaf node)
- `PointCloudRendererComponent`: Renders ARCore point cloud for depth visualization (leaf node)
- `RenderCompositeClient`: Client managing composite renderer creation and configuration

**Core Rendering:**
- `ARRenderer`: Main AR rendering coordinator implementing `SampleRender.Renderer`; manages object detection pipeline, anchor rendering, 3D animations, labeled AR objects, VLM classification callbacks, and bounding box overlay updates
- `ARRenderingLogic`: Encapsulates AR rendering logic including pose transformations and animation state machines
- `ObjectRender`: Renders 3D element-specific models (`rendered/{element}/base.obj` + `texture_diffuse.png`) with jumping/rotating animations (0.05m bounce height, 90°/s rotation); implements distance-based scaling (reference 1.5m, min scale 0.08)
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

- `SmolVLMManager`: Singleton managing SmolVLM2 vision-language model via `llama.cpp`; handles model loading from assets (`smolvlm_element_descriptive_q8.gguf` 436.8MB + `mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf` 108.8MB), image downscaling (64px target for 16x speedup), and streaming inference using `Kotlin Flow`
- `LLamaAndroid`: Android wrapper for `llama.cpp` native library providing JNI bindings for model loading, image analysis, and text generation

**ML Classification** (Object detection and element mapping - 8 files)

**Detection Pipeline (Factory Pattern):**
- `ObjectDetector`: Abstract base class for object detection implementing YUV→RGB conversion utility
- `ObjectDetectorFactory`: Abstract factory for creating detector instances
- `ConfigurableDetectorFactory`: Concrete factory allowing runtime detector selection and configuration (VLM vs MLKit)
- `ObjectDetectorClient`: Wrapper managing multiple detector instances with result callbacks
- `MLKitObjectDetector`: Fast bounding box detection using ML Kit's custom TFLite model (`model_metadata.tflite`); filters by object size constraints (10%-80% of image area)
- `VLMObjectDetector`: Primary detector that crops center circle (30%-100% configurable via `setCropRatio()`), sends to SmolVLM for async classification with element prompt ("Classify into: water, land, fire, wood, metal"), returns immediately with bounding box while VLM processes asynchronously
- `DetectedObjectResult`: Data class containing detection results (label, confidence, centerCoordinate, width, height)

**Element Mapping (Multi-Strategy):**
- `ElementMapper`: Maps detected labels to Chinese Five Elements (Fire, Metal, Earth, Wood, Water) using priority-based matching:
  1. Direct VLM match (exact element names)
  2. Direct class.txt lookup
  3. Fuzzy substring matching
  4. Partial word matching (O(n²) optimized)
  - Includes color codes (#FF6347 Fire, #FFFFFF Metal, etc.), Korean names (불/금/흙/나무/물), hanja characters (火/金/土/木/水), and bidirectional API↔UI conversion

**Utilities:**
- `ImageUtils` (classification): Image rotation and transformation utilities for ML model input
- `VertexUtils`: Coordinate rotation and transformation helpers for bounding box coordinates

**Utility Components** (Helper classes and managers)

- `PendingCollectionManager`: Manages pending element collections in `SharedPreferences` for session persistence; ensures collection data survives AR session closure
- `CustomToast`: Enhanced toast notifications with consistent styling for error/success feedback
- `ImageUtils` (common): Image manipulation utilities including rotation, scaling, and format conversion

**Constants & Configuration** (2 files)

- `AppColors`: Centralized color constants for Five Elements (wood/fire/earth/metal/water) and UI colors with helper methods for color conversion by name/stem/branch
- `AppConstants`: Numeric and timing constants (collection targets, animation durations, permission codes, notification timing)

---
The diagram shows clear separation of concerns with dependencies flowing through ViewModels and service layers, maintaining loose coupling between UI and data layers. The architecture demonstrates:

1.  **AR Pipeline Integration (Composite Pattern):** `ARFragment` → `ARRenderer` → `CompositeRenderer` → (`VLMObjectDetector` | `MLKitObjectDetector`) → `ElementMapper` → `ObjectRendererComponent` → `ObjectRender` → `SampleRender`
2.  **Fortune Display Flow:** `FortuneViewModel` → `FortuneCardView` (with `FortuneTtsManager`, fortune image) → `TodaySajuPaljaView`
3.  **Authentication Chain:** `SignInFragment` → `RetrofitClient` (with `AuthInterceptor`, auto token refresh) → `MainActivity`
4.  **Collection System:** `ARFragment` (press-and-hold scan) → `VLMObjectDetector` (async classification) → `PendingCollectionManager` → `S3UploadService` → `Api.collectElement()`
5.  **Notification Pipeline:** `FortunaFirebaseMessagingService` → `NotificationManager` → `NotificationReceiver` (`AlarmManager`)
6.  **VLM Pipeline:** Camera Frame → `YuvToRgbConverter` → `VLMObjectDetector` (center crop) → `SmolVLMManager` (64px downscale) → Kotlin Flow streaming → `ElementMapper`

The architecture supports testability, maintainability, and scalability through well-defined boundaries between presentation, domain, and data layers, with **85 total source files (70 Kotlin, 15 Java)** organized across 12 main packages.

```mermaid
classDiagram
    direction TB

    %% Presentation Layer
    class MainActivity {
        +NavController navController
        +setupNavigation()
    }
    class FortuneViewModel {
        +fortune: StateFlow
        +loadFortune()
    }
    class ARFragment {
        +ArSession session
        +VLMObjectDetector detector
        +onScanPressed()
    }

    %% Domain Layer
    class FortuneRepository {
        +getDailyFortune()
        +collectElement()
    }
    class VLMObjectDetector {
        +SmolVLMManager vlm
        +detectObject(bitmap)
    }
    class SmolVLMManager {
        +Flow~String~ stream
        +processImage(bitmap)
    }

    %% Data Layer
    class Api {
        <<interface>>
        +getFortune()
        +collectElement()
        +uploadImage()
    }
    class RetrofitClient {
        +AuthInterceptor interceptor
        +create()
    }
    class S3UploadService {
        +uploadToS3(file)
    }

    %% AR Components
    class RenderComponent {
        <<interface>>
        +render(pose)
    }
    class ChakraRenderComponent {
        +ModelRenderable model
        +render(pose)
    }
    class ConfigurableDetectorFactory {
        +create(config)
    }

    MainActivity --> FortuneViewModel
    MainActivity --> ARFragment
    FortuneViewModel --> FortuneRepository
    ARFragment --> VLMObjectDetector
    VLMObjectDetector --> SmolVLMManager
    FortuneRepository --> Api
    Api <|.. RetrofitClient
    ARFragment --> RenderComponent
    RenderComponent <|.. ChakraRenderComponent
    VLMObjectDetector <.. ConfigurableDetectorFactory
    ARFragment --> S3UploadService
```


### 2.2.2 Backend Class Diagram

The following class diagram illustrates the backend architecture built with Django REST Framework (Django 5.2.6+, DRF 3.16.1+), organized into distinct layers following clean architecture principles. The architecture is structured into five main layers with **67 Python source files**:

**Models Layer** (Data/Database Entities)
- **User** (user/models.py): Custom user model extending `AbstractUser` with email as identifier, Google OAuth fields (`google_id`), profile (`nickname`, `gender`, `profile_image`), Saju fields (`birth_date_solar`, `birth_date_lunar`, `solar_or_lunar`, `birth_time_units`, Four Pillars: `yearly_ganji`, `monthly_ganji`, `daily_ganji`, `hourly_ganji`), and `deleted_at` for soft delete support. Key methods: `saju()`, `set_birth_date_and_calculate_saju()`, `soft_delete()`, `update_profile_completeness_status()`.
- **ChakraImage** (core/models.py): Stores uploaded photos with metadata (user FK, `chakra_type`, `date`, `timestamp`) and extracted EXIF data (`latitude`, `longitude`, `device_make`, `device_model`). Indexed on `[user, date]` and `[user, timestamp]`.
- **FortuneResult** (core/models.py): Caches generated fortune predictions. Includes user FK, `for_date`, Gapja info (`gapja_code`, `gapja_name`, `gapja_element`), JSONFields for `fortune_data` (AI content) and `fortune_score` (entropy-based), `fortune_image` (AI-generated visualization), and `status` field ('pending'→'processing'→'completed'). Unique constraint on `['user', 'for_date']`.
- **Custom Managers** (user/managers.py): `ActiveUserManager` (filters out soft-deleted users via `deleted_at__isnull=True`) and `UserManager` (handles user creation including `create_user_from_google_oauth()`).

**Serializers Layer** (Data Transformation)
- **Authentication Serializers**: `GoogleLoginSerializer` (handles Google OAuth ID token validation) and `UserProfileUpdateSerializer` (manages profile updates and Saju recalculation).
- **Core Serializers** (core/serializers.py): A comprehensive set of serializers for Saju (Stem, Branch, Ganji), Fortune (FortuneScore, AIResponse, FortuneResult), Image (ChakraImage, PresignedURL), and various API Response models.

**Services Layer** (Business Logic)
- **FortuneService** (core/services/fortune.py, ~1017 lines): Core orchestration service. Key methods: `get_user_saju_info()`, `calculate_day_ganji()`, `calculate_fortune_balance()` (entropy-based scoring 0-100 across 16 elements), `analyze_saju_compatibility()`, `generate_fortune_with_ai()` (OpenAI structured output with Pydantic models), `generate_fortune_image_with_ai()` (**Google Gemini 2.5 Flash** for 4-panel comic generation with 2:3 aspect ratio, incorporating character images from `/core/static/characters/`), `get_character_file_path()`. **Completion Images**: 25 pre-generated images in `/core/static/complete/result_{user_element}_{needed_element}.png` shown when user collects 5+ elements.
- **ImageService** (core/services/image.py): Handles all photo upload and storage operations. Generates S3/MinIO presigned URLs for direct client uploads (5-minute expiration), extracts EXIF data (GPS, timestamp, device info), and saves image records. Configurable via `USE_S3` setting.
- **DaewoonCalculator** (core/services/daewoon.py): Calculates Daewoon (大運, major life cycles) including `calculate_daewoon_direction()` (forward/backward based on gender and yearly yin-yang), `calculate_daewoon_starting_age()`, and `calculate_daewoon()` (current GanJi pillar). Uses `astronomy-engine` for solar term calculations.

**Async Task Processing** (core/tasks.py)
- **ThreadPoolExecutor** approach (not Celery): `FORTUNE_WORKER_POOL` with max 5 concurrent workers
- Key functions: `schedule_fortune_generation()`, `generate_fortune_sync()`, `update_fortune_sync()`, `schedule_fortune_update()`
- Status tracking via FortuneResult.status ('pending' → 'processing' → 'completed')

**Views Layer** (API Endpoints)
- **Authentication Views** (user/views.py): `GoogleAuthView` (POST for login/signup, issues JWT, handles re-registration after soft deletion), `CustomTokenRefreshView`, `CustomTokenVerifyView`, and `LogoutView` (blacklists refresh token).
- **User Management Views** (user/views.py): `UserProfileView` (GET/PATCH for profile retrieval/updates, triggers Saju recalculation, invalidates existing fortune results on Saju changes, includes chakra collection status in GET) and `UserDeletionView` (DELETE for soft deletion).
- **Core Business Views** (core/views.py):
  - `ChakraImageViewSet`: RESTful endpoints for image management including: `presigned-url` (S3 upload URL), `collect` (record collection), `collection-status`, `needed-element`, `today-progress`, `monthly-history`, `element-focused-history`.
  - `FortuneViewSet`: Handles fortune generation via `@action today` (GET), which retrieves from `FortuneResult` cache or triggers async generation via `schedule_fortune_generation()`. **Completion Detection**: `get_user_element_en()` helper extracts user's 일간 (daily stem) to determine their element. If `ChakraImage.count(user, date, needed_element) >= 5`, returns completion image (`result_{user_element}_{needed_element}.png`) instead of regular fortune image.

**Management Commands** (core/management/commands/)
- `generate_daily_fortunes`: Pre-generate fortunes for all active users. Options: `--workers N`, `--dry-run`, `--user-id N`, `--date YYYY-MM-DD`. Skips image generation in batch mode (`generate_image=False`). Typically scheduled for 10 PM daily.
- `generate_fortune_images`: Generate only images for existing FortuneResult records. Options: `--workers N`, `--skip-existing`, `--user-id N`, `--date YYYY-MM-DD`. Used for backfilling images after fortune generation.

**Middleware** (core/middleware.py)
- `TestAuthenticationMiddleware`: Supports `X-Test-User-Id` header for development/testing. Only active when `DEVELOPMENT_MODE=True` or `TESTING_MODE=True`.

#### Key Architectural Patterns

1.  **Layered Architecture**: Clear separation between Models, Serializers, Services, and Views with unidirectional dependency flow (Views → Serializers → Services → Models).
2.  **Service Layer Pattern**: Business logic encapsulated in dedicated services (FortuneService, ImageService, DaewoonCalculator) ensuring separation of concerns.
3.  **Soft Delete Pattern**: Users are soft-deleted via `deleted_at` timestamp with custom managers filtering deleted records. Re-registration allowed.
4.  **Database Caching Pattern**: `FortuneResult` model acts as a cache to avoid repeated expensive AI API calls.
5.  **Async Processing Pattern**: ThreadPoolExecutor (max 5 workers) for background fortune generation with status tracking.
6.  **Domain-Driven Design**: Traditional Korean fortune concepts (Saju, GanJi, Five Elements, Daewoon, 60 Gapja cycle) modeled as domain value objects in `saju_concepts.py`.
7.  **AI Integration**: OpenAI GPT-4o with structured output (Pydantic models) for consistent, type-safe AI fortune generation. **Google Gemini 2.5 Flash** for 4-panel comic fortune visualization (replaced DALL-E). OpenAI Realtime API for high-quality TTS streaming on Android.
8.  **Direct-to-Cloud Upload**: S3/MinIO presigned URLs (5-min expiration) enable direct client uploads, reducing server load.
9.  **Permission Abstraction**: `DevelopmentOrAuthenticated` permission class allows flexible auth behavior across environments.
10. **Entropy-Based Scoring**: Fortune balance calculated using entropy scoring (0-100) across 16 elements from user's Saju, current date's Saju, and Daewoon.

#### URL Routing Summary

**Core URLs** (`/api/`):
- `chakras/`, `fortunes/` - ViewSet routes
- `chakra/upload-url/`, `chakra/collect/`, `chakra/collection-status/`, `chakra/needed-element/`, `chakra/today-progress/`, `chakra/monthly-history/`, `chakra/element-focused-history/`
- `fortune/today/` - Supports optional `?date=YYYY-MM-DD` parameter for date-specific fortune retrieval. Returns `fortune_image_url` pointing to completion image when 5+ elements collected

**User URLs** (`/api/user/`):
- `auth/google/`, `auth/refresh/`, `auth/verify/`, `auth/logout/`
- `profile/`, `delete/`

**Documentation** (`/api/`):
- `schema/` (OpenAPI), `docs/` (Swagger UI), `redoc/` (ReDoc)

```mermaid
classDiagram
    direction TB

    %% Models
    class User {
        +email: EmailField
        +google_id: CharField
        +nickname: CharField
        +gender: CharField
        +birth_date_solar: DateField
        +birth_date_lunar: DateField
        +yearly_ganji: CharField
        +monthly_ganji: CharField
        +daily_ganji: CharField
        +hourly_ganji: CharField
        +deleted_at: DateTimeField
        +saju() Saju
        +set_birth_date_and_calculate_saju()
        +soft_delete()
    }

    class FortuneResult {
        +user: ForeignKey
        +for_date: DateField
        +gapja_code: IntegerField
        +fortune_data: JSONField
        +fortune_score: JSONField
        +fortune_image: ImageField
        +status: CharField
    }

    class ChakraImage {
        +user: ForeignKey
        +image: ImageField
        +chakra_type: CharField
        +date: DateField
        +latitude: FloatField
        +longitude: FloatField
    }

    %% Services
    class FortuneService {
        +get_user_saju_info()
        +calculate_day_ganji()
        +calculate_fortune_balance()
        +generate_fortune_with_ai()
        +generate_fortune_image_with_ai()
    }

    class ImageService {
        +generate_upload_presigned_url()
        +generate_view_presigned_url()
        +extract_metadata_from_image()
    }

    class DaewoonCalculator {
        +calculate_daewoon_direction()
        +calculate_daewoon_starting_age()
        +calculate_daewoon()
    }

    %% Views
    class GoogleAuthView {
        +post() JWT tokens
    }

    class UserProfileView {
        +get() UserProfile
        +patch() Updated profile
    }

    class FortuneViewSet {
        +today() FortuneResult
    }

    class ChakraImageViewSet {
        +presigned_url()
        +collect()
        +collection_status()
        +monthly_history()
    }

    %% Tasks
    class AsyncTasks {
        +schedule_fortune_generation()
        +generate_fortune_sync()
        +FORTUNE_WORKER_POOL
    }

    %% Relationships
    User "1" --> "*" FortuneResult
    User "1" --> "*" ChakraImage
    FortuneService --> FortuneResult
    FortuneService --> DaewoonCalculator
    FortuneService --> User
    ImageService --> ChakraImage
    FortuneViewSet --> FortuneService
    FortuneViewSet --> AsyncTasks
    ChakraImageViewSet --> ImageService
    UserProfileView --> User
    GoogleAuthView --> User
```

### 2.2.3 DB Model

#### Complete Database Schema

This diagram shows the complete database schema centered around the `fortuna_users` table with its relationships to Django authentication tables and core service tables. The database design follows Django's authentication framework while extending it with custom fields for Fortuna's Korean traditional fortune-telling (Saju) requirements.

**fortuna_users** (Main user table)
- **Authentication & Identity Fields**: id (bigint, PK), password (varchar128), username (varchar150, unique), email (varchar254, unique), google_id (varchar100, unique, nullable)
- **User Profile Information**: first_name (varchar150), last_name (varchar150), nickname (varchar20, unique, nullable), profile_image (varchar500, nullable), gender (varchar1, nullable)
- **Status Flags**: is_superuser (boolean), is_staff (boolean), is_active (boolean), is_profile_complete (boolean)
- **Saju (Four Pillars) Calculation Data**:
  - birth_date_solar (date, nullable) - Solar calendar birth date (used for Saju calculations)
  - birth_date_lunar (date, nullable) - Lunar calendar birth date (converted from/to solar)
  - solar_or_lunar (varchar10, nullable) - Calendar type user selected ('solar' or 'lunar')
  - birth_time_units (varchar10, nullable) - Traditional Korean time units (십이시)
- **Calculated Four Pillars (사주팔자)**: yearly_ganji (varchar2), monthly_ganji (varchar2), daily_ganji (varchar2), hourly_ganji (varchar2) - all nullable
- **Timestamps**: date_joined, created_at, updated_at, last_login (all timestamp with time zone), deleted_at (timestamp with time zone, nullable) - supports soft delete

**core_chakraimage** (Photo uploads with Five Elements metadata)
- **Primary key**: id (bigint)
- **Foreign Key**: user_id (bigint, FK to fortuna_users)
- **Image Data**: image (varchar100, nullable), chakra_type (varchar50) - 'wood', 'fire', 'earth', 'metal', 'water'
- **EXIF Metadata**: date (date), timestamp (timestamp w/ time zone), latitude (double precision, nullable), longitude (double precision, nullable), device_make (varchar100, nullable), device_model (varchar100, nullable)
- **Timestamps**: created_at (timestamp w/ time zone, auto)

**core_fortuneresult** (Generated fortune predictions cache)
- **Primary key**: id (bigint)
- **Foreign Key**: user_id (bigint, FK to fortuna_users)
- **Date**: for_date (date) - Unique with user_id
- **Gapja (60-year cycle) Information**: gapja_code (integer), gapja_name (varchar10), gapja_element (varchar5)
- **Fortune Content (JSONB)**:
  - fortune_data (jsonb) - AI-generated content (summary, balance_description, guidance)
  - fortune_score (jsonb, nullable) - Entropy-based balance score and element distribution
- **Fortune Image**: fortune_image (ImageField, nullable) - AI-generated visualization stored in `fortunes/%Y/%m/%d/`
- **Status Tracking**: status (varchar20) - 'pending', 'processing', 'completed'
- **Timestamps**: created_at, updated_at (timestamp w/ time zone, auto)

**auth_group** (Django authentication groups)
- **Primary key**: id (integer)
- **Fields**: name (varchar150) - Group name

**auth_permission** (Django permissions)
- **Primary key**: id (integer)
- **Fields**: name (varchar255), content_type_id (integer, FK), codename (varchar100)

**fortuna_users_groups** (User-Group junction table)
- **Primary key**: id (bigint)
- **Foreign Keys**: user_id (bigint, FK to fortuna_users), group_id (integer, FK to auth_group)

**fortuna_users_user_permissions** (User-Permission junction table)
- **Primary key**: id (bigint)
- **Foreign Keys**: user_id (bigint, FK to fortuna_users), permission_id (integer, FK to auth_permission)

```mermaid
erDiagram
    fortuna_users {
        bigint id PK
        varchar email UK
        varchar google_id UK
        varchar nickname UK
        varchar profile_image
        varchar gender
        boolean is_profile_complete
        date birth_date_solar
        date birth_date_lunar
        varchar solar_or_lunar
        varchar birth_time_units
        varchar yearly_ganji
        varchar monthly_ganji
        varchar daily_ganji
        varchar hourly_ganji
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    core_chakraimage {
        bigint id PK
        bigint user_id FK
        varchar image
        varchar chakra_type
        date date
        timestamp timestamp
        float latitude
        float longitude
        varchar device_make
        varchar device_model
        timestamp created_at
    }

    core_fortuneresult {
        bigint id PK
        bigint user_id FK
        date for_date
        integer gapja_code
        varchar gapja_name
        varchar gapja_element
        jsonb fortune_data
        jsonb fortune_score
        varchar fortune_image
        varchar status
        timestamp created_at
        timestamp updated_at
    }

    fortuna_users ||--o{ core_chakraimage : "uploads"
    fortuna_users ||--o{ core_fortuneresult : "receives"
```
---
# 3. Technical Specification

## 3.1 On-device VLM


### 3.1.1 Overview

Fortuna uses an on-device Vision-Language Model (VLM) to classify real-world objects into the Five Elements (목/화/토/금/수). 
This enables efficient real-time AR interactions that scale.

**Key Specifications:**
| Component | Details |
|-----------|---------|
| Base Model | SmolVLM2-500M-Video-Instruct (HuggingFace) |
| Fine-tuned Model | `smolvlm_element_descriptive_q8.gguf` (436.8MB, Q8 quantization) |
| Vision Encoder | `mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf` (108.8MB) |
| Runtime | llama.cpp (C++ inference engine) |
| Platform | Android ARM64 via JNI |

---

### 3.1.2 Model Training Pipeline

**📁 Training Environment:**
- **Framework**: PyTorch with LoRA (Low-Rank Adaptation)
- **Dataset**: Custom instruction-tuning dataset built from COCO images + GPT-4o generated labels
- **Tracking**: Weights & Biases (W&B) for experiment tracking
- **Output**: GGUF format for llama.cpp compatibility

**Fine-Tuning Process:**
1. **Dataset Construction**: COCO dataset images labeled with Five Elements categories using GPT-4o
2. **LoRA Fine-Tuning**: Efficient parameter-efficient fine-tuning on SmolVLM2-500M baseline
3. **Quantization**: Q8 quantization for mobile deployment (reduces model size while maintaining accuracy)
4. **Validation**: Element classification accuracy verified via web dashboard (http://147.46.78.61:8002/)

**Training Prompt Template:**
```
Classify this image into one of these elements: water, land, fire, wood, metal.
```

Full Training Report is accessible [here](https://api.wandb.ai/links/bspx/y8gmfs90) as a W&B report.

<img width="654" height="505" alt="image" src="https://github.com/user-attachments/assets/b39c0588-1ff2-4c29-85b9-3a08c8ea67ab" />

---

### 3.1.3 On-Device Architecture & llama.cpp JNI Porting

**📁 Android Integration Files:**
```
app/src/main/java/com/example/fortuna_android/
├── classification/
│   └── SmolVLMManager.kt          # Singleton VLM manager with Kotlin Flow
├── jni/
│   └── LLamaAndroid.kt            # JNI bridge to native llama.cpp
└── libs/
    └── libllama.so                # Pre-compiled ARM64 native library
```

**Component Responsibilities:**

| Class | Responsibility |
|-------|----------------|
| `SmolVLMManager` | Singleton managing model lifecycle, image preprocessing, streaming inference via Kotlin Flow |
| `LLamaAndroid` | JNI wrapper providing Kotlin bindings for llama.cpp functions (load, inference, cleanup) |
| `libllama.so` | Native ARM64 library compiled from llama.cpp using Android NDK |

**Initialization Flow:**
```kotlin
// SmolVLMManager singleton initialization
SmolVLMManager.getInstance(context).apply {
    loadModel(
        modelPath = "smolvlm_element_descriptive_q8.gguf",
        mmprojPath = "mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf"
    )
}
```

Running llama.cpp on Android required significant engineering effort to bridge the C++ inference engine with Kotlin/Java through JNI (Java Native Interface).

**📁 Native Build Structure:**
```
app/src/main/
├── cpp/
│   ├── CMakeLists.txt             # CMake build configuration
│   ├── llama-android.cpp          # JNI implementation (C++ side)
│   └── llama.cpp/                  # llama.cpp source (git submodule)
│       ├── llama.h
│       ├── llama.cpp
│       ├── ggml.h
│       ├── ggml.c
│       └── ...
└── jniLibs/
    └── arm64-v8a/
        └── libllama.so            # Compiled native library (~15MB)
```

**JNI Porting Challenges & Solutions:**

| Challenge | Solution |
|-----------|----------|
| **C++ ↔ Kotlin Type Mismatch** | Custom JNI wrappers for `jstring`, `jbyteArray`, `jobject` conversion |
| **Memory Management** | Manual `NewGlobalRef`/`DeleteGlobalRef` to prevent GC issues during long inference |
| **Thread Safety** | Mutex locks for model state; inference runs on background thread |
| **Large Model Loading** | Asset streaming via `AAssetManager` instead of full file copy |
| **ARM64 Optimization** | NDK r26 with NEON SIMD intrinsics enabled |
| **Multimodal Support** | Extended JNI layer for `llava` image embedding (mmproj integration) |

**CMake Configuration (CMakeLists.txt):**
```cmake
cmake_minimum_required(VERSION 3.22.1)
project("llama-android")

# Enable ARM NEON optimizations
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 -DNDEBUG -march=armv8-a+simd")

# llama.cpp sources
add_library(llama SHARED
    llama.cpp/llama.cpp
    llama.cpp/ggml.c
    llama.cpp/ggml-alloc.c
    llama.cpp/ggml-backend.c
    llama.cpp/ggml-quants.c
    llama-android.cpp  # JNI bridge
)

target_link_libraries(llama
    android
    log
    z
)
```

**JNI Bridge Implementation (llama-android.cpp):**
```cpp
extern "C" JNIEXPORT jlong JNICALL
Java_com_example_fortuna_1android_LLamaAndroid_loadModel(
    JNIEnv *env, jobject thiz,
    jobject asset_manager,
    jstring model_path,
    jstring mmproj_path
) {
    // 1. Get AAssetManager from Java
    AAssetManager *mgr = AAssetManager_fromJava(env, asset_manager);

    // 2. Load model from assets (streaming, not copying)
    const char *model = env->GetStringUTFChars(model_path, nullptr);
    llama_model *lmodel = llama_load_model_from_asset(mgr, model);

    // 3. Load multimodal projector for image understanding
    const char *mmproj = env->GetStringUTFChars(mmproj_path, nullptr);
    clip_ctx *clip = clip_model_load_from_asset(mgr, mmproj);

    // 4. Return pointer as jlong handle
    return reinterpret_cast<jlong>(new ModelContext{lmodel, clip});
}

extern "C" JNIEXPORT jstring JNICALL
Java_com_example_fortuna_1android_LLamaAndroid_analyzeImage(
    JNIEnv *env, jobject thiz,
    jlong model_ptr,
    jbyteArray image_data,
    jstring prompt
) {
    // 1. Decode image bytes to llava format
    // 2. Run multimodal inference
    // 3. Stream tokens back via callback (for Kotlin Flow)
    // 4. Return final classification result
}
```

**Kotlin JNI Interface (LLamaAndroid.kt):**
```kotlin
class LLamaAndroid {
    companion object {
        init {
            System.loadLibrary("llama")  // Load libllama.so
        }
    }

    // Native method declarations
    external fun loadModel(
        assetManager: AssetManager,
        modelPath: String,
        mmprojPath: String
    ): Long  // Returns native pointer handle

    external fun analyzeImage(
        modelPtr: Long,
        imageData: ByteArray,
        prompt: String
    ): String

    external fun freeModel(modelPtr: Long)

    // Callback for streaming tokens
    external fun setTokenCallback(callback: (String) -> Unit)
}
```

**Build & Deployment:**
```bash
# Build native library with NDK
./gradlew :app:externalNativeBuildDebug

# Output: app/build/intermediates/cmake/debug/obj/arm64-v8a/libllama.so
# Size: ~15MB (stripped, release build)
```

---

### 3.1.4 Inference Pipeline

**Image Preprocessing:**
1. **YUV→RGB Conversion**: ARCore camera frames converted via `YuvToRgbConverter`
2. **Center Crop**: `VLMObjectDetector` crops center circle (30%-100% configurable via `setCropRatio()`)
3. **Downscaling**: Images resized to 64px on shorter side (16x faster than 256px baseline)

**Inference Flow:**
```mermaid
flowchart LR
    A[Camera Frame<br/>YUV420] --> B[YuvToRgbConverter]
    B --> C[Center Crop<br/>30-100%]
    C --> D[64px Downscale]
    D --> E[SmolVLMManager]
    E --> F[Kotlin Flow<br/>Streaming Tokens]
    F --> G[Element Result<br/>fire/water/wood/metal/earth]
```

**Streaming Inference:**
- Token generation uses **Kotlin Flow** for real-time streaming results
- Async callback pattern allows UI to remain responsive during inference
- Typical inference time: 500ms-2s depending on device capability

**Classification Output:**
```kotlin
sealed class VLMResult {
    data class Success(val element: Element) : VLMResult()
    data class Error(val message: String) : VLMResult()
    object Processing : VLMResult()
}
```

---

### 3.1.5 Integration with AR Detection

**VLMObjectDetector** coordinates between AR camera and VLM:

```kotlin
class VLMObjectDetector(private val vlmManager: SmolVLMManager) {
    private var cropRatio: Float = 0.5f  // 50% default

    fun setCropRatio(ratio: Float)  // Range: 0.3 - 1.0

    suspend fun detect(bitmap: Bitmap): Flow<DetectedObjectResult>
}
```

**Detection Pipeline (Factory Pattern):**
- `ConfigurableDetectorFactory` allows runtime switching between VLM and MLKit detectors
- VLM provides element classification; MLKit provides fast bounding box detection
- Results combined for accurate element placement in AR scene

Full flow can be described as below.
<img width="708" height="291" alt="image" src="https://github.com/user-attachments/assets/a8d08868-b7ad-4435-8828-c79e09a65914" />

---

### 3.1.6 Performance Optimization

| Optimization | Impact |
|--------------|--------|
| Q8 Quantization | 50% size reduction vs FP16, minimal accuracy loss |
| 64px Downscaling | 16x faster inference vs 256px |
| Kotlin Flow Streaming | Non-blocking UI during inference |
| Singleton Pattern | Single model instance, reduced memory footprint |
| ARM64 NEON | Hardware-accelerated vector operations |

**Memory Footprint:**
- Model loading: ~600MB peak (model + vision encoder)
- Runtime inference: ~200MB additional
- Recommended device RAM: 4GB+

---

### 3.1.7 Element Mapping

Post-inference, `ElementMapper` converts VLM output to Five Elements with multi-strategy matching:

| Priority | Strategy | Example |
|----------|----------|---------|
| 1 | Direct VLM match | "fire" → Fire |
| 2 | class.txt lookup | "candle" → Fire |
| 3 | Fuzzy substring | "fireplace" → Fire |
| 4 | Partial word match | "camp fire" → Fire |

**Element Properties:**
```kotlin
enum class Element(
    val korean: String,    // 불, 물, 나무, 금, 흙
    val hanja: String,     // 火, 水, 木, 金, 土
    val color: String      // #FF6347, #4169E1, etc.
)
```

---

### 3.1.8 VLM Accuracy/Performance Validation

- Purpose: Test on-device VLM (Object Detection & Labeling), which is difficult to cover with traditional unit or integration tests
- Framework: External validation via web dashboard and performance reports
- Scope: Verification is split into two main areas:

**Correctness Testing** 
- Verifies correct operation, detection, and labeling logic
- Tool: Independent web-based correctness test site
- Report: http://147.46.78.61:8002/

**Performance Testing**
- Verifies effectiveness, efficiency, and resource usage
- Tool: Weights & Biases (Wandb) test reports
- Report: https://api.wandb.ai/links/bspx/y8gmfs90


## 3.2 Google ARCore

### 3.2.1 ARCore Setup and Configuration

**📁 Directory Structure:**
```
app/src/main/java/com/example/fortuna_android/ui/
├── ARFragment.kt                    # Main AR UI component
├── ARSessionManager.kt              # Session management interface
├── ARCoreSessionLifecycle.kt        # Session lifecycle implementation
└── ARRenderer.kt                    # AR rendering engine
```

The project integrates Google ARCore SDK for Android through the following approach:

**Core ARCore Session Configuration**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARFragment.kt:197-233`
- **Focus Mode**: AUTO for better object detection
- **Depth Mode**: Automatically selected based on device capability (AUTOMATIC → RAW_DEPTH_ONLY → DISABLED)
- **Camera Configuration**: Back-facing camera with highest available resolution

**Session Lifecycle Management**
**Files:**
- `app/src/main/java/com/example/fortuna_android/ui/ARCoreSessionLifecycle.kt` - Main lifecycle implementation
- `app/src/main/java/com/example/fortuna_android/ui/ARSessionManager.kt` - Interface definition

The ARCore session lifecycle is managed through a dedicated `ARCoreSessionLifecycleHelper` class that implements the Android Lifecycle API pattern:

**Key Features**:
- Automatic ARCore installation request
- Camera permission handling
- Session creation, pause, resume, and destruction
- Exception handling for common ARCore errors

**Session Manager Interface** (`ARSessionManager.kt:10-41`):
```kotlin
interface ARSessionManager : LifecycleObserver {
    var exceptionCallback: ((Exception) -> Unit)?
    var beforeSessionResume: ((Session) -> Unit)?
    val sessionCache: Session?
    fun onRequestPermissionsResult(...)
    fun tryCreateSession(): Session?
}
```

**Camera Setup**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARFragment.kt:222-228`
- Back-facing camera selection
- Maximum resolution configuration for optimal object detection
- Autofocus enabled for sharp image capture

**Tracking State Handling**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARRenderer.kt:514-516`
- Frame processing only occurs when ARCore tracking state is `TRACKING`
- Graceful degradation when tracking is lost

---

### 3.2.2 3D Element-Character Assets

**3D object generation: Self-Made 3D assets**
- Initial 3D object constructed from 2D image using https://hyper3d.ai/
- Refine and cutomize 3D objects with Blender
- We manually construct 3d objects(**self-made**) by ourselves using Blender!!

**📁 Core Rendering Files:**
```
app/src/main/assets/
├── shaders/
│   ├── object.vert                  # Vertex shader for 3D objects
│   └── object.frag                  # Fragment shader for lighting & texturing
└── rendered/
    ├── fire/base.obj + texture_diffuse.png
    ├── metal/base.obj + texture_diffuse.png
    ├── earth/base.obj + texture_diffuse.png
    ├── wood/base.obj + texture_diffuse.png
    └── water/base.obj + texture_diffuse.png
```
**manufacturing 3d objects** 
<img width="753" height="451" alt="blender" src="https://github.com/user-attachments/assets/ee956e92-8698-4294-bd55-670e29cc79e8" />

**texture_diffuse.png example**  
<img width="423" height="424" alt="image" src="https://github.com/user-attachments/assets/0307ac3b-0b5a-4fc2-a4d9-e01d2968dc77" />

---

### 3.2.3 AR Rendering Architecture

**📁 Directory Structure:**
```
app/src/main/java/com/example/fortuna_android/render/
├── RenderComponent.kt               # Base component interface
├── CompositeRenderer.kt             # Composite pattern implementation
├── BackgroundRendererComponent.kt   # Camera feed rendering
├── PointCloudRendererComponent.kt   # Environment mapping
├── ObjectRendererComponent.kt       # AR objects rendering
├── ObjectRender.kt                  # Core object rendering logic
├── PointCloudRender.kt              # Point cloud rendering logic
└── RenderContext.kt                 # Shared rendering data
```

The AR rendering system uses the **Composite Design Pattern** to organize rendering components hierarchically:

**Root Structure**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARRenderer.kt:339-348`
```
AR Root
├── BackgroundRendererComponent (Camera feed)
└── 3D Scene
    ├── PointCloudRendererComponent (Environment mapping)
    └── ObjectRendererComponent (AR objects/spheres)
```

**1. Background Renderer**
- **File**: `app/src/main/java/com/example/fortuna_android/render/BackgroundRendererComponent.kt`
- **Core Logic**: `app/src/main/java/com/example/fortuna_android/common/samplerender/arcore/BackgroundRenderer.java`
- Renders live camera feed as background
- Handles depth visualization (optional)
- Updates display geometry per frame

**2. Point Cloud Renderer**
- **File**: `app/src/main/java/com/example/fortuna_android/render/PointCloudRendererComponent.kt`
- **Core Logic**: `app/src/main/java/com/example/fortuna_android/render/PointCloudRender.kt`
- Visualizes ARCore's environmental understanding
- Shows detected feature points in 3D space
- Helps users understand tracking quality

**3. Object Renderer**
- **File**: `app/src/main/java/com/example/fortuna_android/render/ObjectRendererComponent.kt`
- **Core Logic**: `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt`
- Renders interactive 3D objects (spheres) at anchor positions
- Handles animation (jumping/rotating effects)
- Manages distance-based scaling
- Element-specific visual styling


**Rendering Pipeline**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARRenderer.kt:466-535`
The rendering pipeline processes each frame through:
1. ARCore session update
2. Camera matrix calculation
3. Tracking state validation
4. Composite renderer tree traversal
5. Individual component rendering

**3D Object Positioning and Anchoring**

**Files:**
- `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt:172-187`
- `app/src/main/java/com/example/fortuna_android/ui/ARRenderer.kt:639-673`

**Anchor Position**
- Objects are positioned using ARCore Anchor system for persistent world positions
- Uses ARCore hit-testing for accurate world positioning
- Converts 2D screen coordinates to 3D world positions
- Creates persistent anchors for stable object placement
- Distance calculation for size scaling
- 3D coordinates extracted from `Pose.translation` (x, y, z in meters)
- Pose includes both position and orientation in world space

**Anchor Stability**
- Anchors remain stable across tracking interruptions
- Anchoring location pre-calculated with the analyze call, so anchor is made on initial location
- Even camera has moved during the analysis, anchoring is not effected

**Camera-Facing Billboard System**
- **File**: `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt:188-201`
- Objects automatically rotate to face the camera for optimal visibility
- Camera position extracted from calculating **inverse view matrix** transformation
- Y-axis rotation calculated using `atan2(dirX, dirZ)` for horizontal facing
- Maintains object upright orientation (no tilting)

**3D Character Animation System**
- **File**: `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt:204-212`
- Objects randomly has one of the two-kind animations
- Jumping Animation (cute jumping up-and-down)
- Rotating Animation (rotating on y-axis)

**Shader-Based Rendering**

**Vertex Shader (object.vert)**
- Transforms 3D object vertices from world space to screen space
- Input: 3D position, texture coordinates, surface normals
- Output: Screen position, transformed normals, UV coordinate

**Fragment Shader (object.frag)**
- Determines the final color of each pixel
- Input: Interpolated vertex data (normals, UV coords)
- Output: Final pixel color with lighting

---

### 3.2.4 AR Session Management

The AR session is tightly integrated with Android's activity lifecycle:

**ARFragment Lifecycle** (`ARFragment.kt:736-774`):
- `onResume`: Show surface view, resume session, start background music
- `onPause`: Hide surface view, pause session, pause audio
- `onStop`: Ensure cleanup without disrupting MainActivity's ARCore management

**Session Helper Lifecycle** (`ARCoreSessionLifecycle.kt:75-102`):
- `onResume`: Check permissions, create session, configure and resume
- `onPause`: Pause ARCore session
- `onDestroy`: Properly close ARCore session and release native resources

**Permission and Installation Handling**

**Camera Permissions** (`ARCoreSessionLifecycle.kt:76-79`):
- Runtime permission requests
- Permission rationale display
- Settings redirection for denied permissions

**ARCore Installation** (`ARCoreSessionLifecycle.kt:54-64`):
- Automatic installation request through `ArCoreApk.requestInstall()`
- Graceful handling of installation pending state
- Session creation retry after installation

**Exception Management** (`ARFragment.kt:1620-1641`):
- Comprehensive error mapping for ARCore exceptions
- User-friendly error messages
- Camera access error categorization
- Graceful degradation strategies

---

### 3.2.5 UI/UX Components

**Scan Button**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/ARFragment.kt:1524-1611`
- Press-and-hold interaction for size selection
- Real-time visual feedback (30%-100% range)
- Audio feedback during interaction
- Prevents accidental scanning

**Bounding Box Overlay**
- **File**: `app/src/main/java/com/example/fortuna_android/ui/BoundingBoxOverlayView.kt`
- Transparent overlay for detection visualization
- Dynamic size preview during scanning
- Object detection result display
- VLM analysis state indication

**Audio Integration**
- **Files**: `app/src/main/java/com/example/fortuna_android/ui/ARFragment.kt:435-725`
- Background music during AR session (lines 435-520)
- Element-specific sound effects (Pokémon-style) (lines 525-642)
- Scan button interaction sounds (lines 647-684)
- VLM analysis audio feedback (lines 688-734)

---

### 3.2.6 Performance Considerations

**Rendering Performance Optimizations**

**GPU Resource Management**
- **File**: `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt:86-135`
- Meshes and textures loaded once during surface creation
- OpenGL shader compilation cached for reuse
- Depth testing enabled for proper z-ordering
- Texture clamping prevents UV coordinate artifacts
- Batch rendering where possible
- Level-of-detail based on distance
- Optimized point cloud rendering

**Matrix Calculation Efficiency**
- **File**: `app/src/main/java/com/example/fortuna_android/render/ObjectRender.kt:79-81`
- Pre-allocated transformation matrices (model, modelView, modelViewProjection)
- View and projection matrices shared across all objects

**Frustum Culling and Level Of Detail**
- Objects beyond reasonable viewing distance automatically culled
- Animation updates only when objects are visible
- Texture resolution optimized for mobile GPU performance

**Memory Optimization**:
- Anchor cleanup when objects are collected
- Texture reuse for similar objects
- Frame allocation minimization in render loop
- Background thread for heavy VLM processing

**Hardware Requirements**:
- ARCore-supported device
- Minimum Android API 28
- Sufficient RAM for VLM processing
- GPU support for OpenGL ES 3.0+

**Graceful Degradation**:
- Fallback for devices without depth support
- Reduced quality modes for older devices
- Error handling for unsupported features

**Data Throughput**:
Per Frame (60 FPS):
- Vertex data: ~50KB per object × 5 objects = 250KB
- Texture data: Cached in GPU memory (~40MB total)
- Matrix uniforms: ~200 bytes per objects
- Camera texture: ~8MB (1080p YUV)
Total GPU memory bandwidth: ~500MB/second

The GPU essentially transforms thousands of 3D vertices into millions of screen pixels through highly parallel processing, with each stage optimized for specific operations (vector math, texture sampling, rasterization) running simultaneously across hundreds of processing units.

---

### 3.2.7 Conclusion

The AR implementation in Fortuna Android demonstrates a sophisticated integration of ARCore with modern Android development practices. The use of design patterns (Composite for rendering), proper lifecycle management, and asynchronous processing creates a robust and maintainable AR experience. 

The architecture supports future extensibility through its modular design, comprehensive error handling, and clean separation of concerns between AR rendering, ML processing, and game logic.

---

# 4. Testing Plan

## 4.1 Client Testing

Unit & Integration test is performed

### Framework & Tools

- **JUnit 4** - Test runner and assertions
- **Robolectric 4.14.1** - Android unit testing without emulator (SDK 34)
- **AndroidX Test** - Android testing utilities
- **Espresso** - UI testing framework
- **MockK 1.13.12** - Kotlin-first mocking (unit + Android tests)
- **Mockito 5.7.0** - Traditional Java mocking
- **MockWebServer 4.12.0** - HTTP client testing
- **Coroutines Test 1.7.3** - Async testing utilities
- **Navigation Testing** - Fragment navigation testing (androidx.navigation:navigation-testing)
- **Fragment Testing 1.6.2** - Fragment lifecycle testing
- **Architecture Testing** - LiveData/ViewModel testing (androidx.arch.core:core-testing)

### Test Statistics

| Category | Files | Description |
|----------|-------|-------------|
| Unit Tests | 36 | JVM-based tests in `/src/test/` |
| Instrumented Tests | 32 | Device/emulator tests in `/src/androidTest/` |
| Total Test Files | 68 | Combined Android test coverage |

### Coverage Goals

- **Frontend**: 80%+ overall, excluding external VLM module (~545MB model files)


### Frontend Testing Strategy

1. Unit Tests (`/src/test/`) - **36 files**
- **Framework**: Robolectric + MockK + JUnit 4
- **Purpose**: Test individual components in isolation
- **Scope**: API layer (ApiServiceTest, AuthInterceptorTest), Classification (MLKitObjectDetectorTest, ElementMapperTest), UI components (ARRendererTest, FortuneCardViewTest, etc.), Utilities (CameraPermissionHelperTest, PendingCollectionManagerTest)
- **Mocking**: MockK for Kotlin-friendly mocking
- **Environment**: JVM-based with Robolectric SDK 34 (no emulator required)

2. Integration Tests (`/src/androidTest/`) - **32 files**
- **Framework**: AndroidX Test + Espresso + MockK Android
- **Purpose**: Test component interactions and Android-specific behavior
- **Scope**: Activities (MainActivityNavigationTest), Fragments (all major fragments), VLM (SmolVLMManagerTest, SmolVLMPerformanceTest), AR (ARRendererSimpleIntegrationTest, ARSphereCollectionIntegrationTest), Services (NotificationManagerInstrumentedTest)
- **Environment**: Real Android device/emulator

3. End-to-End Manual Tests (`/src/androidTest/aaa_e2e/`)
- **Framework**: Espresso + ARCore testing
- **Purpose**: Test complete user workflows. AR view, Anchoring, and Rendering tasks are meaningful only in real camera preview with real objects, requiring manual testing for AR Rendering logic. Extracted AR logic is automatically tested by `ARRendererTest.kt` and `ARRenderingLogicTest.kt` You should login -> navigate to AR game -> test the real world detections and effects -> logout within 90 seconds.
- **Scope**: Full app scenarios, AR functionality
- **Priority**: Runs first alphabetically, so when the integrated tests begin with real device, you should do manual test for testing AR functionalities.
- **Code**: `ARRendererE2ECoverageTest.kt`

4. VLM Tests
- **Framework**: External validation via web dashboard and performance reports
- **Purpose**: Test on-device VLM (Object Detection & Labeling), which is difficult to cover with traditional unit or integration tests
- **Scope**: Verification is split into two main areas:
  - **Correctness Testing**: Verifies correct operation, detection, and labeling logic
    - **Tool**: Independent web-based correctness test site
    - **Report**: http://147.46.78.61:8002/
  - **Performance Testing**: Verifies effectiveness, efficiency, and resource usage
    - **Tool**: Weights & Biases (Wandb) test reports
    - **Report**: https://api.wandb.ai/links/bspx/y8gmfs90

### Testing Commands
```bash
./gradlew clean
./gradlew :app:testDebugUnitTest :app:connectedDebugAndroidTest :app:jacocoFullReport
open app/build/reports/index.html
```

### Coverage Reports
- **Unit Test Coverage**: `jacocoTestReport` task
- **Android Test Coverage**: `jacocoAndroidTestReport` task
- **Combined Coverage**: `jacocoFullReport` task
- **Output**: HTML, XML reports in `app/build/reports/`
- **Exclusions**: R.class, BuildConfig, Tests, generated code, databinding, android framework

### Results
- From previous results achieving 80% coverage, coverage fell down to 20% as debugging processes had included adhoc branching logics. This is planned to be covered after iteration 5.
<img width="1187" height="400" alt="image" src="https://github.com/user-attachments/assets/ce09d3e4-f697-48da-899c-bcc0528ac71e" />
<img width="814" height="484" alt="image" src="https://github.com/user-attachments/assets/50550361-6948-4e0f-a60e-0bf40f1e31b4" />

---

## 4.2 Server Testing

### Framework & Tools
- **pytest 8.0.0+** with pytest-django and pytest-cov
- **Django TestCase** - Standard Django testing
- **unittest.mock / MagicMock** - Python mocking
- **moto 5.1.14** - AWS S3 mocking for integration tests
- **factory-boy 3.3.0+** - Test data generation
- **coverage 7.0.0+** with django-coverage-plugin 3.1.1

### Test Statistics

| Category | Files | Location |
|----------|-------|----------|
| Core Tests | 11 | `core/tests/` |
| User Tests | 2 | `user/tests/` |
| Total | 13 | Combined backend coverage |

### Coverage Goals
- **Backend**: 80%+ overall (Model: 90%, Service: 85%, View: 75%)

### Backend Testing Strategy

CI/CD testing triggered by Github Pull Request (`python-tests.yml`)

**Test Files:**
- **Core Module** (11 files):
  - `test_fortune_service.py` - FortuneService unit tests (GanJi calculations, Saju info, compatibility)
  - `test_api_endpoints.py` - API endpoint tests (image uploads, fortune retrieval)
  - `test_presigned_url.py`, `test_presigned_url_endpoints.py`, `test_presigned_url_e2e.py` - S3 presigned URL tests (mocked with moto)
  - `test_saju_calculation.py` - Traditional Korean Saju calculation tests
  - `test_fortune_balance.py` - Entropy-based fortune balance algorithm tests
  - `test_daewoon.py` - Daewoon (大運) calculation tests
  - `test_image_service.py` - Image processing service tests
  - `test_middleware.py` - TestAuthenticationMiddleware tests
  - `test_persistence.py` - Database persistence tests

- **User Module** (2 files):
  - `test_profile_update.py` - User profile update tests
  - `test_user_deletion.py` - User account soft deletion tests

**Test Approach:**
- **Models**: User model, FortuneResult, ChakraImage CRUD and validation
- **Services**: FortuneService AI integration (mocked OpenAI), Saju calculations, ImageService (mocked S3)
- **Views/API**: Authentication endpoints, fortune generation, photo upload with mocked Google OAuth 2.0
- **E2E**: Complete S3 workflow with moto @mock_aws decorator
- **Test Rules**: AAA pattern, Scenario-based, Reusing Helper Methods

### Configuration
- **Settings**: `fortuna_api.settings.testing` (SQLite in-memory, disabled migrations, MD5 hasher)
- **Coverage Config**: `.coveragerc` (source: `./fortuna_api/`, omit: migrations, tests, venv)
- **Markers**: `slow`, `integration`, `unit`

### Testing Commands
```bash
poetry run coverage run manage.py test
poetry run coverage report
poetry run coverage html
```

### Results
- Achieved 89% coverage (improved from previous 87%)
<img width="1132" height="544" alt="image" src="https://github.com/user-attachments/assets/75676a7f-398d-425d-81e3-7d985b8734c3" />


---

## 4.3 Acceptance Testing

### User Stories

1. **As a new user**, I want to sign up with Google OAuth and input my birth information (date, time, gender, nickname), so that I can receive personalized Saju-based fortune readings and missions
2. **As a registered user**, I want to view my daily fortune analysis and see which Chakras are deficient, so that I can understand what energy I need to collect today
3. **As a user on a Chakra collection mission**, I want to use AR camera with real-time object detection that displays 3D Chakra objects when appropriate items are detected, so that I can collect the deficient Chakras in an engaging way
4. **As a user collecting Chakras**, I want the system to automatically capture screenshots when I collect a Chakra, so that I can review these special moments later
5. **As a user tracking progress**, I want to view my Chakra collection progress and history with thumbnail previews of my collection moments, so that I can see which energies I've replenished and which I still need
6. **As a returning user**, I want to log in automatically with saved credentials and receive daily mission notifications, so that I can consistently engage with my fortune improvement journey
