# Feature: Media & Content Management

## Overview

Manages multimedia learning content including YouTube video integration, file uploads, blog content, and static CMS pages for the PTE Way platform.

---

## Feature Requirements

### FR-7.1: YouTube Video Management

- The platform hosts links to YouTube tutorial and learning videos.
- Videos are categorised by type (e.g., tips, tutorials, exam strategies).
- Users can browse videos by category or type.
- Video types are managed as a configurable list by administrators.

### FR-7.2: File Upload (Storage)

- The platform supports file uploads to cloud storage for:
  - User profile images
  - Chat media (images, videos)
  - Document storage (PDF study materials)
  - Broadcast images
- Uploaded files receive unique filenames to prevent collisions.
- Files are stored with appropriate access control for their content type.
- Storage paths are organised by content type:
  - `userprofile/` — Profile images
  - `chatimages/` — Chat media
  - `storage/` — General documents and study PDFs
  - `broadcastimages/` — Broadcast images
- **Implementation note:** File uploads use ASP.NET Core's built-in `IFormFile` (no Multer equivalent needed). Files are uploaded to AWS S3 via the `AWSSDK.S3` package (`AmazonS3Client.PutObjectAsync`). The `IStorageService` abstraction in `PteWay.Application` is implemented by `S3StorageService` in `PteWay.Infrastructure`.

### FR-7.3: Blog System

- Blog posts with categories and tags for educational content.
- Users can comment on blog posts.
- Blog subscription for email updates.
- Administrator-managed blog content.
- **Implementation note:** Blog subscription notification emails are sent via `MailKit` using the `IEmailService` interface. Email templates are rendered using Razor views or a Scriban template engine.

### FR-7.4: CMS Pages

- Static content pages manageable by administrators (e.g., About, Privacy Policy, FAQ).
- Template-based content rendering.

---

## User Stories

### Video Content

> **US-7.1**: As a student, I want to browse tutorial videos so that I can learn PTE strategies and tips.
>
> **Acceptance Criteria:**
> - I can see a list of available YouTube videos
> - Videos are organised by category/type
> - I can filter videos by type
> - Clicking a video opens it for viewing

> **US-7.2**: As a student, I want to view videos by category so that I can find content relevant to my study focus.
>
> **Acceptance Criteria:**
> - I can see video type categories
> - I can select a category to see related videos
> - Each video shows its title and type

### File Uploads

> **US-7.3**: As a student, I want to upload a profile picture so that other users can identify me.
>
> **Acceptance Criteria:**
> - I can select an image file (JPG, PNG)
> - The image is uploaded and displayed on my profile
> - The old image is replaced when I upload a new one

> **US-7.4**: As a student, I want to share images in chat so that I can communicate visually with other students.
>
> **Acceptance Criteria:**
> - I can select an image or video file to upload in chat
> - The media appears inline in the chat conversation
> - Other users can view the shared media

---

## API Endpoints

| Method | Endpoint                              | Auth | Description                    |
| ------ | ------------------------------------- | ---- | ------------------------------ |
| GET    | `/media/youtube-videos`               | Yes  | Get all YouTube videos         |
| GET    | `/media/youtube-videos/types/:type`   | Yes  | Get videos by type             |
| GET    | `/media/youtube-type`                 | Yes  | Get video type categories      |
| POST   | `/chat/upload-media`                  | Yes  | Upload media file (chat)       |
| PUT    | `/users/:id/update-user-profile`      | Yes  | Upload profile image           |

---

## Data Models

### YoutubeVideoType

| Field  | Type   | Description      |
| ------ | ------ | ---------------- |
| id     | int    | Primary key      |
| name   | string | Video type name  |
| status | int    | Active/inactive  |

### YoutubeVideos

| Field   | Type     | Description               |
| ------- | -------- | ------------------------- |
| id      | int      | Primary key               |
| title   | string   | Video title               |
| url     | string   | YouTube embed URL         |
| type_id | int      | Foreign key to VideoType  |
| status  | int      | Active/inactive           |

### Storage

| Field      | Type     | Description              |
| ---------- | -------- | ------------------------ |
| id         | int      | Primary key              |
| filename   | string   | File name in storage     |
| path       | string   | Storage path             |
| type       | string   | File type/category       |
| user_id    | int      | Uploader user ID         |
| created_at | datetime | Upload timestamp         |

### Blog

| Field       | Type     | Description         |
| ----------- | -------- | ------------------- |
| id          | int      | Primary key         |
| title       | string   | Blog title          |
| content     | text     | Blog body           |
| category_id | int      | Blog category       |
| author_id   | int      | Author (admin)      |
| status      | int      | Published/draft     |
| created_at  | datetime | Publication date    |

---

## Implementation Notes

**File upload controller pattern:**

```csharp
[HttpPost("upload-media")]
[Authorize]
public async Task<IActionResult> UploadMedia([FromForm] IFormFile file)
{
    var key = $"{Guid.NewGuid()}{Path.GetExtension(file.FileName)}";
    var url = await _storageService.UploadAsync(
        file.OpenReadStream(), "chatimages/", key, file.ContentType);
    return Ok(ApiResponse<string>.Ok(url));
}
```

**DbSet registrations in `AppDbContext`:**
```csharp
public DbSet<YoutubeVideoType> YoutubeVideoTypes { get; set; }
public DbSet<YoutubeVideos> YoutubeVideos { get; set; }
public DbSet<Storage> Storages { get; set; }
public DbSet<Blog> Blogs { get; set; }
```
