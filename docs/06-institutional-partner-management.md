# Feature: Institutional & Partner Management

## Overview

Supports institutional access where institutes (coaching centres, schools) can manage groups of student users on the PTE Way platform. Also includes a partner program and an affiliate/referral program for revenue sharing.

> **PTE Way Note:** Review the specific commission rates, subscription tiers, and institute feature set required for the PTE Way audience before finalising these requirements.

---

## Feature Requirements

### FR-6.1: Institute Registration & Management

- Institutes can register and manage their organisation on the platform.
- Institutes can have multiple students associated with their account.
- Students can submit requests to join an institute.
- Institutes can approve or reject join requests.
- Institute-level subscriptions provide access for all associated students.

### FR-6.2: Institute-Student Association

- Students can be linked to an institute via an institute identifier.
- Institute join requests can be submitted and approved/rejected.
- Institute users are tracked in a dedicated table.
- A student can only be associated with one institute at a time.

### FR-6.3: Institute Mock Test Configuration

- Institutes can configure which mock tests are available to their students.
- Students see only the mock tests that their institute has enabled.
- Institute administrators can enable or disable specific tests at any time.

### FR-6.4: Partner Program

- Partners can manage their own groups of users.
- Partner users have separate tracking for tests and results.
- Partners can manage practice add-ons for their users.
- Partner user results are stored and reportable.

### FR-6.5: Affiliate Program

- Users can participate in an affiliate/referral program.
- Affiliates earn commissions on purchases made by referred users.
- Commission rates are configurable per affiliate.
- Lead tracking connects referred users to their affiliate source.
- Payment history tracks affiliate earnings over time.

### FR-6.6: Institute Subscriptions

- Dedicated subscription plans for institutional accounts.
- Institute subscriptions cover platform access for all associated students.
- Separate pricing tiers for institutional plans vs individual student plans.
- Subscription history is tracked per institute and per student.

---

## User Stories

> **US-6.1**: As an institute administrator, I want to register my organisation so that I can manage my students' PTE preparation on the platform.
>
> **Acceptance Criteria:**
> - I can create an institute account
> - I can invite or approve students to join my institute
> - I can see all students currently associated with my institute

> **US-6.2**: As a student, I want to join my institute on the platform so that I can access the resources provided by my coaching centre.
>
> **Acceptance Criteria:**
> - I can find and request to join my institute
> - Once approved, I can access institute-provided resources
> - I can see my institute association on my profile

> **US-6.3**: As an institute administrator, I want to configure which mock tests my students can access so that I can align their preparation with my curriculum.
>
> **Acceptance Criteria:**
> - I can see all available mock tests
> - I can enable or disable specific tests for my students
> - Students only see the tests I have enabled for them

> **US-6.4**: As an affiliate, I want to track my referrals and earnings so that I can monitor my affiliate income.
>
> **Acceptance Criteria:**
> - I can see a list of users I have referred to the platform
> - I can see my commission rate and total accumulated earnings
> - I can view a history of my affiliate payments

---

## Data Models

### Institute

| Field      | Type     | Description                  |
| ---------- | -------- | ---------------------------- |
| id         | int      | Primary key                  |
| name       | string   | Institute name               |
| status     | int      | Active/inactive              |
| created_at | datetime | Registration timestamp       |

### InstituteUser

| Field        | Type | Description               |
| ------------ | ---- | ------------------------- |
| id           | int  | Primary key               |
| institute_id | int  | Foreign key to Institute  |
| user_id      | int  | Foreign key to User       |

### InstituteJoin

| Field        | Type     | Description               |
| ------------ | -------- | ------------------------- |
| id           | int      | Primary key               |
| institute_id | int      | Foreign key to Institute  |
| user_id      | int      | Foreign key to User       |
| status       | int      | Pending/approved/rejected |
| created_at   | datetime | Request timestamp         |

### Affiliation

| Field           | Type    | Description               |
| --------------- | ------- | ------------------------- |
| id              | int     | Primary key               |
| name            | string  | Affiliate program name    |
| commission_rate | decimal | Commission percentage     |
| status          | int     | Active/inactive           |

### AffiliateUser

| Field          | Type     | Description                |
| -------------- | -------- | -------------------------- |
| id             | int      | Primary key                |
| affiliation_id | int      | Foreign key to Affiliation |
| user_id        | int      | Foreign key to User        |
| earnings       | decimal  | Total accumulated earnings |
| created_at     | datetime | Join timestamp             |

### AffiliationLeads

| Field          | Type     | Description                         |
| -------------- | -------- | ----------------------------------- |
| id             | int      | Primary key                         |
| affiliate_id   | int      | Foreign key to AffiliateUser        |
| referred_user_id | int    | Foreign key to referred User        |
| created_at     | datetime | Lead creation timestamp             |

### SubscriptionPlanInstitute

| Field      | Type    | Description                           |
| ---------- | ------- | ------------------------------------- |
| id         | int     | Primary key                           |
| name       | string  | Plan name                             |
| price      | decimal | Plan price                            |
| duration   | int     | Validity period (days)                |
| max_users  | int     | Maximum students covered              |
| status     | int     | Active/inactive                       |

---

## Implementation Notes

**Join table configurations:** The many-to-many relationships between institutes and users (`InstituteUser`) and between affiliates and their referred users (`AffiliationLeads`) are configured using EF Core Fluent API in `PteWay.Infrastructure/Persistence/Configurations/`:

```csharp
// InstituteUserConfiguration.cs
public class InstituteUserConfiguration : IEntityTypeConfiguration<InstituteUser>
{
    public void Configure(EntityTypeBuilder<InstituteUser> builder)
    {
        builder.HasKey(x => x.Id);
        builder.HasOne<Institute>().WithMany().HasForeignKey(x => x.InstituteId);
        builder.HasOne<User>().WithMany().HasForeignKey(x => x.UserId);
        builder.ToTable("institute_users");
    }
}
```

**DbSet registrations in `AppDbContext`:**
```csharp
public DbSet<Institute> Institutes { get; set; }
public DbSet<InstituteUser> InstituteUsers { get; set; }
public DbSet<InstituteJoin> InstituteJoins { get; set; }
public DbSet<Affiliation> Affiliations { get; set; }
public DbSet<AffiliateUser> AffiliateUsers { get; set; }
public DbSet<AffiliationLeads> AffiliationLeads { get; set; }
public DbSet<SubscriptionPlanInstitute> SubscriptionPlansInstitute { get; set; }
```
