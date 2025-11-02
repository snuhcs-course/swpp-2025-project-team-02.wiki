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
As an unregistered user, I want to link my social network service account, enter my birth date and time, pick my sex, and enter my nickname, so that my signup is completed.

**User Acceptance Criteria 1**

`Scenario` Successful New Sign-up
`Given` an unregistered user is on the app’s launch screen.
`When` they tap a social login button, successfully authenticate with the social account, and are redirected to the additional information screen.
And they enter a valid birth date and time, select a sex, and enter an nickname.
And they tap the ‘Complete Sign-up’ button.
`Then` the user’s app account should be created and linked to their social account.
And they should be logged into the app and navigated to the main screen.

#### 5.1.2 Existing User Social Login and Auto-Login

**User Story**
As a registered user, I want to authenticate against my social network service account which is linked to the app, so that I can easily log in. Optionally, the app provides auto-login.

**User Acceptance Criteria 1**

`Scenario` Successful Login with a Linked Social Account
`Given` a registered user with a linked social account is logged out.
`When` they tap the corresponding social login button on the login screen.
And they successfully authenticate with the social network service.
`Then` they should be logged into the app and navigated to the main screen.

**User Acceptance Criteria 2**

`Scenario` Successful Auto-Login
`Given` a user has previously logged in and has not explicitly logged out.
`When` they completely close and then reopen the app.
`Then` they should be automatically logged in without any login procedures.
And they should be taken directly to the app’s main screen.

**User Acceptance Criteria 3**

`Scenario` Auto-Login Fails After Explicit Logout
`Given` a user had previously logged in.
`When` they explicitly tap the ‘Logout’ button within the app.
And they subsequently close and reopen the app.
`Then` they should not be automatically logged in.
And they should be presented with the login screen.

#### 5.1.3 View Daily Fortune and Participate in Chakra Collection Missions

**User Story**
As a registered user, I want to check today's deficient energy and collect Chakras to replenish that energy.

**User Acceptance Criteria 1**

`Scenario` User receives appropriate mission when accessing camera based on fortune information
`Given` a user is viewing their surroundings through the camera lens.
`When` an appropriate object is detected by the system.
`Then` a Chakra object matching the detected object's attributes should be displayed on the screen, and the collected Chakra should be saved to the user's collection.

#### 5.1.4 Snapshot Management of Chakra Collection Moments

**User Story**
As a user who has collected all deficient energies, I want to review the moments when I replenished my lacking energies from the past.

**User Acceptance Criteria 1**

`Scenario` Screenshots are saved for moments when user collected Chakras
`Given` a user has collected Chakras through AR interaction.
`When` the Chakra collection occurs.
`Then` a screenshot of that moment should be captured and should be accessible for later viewing.

#### 5.1.5 Daily Mission Creation Notifications

**User Story**
As a registered user, I want to check the energy I need for today and receive missions that help me replenish that energy.

**User Acceptance Criteria 1**

`Scenario` Daily fortune balance score is calculated and missions are generated when date changes
`Given` a new day has started for the user.
`When` the system calculates the user's daily fortune balance score based on their Saju.
`Then` appropriate missions should be generated to help the user collect the deficient Chakras, and the user should be notified of these missions.

## 6. Non-functional Requirements

|     | Requirement                   | Domain                           | Description                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ----------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Daily Fortune Calculation     | AI Processing                    | Daily fortune and deficient energy analysis must be calculated at the start of each day based on the user's Saju. The system should complete fortune balance score calculations and mission generation within 3 seconds to ensure users can immediately access their daily guidance without delay.                                                                                |
| 2   | Real-time Object Detection    | AR & AI Processing               | Object detection in AR camera view must operate in real-time with detection latency under 500ms. The system should accurately identify objects that match the user's deficient Chakra attributes and trigger appropriate 3D Chakra object rendering immediately upon detection.                                                                                                   |
| 3   | Security & Privacy            | Authentication & Data Protection | Implement secure social login with OAuth 2.0, encrypt all user data including screenshots and personal information (birth date, time) using AES-256. All API communications must use HTTPS. Personal Saju data and collected Chakra screenshots should be stored securely with access controls and regular security audits.                                                        |
| 4   | AR Performance                | Augmented Reality                | AR interface must maintain 30 FPS performance on target devices with minimal latency. 3D Chakra objects should render and display within 200ms of object detection. AR overlays and interactive 3D Chakras should respond within 100ms to user interactions to provide smooth gamified experience. Screenshot capture must complete within 1 second.                               |
| 5   | Push Notification Reliability | User Engagement                  | Daily mission notifications must be delivered with 95% reliability when new missions are generated each day. The system should handle different time zones and provide fallback mechanisms for failed notifications to ensure consistent user engagement.                                                                                                                          |
| 6   | On-device VLM Performance | VLM optimization                  | VLM should capture element-representing objects precisely(over 90%).   when new missions are generated each day. The system should handle different time zones and provide fallback mechanisms for failed notifications to ensure consistent user engagement.                                                                                                                          |

## 7. User Interface Requirements

### 7.1 First Access Screen

![First Access Screen](./requirements-and-specifications/ProfileEditingView.jpeg)

Initial login screen with Google social login option and onboarding flow (4 steps) for collecting user's birth date, time, gender, and nickname.

### 7.2 Main Screen - Daily Fortune Display

![Main Screen - No Photos](./requirements-and-specifications/FortuneView.jpeg)

Main screen displaying today's fortune analysis and deficient energy information. Shows current date/time, fortune balance score, and the specific Chakras the user needs to collect. Includes a camera button to start AR Chakra collection missions.

### 7.3 AR Chakra Collection Screen

![Take Photo Screen](https://github.com/user-attachments/assets/d7126987-5a47-4f11-88e0-da103eeef664)


AR camera interface with real-time object detection. When an appropriate object matching the user's deficient Chakra is detected, a 3D Chakra object (e.g., "물 원소" - water Chakra) appears as an AR overlay on the detected object. Users can interact with the 3D Chakra to collect it, and when user successes the mission, user obtains that element. User can view gained elements so far in his profile.

### 7.4 Main Screen - Chakra Collection Progress

![Main Screen - After Login](./requirements-and-specifications/Homeview.jpeg)

Main screen displaying Chakra collection progress with visual indicators showing which Chakras have been collected (e.g., 1/5 elements collected). Shows thumbnail previews of screenshot moments when each Chakra was collected. Displays remaining deficient Chakras that still need to be collected and prompts users to continue their missions.

### 7.5 Profile Screen

![Profile Screen](./requirements-and-specifications/ProfileView.jpeg)

User profile showing nickname, birth information (Saju details), and accumulated Chakra collection statistics (목·화·토·금·수). Displays historical data of collected Chakras over time, achievement badges for mission completion, and settings options including notification preferences and AR camera permissions.
