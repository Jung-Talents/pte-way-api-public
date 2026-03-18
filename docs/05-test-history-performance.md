# Feature: Test History & Performance Analytics

## Overview

Provides comprehensive tracking and reporting of test results and learning progress. Users can review past test attempts, view detailed score breakdowns, and monitor improvement over time across all four PTE sections.

---

## Feature Requirements

### FR-5.1: Mock Test History

- Users can view a list of all their past mock test attempts.
- Each entry shows the test name, date, and overall score.
- Users can click into any attempt for a detailed breakdown.
- History is sorted with most recent attempts first.

### FR-5.2: Sectional Test History

- Users can view a list of all past sectional test attempts.
- History is filterable by section (Speaking, Writing, Reading, Listening).
- Each entry shows the section, date, and score.

### FR-5.3: Detailed Test Reports

- Users can view detailed reports for any completed test.
- Reports include:
  - Overall score
  - Section-by-section breakdown (Speaking, Writing, Reading, Listening)
  - Individual question results
  - Category-level performance analysis
- Reports can be drilled down by category for granular insights.

### FR-5.4: Practice Progress Tracking

- Users can view their progress on practice sessions.
- Progress is tracked per section and per question type.
- Shows number of questions attempted, scores, and improvement trends.

### FR-5.5: Performance Dashboard

- A centralised view showing:
  - Practice progress across all sections
  - Mock test performance trends over time
  - Section-wise strengths and weaknesses
  - Progress toward the student's target score
- Dashboard data includes scoring statistics and averages.

### FR-5.6: Section-Level Progress Dashboard

- Detailed progress view per PTE section.
- Shows marks and completion status for each question type within a section.
- Highlights question types with low scores for targeted improvement.

---

## User Stories

### Test History

> **US-5.1**: As a student, I want to view my mock test history so that I can see how I have performed over time.
>
> **Acceptance Criteria:**
> - I can see a list of all my mock test attempts
> - Each entry shows the test name, date taken, and overall score
> - The list is sorted by most recent first
> - I can click into any attempt for more details

> **US-5.2**: As a student, I want to see a detailed report for a completed test so that I understand my strengths and weaknesses.
>
> **Acceptance Criteria:**
> - I can view the score for each section (Speaking, Writing, Reading, Listening)
> - I can see my performance on individual question types
> - I can see which categories I scored highest and lowest in
> - The report clearly highlights areas for improvement

> **US-5.3**: As a student, I want to view my sectional test history so that I can track improvement in specific areas.
>
> **Acceptance Criteria:**
> - I can filter history by section
> - Each entry shows the date and score
> - I can compare scores across attempts to see improvement over time

### Performance Analytics

> **US-5.4**: As a student, I want to view my performance dashboard so that I can get an overview of my learning progress.
>
> **Acceptance Criteria:**
> - I can see my practice progress for each section
> - I can see my mock test score trends displayed as a chart
> - I can see how close I am to my target score
> - The dashboard updates automatically as I complete tests

> **US-5.5**: As a student, I want to see practice progress per section so that I know which question types need more work.
>
> **Acceptance Criteria:**
> - I can select a section to see detailed progress
> - Each question type shows the number attempted and average score
> - Low-scoring question types are highlighted
> - A progress percentage is shown for each type

---

## API Endpoints

### Test History

| Method | Endpoint                                           | Auth | Description                      |
| ------ | -------------------------------------------------- | ---- | -------------------------------- |
| POST   | `/test-history/mock-test`                          | Yes  | List mock test history           |
| POST   | `/test-history/sectional-test`                     | Yes  | List sectional test history      |
| POST   | `/test-history/history-details`                    | Yes  | Get detailed test results        |
| POST   | `/test-history/report-history-detail`              | Yes  | Get detailed test report         |
| POST   | `/test-history/report-history-category-detail`     | Yes  | Get category-level report        |

### Performance Analytics

| Method | Endpoint                              | Auth | Description                        |
| ------ | ------------------------------------- | ---- | ---------------------------------- |
| POST   | `/performance/practice`               | Yes  | Get practice progress data         |
| POST   | `/performance/mock`                   | Yes  | Get mock test performance data     |
| POST   | `/users/dashboard`                    | Yes  | Get dashboard overview             |
| POST   | `/users/progress-section-dashboard`   | Yes  | Get section-level progress         |

---

## Data Models

### UserProgress

| Field        | Type     | Description                      |
| ------------ | -------- | -------------------------------- |
| id           | int      | Primary key                      |
| user_id      | int      | Foreign key to User              |
| section      | string   | PTE section                      |
| category     | string   | Question category/type           |
| marks        | float    | Score achieved                   |
| total_marks  | float    | Maximum possible score           |
| attempted_at | datetime | Attempt timestamp                |

### PracticeResults

| Field         | Type     | Description                       |
| ------------- | -------- | --------------------------------- |
| id            | int      | Primary key                       |
| user_id       | int      | Foreign key to User               |
| section       | string   | PTE section                       |
| question_type | string   | Question type within section      |
| score         | float    | Score achieved                    |
| completed_at  | datetime | Completion timestamp              |

---

## Implementation Notes

**EF Core queries:** Performance dashboard and section-level analytics involve multi-table joins and aggregations. These are implemented using EF Core LINQ for simple lookups and `FromSqlRaw()` / `FromSqlInterpolated()` for complex aggregation queries where raw SQL provides better performance.

```csharp
// Example: section score averages using FromSqlRaw
var sectionAvg = await _context.UserTestResults
    .FromSqlRaw(@"
        SELECT section, AVG(score) as avg_score, COUNT(*) as attempts
        FROM user_progress
        WHERE user_id = {0}
        GROUP BY section", userId)
    .ToListAsync();
```

**DbSet registrations in `AppDbContext`:**
```csharp
public DbSet<UserTest> UserTests { get; set; }
public DbSet<UserTestResult> UserTestResults { get; set; }
public DbSet<UserTestSectional> UserTestSectionals { get; set; }
public DbSet<UserTestResultSectional> UserTestResultSectionals { get; set; }
public DbSet<UserProgress> UserProgress { get; set; }
public DbSet<PracticeResults> PracticeResults { get; set; }
```
