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
| Rev 7.0 | 2025-12-07 | Updated bug fix, User experience Improvement, Finalize Document |

## 2. Project Abstract

As of 2024, the Korean Saju (fortune-telling) market has grown to a scale of 1.4 to 3 trillion KRW. Platforms like Jeomsin have surpassed 15 million cumulative downloads and 1.64 million monthly active users (MAU). This reflects a growing interest among younger generations, especially Gen Z, who seek answers about their uncertain futures through fortune-telling. However, traditional Saju analysis remains inaccessible, relying on complex Chinese characters and abstract concepts that fail to provide practical advice.

Fortuna bridges this gap by reinterpreting Saju through engaging daily interactions and offering methods to improve one's fortune(개운) on a more everyday-life-level. Users identify which of the 5 elements (목화토금수) they lack everyday - which is based on a score calculated with 16 cells of 12간지. And they are guided to collect the lacking element by finding relevant objects around using AR game to make the daily fortune better. By completing these missions, they engage in an AR interaction to collect the "Chakra" for that attribute, thereby replenishing what they are missing. Through AR overlays and interactive elements, users capture snapshots of moments where they gathered the needed energy, transforming this process from mere data collection into an enjoyable experience. This approach encourages consistent user engagement while enabling a richer, more everyday, and participatory way to supplement one's fortune.

Fortuna applies Object Detection technology to reinterpret traditional Saju concepts like 'Ohaeng' (the Five Elements, 오행) and 'Sipsin' (the Ten Gods, 십신) in a modern context. As a result, users not only receive clear, personalized guidance that connects ancient wisdom with their modern lifestyles but are also motivated to start with a sense of enjoyment by completing missions, especially when life feels challenging.

Fortuna functions as a "daily companion," transforming traditional fortune-telling into an interactive tool that can be applied to life in a modern, micro, and everyday manner.

## 3. Customer

Our target customers are GenZ users who check their daily fortune but often find traditional Saju difficult to use. This is why we focused on amusement of app itself, cuteness of the AR characters, and interactions between users and the app.

**Primary customer segments include:**

- **Existing fortune app users**: Users who regularly check apps like Jeomsin(점신) but struggle to apply generic fortune readings to their actual daily decisions and routines(e.g., "today's lucky color: blue").
- **Casual fortune enthusiasts**: Users curious about Saju but intimidated by complex terminology and traditional interfaces
- **People feel helpless because they just check their fortunes and think they can't improve it**

Complex Chinese characters and vague explanations make it hard for them to connect daily fortune to their real life. Fortuna helps them design their daily routine more easily with clear, personalized guidance based on Korean Saju principles. Moreover, Fortuna provides opportunities for changing one's today fortune with AR element finding games.

## 4. Competitive Landscape

<img width="800" alt="Competitive Landscape" src="https://github.com/user-attachments/assets/71d6b0cb-76ab-4c7f-8fbd-e1424895ca24" />


Compared to existing Saju services, Fortuna differentiates itself by combining accessibility, depth, and micro-level solutions to bring users peace of mind. 'Jeomsin' offers short, category-based fortunes such as business, love, or study luck, which are easy to read but overly simplistic. It often stops at generic advice, like suggesting a color for the day, or provides feedback in overly macroscopic and ambiguous sentences such as, "Don't take the easy route by following the trend; find your own unique item." Posteller, on the other hand, provides detailed interpretations rooted in the Manse Calendar, but its explanations rely heavily on technical Saju concepts that are difficult for most users to understand, and it lacks everyday guidance. Similarly, Shinhan Life delivers category-based fortunes across yearly, monthly, and daily scopes, but its content remains generalized, simple to consume, and non-actionable.

Comparing to LLMs, such as ChatGPT, Google Gemini, and Claude, they even cannot calculate the Saju accurately due to lack of knowledge about the ancient Asian-culture-based concept 'Saju'. Wrong calculation can make absolutely different fortune and wrong individualization to user, which can harm the user experience.

Fortuna, while rooted in traditional Saju principles, provides personalized, data-driven daily guides and serves as a participatory fortune guide through "Chakra-collecting" actions using AR technology with absolute accuracy of Saju. Moreover, as a game-like application, Fortuna allows users to supplement areas of deficient luck through AR interactions that make complex Saju concepts directly actionable, transforming fortune-telling from a passive act of 'reading' into an active 'daily practice.'

## 5. Functional Requirements

### 5.1 User Stories

#### 5.1.1 New User Social Account Sign-up

**User Story**
As a new user who wants personalized daily fortunes, I want to sign up quickly, enter the required information for fortune telling, and learn the overall concept of the application so that I can understand how to use the app effectively.

**User Acceptance Criteria 1**

`Scenario` Successful New Sign-up with Google Account
`Given` an unregistered user is on the app's launch screen.
`When` they tap "Login with Google Account" button and successfully authenticate with the Google account.
`Then` they should be redirected to the profile input screen (`ProfileInputFragment`).

**User Acceptance Criteria 2**

`Scenario` Profile Input Validation - Nickname Length
`Given` the profile input screen is displayed.
`When` they enter a nickname exceeding 6 characters (e.g., "테스터테스터다").
`Then` the system should fail to proceed and display warning message "닉네임은 최대 6자까지 입력 가능합니다" (validated with real-time InputFilter).

**User Acceptance Criteria 3**

`Scenario` Profile Input Persistence After App Termination
`Given` the profile input screen is displayed.
`When` the user turns off the app while inputting information.
`Then` the user should navigate to profile input screen when they turn on the app again.

**User Acceptance Criteria 4**

`Scenario` Complete Profile Setup and Navigate to Tutorial
`Given` the profile input screen is displayed with valid inputs (Nickname: "테스터", Birth: 2001-03-24 양력, Gender: 남성, Time: 자시).
`When` they fill in all user information and click '프로필 저장' button.
`Then` `ProfileUtils.isProfileComplete()` validates all required fields are populated.
`And` the user's app account should be created and linked to their social account.
`And` they should land on the saju tutorial overlay page (on main page) with message "운세가 생성되는 동안 사주 가이드를 둘러보세요!".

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
As a user who checks my fortune every day, I want to view today's fortunes so that I can understand how my fortune is today.

**User Acceptance Criteria 1**

`Scenario` View Daily Fortune with Saju Analysis
`Given` a logged-in user navigates to the fortune screen ('홈(운세)' tab or TodayFortuneFragment).
`And` fortune data has been generated at the server-side.
`When` the `FortuneViewModel` loads fortune data from `/api/fortune/today/`.
`Then` the user should see the needed element displayed in the middle of the screen (e.g., "목 木") with description "목의 기운을 모아 균형 잡으세요!".
`And` AR game collection status in "오늘 보충한 기운" section should be displayed with initial value of 0.
`And` daily fortune score (entropy-based 0-100) should be shown.
`And` the user should see their Four Pillars (사주팔자) displayed via `SajuPaljaView` or `TodaySajuPaljaView` with element colors.
`And` they should see fortune score, deficient elements, and daily guidance.

**User Acceptance Criteria 2**

`Scenario` View Detailed Fortune Information
`Given` fortune descriptions are displayed in the Main Tab.
`When` the user scrolls down a little bit.
`Then` they should see "오늘의 오행 균형" and "당신의 운세를 좋게 만드는 방법" sections with AI-generated image & text.
`And` the AI-generated fortune image should be displayed via `FortuneCardView` (e.g., cartoon of fire character harmonizing with wood elements).
`And` they should be guided by AI with their daily fortune and methods to strengthen their luck for the day.

**User Acceptance Criteria 3**

`Scenario` View Saju Tables and Fortune Elements
`Given` fortune descriptions are displayed in the Main Tab.
`When` the user scrolls down to '오늘의 운기' section and '당신의 사주팔자' section.
`Then` two 4x2 tables should be displayed with 간지:
- 오늘의 운기 (대운/세운/월운/일운)
- 당신의 사주팔자 (연주/월주/일주/시주)

**User Acceptance Criteria 4**

`Scenario` Listen to Fortune Audio Explanation
`Given` the user is on the fortune screen with fortune data loaded.
`When` the user clicks the speaker icon at "오늘의 오행 균형" or "당신의 운세를 좋게 만드는 방법".
`Then` fun audio explanation for the fortune should be played automatically via `FortuneTtsManager` (Android native or OpenAI Realtime).

**User Acceptance Criteria 5**

`Scenario` Stop Fortune Audio Narration
`Given` the app is narrating the explanation of the daily fortune.
`When` the user clicks the big circular speaker icon at the bottom of "당신의 운세를 좋게 만드는 방법" (="운세 듣기" modal).
`Then` audio explanation should stop.

**User Acceptance Criteria 6**

`Scenario` Fortune Score Updates with Element Collection
`Given` the user has collected some of the required elements through the AR game.
`When` they come back to the Main Tab.
`Then` the score should increment by 4 points per collected element.
`And` the score can exceed 100 points (to please users).

**User Acceptance Criteria 7**

`Scenario` Celebration Image After Complete Collection
`Given` the user has collected all 5 required elements through the AR game.
`When` they come back to the Main Tab.
`Then` the image should change to a celebration image with the character in a happy, cheering mood.

#### 5.1.4 AR Element Collection Gameplay

**User Story**
As a user who wants to actively improve my fortune, I want to collect required 오행 elements through AR Game, track my collection history, and see how these collected elements affect my fortune.

**User Acceptance Criteria 1**

`Scenario` Camera Permission Check
`Given` the application does not have camera permission (설정 > 애플리케이션 정보 > 권한 > 카메라 > 허용 안함).
`When` the user enters the app to try to play AR 개운 game.
`Then` camera permission needed notification should be shown and navigate to device settings.

**User Acceptance Criteria 2**

`Scenario` Initialize AR Game via Navigation
`Given` a user is on the main screen ("홈 tab") with login status.
`When` they navigate to '개운' tab OR click '오늘의 기운 보충하러가기' button.
`Then` AR 개운 Game should be initialized with back camera preview and game UI.
`And` the user should hear BGM for the game.

**User Acceptance Criteria 3**

`Scenario` AR Camera Auto-Focus
`Given` AR game is active.
`When` the user moves camera (device) to face different environment.
`Then` AR camera should auto-focus to the new environment.

**User Acceptance Criteria 4**

`Scenario` Element Detection Process - Press and Hold
`Given` AR game is active.
`When` the user presses '수집' button and holds it (0.3s-3s for size selection).
`Then` the circle area in the center should grow.
`And` capturing music should be played (music is changed).

**User Acceptance Criteria 5**

`Scenario` VLM Analysis Starts
`Given` the user is holding '수집' button with an image in view (e.g., Metal image).
`When` the user releases '수집' button.
`Then` `VLMObjectDetector` should crop the center circle (configurable 30%-100%) and send it to `SmolVLMManager`.
`And` VLM should start element analysis on the current circle area.
`And` spinner UI should be shown with analyze music playing.

**User Acceptance Criteria 6**

`Scenario` Successful Element Detection and 3D Character Spawn
`Given` VLM is analyzing circle area (spinner UI is shown) with a valid object (e.g., Metal image).
`When` analysis completes and the VLM classifies the object into one of the Five Elements (fire, water, wood, metal, earth).
`Then` the corresponding element character should appear (e.g., "Metal" character).
`And` gamified message "몬스터 출현! 클릭하여 수집해보세요!" should be displayed.
`And` the character should be anchored at real-world location of the object via `ObjectRender`.
`And` crying sound of 3D character should be played.
`And` BGM should be re-played.
`And` a 3D element sphere with the correct texture and animations (jumping/rotating) should be rendered.

**User Acceptance Criteria 7**

`Scenario` Detection Failure in Dark Environment
`Given` VLM is analyzing circle area with full dark image inside the camera frame.
`When` analysis completes.
`Then` the system should inform the user that detection failed with message "원소를 찾을 수 없습니다. (후략)".
`And` the user should be guided to move device around for AR camera to understand the environment and redo detection.
`And` BGM should be re-played.

**User Acceptance Criteria 8**

`Scenario` 3D Character Animations
`Given` analysis succeeded and 3D character is anchored.
`When` the character is displayed.
`Then` the 3D character should begin animation randomly either bouncing or rotating.

**User Acceptance Criteria 9**

`Scenario` 3D Character World Anchoring
`Given` 3D characters are anchored.
`When` the user moves from place to place while holding the device.
`Then` 3D characters should be fixed in real-world coordinates.
`And` bouncing animation characters should always face the direction of the device (camera).

**User Acceptance Criteria 10**

`Scenario` 3D Character Distance-Based Scaling
`Given` 3D characters are anchored.
`When` the user moves farther from an object with the device.
`Then` 3D character scale should increase to keep apparent size consistent.
`When` the user moves closer to the object.
`Then` the shown 3D character size should get bigger because scale is fixed.

**User Acceptance Criteria 11**

`Scenario` Display Collection Mission Status
`Given` AR game is active with tester profile.
`When` the game interface is displayed.
`Then` needed element of today (e.g., "목 木") and collected status (e.g., "0/5") should be shown.

**User Acceptance Criteria 12**

`Scenario` Collect Non-Required Element
`Given` any element character is in AR camera view.
`When` the user clicks the shown element character.
`Then` the 3D character should disappear with celebration particle representing the corresponding element.

**User Acceptance Criteria 13**

`Scenario` Collect Required Element - Progress Update
`Given` required element character is in AR view and mission is not completed yet.
`When` the user clicks the shown required element character.
`Then` a photo should be captured and uploaded to S3 via presigned URL.
`And` the collection should be recorded via the `/api/chakra/collect/` endpoint.
`And` collected status count should increase by 1 (e.g., "1 / 5 수집").
`And` feedback with long vibration should be provided.
`And` message "수집 완료! (1/5)" should be displayed.

**User Acceptance Criteria 14**

`Scenario` Complete Daily Mission
`Given` the user has collected 4 required elements (only one count is left for today mission).
`When` the user clicks the shown required element character and successfully collects it.
`Then` pop-up modal "오늘의 기운 수집 완료!" should be shown (Today mission success notification).

**User Acceptance Criteria 15**

`Scenario` Attempt Collection After Mission Complete
`Given` the user has completed today's mission (5/5 required elements collected).
`When` the user clicks the shown required element character (수집 목표 원소).
`Then` feedback with short vibration should be provided.
`And` message "XX는 더 이상 필요하지 않아요" should be displayed.

**User Acceptance Criteria 16**

`Scenario` Collect Non-Required Element When Mission Incomplete
`Given` the user has collected one or more required elements (e.g., anything not woody like MacBook Pro inside camera frame).
`When` the user clicks the shown non-required element character (수집 목표 아닌 원소).
`Then` feedback with short vibration should be provided.
`And` message "XX는 더 이상 필요하지 않아요" should be displayed.

**User Acceptance Criteria 17**

`Scenario` Continue Playing After Mission Complete
`Given` today mission success notification is shown (modal "오늘의 기운 수집 완료!") with 5/5 elements collected.
`When` the user waits a few seconds.
`Then` the user should be able to continue playing AR game.

**User Acceptance Criteria 18**

`Scenario` Exit AR After Mission Complete
`Given` today mission success notification is shown (modal "오늘의 기운 수집 완료!") with 5/5 elements collected.
`When` the user presses back button.
`Then` AR game should close and return to the previous tab.

**User Acceptance Criteria 19**

`Scenario` Reset AR Environment
`Given` any camera view with any element character in AR view.
`When` the user presses '리셋' button.
`Then` all 3D characters should be eliminated.
`And` message "AR 초기화 완료!" should be shown.

**User Acceptance Criteria 20**

`Scenario` Exit AR Game via Back Button
`Given` AR game is active.
`When` the user presses back button UI or device navigation bar back button.
`Then` AR game should close and return to the previous tab.

**User Acceptance Criteria 21**

`Scenario` Exit AR Game via Navigation
`Given` AR game is active.
`When` the user navigates to other tab using bottom navigation bar.
`Then` AR game should close and navigate to the clicked tab.

#### 5.1.5 Element Collection History Management

**User Story**
As a user who has collected elements, I want to review my collection history and track my collection statistics.

**User Acceptance Criteria 1**

`Scenario` Photos Upload During Collection
`Given` a user has collected an element through AR interaction (tapping sphere).
`When` the element collection occurs.
`Then` `S3UploadService` should request a presigned URL via `/api/chakra/upload-url/`.
`And` the photo should be uploaded directly to S3/MinIO with multi-format support (JPEG, PNG, WebP).
`And` `PendingCollectionManager` should persist the collection in SharedPreferences until upload succeeds.
`And` the collection record should be saved via `/api/chakra/collect/` with the photo reference.

**User Acceptance Criteria 2**

`Scenario` View Element Collection Details from Profile
`Given` the user has completed collecting today's elements (5/5) and navigates to '프로필' tab.
`When` the user clicks the cell for count of element collected.
`Then` the user should successfully see the date when and how many elements they collected per count.
`And` they should be able to view element-specific collection history via `ElementHistoryDialogFragment` with `ElementHistoryAdapter`.

**User Acceptance Criteria 3**

`Scenario` View Monthly Collection History
`Given` a user navigates to the Atom tab (`AtomFragment`).
`When` the monthly history is loaded via `/api/chakra/monthly-history/`.
`Then` the user should see a calendar grid via `CalendarAdapter` with daily collection progress indicators (checkmarks, element dots).
`And` monthly summarization table should display completion statistics.
`And` daily completion status should be displayed when all needed elements were collected.

#### 5.1.6 Daily Mission Creation Notifications

**User Story**
As a registered user, I want to check the energy I need for today and receive notifications that remind me to collect my daily elements.

**User Acceptance Criteria 1**

`Scenario` Daily Fortune Balance Score Calculation
`Given` a new day has started (batch job runs at 10 PM via `generate_daily_fortunes` command).
`When` `FortuneService.calculate_fortune_balance()` computes entropy score across 16 elements (user Saju + date Saju + Daewoon).
`Then` `FortuneResult` should be created with status='pending', then async generation via ThreadPoolExecutor updates to 'completed'.
`And` the needed element for collection should be available via `/api/chakra/needed-element/`.
`And` users can be notified via FCM push notification.

**User Acceptance Criteria 2**

`Scenario` User Receives Scheduled Daily Notifications
`Given` a user has the app installed with notification permissions granted.
`When` the scheduled notification time arrives (configured via AlarmManager with `NotificationReceiver`).
`Then` `FortunaFirebaseMessagingService` should create notification channel and display reminder.
`And` tapping the notification should navigate to the fortune screen.

#### 5.1.7 First-Time User Tutorial

**User Story**
As a new user who wants to understand the core features of the app, I want to view tutorials for the main page and AR gameplay so that I know how to use them properly.

**User Acceptance Criteria 1**

`Scenario` Complete Onboarding Introduction
`Given` a user launches the app for the first time via `IntroActivity`.
`When` they view the intro screens.
`Then` they should see a series of 6 tutorial pages explaining the app concept via ViewPager2 with `IntroPagerAdapter` (IntroPage1-6ViewHolder).
`And` dot indicators should show progress through the pages (1/6, 2/6, etc.).
`And` page 4 should display animations (rotate_clockwise, fade_animation).
`And` skip button should allow bypassing remaining pages.
`And` they should be able to swipe through the pages and proceed to login via `AuthContainerActivity`.

**User Acceptance Criteria 2**

`Scenario` First-Time Saju Guide After Profile Setup
`Given` a user has just registered the profile and arrived at the main view (User Onboarding step 5).
`When` they see the overlaid saju explanation page with message "운세가 생성되는 동안 사주 가이드를 둘러보세요!".
`And` they view saju guide and touch the middle of screen until '지금 가이드를 확인해 볼까요?' message appears.
`And` they click '나중에' button.
`Then` the user should be navigated to "Home Tab" and see '오늘의 운세' main view.

**User Acceptance Criteria 3**

`Scenario` Wait for Fortune Generation with Loading Messages
`Given` the user has just registered the profile and arrived at the main view.
`When` the user waits for AI to create the new fortune.
`Then` while waiting, placeholder should be displayed: "운세를 생성하고 있습니다... 잠시만 기다려주세요!"
`And` after waiting a few seconds, the user should successfully see a new fortune advice card.

**User Acceptance Criteria 4**

`Scenario` Navigate to Saju Guide from Main View
`Given` the user sees '오늘의 운세' main view.
`When` they click '가이드' button on bottom navigation bar (second tab).
`And` walk through explanations.
`Then` they should successfully see explanations for the concept of 사주팔자 and learn the concept of "개운".

**User Acceptance Criteria 5**

`Scenario` Home Tutorial Overlay Activation
`Given` the user sees '오늘의 운세' main view with tester profile.
`When` they click '오늘의 기운 보충하러가기' button.
`Then` Home tutorial overlay should be displayed with instructions.

**User Acceptance Criteria 6**

`Scenario` Progress Through Home Tutorial
`Given` Home tutorial overlay is displayed.
`When` the user reads and touches the middle of screen.
`Then` the tutorial should progress to the next step.
`And` finally navigate to AR screen with AR tutorial.

**User Acceptance Criteria 7**

`Scenario` Main Feature Tutorial - Initial Steps
`Given` the user is at the bottom of 'Home(홈)' tab.
`When` they click "개운 튜토리얼" button at the bottom of "Home Tab".
`Then` the user should see (1) explanation about "오행", (2) cute "복" character, and (3) close("닫기") button.

**User Acceptance Criteria 8**

`Scenario` Close Tutorial and Return to Main Page
`Given` the user sees (1) explanation about "오행", (2) cute "복" character, and close button.
`When` they click "닫기" button.
`Then` the user should go back to main page before they clicked "개운 튜토리얼" button.

**User Acceptance Criteria 9**

`Scenario` Tutorial Progress - Representative Element
`Given` the user sees (1) explanation about "오행", (2) cute "복" character, and close button.
`When` they click any part of display (excluding "닫기" button).
`Then` the user should see (1) explanation for representative 오행 (대표 오행), and (2) display spotlighting representative 오행 (대표 오행) written in 한자.

**User Acceptance Criteria 10**

`Scenario` Tutorial Progress - Fortune Rate
`Given` the user sees explanation for representative 오행 (대표 오행) with spotlight.
`When` they click any part of display (excluding "닫기" button).
`Then` the user should see (1) explanation about fortune rate (운세 점수), and (2) display spotlighting fortune rate (운세 점수).

**User Acceptance Criteria 11**

`Scenario` Tutorial Progress - Saju Explanation
`Given` the user sees explanation about fortune rate (운세 점수) with spotlight.
`When` they click any part of display (excluding "닫기" button).
`Then` the user should see (1) explanation about saju explanation (사주 풀이), and (2) display spotlighting saju explanation with written form (사주 글 설명) OR saju explanation with cartoon (사주 만화) for users who get cartoon explanation.

**User Acceptance Criteria 12**

`Scenario` Tutorial Progress - AR Game Lead Message
`Given` the user sees explanation about saju explanation (사주 풀이) with spotlight.
`When` they click any part of display (excluding "닫기" button).
`Then` the user should see (1) lead message for AR game "오늘의 운을 열러 가볼까요?", and (2) display should not spotlight any part of UI.

**User Acceptance Criteria 13**

`Scenario` Tutorial Progress - AR Game Explanation
`Given` the user sees lead message for AR game "오늘의 운을 열러 가볼까요?" with tester profile (date: 12.04.2025).
`When` they click any part of display (excluding "닫기" button).
`Then` the user should see explanation about AR Game (e.g., "주변에서 나무와 관련된 대상을 찾아보세요!").

**User Acceptance Criteria 14**

`Scenario` Start AR Game from Tutorial
`Given` the user sees explanation about AR Game ("주변에서 나무와 관련된 대상을 찾아보세요!") with tester profile.
`When` they click "시작하기" button.
`Then` UI should switch to AR game successfully (Guide Modal disappears).

**User Acceptance Criteria 15**

`Scenario` Prevent Accidental Tutorial Exit
`Given` the user sees explanation about AR Game ("주변에서 나무와 관련된 대상을 찾아보세요!") with tester profile.
`When` they click any part of display excluding "시작하기" and "Bottom main bar".
`Then` nothing should happen (no UI switch to any fragment, NO SIDE EFFECT).

**User Acceptance Criteria 16**

`Scenario` Access Full Saju Guide Tutorial
`Given` the user sees the bottom of 'Home(홈)' tab.
`When` they click "사주 가이드" button.
`Then` the user should walk through all explanations in the '가이드' tab via `navigateToSajuGuideWithWalkthrough()`.

**User Acceptance Criteria 17**

`Scenario` Close Saju Guide and Return
`Given` the user sees explanations in the '가이드' tab.
`When` they click "닫기" button.
`Then` the user should go back to main page before they clicked "사주 가이드" button.

**User Acceptance Criteria 18**

`Scenario` AR Tutorial Overlay (Detailed)
`Given` a user navigates to the AR element collection feature via `ARFragment`.
`When` they access the AR camera for the first time or request tutorial replay from `TodayFortuneFragment`.
`Then` `TutorialOverlayFragment` should appear with Pokemon-style dialogue overlay.
`And` `SpotlightOverlayView` should highlight specific UI elements.
`And` the tutorial should explain press-and-hold scan, element detection, sphere collection mechanics, and daily mission objectives.

**User Acceptance Criteria 19**

`Scenario` Replay Tutorials via Separated Buttons
`Given` a user is on `TodayFortuneFragment`.
`When` they want to re-learn about the app.
`Then` they should see two separated buttons: "사주 가이드" and "개운 튜토리얼".
`And` tapping "사주 가이드" should call `navigateToSajuGuideWithWalkthrough()` and walk through all explanations in the Guide tab.
`And` tapping "개운 튜토리얼" should reset AR tutorial flags and show `TutorialOverlayFragment`.
`And` tapping close ("닫기") button on either tutorial returns user to the main page.

#### 5.1.8 User Profile Management

**User Story**
As a registered user, I want to update my birth information in my profile so that the system can update my fortune accordingly.

**User Acceptance Criteria 1**

`Scenario` View User Profile
`Given` a logged-in user is on the main screen.
`When` they navigate to '프로필' tab.
`Then` user profile should be displayed with name, birth date information, and element badges.
`And` they should see their nickname, birth date (solar/lunar), time (십이시), gender, and Four Pillars (간지).
`And` accumulated Chakra collection statistics (목·화·토·금·수) should be displayed with element icons.

**User Acceptance Criteria 2**

`Scenario` Navigate to Profile Edit Screen
`Given` the user sees profile tab (page).
`When` they click '프로필 수정하기' button.
`Then` the user should navigate to profile edit screen via `ProfileEditFragment` or `ProfileEditDialogFragment`.

**User Acceptance Criteria 3**

`Scenario` Successfully Update Profile
`Given` the user is on the profile edit screen with valid inputs (Nickname: "테스터", Birth: 2004-03-24 양력, Gender: 남성, Time: 자시).
`When` they fill all fields and touch '프로필 저장' button.
`Then` `UserProfileUpdateSerializer` should validate the input (nickname max 6 chars with InputFilter, uniqueness).
`And` profile should be saved successfully via `/api/user/profile/` PATCH.
`And` `set_birth_date_and_calculate_saju()` should recalculate Four Pillars with calendar conversion.
`And` existing `FortuneResult` entries should be invalidated on Saju changes.
`And` the user should navigate to profile page.
`And` the user can check modified profile info.

**User Acceptance Criteria 4**

`Scenario` Update Profile with Valid Nickname
`Given` the user is on the profile edit screen with new nickname "새이름123".
`When` they click '프로필 수정하기', change nickname and birth date, and save.
`Then` profile should be updated successfully.
`And` their daily fortune calculations should reflect the new birth data.

**User Acceptance Criteria 5**

`Scenario` Profile Update Validation - Nickname Too Long
`Given` the user is on the profile edit screen with new nickname "새이름1234" (7 characters).
`When` they click '프로필 수정하기', change nickname and birth date, and save.
`Then` invalid values should be rejected.
`And` toast message "닉네임은 최대 6자까지 입력 가능합니다" should be shown.

**User Acceptance Criteria 6**

`Scenario` Profile Update Validation - Empty Nickname
`Given` the user is on the profile edit screen with empty nickname.
`When` they click '프로필 수정하기', change nickname and birth date, and save.
`Then` invalid values should be rejected.
`And` toast message "닉네임을 입력해주세요" should be shown.

**User Acceptance Criteria 7**

`Scenario` Profile Update with Fortune Regeneration
`Given` the user has modified their profile with new birth data.
`When` new fortune is being generated.
`Then` loading messages should be shown: "운세를 생성하고 있습니다...", "AI가 당신의 사주와 오늘의 기운을 분석하고 있습니다.", "곧 맞춤형 조언을 제공해드리겠습니다."

**User Acceptance Criteria 8**

`Scenario` User Logout
`Given` the user sees profile tab (page).
`When` they click '로그아웃' button.
`Then` the user should be logged out and returned to login screen.

**User Acceptance Criteria 9**

`Scenario` User Account Deletion
`Given` the profile screen is displayed.
`When` they touch '회원 탈퇴' button and confirm ("탈퇴").
`Then` the user's account should be deleted (soft delete) and logged out.
`And` the user should be returned to login screen.
`And` all user data should be deleted.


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
