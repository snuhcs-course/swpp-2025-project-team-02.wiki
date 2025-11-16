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

![Competitive Landscape](./requirements-and-specifications/competitive_landscape.png)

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
`When` they tap a social login button, successfully authenticate with the social account, and are redirected to the additional information screen.
`And` they enter a valid birth date and time, select a sex, and choose calendar type (solar/lunar).
`And` they tap the 'Complete Sign-up' button.
`Then` the user's app account should be created and linked to their social account.
`And` they should be logged into the app and navigated to the main screen.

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
`When` an appropriate real-world object is detected by the ML Kit object detection system.
`And` the VLM (Vision-Language Model) classifies the object into one of the Five Elements.
`Then` a 3D element sphere matching the detected object's attributes should be rendered on the screen.
`And` when the user collects the element, it should be saved to the user's daily collection with an uploaded photo.

**User Acceptance Criteria 2**

`Scenario` User views daily fortune with Saju analysis
`Given` a logged-in user navigates to the fortune screen.
`When` the daily fortune data is loaded.
`Then` the user should see their Four Pillars (사주팔자) displayed with element colors.
`And` they should see deficient elements and daily guidance.
`And` they should be able to listen to the fortune via Text-to-Speech (Android native or OpenAI Realtime).

#### 5.1.4 Element Collection Image Management

**User Story**
As a user who has collected elements, I want to review my collection history and the photos captured during element collection.

**User Acceptance Criteria 1**

`Scenario` Photos are uploaded when user collects elements
`Given` a user has collected an element through AR interaction.
`When` the element collection occurs.
`Then` a photo of that moment should be captured and uploaded to S3 via presigned URL.
`And` the collection record should be saved with the photo reference.

**User Acceptance Criteria 2**

`Scenario` User views monthly collection history
`Given` a user navigates to the calendar/atom view.
`When` the monthly history is loaded.
`Then` the user should see a calendar with daily collection progress indicators.
`And` they should be able to view element-specific collection history with dates.
`And` completion status should be displayed for days when all five elements were collected.

#### 5.1.5 Daily Mission Creation Notifications

**User Story**
As a registered user, I want to check the energy I need for today and receive notifications that remind me to collect my daily elements.

**User Acceptance Criteria 1**

`Scenario` Daily fortune balance score is calculated and missions are generated when date changes
`Given` a new day has started for the user.
`When` the system calculates the user's daily fortune balance score based on their Saju.
`Then` appropriate element collection missions should be generated based on deficient elements.
`And` the user should be notified of these missions via FCM push notification or local notification.

**User Acceptance Criteria 2**

`Scenario` User receives scheduled daily notifications
`Given` a user has the app installed with notification permissions granted.
`When` the scheduled notification time arrives (configured via AlarmManager).
`Then` a notification should be displayed reminding the user to check their daily fortune and collect elements.

#### 5.1.6 First-Time User Tutorial

**User Story**
As a new user, I want to understand how to use the app through an interactive tutorial, so that I can effectively collect elements and understand the Saju system.

**User Acceptance Criteria 1**

`Scenario` User completes onboarding introduction
`Given` a user launches the app for the first time.
`When` they view the intro screens.
`Then` they should see a series of tutorial pages explaining the app concept via ViewPager2.
`And` they should be able to swipe through the pages and proceed to login.

**User Acceptance Criteria 2**

`Scenario` User receives in-app tutorial overlay
`Given` a user navigates to the AR element collection feature.
`When` they access the AR camera for the first time or request tutorial replay.
`Then` a Pokemon-style dialogue tutorial overlay should appear with spotlight effects.
`And` the tutorial should explain element detection, collection mechanics, and mission objectives.

#### 5.1.7 User Profile Management

**User Story**
As a registered user, I want to view and edit my profile information including birth data, so that I can keep my Saju calculations accurate.

**User Acceptance Criteria 1**

`Scenario` User views their profile
`Given` a logged-in user navigates to the profile screen.
`When` the profile data is loaded.
`Then` they should see their birth date, time, sex, and calendar type.
`And` they should have options to edit profile, logout, or delete account.

**User Acceptance Criteria 2**

`Scenario` User edits their profile
`Given` a user is on the profile screen.
`When` they tap the edit button and modify their birth information.
`And` they save the changes.
`Then` the updated information should be sent to the backend.
`And` their daily fortune calculations should reflect the new birth data.

## 6. Non-functional Requirements

|     | Requirement                   | Domain                           | Description                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ----------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Daily Fortune Calculation | AI Processing | Daily fortune and deficient energy analysis must be calculated at the start of each day based on the user's Saju (Four Pillars of Destiny). The system should complete fortune balance score calculations and mission generation within 3 seconds to ensure users can immediately access their daily guidance without delay. |
| 2 | Real-time Object Detection | AR & AI Processing | Object detection in AR camera view must operate in real-time with ML Kit bounding box detection latency under 500ms. The system should accurately identify objects and trigger appropriate 3D element sphere rendering immediately upon detection. VLM-based element classification may run asynchronously but should complete within 2 seconds. |
| 3 | Security & Privacy | Authentication & Data Protection | Implement secure social login with Google OAuth 2.0, encrypt all user data including uploaded photos and personal information (birth date, time) using AES-256. All API communications must use HTTPS with JWT Bearer token authentication and automatic token refresh. Personal Saju data and collected element photos stored in S3 should be secured with presigned URLs and access controls. |
| 4 | AR Performance | Augmented Reality | AR interface must maintain 30 FPS performance on target devices with minimal latency. 3D element spheres should render and display within 200ms of object detection with smooth jumping/rotating animations. AR overlays including bounding boxes and labels should respond within 100ms to camera movement. Element collection photo upload to S3 must complete within 3 seconds including presigned URL generation. |
| 5 | On-device VLM Performance | VLM Optimization | SmolVLM vision-language model running on-device via llama.cpp should classify detected objects into Five Elements (Fire, Water, Wood, Metal, Earth) with over 90% accuracy. Model inference should complete within 2 seconds per object with image downscaling to 64px for optimization. The system should handle model loading from assets efficiently and provide streaming inference results via Kotlin Flow. |
| 6 | Push Notification Reliability | User Engagement | Daily fortune notification delivery rate must exceed 95% when new missions are generated each day. The system should handle FCM token management, topic subscriptions, and scheduled local notifications via AlarmManager. Fallback mechanisms should be provided for failed notifications to ensure consistent user engagement. |
| 7 | Text-to-Speech Quality | Audio Processing | TTS playback should start within 1 second of user interaction. The system should support both Android native TTS (Korean language with customizable pitch/speed) and OpenAI Realtime API integration for high-quality streaming. Single-active-text enforcement should prevent audio overlap. |
| 8 | Data Persistence | Offline Support | Pending element collections must be persisted in SharedPreferences to survive AR session closure or app termination. The system should automatically retry failed S3 uploads with multi-format support (JPEG, PNG, WebP) and ensure collection data consistency. |


## 7. User Interface Requirements

### 7.1 First Access Screen: Sign Up Page

![First Access Screen](./requirements-and-specifications/ProfileEditingView.jpeg)

Initial login screen with Google social login option and onboarding flow (4 steps) for collecting user's birth date, time, gender, and nickname.

### 7.2 Main Screen 1 - Home Tab (Today's Fortune)

![main-tab-1](https://github.com/user-attachments/assets/7d9cbcf0-51ab-42ef-90ac-97ed992cf563)

Main screen displaying detailed analysis about today's fortune and user's expected behavior for 개운. This page provides a reason of the today's fortune and lacking elements.
Also, use can experience informative 'Game Tutorial' for AR Game.

### 7.3 Main Screen 2 - Guide Tab (Saju Explanation)

![main-tab-2](https://github.com/user-attachments/assets/1aed80c2-5d24-4c91-9b0c-c6baf6416728)

This tab gives concise explanation about Saju. Even an user who is not familiar with Saju Concept can understand what is 'saju' and 'today's fortune' and why they have to actively '개운 AR Game'

Main screen displaying today's fortune analysis and deficient energy information. Shows current date/time, fortune balance score, and the specific Chakras the user needs to collect. Includes a camera button to start AR Chakra collection missions.

### 7.4 Main Screen 3: AR Game Tab (Chakra Collection Game) 

![main-tab-3](https://github.com/user-attachments/assets/b830a069-65cb-4276-91e5-2e2233ac0120)

AR camera interface with real-time object detection. When an appropriate object matching the user's deficient Chakra is detected, a 3D Chakra object (e.g., "물 원소" - water Chakra) appears as an AR overlay on the detected object. Users can interact with the 3D Chakra to collect it, and when user successes the mission, user obtains that element. User can view gained elements so far in his profile.

### 7.4 Main Screen 4: History Tab (Monthly Chakra Collection History) 

![main-tab-4](https://github.com/user-attachments/assets/5d2d727c-ca1b-488e-9ab5-9bd1b71f89ec)

User can get information about their Chakra Collection History by month. This view uses calender UI to give more visualized experience about their collection history. User also can get information by 'Monthly Summarization Table' below calender.

### 7.5 Main Screen 5: Profile Tab

![main-tab-5](https://github.com/user-attachments/assets/8040bf1b-e8d2-4b07-9197-2188a988f735)

User profile showing nickname, birth information (Saju details), and accumulated Chakra collection statistics (목·화·토·금·수). Displays historical data of collected Chakras over time, achievement badges for mission completion, and settings options.
