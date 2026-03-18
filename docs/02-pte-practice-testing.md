# Feature: PTE Practice & Testing

## Overview

The core learning engine of the PTE Way platform. Provides practice tests, full mock exams, and sectional tests across all four PTE Academic sections: Speaking, Writing, Reading, and Listening. Also includes weekly prediction content and last-minute study materials.

---

## Feature Requirements

### FR-2.1: Practice Tests

- Users can practise individual question types for each PTE section.
- Practice sessions consume tokens from the user's balance.
- Practice results are saved for performance tracking and analytics.
- Each section has its own practice flow, question types, and scoring logic.
- Users can access weekly prediction questions for focused, exam-relevant study.
- A "Last Minute Study" feature provides curated quick-review materials.

**Supported question types per section:**

| Section   | Question Types |
|-----------|----------------|
| Speaking  | Read Aloud, Repeat Sentence, Describe Image, Re-tell Lecture, Answer Short Question |
| Writing   | Summarize Written Text, Write Essay |
| Reading   | Multiple Choice (Single), Multiple Choice (Multiple), Re-order Paragraphs, Fill in the Blanks (Drag-and-Drop), Reading & Writing Fill in the Blanks |
| Listening | Summarize Spoken Text, Multiple Choice (Single), Multiple Choice (Multiple), Fill in the Blanks, Highlight Correct Summary, Select Missing Word, Highlight Incorrect Words, Write from Dictation |

### FR-2.2: Mock Tests (Full Exam Simulation)

- Users can take full-length PTE mock exams covering all four sections.
- Mock tests follow the official PTE Academic exam format and timing.
- Each mock test has a defined set of questions across sections.
- On completion, users receive a score breakdown by section.
- Mock tests require tokens or purchased access to unlock.
- Users can re-attempt unlocked mock tests; each attempt is recorded separately.

### FR-2.3: Sectional Tests

- Users can take tests focused on a single PTE section.
- Each section has its own question bank and scoring logic.
- Sectional test results are tracked separately from mock tests.
- Users can view history of their sectional test attempts.

### FR-2.4: Test Unlocking

- Mock tests can be unlocked using token credits.
- Users can browse available tests and see which are locked or unlocked.
- Purchasing a token package unlocks a set of mock tests.
- Individual tests can also be unlocked using credits.
- Unlocked tests remain accessible for future attempts.

### FR-2.5: Question Categories

- Questions are organised by category mapping to PTE question types.
- Users can filter practice sessions by category.
- Category-level performance data is available in analytics.

### FR-2.6: Weekly Prediction

- A curated set of prediction questions updated weekly.
- Questions reflect likely exam topics for the current week.
- Prediction questions can be practised using the standard practice flow.

### FR-2.7: Last Minute Study

- A curated set of high-priority study materials for students close to their exam date.
- Materials cover all four PTE sections.

---

## User Stories

### Practice Tests

> **US-2.1**: As a student, I want to practise individual PTE question types so that I can improve specific skills.
>
> **Acceptance Criteria:**
> - I can select a PTE section (Speaking, Writing, Reading, Listening)
> - I can choose a specific question type within that section
> - I see a practice question and can submit my answer
> - My response is scored and I receive feedback
> - My token balance is deducted for the practice session

> **US-2.2**: As a student, I want to access weekly prediction questions so that I can focus on likely exam topics.
>
> **Acceptance Criteria:**
> - I can view the current week's prediction questions
> - Questions are updated on a weekly cycle
> - I can practise prediction questions like regular questions

> **US-2.3**: As a student, I want to use Last Minute Study materials so that I can quickly review key content before my exam.
>
> **Acceptance Criteria:**
> - I can access a curated set of high-priority study materials
> - Materials cover all four PTE sections
> - I can mark materials as reviewed

### Mock Tests

> **US-2.4**: As a student, I want to take a full mock PTE exam so that I can simulate the real test experience.
>
> **Acceptance Criteria:**
> - I can start a mock test that covers all four sections in exam order
> - The test is timed according to real PTE format
> - I cannot skip between sections out of order
> - On completion, I receive a score for each section
> - My overall score is calculated and displayed

> **US-2.5**: As a student, I want to unlock mock tests using my tokens so that I can access premium test content.
>
> **Acceptance Criteria:**
> - I can see which mock tests are available and their token cost
> - I can unlock a test if I have sufficient tokens
> - My token balance is deducted upon unlocking
> - The unlocked test remains accessible for future attempts

> **US-2.6**: As a student, I want to re-attempt a mock test so that I can track my improvement over time.
>
> **Acceptance Criteria:**
> - I can re-take any mock test I have unlocked
> - Each attempt is recorded separately
> - I can compare scores across attempts in my test history

### Sectional Tests

> **US-2.7**: As a student, I want to take a sectional test for a specific PTE section so that I can focus on my weaker areas.
>
> **Acceptance Criteria:**
> - I can choose a single section (Speaking, Writing, Reading, or Listening)
> - The test contains only questions from that section
> - I receive a section-specific score on completion
> - My result is saved and visible in my test history

> **US-2.8**: As a student, I want to view my sectional test history so that I can track my progress in each section.
>
> **Acceptance Criteria:**
> - I can see a list of all my past sectional test attempts
> - Each entry shows the section, date, and score
> - I can click into a result for a detailed breakdown

---

## API Endpoints

### Practice

| Method | Endpoint                              | Auth | Description                        |
| ------ | ------------------------------------- | ---- | ---------------------------------- |
| POST   | `/practice/speaking`                  | Yes  | Get speaking practice questions    |
| POST   | `/practice/writing`                   | Yes  | Get writing practice questions     |
| POST   | `/practice/reading`                   | Yes  | Get reading practice questions     |
| POST   | `/practice/listening`                 | Yes  | Get listening practice questions   |
| POST   | `/users/practice-weekly-prediction`   | Yes  | Get weekly prediction questions    |
| POST   | `/users/last-minute-study`            | Yes  | Get last minute study materials    |

### Mock Tests

| Method | Endpoint                              | Auth | Description                        |
| ------ | ------------------------------------- | ---- | ---------------------------------- |
| POST   | `/mock-test/speaking`                 | Yes  | Get speaking mock test questions   |
| POST   | `/mock-test/writing`                  | Yes  | Get writing mock test questions    |
| POST   | `/mock-test/reading`                  | Yes  | Get reading mock test questions    |
| POST   | `/mock-test/listening`                | Yes  | Get listening mock test questions  |
| POST   | `/purchase/mock-test-list-to-unlock`  | Yes  | List tests available to unlock     |
| POST   | `/purchase/unlock-mock-by-credits`    | Yes  | Unlock a test using credits        |

### Sectional Tests

| Method | Endpoint                              | Auth | Description                        |
| ------ | ------------------------------------- | ---- | ---------------------------------- |
| POST   | `/sectional-test/speaking`            | Yes  | Get speaking sectional questions   |
| POST   | `/sectional-test/writing`             | Yes  | Get writing sectional questions    |
| POST   | `/sectional-test/reading`             | Yes  | Get reading sectional questions    |
| POST   | `/sectional-test/listening`           | Yes  | Get listening sectional questions  |
| POST   | `/sectional-test/history`             | Yes  | Get sectional test history         |

---

## Data Models

### Test (Mock Test Definition)

| Field      | Type     | Description            |
| ---------- | -------- | ---------------------- |
| id         | int      | Primary key            |
| name       | string   | Test name              |
| status     | int      | Active/inactive        |
| created_at | datetime | Creation timestamp     |

### UserTest (Mock Test Attempt)

| Field        | Type     | Description                |
| ------------ | -------- | -------------------------- |
| id           | int      | Primary key                |
| user_id      | int      | Foreign key to User        |
| test_id      | int      | Foreign key to Test        |
| score        | float    | Overall score              |
| completed_at | datetime | Completion timestamp       |
| status       | int      | Completion status          |

### UserTestResult (Mock Test Score Breakdown)

| Field           | Type  | Description                |
| --------------- | ----- | -------------------------- |
| id              | int   | Primary key                |
| user_test_id    | int   | Foreign key to UserTest    |
| speaking_score  | float | Speaking section score     |
| writing_score   | float | Writing section score      |
| reading_score   | float | Reading section score      |
| listening_score | float | Listening section score    |

### UserTestSectional (Sectional Test Attempt)

| Field        | Type     | Description                |
| ------------ | -------- | -------------------------- |
| id           | int      | Primary key                |
| user_id      | int      | Foreign key to User        |
| section      | string   | Section name               |
| score        | float    | Section score              |
| completed_at | datetime | Completion timestamp       |

### Question Entities

Separate question tables per section:

- `QuestionSectionalSpeaking`
- `QuestionSectionalWriting`
- `QuestionSectionalReading`
- `QuestionSectionalListening`

Each entity contains section-specific fields for question content, answer options, audio/image asset references, and scoring criteria.

**EF Core mapping:** Each question entity is registered as its own `DbSet<T>` in `AppDbContext`:

```csharp
public DbSet<QuestionSectionalSpeaking> QuestionsSectionalSpeaking { get; set; }
public DbSet<QuestionSectionalWriting> QuestionsSectionalWriting { get; set; }
public DbSet<QuestionSectionalReading> QuestionsSectionalReading { get; set; }
public DbSet<QuestionSectionalListening> QuestionsSectionalListening { get; set; }
public DbSet<Question> Questions { get; set; }
public DbSet<Test> Tests { get; set; }
public DbSet<UserTest> UserTests { get; set; }
public DbSet<UserTestResult> UserTestResults { get; set; }
public DbSet<UserTestSectional> UserTestSectionals { get; set; }
```

Entity configurations (table names, column types, relationships) are defined using EF Core Fluent API in `PteWay.Infrastructure/Persistence/Configurations/`.
