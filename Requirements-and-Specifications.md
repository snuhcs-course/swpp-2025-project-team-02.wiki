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

## 2. Project Abstract

The Korean fortune-telling (Saju) market has grown to 1.4–3 trillion KRW as of 2024, with platforms like Jeomsin surpassing 15 million downloads and 1.64 million monthly users. This reflects growing interest among younger generations, especially Gen Z, who seek answers about their uncertain futures through fortune-telling. Yet traditional Saju remains inaccessible, relying on complex Chinese characters and abstract concepts that fail to provide practical advice.

Fortuna bridges this gap by reimagining Saju with AI-driven personalization and engaging daily interactions. Through AR overlays, users capture daily photos of outfits or activities, guided by interactive elements that transform routine data gathering into an enjoyable experience. This approach ensures consistent participation while enabling richer, more accurate Saju analysis.

By applying multimodal AI to photos, location data, and timestamps, Fortuna generates actionable insights that reinterpret traditional concepts such as Ohang (five elements, 오행) and Sipsin (ten heavenly stems, 십신). The result is clear, personalized guidance that connects ancient wisdom with modern routines.

Fortuna transforms traditional fortune-telling into a modern, interactive daily companion.

## 3. Customer

Our target customers are GenZ users who check their daily fortune but often find traditional Saju difficult to use.

**Primary customer segments include:**

- **Existing fortune app users**: Users who regularly check apps like Jeomsin but struggle to apply generic fortune readings (e.g., "today's lucky color: blue") to their actual daily decisions and routines
- **Casual fortune enthusiasts**: Users curious about Saju but intimidated by complex terminology and traditional interfaces

Complex Chinese characters and vague explanations make it hard for them to connect Saju to their real life. Fortuna helps them design their daily routine more easily with clear, personalized guidance based on Korean Saju principles.

## 4. Competitive Landscape

![Competitive Landscape](./requirements-and-specifications/competitive_landscape.png)

Compared to existing Saju services, Fortuna stands out by combining accessibility with depth. Jeomsin offers short, category-based fortunes such as business, love, or study luck, which are easy to read but overly simplistic—often reduced to daily colors or generic advice with no personalization or actionable meaning. Posteller, on the other hand, provides detailed interpretations rooted in the Manse Calendar, but the explanations rely heavily on technical Saju concepts that are difficult for most users to understand, and they still lack personalization or guidance that connects to daily life. Similarly, Shinhan Life delivers category-based fortunes across yearly, monthly, and daily scopes, but its content remains generalized, simple to consume, and non-actionable.

Fortuna reimagines this landscape by offering personalized, data-driven daily guidance rooted in traditional Saju principles. Through AI and Personalized Data collection pipeline, Fortuna translates complex concepts into clear, engaging insights that adapt to each user’s lifestyle. Unlike competitors, it provides not just fortune readings but actionable and meaningful guidance, transforming fortune-telling from a passive reading into an interactive daily practice.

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

#### 5.1.3 Daily Fortune Generation Based on Photo Upload

**User Story**
As a registered user, I want to upload photos of my daily outfit and receive personalized fortune predictions each evening, so that I can get actionable guidance for the next day based on traditional Saju principles.

**User Acceptance Criteria 1**

`Scenario` If user took pictures or uploaded his/her own cloth picture on our app, fortuna should provide tomorrow's fortune based on his/her SAJU and day cloth
`Given` that user took red pants that day and uploaded his selfi on fortuna
`When` designated time (right before sleep) comes
`Then` User should get tomorrow's prediction based on his SAJU and occult meaning of red pants.

**User Acceptance Criteria 2**

`Scenario` Successful Fortune Generation and Display
`Given` I am a registered user, logged into the application during the day.
`When` I navigate to the fortune feature and successfully upload a clear, full-body photo of my outfit for the day.
`Then` At night, I receive a notification containing my fortune for tomorrow, presented on a digital card designed with a traditional Korean art frame. The card displays a single paragraph that explains the day’s Chakra relationship based on my outfit and provides a prediction for the next day.

**User Acceptance Criteria 3**

`Scenario` AI Content Analysis and Relevance
`Given` I have successfully uploaded a photo showing a distinct outfit (e.g., wearing a blue shirt in a park).
`When` The AI processes the image and generates the fortune.
`Then` The explanation within the fortune card should reflect the key elements of my photo, such as the color of my clothes (blue) and the environment (park), and connect them to concepts of 음양오행(Chakras).

**User Acceptance Criteria 4**

`Scenario` Handling Unclear or Invalid Photos
`Given` I am a registered user attempting to upload a photo.
`When` I upload a photo that is blurry, too dark, or does not clearly show my outfit.
`Then` The system should reject the photo and provide an error message asking me to upload a clearer picture where my attire is visible to ensure an accurate fortune.

**User Acceptance Criteria 5**

`Scenario` Visual Presentation of the Fortune Card
`Given` A fortune has been successfully generated for me.
`When` I view the fortune.
`Then` The text content must be enclosed within a visual design that clearly resembles a traditional Korean frame for drawings, enhancing the thematic experience.

#### 5.1.4 Photo Gallery Management

**User Story**
As a registered user who has uploaded photos, I want to view and manage my previous uploaded photos in a gallery tab, so that I can review my history and delete unwanted photos.

**User Acceptance Criteria 1**

`Scenario` Uploaded pictures should be added to 'gallery' tab
`Given` that a user uploaded his own selfi on fortuna app
`When` they click gallery tab right after uploading
`Then` they should check pictures they uploaded to fortuna app

#### 5.1.5 Daily AR Photo Upload Notifications

**User Story**
As a registered user, I want to receive daily push notifications that guide me to upload photos through AR interactions, so that I can maintain consistent engagement and receive personalized fortune cards each evening.

**User Acceptance Criteria 1**

`Scenario` Daily AR photo upload triggers next-day fortune
`Given` that Iam registered user who receives a push notification at the set time,
`When` I upload my daily outfit photos using the AR interaction
`Then` the system should save my photo and generated a personalized fortune card at OO pm based on the collected data

## 6. Non-functional Requirements

|     | Requirement                   | Domain                           | Description                                                                                                                                                                                                                                                                                                                                                                        |
| --- | ----------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Fortune Generation Latency    | AI Processing                    | Fortune cards must be pre-generated and ready for instant display at designated times (e.g., 9 PM). The system should process daily photos in background throughout the day, completing AI analysis, Saju calculations, and content generation before the scheduled notification time to ensure users can immediately access their personalized fortune without any loading delay. |
| 2   | Photo Upload Performance      | Photo Management                 | Photo uploads through AR interface must complete within 5 seconds under normal network conditions. The system should compress images to optimize upload time while maintaining sufficient quality for AI analysis. Progress indicators must be displayed during upload.                                                                                                            |
| 3   | Security & Privacy            | Authentication & Data Protection | Implement secure social login with OAuth 2.0, encrypt all user data including photos and personal information (birth date, time) using AES-256. All API communications must use HTTPS. Personal Saju data and photos should be stored securely with access controls and regular security audits.                                                                                   |
| 4   | AR Performance                | Augmented Reality                | AR photo capture interface must maintain 30 FPS performance on target devices with minimal latency. AR overlays and interactive elements should respond within 100ms to user interactions to provide smooth gamified experience.                                                                                                                                                   |
| 5   | Push Notification Reliability | User Engagement                  | Daily push notifications must be delivered with 95% reliability at user-configured times. The system should handle different time zones and provide fallback mechanisms for failed notifications to ensure consistent user engagement.                                                                                                                                             |
| 6   | Offline Capability            | Reliability & Usability          | The app should cache previously generated fortune cards for offline viewing. Photo gallery must be accessible offline with cached images. Network errors should be handled gracefully with appropriate user feedback and retry mechanisms.                                                                                                                                         |

## 7. User Interface Requirements

### 7.1 First Access Screen

![First Access Screen](./requirements-and-specifications/first_access.png)

Initial login screen with Google social login option and onboarding flow (4 steps) for collecting user's birth date, time, gender, and nickname.

### 7.2 Main Screen - No Photos Uploaded

![Main Screen - No Photos](./requirements-and-specifications/main_no_photo.png)

Main screen prompting users to upload their first photo of the day. Shows current date/time and camera button to start photo capture.

### 7.3 AR Photo Capture Screen

![Take Photo Screen](./requirements-and-specifications/take_photo.png)

Camera interface with AR overlay showing detected elements (e.g., "물 원소" - water element). Includes confirmation dialog after capture to save the photo with collected Chakra data.

### 7.4 Main Screen - After Photo Upload

![Main Screen - After Login](./requirements-and-specifications/main_after_login.png)

Main screen displaying uploaded photos in a grid layout with collection progress indicator (1/4). Shows how many photos have been collected and prompts for more uploads.

### 7.5 Fortune Card Display Screen

![Fortune Card Screen](./requirements-and-specifications/main_saju.png)

Fortune card with traditional Korean design displaying personalized fortune interpretation and guidance for the next day based on collected photos. Users can tap uploaded photos to view a daily summary and the collected elements (오행) associated with that image.

### 7.6 Profile Screen

![Profile Screen](./requirements-and-specifications/profile.png)

User profile showing nickname, birth information, and collected element statistics (목·화·토·금·수). Includes settings options and tracking of accumulated Chakra collection history.
