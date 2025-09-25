# Project: Fortuna

### Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-project-abstract)
- [3. Customer](#3-customer)
- [4. Competitive Landscape](#4-competitive-landscape)
- [5. Functional Requirements](#5-functional-requirements)
  - [5.1 Use Cases](#51-use-cases)
  - [5.2 User Stories](#52-user-stories)
  - [5.3 User Acceptance Test](#53-user-acceptance-test)
- [6. Non-functional Requirements](#6-non-functional-requirements)
- [7. User Interface Requirements](#7-user-interface-requirements)
  - [7.1 Workflow](#71-workflow)
  - [7.2 Views](#72-views)

## 1. Document Revision History

| Version | Date       | Description                                    |
| ------- | ---------- | ---------------------------------------------- |
| Rev 1.0 | 2025-09-25 | Initial version                                |

## 2. Project Abstract

## 3. Customer

## 4. Competitive Landscape

## 5. Functional Requirements

### 5.2 User Stories

## [Story 1]

### User Stories

New User Social Account Sign-up
As an unregistered user, I want to link my social network service account, enter my birth date and time, pick my sex, and enter my nickname, so that my signup is completed.

### User Acceptance Criteria 1

`Scenario` Successful New Sign-up
`Given` an unregistered user is on the app’s launch screen.
`When` they tap a social login button, successfully authenticate with the social account, and are redirected to the additional information screen.
And they enter a valid birth date and time, select a sex, and enter an unused nickname.
And they tap the ‘Complete Sign-up’ button.
`Then` the user’s app account should be created and linked to their social account.
And they should be logged into the app and navigated to the main screen.

## [Story 2]

### User Story

Existing User Social Login and Auto-Login
As a registered user, I want to authenticate against my social network service account which is linked to the app, so that I can easily log in. Optionally, the app provides auto-login.

### User Acceptance Criteria 1

`Scenario` Successful Login with a Linked Social Account
`Given` a registered user with a linked social account is logged out.
`When` they tap the corresponding social login button on the login screen.
And they successfully authenticate with the social network service.
`Then` they should be logged into the app and navigated to the main screen.

### User Acceptance Criteria 2

`Scenario` Successful Auto-Login
`Given` a user has previously logged in and has not explicitly logged out.
`When` they completely close and then reopen the app.
`Then` they should be automatically logged in without any login procedures.
And they should be taken directly to the app’s main screen.

### User Acceptance Criteria 3

`Scenario` Auto-Login Fails After Explicit Logout
`Given` a user had previously logged in.
`When` they explicitly tap the ‘Logout’ button within the app.
And they subsequently close and reopen the app.
`Then` they should not be automatically logged in.
And they should be presented with the login screen.

## [Story 3]

### User Story

As a registered user, I will be instructed every night with tomorrow's fortune if I upload a photo of my look for the day during the day.
I'll take a picture of myself standing in front of the mirror so that the photo contains how i dressed up.
the way I dressed up and the location i've been should be reflected to the fortune as it's related to my 음양오행 by AI.
AI should generate a concise explanation of the Chakra relationship of the day I spent and predict tomorrow's in a single paragraph.
AI should wrap the content above with a simple fortune card designed like a K-traditional frame for drawings.

### User Acceptance Criteria 1

`Scenario` If user took pictures or uploaded his/her own cloth picture on our app, fortuna should provide tomorrow's fortune based on his/her SAJU and day cloth
`Given` that user took red pants that day and uploaded his selfi on fortuna
`When` designated time (right before sleep) comes
`Then` User should get tomorrow's prediction based on his SAJU and occult meaning of red pants.

### User Acceptance Criteria 2

Successful Fortune Generation and Display
`Given` I am a registered user, logged into the application during the day.
`When` I navigate to the fortune feature and successfully upload a clear, full-body photo of my outfit for the day.
`Then` At night, I receive a notification containing my fortune for tomorrow, presented on a digital card designed with a traditional Korean art frame. The card displays a single paragraph that explains the day’s Chakra relationship based on my outfit and provides a prediction for the next day.

### User Acceptance Criteria 3

AI Content Analysis and Relevance
`Given` I have successfully uploaded a photo showing a distinct outfit (e.g., wearing a blue shirt in a park).
`When` The AI processes the image and generates the fortune.
`Then` The explanation within the fortune card should reflect the key elements of my photo, such as the color of my clothes (blue) and the environment (park), and connect them to concepts of 음양오행 and Chakras.

### User Acceptance Criteria 4

Handling Unclear or Invalid Photos
`Given` I am a registered user attempting to upload a photo.
`When` I upload a photo that is blurry, too dark, or does not clearly show my outfit.
`Then` The system should reject the photo and provide an error message asking me to upload a clearer picture where my attire is visible to ensure an accurate fortune.

### User Acceptance Criteria 5

Visual Presentation of the Fortune Card
`Given` A fortune has been successfully generated for me.
`When` I view the fortune.
`Then` The text content must be enclosed within a visual design that clearly resembles a traditional Korean frame for drawings, enhancing the thematic experience.

## [Story 4]

### User Story

As a fortuna user who already uploaded their photos,
I can view my previous uploaded photos on 'gallery tab'
so that I can check what photos I uploaded in fortuna and may delete some of that

### User Acceptance Criteria

`Scenario` Uploaded pictures should be added to 'gallery' tab
`Given` that a user uploaded his own selfi on fortuna app
`When` they click gallery tab right after uploading
`Then` they should check pictures they uploaded to fortuna app

## [Story 5]

### User Story

As a registered users,
I can receive daily push notifications to upload my outfit or other guided photos through AR interaction, so that I can get a personalized fortune card for the upcoming day at night(9pm?)

### User Acceptance Critera

`Scenario` Daily AR photo upload triggers next-day fortune
`Given` that Iam registered user who receives a push notification at the set time,
`When` I upload my daily outfit photos using the AR interaction
`Then` the system should save my photo and generated a personalized fortune card at OO pm based on the collected data

## 6. Non-functional Requirements

## 7. User Interface Requirements
