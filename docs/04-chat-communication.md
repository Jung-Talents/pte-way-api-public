# Feature: Chat & Communication

## Overview

Real-time communication features including a public group chat for all logged-in users and private direct messaging between individual users. Supports text, image, and video messages. Also covers system-wide broadcast announcements.

Real-time message delivery is implemented using **SignalR** (`Microsoft.AspNetCore.SignalR`). The REST endpoints listed in this document handle message history loading and media upload. Live message push uses the SignalR hub.

---

## Feature Requirements

### FR-4.1: Public Group Chat

- All logged-in users can participate in a public group chat.
- Messages are visible to all online users in the group.
- Users can send text messages to the group.
- Message history is paginated with "load more" functionality.
- New messages appear in real-time for all participants via the SignalR hub.

### FR-4.2: Private Direct Messaging

- Users can send private messages to other individual users.
- Direct message conversations are visible only to the two participants.
- Users can view their personal chat history with any other user.
- Message history is paginated.
- Real-time delivery is routed via SignalR using `Clients.User(receiverId)` — messages arrive instantly for online recipients.

### FR-4.3: Media Sharing in Chat

- Users can upload and share images in chat conversations.
- Users can upload and share videos in chat conversations.
- Media files are uploaded to file storage (e.g., AWS S3).
- Uploaded media is accessible via a public URL.

### FR-4.4: Online User Tracking

- Users can see who is currently online.
- Online user list supports pagination via "load more".
- Users can update their own online/offline status.

### FR-4.5: Broadcast Messages

- System-wide announcements can be sent to all users.
- Broadcasts can optionally target users by nationality or user type.
- Broadcast messages can include an attached image.

---

## User Stories

### Group Chat

> **US-4.1**: As a student, I want to participate in a group chat so that I can interact with other PTE Way students.
>
> **Acceptance Criteria:**
> - I can see the group chat when I navigate to the chat section
> - I can read messages from other users
> - I can send text messages to the group
> - Messages appear in chronological order
> - I can load older messages by scrolling up

> **US-4.2**: As a student, I want to see who is online so that I know who I can chat with.
>
> **Acceptance Criteria:**
> - I can see a list of currently online users
> - I can load more online users if the list is long
> - Online status reflects near-real-time state

### Direct Messaging

> **US-4.3**: As a student, I want to send a private message to another user so that I can have a one-on-one conversation.
>
> **Acceptance Criteria:**
> - I can select a user from the online list
> - I can send a text message to that user
> - Only the two of us can see the conversation
> - I can view our full message history

### Media Sharing

> **US-4.4**: As a student, I want to share images and videos in chat so that I can communicate more effectively.
>
> **Acceptance Criteria:**
> - I can upload an image or video file
> - The media is displayed inline in the chat
> - Other users can view the shared media
> - Supported formats include common image and video types

---

## API Endpoints

| Method | Endpoint                           | Auth | Description                      |
| ------ | ---------------------------------- | ---- | -------------------------------- |
| POST   | `/chat/get`                        | Yes  | Get group chat messages          |
| POST   | `/chat/send-message`               | Yes  | Send a chat message              |
| POST   | `/chat/load-more-online-users`     | Yes  | Paginate online users            |
| POST   | `/chat/get-personal-chat`          | Yes  | Get direct message history       |
| POST   | `/chat/upload-media`               | Yes  | Upload image/video to chat       |
| POST   | `/chat/more-public-chat`           | Yes  | Load more public chat messages   |
| POST   | `/users/get-group`                 | Yes  | Get group chat info              |

---

## SignalR Hub Specification

### Hub Endpoint

```
/hubs/chat
```

Requires JWT Bearer authentication. Connect using the `@microsoft/signalr` JS client:

```js
import * as signalR from "@microsoft/signalr";

const connection = new signalR.HubConnectionBuilder()
  .withUrl("/hubs/chat", {
    accessTokenFactory: () => localStorage.getItem("token"),
  })
  .withAutomaticReconnect()
  .build();

await connection.start();
```

### Hub Methods (client → server)

| Method | Parameters | Description |
|---|---|---|
| `SendGroupMessage` | `message: string` | Send a message to the public group chat |
| `SendPrivateMessage` | `receiverId: int, message: string` | Send a private message to a specific user |

### Hub Events (server → client)

| Event | Payload | Description |
|---|---|---|
| `ReceiveGroupMessage` | `Chat` object | A new group message has arrived |
| `ReceivePrivateMessage` | `Chat` object | A new private message has arrived |
| `UserOnline` | `userId: int` | A user has connected |
| `UserOffline` | `userId: int` | A user has disconnected |

### Connection Lifecycle

- **OnConnectedAsync**: Sets the user's `online_status = 1` in the database and broadcasts `UserOnline` to all clients.
- **OnDisconnectedAsync**: Sets `online_status = 0` and broadcasts `UserOffline` to all clients.

### REST vs SignalR Responsibility Split

| Action | Mechanism |
|---|---|
| Send new message (real-time) | SignalR hub method |
| Load message history | REST `POST /chat/get` |
| Load more messages (pagination) | REST `POST /chat/more-public-chat` |
| Load personal chat history | REST `POST /chat/get-personal-chat` |
| Upload media | REST `POST /chat/upload-media` |
| Get online users list | REST `POST /chat/load-more-online-users` |

---

## Data Models

### Chat

| Field       | Type     | Description                               |
| ----------- | -------- | ----------------------------------------- |
| id          | int      | Primary key                               |
| user_id     | int      | Sender user ID                            |
| receiver_id | int      | Receiver user ID (null for group chat)    |
| message     | string   | Message content                           |
| type        | string   | Message type (text, image, video)         |
| group_id    | int      | Group ID (for group messages)             |
| created_at  | datetime | Message timestamp                         |

### Groups

| Field      | Type     | Description         |
| ---------- | -------- | ------------------- |
| id         | int      | Primary key         |
| name       | string   | Group name          |
| status     | int      | Active/inactive     |
| created_at | datetime | Creation timestamp  |

### Broadcast

| Field       | Type     | Description                    |
| ----------- | -------- | ------------------------------ |
| id          | int      | Primary key                    |
| title       | string   | Broadcast title                |
| message     | string   | Broadcast content              |
| image       | string   | Attached image (storage path)  |
| nationality | string   | Target nationality (nullable)  |
| user_type   | string   | Target user type (nullable)    |
| created_at  | datetime | Broadcast timestamp            |
