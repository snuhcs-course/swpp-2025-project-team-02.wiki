# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-project-abstract)
- [3. Customer](#3-customer)
- [4. Competitive Landscape](#4-competitive-landscape)
- [5. Functional Requirements](#5-functional-requirements)
  - [5.1 User Stories](#51-user-stories)
- [6. Non-functional Requirements](#6-non-functional-requirements)
- [7. User Interface Requirements](#7-user-interface-requirements)
  - [7.1 Workflow](#71-workflow)
  - [7.2 Views](#72-views)

## 1. Document Revision History

| Version | Date       | Description     |
| ------- | ---------- | --------------- |
| Rev 1.0 | 2025-09-25 | Initial version |
| Rev 1.1 | 2025-10-01 | Draft           |
| Rev 2.0 | 2025-10-19 | Concept Modified|
| Rev 3.0 | 2025-11-02 | Concretize |
| Rev 4.0 | 2025-11-16 | Added Usability Feature  |
| Rev 5.0 | 2025-11-27 | Updated NFRs and user stories to match current implementation |
| Rev 6.0 | 2025-11-30 | Updated to Gemini image generation, added completion celebration, 6-page onboarding, TTS system details, ARFragment cache invalidation, aligned with UAT test cases (reset button, score +4/element, validation messages) |

## 2. Project Abstract

As of 2024, the Korean Saju (fortune-telling) market has grown to a scale of 1.4 to 3 trillion KRW. Platforms like Jeomsin have surpassed 15 million cumulative downloads and 1.64 million monthly active users (MAU). This reflects a growing interest among younger generations, especially Gen Z, who seek answers about their uncertain futures through fortune-telling. However, traditional Saju analysis remains inaccessible, relying on complex Chinese characters and abstract concepts that fail to provide practical advice.

Fortuna bridges this gap by reinterpreting Saju through engaging daily interactions and offering methods to improve one's fortune(개운) on a more micro-level. Users identify which of the 16 daily-changing attributes they lack and undertake AI-generated missions tailored to them. By completing these missions, they engage in an AR interaction to collect the "Chakra" for that attribute, thereby replenishing what they are missing. Through AR overlays and interactive elements, users capture snapshots of moments where they gathered the needed energy, transforming this process from mere data collection into an enjoyable experience. This approach encourages consistent user engagement while enabling a richer, more everyday, and participatory way to supplement one's fortune.

Fortuna applies Object Detection technology to reinterpret traditional Saju concepts like 'Ohaeng' (the Five Elements, 오행) and 'Sipsin' (the Ten Gods, 십신) in a modern context. As a result, users not only receive clear, personalized guidance that connects ancient wisdom with their modern lifestyles but are also motivated to start with a sense of enjoyment by completing missions, especially when life feels challenging.

Fortuna functions as a "daily companion," transforming traditional fortune-telling into an interactive tool that can be applied to life in a modern, micro, and everyday manner.

## 3. Customer

Our target customers are GenZ users who check their daily fortune but often find traditional Saju difficult to use.

**Primary customer segments include:**

- **Existing fortune app users**: Users who regularly check apps like Jeomsin but struggle to apply generic fortune readings (e.g., "today's lucky color: blue") to their actual daily decisions and routines
- **Casual fortune enthusiasts**: Users curious about Saju but intimidated by complex terminology and traditional interfaces
- **People feel helpless because they just check their fortunes and think they can't improve it**

Complex Chinese characters and vague explanations make it hard for them to connect daily fortune to their real life. Fortuna helps them design their daily routine more easily with clear, personalized guidance based on Korean Saju principles. Moreover, Fortuna provides opportunities for changing one's today fortune with AR element finding games.

## 4. Competitive Landscape

<img width="800" alt="Competitive Landscape" src="https://github.com/user-attachments/assets/71d6b0cb-76ab-4c7f-8fbd-e1424895ca24" />


Compared to existing Saju services, Fortuna differentiates itself by combining accessibility, depth, and micro-level solutions to bring users peace of mind. 'Jeomsin' offers short, category-based fortunes such as business, love, or study luck, which are easy to read but overly simplistic. It often stops at generic advice, like suggesting a color for the day, or provides feedback in overly macroscopic and ambiguous sentences such as, "Don't take the easy route by following the trend; find your own unique item." Posteller, on the other hand, provides detailed interpretations rooted in the Manse Calendar, but its explanations rely heavily on technical Saju concepts that are difficult for most users to understand, and it lacks everyday guidance. Similarly, Shinhan Life delivers category-based fortunes across yearly, monthly, and daily scopes, but its content remains generalized, simple to consume, and non-actionable.

Fortuna, while rooted in traditional Saju principles, provides personalized, data-driven daily guides and serves as a participatory fortune guide through "Chakra-collecting" actions using AR technology. As a game-like application, Fortuna allows users to supplement areas of deficient luck through AR interactions that make complex Saju concepts directly actionable, transforming fortune-telling from a passive act of 'reading' into an active 'daily practice.'

## 5. Functional Requirements

### 5.1 User Stories

#### 5.1.1 New User Social Account Sign-up

**User Story**
As an unregistered user, I want to link my social network service account, enter my birth date and time, pick my sex, and select calendar type (solar/lunar), so that my signup is completed.

**User Acceptance Criteria 1**

`Scenario` Successful New Sign-up
`Given` an unregistered user is on the app's launch screen.
`When` they tap a social login button, successfully authenticate with the social account, and are redirected to the additional information screen (`ProfileInputFragment`).
`And` they enter a valid nickname (max 6 characters, validated with real-time InputFilter showing error "닉네임은 최대 6자까지 입력 가능합니다").
`And` they enter a valid birth date and time via dark-themed spinners, select a sex, and choose calendar type (solar/lunar).
`And` they tap the 'Complete Sign-up' button.
`Then` `ProfileUtils.isProfileComplete()` validates all required fields are populated.
`And` the user's app account should be created and linked to their social account.
`And` they should be logged into the app and navigated to the main screen.
`And` if the app is terminated during profile input, user returns to profile input screen upon restart.

#### 5.1.2 Existing User Social Login and Auto-Login

**User Story**
As a registered user, I want to authenticate against my social network service account which is linked to the app, so that I can easily log in. Optionally, the app provides auto-login.

**User Acceptance Criteria 1**

`Scenario` Successful Login with a Linked Social Account
`Given` a registered user with a linked social account is logged out.
`When` they tap the corresponding social login button on the login screen.
`And` they successfully authenticate with the social network service.
`Then` they should be logged into the app and navigated to the main screen.

**User Acceptance Criteria 2**

`Scenario` Successful Auto-Login
`Given` a user has previously logged in and has not explicitly logged out.
`When` they completely close and then reopen the app.
`Then` they should be automatically logged in without any login procedures.
`And` they should be taken directly to the app's main screen.

**User Acceptance Criteria 3**

`Scenario` Auto-Login Fails After Explicit Logout
`Given` a user had previously logged in.
`When` they explicitly tap the 'Logout' button within the app.
`And` they subsequently close and reopen the app.
`Then` they should not be automatically logged in.
`And` they should be presented with the login screen.

#### 5.1.3 View Daily Fortune and Participate in Element Collection Missions

**User Story**
As a registered user, I want to check today's deficient energy based on my Saju (Four Pillars of Destiny) and collect Five Elements (Fire, Water, Wood, Metal, Earth) to replenish that energy.

**User Acceptance Criteria 1**

`Scenario` User receives appropriate mission when accessing AR camera based on fortune information
`Given` a user is viewing their surroundings through the AR camera lens.
`And` camera permission is granted (if not, navigates to device settings).
`When` they press and hold the collect button ("수집", 0.3s-3s for size selection).
`And` the `VLMObjectDetector` crops the center circle (configurable 30%-100%) and sends it to `SmolVLMManager`.
`And` the VLM classifies the object into one of the Five Elements (fire, water, wood, metal, earth).
`Then` a 3D element sphere with the correct texture and animations (jumping/rotating) should be rendered via `ObjectRender`.
`And` gamified message "몬스터 출현! 클릭하여 수집해보세요!" should be displayed.
`And` if detection fails (e.g., dark environment), user is informed and guided to move device.
`And` when the user taps the sphere to collect it, a photo should be captured and uploaded to S3 via presigned URL.
`And` the collection should be recorded via the `/api/chakra/collect/` endpoint.
`And` the user can reset all 3D characters by pressing the reset button ("리셋"), showing "AR 초기화 완료" message.

**User Acceptance Criteria 2**

`Scenario` User views daily fortune with Saju analysis
`Given` a logged-in user navigates to the fortune screen (Home tab or TodayFortuneFragment).
`When` the `FortuneViewModel` loads fortune data from `/api/fortune/today/`.
`Then` the user should see their Four Pillars (사주팔자) displayed via `SajuPaljaView` or `TodaySajuPaljaView` with element colors.
`And` they should see fortune score (entropy-based 0-100), deficient elements, and daily guidance.
`And` the score increments by 4 points per collected element (score can exceed 100).
`And` the AI-generated fortune image should be displayed via `FortuneCardView`.
`And` they should be able to listen to the fortune via `FortuneTtsManager` (Android native or OpenAI Realtime).
`And` when the user has collected all 5 required elements, the image changes to a celebration image with the character in a happy, cheering mood.

#### 5.1.4 Element Collection Image Management

**User Story**
As a user who has collected elements, I want to review my collection history and the photos captured during element collection.

**User Acceptance Criteria 1**

`Scenario` Photos are uploaded when user collects elements
`Given` a user has collected an element through AR interaction (tapping sphere).
`When` the element collection occurs.
`Then` `S3UploadService` should request a presigned URL via `/api/chakra/upload-url/`.
`And` the photo should be uploaded directly to S3/MinIO with multi-format support (JPEG, PNG, WebP).
`And` `PendingCollectionManager` should persist the collection in SharedPreferences until upload succeeds.
`And` the collection record should be saved via `/api/chakra/collect/` with the photo reference.

**User Acceptance Criteria 2**

`Scenario` User views monthly collection history
`Given` a user navigates to the Atom tab (`AtomFragment`).
`When` the monthly history is loaded via `/api/chakra/monthly-history/`.
`Then` the user should see a calendar grid via `CalendarAdapter` with daily collection progress indicators (checkmarks, element dots).
`And` they should be able to view element-specific collection history via `ElementHistoryDialogFragment` with `ElementHistoryAdapter`.
`And` monthly summarization table should display completion statistics.
`And` daily completion status should be displayed when all needed elements were collected.

#### 5.1.5 Daily Mission Creation Notifications

**User Story**
As a registered user, I want to check the energy I need for today and receive notifications that remind me to collect my daily elements.

**User Acceptance Criteria 1**

`Scenario` Daily fortune balance score is calculated and missions are generated when date changes
`Given` a new day has started (batch job runs at 10 PM via `generate_daily_fortunes` command).
`When` `FortuneService.calculate_fortune_balance()` computes entropy score across 16 elements (user Saju + date Saju + Daewoon).
`Then` `FortuneResult` should be created with status='pending', then async generation via ThreadPoolExecutor updates to 'completed'.
`And` the needed element for collection should be available via `/api/chakra/needed-element/`.
`And` users can be notified via FCM push notification.

**User Acceptance Criteria 2**

`Scenario` User receives scheduled daily notifications
`Given` a user has the app installed with notification permissions granted.
`When` the scheduled notification time arrives (configured via AlarmManager with `NotificationReceiver`).
`Then` `FortunaFirebaseMessagingService` should create notification channel and display reminder.
`And` tapping the notification should navigate to the fortune screen.

#### 5.1.6 First-Time User Tutorial

**User Story**
As a new user, I want to understand how to use the app through an interactive tutorial, so that I can effectively collect elements and understand the Saju system.

**User Acceptance Criteria 1**

`Scenario` User completes onboarding introduction
`Given` a user launches the app for the first time via `IntroActivity`.
`When` they view the intro screens.
`Then` they should see a series of 6 tutorial pages explaining the app concept via ViewPager2 with `IntroPagerAdapter` (IntroPage1-6ViewHolder).
`And` dot indicators should show progress through the pages (1/6, 2/6, etc.).
`And` page 4 should display animations (rotate_clockwise, fade_animation).
`And` skip button should allow bypassing remaining pages.
`And` they should be able to swipe through the pages and proceed to login via `AuthContainerActivity`.

**User Acceptance Criteria 2**

`Scenario` User receives guided Saju education during fortune generation
`Given` a user has completed profile setup and fortune is being generated for the first time.
`When` `SajuGuideNudgeOverlayFragment` appears with 3-step Pokemon-style dialogue.
`And` the user taps "가이드 보기" (View Guide) button.
`Then` `SajuGuideFragment` should open with `SajuGuideWalkthroughOverlayFragment`.
`And` the walkthrough should guide through 6 pages: 사주 → 일주 → 천간/지지 → 오행 → 사주팔자+운기 → 개운.
`And` "has_completed_saju_guide_walkthrough" SharedPreferences flag should be set on completion.

**User Acceptance Criteria 3**

`Scenario` User receives AR tutorial overlay
`Given` a user navigates to the AR element collection feature via `ARFragment`.
`When` they access the AR camera for the first time or request tutorial replay from `TodayFortuneFragment`.
`Then` `TutorialOverlayFragment` should appear with Pokemon-style dialogue overlay.
`And` `SpotlightOverlayView` should highlight specific UI elements.
`And` the tutorial should explain press-and-hold scan, element detection, sphere collection mechanics, and daily mission objectives.

**User Acceptance Criteria 4**

`Scenario` User can replay tutorials via separated buttons
`Given` a user is on `TodayFortuneFragment`.
`When` they want to re-learn about the app.
`Then` they should see two separated buttons: "사주 가이드" and "개운 튜토리얼".
`And` tapping "사주 가이드" should call `navigateToSajuGuideWithWalkthrough()` and walk through all explanations in the Guide tab.
`And` tapping "개운 튜토리얼" should reset AR tutorial flags and show `TutorialOverlayFragment`.
`And` tapping close ("닫기") button on either tutorial returns user to the main page.

#### 5.1.7 User Profile Management

**User Story**
As a registered user, I want to view and edit my profile information including birth data, so that I can keep my Saju calculations accurate.

**User Acceptance Criteria 1**

`Scenario` User views their profile
`Given` a logged-in user navigates to the Profile tab (`ProfileFragment`).
`When` the profile data is loaded via `/api/user/profile/` GET.
`Then` they should see their nickname, birth date (solar/lunar), time (십이시), gender, and Four Pillars (간지).
`And` accumulated Chakra collection statistics (목·화·토·금·수) should be displayed with element icons.
`And` clicking an element icon shows date and count of collected elements.
`And` they should have options to edit profile, logout, or delete account (soft delete).

**User Acceptance Criteria 2**

`Scenario` User edits their profile
`Given` a user is on the profile screen.
`When` they tap the edit button and open `ProfileEditFragment` or `ProfileEditDialogFragment`.
`And` they modify their birth information (date, calendar type, time units, gender).
`And` they save the changes via `/api/user/profile/` PATCH.
`Then` `UserProfileUpdateSerializer` should validate the input (nickname max 6 chars with InputFilter, uniqueness).
`And` empty nickname shows toast "닉네임을 입력해주세요", exceeding 6 chars shows "닉네임은 최대 6자까지 입력 가능합니다".
`And` `set_birth_date_and_calculate_saju()` should recalculate Four Pillars with calendar conversion.
`And` existing `FortuneResult` entries should be invalidated on Saju changes.
`And` their daily fortune calculations should reflect the new birth data.
`And` while new fortune is being generated, loading messages are shown: "운세를 생성하고 있습니다...", "AI가 당신의 사주와 오늘의 기운을 분석하고 있습니다.", "곧 맞춤형 조언을 제공해드리겠습니다."

## 6. Non-functional Requirements

|     | Requirement                   | Domain                           | Description                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ----------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Daily Fortune Calculation | AI Processing | Daily fortune and deficient energy analysis must be calculated based on the user's Saju (Four Pillars of Destiny). The system uses ThreadPoolExecutor (max 5 workers) for async generation with status tracking ('pending'→'processing'→'completed'). Fortune balance uses entropy scoring (0-100) across 16 elements including Daewoon. Batch pre-generation via `generate_daily_fortunes` management command scheduled at 10 PM. **Date-based API**: `/fortune/today/` supports optional `?date=YYYY-MM-DD` parameter for querying specific dates. Image generation handled separately via `generate_fortune_images` command. |
| 2 | Real-time Object Detection | AR & AI Processing | Object detection uses a Factory Pattern (`ConfigurableDetectorFactory`) allowing runtime switching between ML Kit (fast bounding box) and VLM (element classification). VLM-based classification runs asynchronously with immediate bounding box display and callback-based label updates. Press-and-hold scan with configurable crop ratio (30%-100%). |
| 3 | Security & Privacy | Authentication & Data Protection | Implement secure social login with Google OAuth 2.0 via `google.oauth2.id_token` verification. JWT tokens (SimpleJWT) with 1-hour access and 180-day refresh lifetime, automatic token refresh via AuthInterceptor on 401 responses. Soft delete for user accounts with re-registration support. S3/MinIO presigned URLs (5-minute expiration) for secure direct uploads. |
| 4 | AR Performance | Augmented Reality | AR interface uses Composite Design Pattern for layered rendering (background → point cloud → objects). 3D element spheres render with jumping (0.05m height) and rotating (90°/s) animations. Distance-based scaling (reference 1.5m, min scale 0.08) ensures readability. OpenGL ES 3.0 with custom vertex/fragment shaders for textured element models. |
| 5 | On-device VLM Performance | VLM Optimization | SmolVLM2 (`smolvlm_element_descriptive_q8.gguf` 436.8MB + mmproj 108.8MB, Q8 quantization) running via llama.cpp with JNI bindings. Image downscaling to 64px (16x speedup vs 256px). Kotlin Flow for streaming token generation. Multi-strategy element mapping: direct VLM match → class.txt lookup → fuzzy matching → partial word matching. |
| 6 | Push Notification Reliability | User Engagement | FCM integration via `FortunaFirebaseMessagingService` with notification channel creation. Local notifications scheduled via AlarmManager with `NotificationReceiver` BroadcastReceiver. Topic subscriptions for broadcast notifications. |
| 7 | Text-to-Speech Quality | Audio Processing | TTS via `TtsAdapter` abstraction supporting Android native (`AndroidTtsAdapter` with Korean language, customizable pitch/speed) and OpenAI Realtime API (`OpenAiRealtimeTtsAdapter`). `FortuneTtsManager` enforces single-active-text to prevent audio overlap with visual feedback (glow effects). |
| 8 | Data Persistence | Offline Support | `PendingCollectionManager` persists pending element collections in SharedPreferences for session recovery. `S3UploadService` handles async uploads with multi-format support (JPEG, PNG, WebP) and presigned URL flow. FortuneResult caching prevents repeated AI API calls. |
| 9 | Fortune Image Generation | AI Visualization | **Google Gemini 2.5 Flash** integration for 4-panel comic fortune visualization (2:3 aspect ratio) via `generate_fortune_image_with_ai()`. Character images stored in `/core/static/characters/` (wood.png, fire.png, earth.png, metal.png, water.png). Generated images stored in FortuneResult `fortune_image` field. **Completion Celebration**: 25 pre-generated images in `/core/static/complete/result_{user_element}_{needed_element}.png` shown when user collects 5+ needed elements (displays "✨기운을 모두 채웠어요!✨" with golden styling and +20 bonus points). |
| 10 | Test Coverage | Quality Assurance | Android: 80%+ coverage via JaCoCo (36 unit tests, 32 instrumented tests). Backend: 89% coverage via coverage.py (13 test files). CI/CD via GitHub Actions (`python-tests.yml`). External VLM validation via Weights & Biases reports. |
| 11 | Guided Onboarding | User Education | Multi-stage onboarding system: (1) `IntroActivity` with 6-page ViewPager2, (2) `ProfileInputFragment` with 4-step wizard and nickname validation (max 6 chars), (3) `SajuGuideNudgeOverlayFragment` during fortune generation, (4) `SajuGuideWalkthroughOverlayFragment` synchronized with 6-page guide, (5) `ElementCollectionNudgeOverlayFragment` for AR introduction. All states tracked via SharedPreferences flags. Separated tutorial buttons ("사주 가이드", "개운 튜토리얼") for replay. |


## 7. User Interface Requirements

### 7.1 First Access Screen: Sign Up Page

<img width="250" alt="First Access Screen" src="https://github.com/user-attachments/assets/c654eada-fe62-452b-af2b-b4bb9dc739b9" />

Initial login screen with Google social login option, followed by 6-page intro walkthrough (`IntroActivity` with ViewPager2) and 4-step profile wizard (`ProfileInputFragment`) for collecting user's birth date, time, gender, and nickname (max 6 characters with validation). Dark-themed spinners for date/time selection.

### 7.2 Main Screen 1 - Home Tab (Today's Fortune)

<img width="250" alt="main-tab-1" src="https://github.com/user-attachments/assets/7c5ab03f-0722-402a-8f66-923547f13dee" />

Main screen (`TodayFortuneFragment`) displaying detailed analysis about today's fortune with AI-generated 4-panel comic image and TTS speaker icons. Shows fortune score (increments +4 per collected element), deficient elements, and daily guidance.
- **"오늘의 기운 보충하러가기" button**: Navigates to AR game (shows home tutorial overlay for first-time users, direct navigation for returning users). If fortune is not yet generated, shows toast "운세 생성이 완료되면 이용 가능합니다".
- **Two separated tutorial buttons**: "사주 가이드" (navigates to Saju Guide with walkthrough) and "개운 튜토리얼" (replays AR tutorial).
- **Completion celebration**: When 5+ elements collected, displays "기운을 모두 채웠어요!" with golden styling and celebration image showing character in happy, cheering mood.

### 7.3 Main Screen 2 - Guide Tab (Saju Explanation)

<img width="250" alt="main-tab-2" src="https://github.com/user-attachments/assets/1aed80c2-5d24-4c91-9b0c-c6baf6416728" />
<img width="250" alt="main-guide-with-walkthrough" src="https://github.com/user-attachments/assets/04d471f2-5371-44d0-9add-b191d3c90258" />

Educational 6-page guide (`SajuGuideFragment`) about the Saju system with ViewPager2 and dot indicators. For first-time users, `SajuGuideWalkthroughOverlayFragment` provides synchronized page-by-page explanations covering: 사주 → 일주 → 천간/지지 → 오행 → 사주팔자+운기 → 개운. Helps users understand why they need to participate in AR element collection.

### 7.4 Main Screen 3: AR Game Tab (Chakra Collection Game) 

<img width="250" alt="main-tab-3" src="https://github.com/user-attachments/assets/b830a069-65cb-4276-91e5-2e2233ac0120" />

AR camera interface (`ARFragment`) with VLM-powered object detection. Press-and-hold "수집" button with configurable crop ratio (30%-100%). When element detected, 3D sphere with jumping/rotating animations appears with gamified message "몬스터 출현! 클릭하여 수집해보세요!". First-time users see `TutorialOverlayFragment` with Pokemon-style dialogue and `SpotlightOverlayView` highlighting UI elements. Photos auto-captured on collection and uploaded to S3.
- **Collection feedback**: Required element shows "수집 완료!" with long vibration; non-required shows short vibration with "XX는 더 이상 필요하지 않아요".
- **Reset button**: "리셋" button clears all 3D characters with "AR 초기화 완료" message.
- **On quest completion (5 elements)**: Shows "목표 달성 완료" message, invalidates `FortuneViewModel` cache to refresh home screen with celebration image. User can continue playing or press back to exit.

### 7.4 Main Screen 4: History Tab (Monthly Chakra Collection History) 

<img width="250" alt="main-tab-4" src="https://github.com/user-attachments/assets/5d2d727c-ca1b-488e-9ab5-9bd1b71f89ec" />

Monthly collection history (`AtomFragment`) with calendar grid (`CalendarAdapter`) showing daily progress indicators: checkmarks for completion, element-colored dots for partial collection. `ElementHistoryDialogFragment` provides element-specific collection details. Monthly summarization table displays completion statistics. Data loaded via `/api/chakra/monthly-history/`.

### 7.5 Main Screen 5: Profile Tab

<img width="250" alt="main-tab-5" src="https://github.com/user-attachments/assets/8040bf1b-e8d2-4b07-9197-2188a988f735" />

User profile (`ProfileFragment`) showing nickname (max 6 chars), birth information (Saju details with Four Pillars 간지), and accumulated Chakra collection statistics (목·화·토·금·수). Edit via `ProfileEditFragment` with dark-themed spinners and validation. Soft delete account option. Data managed via `/api/user/profile/`.
