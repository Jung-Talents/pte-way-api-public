# Feature: Authentication & User Management

## Overview

Handles user registration, login (email and social), session management, profile management, token credits, and account settings for the PTE Way platform.

---

## Feature Requirements

### FR-1.1: User Registration

- Users can register with email, password, first name, and last name.
- System sends an activation email with a unique activation token.
- Account remains inactive until the user clicks the activation link.
- Duplicate email addresses are rejected with a clear error message.
- Passwords are hashed before storage.

### FR-1.2: Email/Password Login

- Users can log in with their registered email and password.
- On successful login, the system returns a JWT token and user profile data.
- JWT token is stored server-side for session validation.
- Invalid credentials return an appropriate error message without revealing which field is wrong.
- **Implementation note:** JWT is issued and validated using `Microsoft.AspNetCore.Authentication.JwtBearer`. After signature verification, `JwtBearerEvents.OnTokenValidated` checks that the token in `user.token` column matches, enabling server-side session revocation on logout.

### FR-1.3: Social Login (Google OAuth)

- Users can log in or register using their Google account.
- If the Google email matches an existing account, the user is logged in.
- If no account exists, a new account is created from the Google profile data.
- Returns the same JWT token and user profile as regular login.
- **Implementation note:** Google ID token is validated server-side using `Google.Apis.Auth` (`GoogleJsonWebSignature.ValidateAsync(idToken, new ValidationSettings { Audience = [clientId] })`). The `payload.Email`, `payload.Name`, and `payload.Picture` fields are used to create or match the account.

### FR-1.4: Logout

- Users can end their session by logging out.
- The stored JWT token is invalidated on logout.
- All protected resources become inaccessible after logout.

### FR-1.5: User Profile Management

- Users can view their profile information.
- Users can update their profile including:
  - First name, last name
  - Profile image (uploaded to file storage)
  - Contact information
  - Target PTE score
- Profile image uploads support JPG and PNG formats.

### FR-1.6: Password Management

- Users can change their password while logged in.
- Requires the current password for verification.
- New password is hashed before storage using `BCrypt.Net-Next`.

### FR-1.7: Token Credit System

- Each user has a token balance for accessing practice and mock tests.
- Daily tokens are allocated automatically for active students on a 24-hour cycle.
- Promotional tokens can be credited to accounts by administrators.
- Token balance is deducted when starting a test session.
- Users can check their current token status and breakdown.
- VIP tokens provide unlimited access for a defined validity period.
- **Implementation note:** Daily allocation is handled by `DailyTokenHostedService`, a `BackgroundService` that runs once per day at midnight UTC. This replaces the inline login-time check used in simpler implementations.

### FR-1.8: Online Status Tracking

- Users can update their online/offline status.
- Online status is visible to other users in chat features.

### FR-1.9: Notification System

- Users can retrieve their notifications.
- Notifications include system announcements and activity updates.

### FR-1.10: Target Score Setting

- Users can set their target PTE score (10–90 scale).
- Target score is used for progress tracking and performance analytics.

### FR-1.11: Dashboard Data

- The system provides a personalised dashboard including:
  - Token balance and status
  - Recent test results
  - Progress summary across all sections
  - Upcoming or recommended practice
- Section-level progress data is available separately for detailed views.

---

## User Stories

### Registration & Activation

> **US-1.1**: As a new student, I want to register with my email and password so that I can create an account on the PTE Way platform.
>
> **Acceptance Criteria:**
> - I can enter my email, password, first name, and last name
> - I receive an activation email after registering
> - I cannot log in until I activate my account
> - I see an error if my email is already registered

> **US-1.2**: As a registered student, I want to activate my account by clicking the link in my email so that I can start using the platform.
>
> **Acceptance Criteria:**
> - Clicking the activation link activates my account
> - I can log in after activation
> - An expired or invalid link shows an error message

### Login & Session

> **US-1.3**: As a registered student, I want to log in with my email and password so that I can access my learning dashboard.
>
> **Acceptance Criteria:**
> - I enter my email and password
> - On success, I am redirected to my dashboard
> - On failure, I see a clear error message
> - My session persists until I log out or the token expires

> **US-1.4**: As a student, I want to log in with my Google account so that I can access the platform without creating a separate password.
>
> **Acceptance Criteria:**
> - I can click "Sign in with Google"
> - If I have an existing account with that email, I am logged in
> - If I don't have an account, one is created automatically
> - I receive the same access as email/password users

> **US-1.5**: As a logged-in student, I want to log out so that my session is securely ended.
>
> **Acceptance Criteria:**
> - Clicking logout ends my session
> - I cannot access protected pages after logout
> - My JWT token is invalidated

### Profile Management

> **US-1.6**: As a student, I want to view and edit my profile so that my information is up to date.
>
> **Acceptance Criteria:**
> - I can see my current profile information
> - I can update my name and contact details
> - I can upload a profile picture (JPG/PNG)
> - Changes are saved and reflected immediately

> **US-1.7**: As a student, I want to change my password so that I can keep my account secure.
>
> **Acceptance Criteria:**
> - I must enter my current password to verify identity
> - I can enter and confirm a new password
> - The new password is effective immediately
> - An error is shown if the current password is incorrect

### Token Management

> **US-1.8**: As a student, I want to receive daily tokens so that I can practice without purchasing additional credits.
>
> **Acceptance Criteria:**
> - I receive a set number of tokens each day
> - Daily tokens reset on a 24-hour cycle
> - I can see my current token balance on my dashboard

> **US-1.9**: As a student, I want to see my token balance and usage details so that I know how many tests I can take.
>
> **Acceptance Criteria:**
> - I can view my current token balance
> - I can see token type (standard vs VIP)
> - I can see expiry dates for time-limited tokens
> - I can see a breakdown of token sources (daily, promotional, purchased)

### Goal Setting

> **US-1.10**: As a student, I want to set my target PTE score so that the platform can track my progress towards my goal.
>
> **Acceptance Criteria:**
> - I can select a target score between 10 and 90
> - My target score appears on my dashboard
> - My progress is measured against this target

---

## API Endpoints

| Method | Endpoint                                  | Auth | Description                    |
| ------ | ----------------------------------------- | ---- | ------------------------------ |
| POST   | `/login`                                  | No   | Email/password login           |
| POST   | `/login/social-login`                     | No   | Google OAuth login             |
| POST   | `/register`                               | No   | Register new account           |
| POST   | `/register/activate-account`              | No   | Activate account via token     |
| POST   | `/logout`                                 | Yes  | End session                    |
| GET    | `/users/:id`                              | Yes  | Get user profile               |
| PUT    | `/users/:id/update-user-profile`          | Yes  | Update profile with image      |
| POST   | `/users/change-password`                  | Yes  | Change password                |
| GET    | `/users/:id/daily-token`                  | Yes  | Trigger daily token allocation |
| GET    | `/users/:id/get-token-details`            | Yes  | Get token details              |
| GET    | `/users/:id/token-status`                 | Yes  | Check VIP token status         |
| POST   | `/users/:id/update-online-status`         | Yes  | Update online status           |
| GET    | `/users/:id/notifications`                | Yes  | Get notifications              |
| POST   | `/users/set-target-score`                 | Yes  | Set target PTE score           |
| POST   | `/users/dashboard`                        | Yes  | Get dashboard data             |
| POST   | `/users/progress-section-dashboard`       | Yes  | Get section-level progress     |
| GET    | `/users/:id/carts/count`                  | Yes  | Get cart item count            |
| GET    | `/healthcheck`                            | No   | Service health check           |

---

## Data Models

### User

| Field              | Type     | Description                         |
| ------------------ | -------- | ----------------------------------- |
| id                 | int      | Primary key                         |
| email              | string   | Unique email address                |
| password           | string   | BCrypt hashed password              |
| first_name         | string   | First name                          |
| last_name          | string   | Last name                           |
| token              | string   | JWT session token (server-side copy for revocation) |
| actToken           | string   | Email activation token              |
| student            | int      | Student status flag                 |
| credit             | int      | Token credit balance                |
| daily_token        | int      | Daily token allocation              |
| promotional_credit | int      | Promotional token balance           |
| profile_image      | string   | S3 storage path for profile image   |
| target_score       | int      | Target PTE score (10–90)            |
| online_status      | int      | Online/offline flag                 |
| institute_id       | int      | Associated institute (nullable)     |
| created_at         | datetime | Account creation timestamp          |

**C# entity:** `PteWay.Domain/Entities/User.cs` — registered as `DbSet<User>` in `AppDbContext`.
