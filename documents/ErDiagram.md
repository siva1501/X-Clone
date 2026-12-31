# ER Diagram

## Project: X-Clone

The following proposed database design uses Django ORM and PostgreSQL. The Mermaid diagram can be rendered directly in GitHub or a Mermaid-compatible Markdown viewer.

```mermaid
erDiagram
    USER ||--o| PROFILE : has
    USER ||--o{ POST : creates
    USER ||--o{ FOLLOW : follows
    USER ||--o{ FOLLOW : is_followed
    USER ||--o{ LIKE : gives
    POST ||--o{ LIKE : receives
    POST ||--o{ POST : has_replies
    POST ||--o{ MEDIA : contains

    USER {
        bigint id PK
        string username UK
        string email UK
        string password
        boolean is_active
        datetime date_joined
    }
    PROFILE {
        bigint id PK
        bigint user_id FK,UK
        string display_name
        text bio
        string profile_picture
        string cover_image
    }
    POST {
        bigint id PK
        bigint user_id FK
        bigint parent_post_id FK "nullable"
        text content
        datetime created_at
        datetime updated_at
    }
    FOLLOW {
        bigint id PK
        bigint follower_id FK
        bigint following_id FK
        datetime created_at
    }
    LIKE {
        bigint id PK
        bigint user_id FK
        bigint post_id FK
        datetime created_at
    }
    MEDIA {
        bigint id PK
        bigint post_id FK
        string file
        string media_type
        datetime created_at
    }
```

## ER Diagram Key Design Points

### USER Entity

- Stores account details for authentication.
- Uses Django's authentication system with a custom user model extending `AbstractUser` to enforce unique email addresses.
- Passwords are hashed using Django's password management functions, never stored as plain text.
- Both personas use the same user model.

### PROFILE Entity

- Extends USER with display name, bio, profile picture and cover image.
- Uses `OneToOneField` to associate a profile with a user.
- Only the account owner can update their profile.

### POST Entity

- Stores text content, author and creation/update timestamps.
- Uses a `ForeignKey` to USER.
- Uses an optional self-referencing `parent_post` foreign key to support threaded replies.
- A top-level post has no parent; a reply references another post or reply.
- Only the author can edit or delete their post.
- A suggested initial text limit is 280 characters.

### FOLLOW Entity

- Connects two USER records through `follower` and `following` foreign keys.
- A composite unique constraint on `(follower, following)` prevents duplicate follows.
- A check constraint prevents users from following themselves.

### LIKE Entity

- Connects a USER with a POST.
- A composite unique constraint on `(user, post)` prevents duplicate likes.
- Unliking removes the corresponding LIKE record.

### MEDIA Entity

- Stores image or video file references associated with a POST.
- One post can contain multiple media attachments.
- Validate media type and file size before accepting uploads.
- Store files in persistent media storage; store their references in the database.

## Key Relationships

| Relationship | Type | Description |
|---|---|---|
| USER → PROFILE | One-to-zero-or-one | A user has at most one profile. |
| USER → POST | One-to-many | A user can create multiple posts. |
| USER → FOLLOW | One-to-many | A user can follow and be followed by many users. |
| USER → LIKE | One-to-many | A user can like multiple posts. |
| POST → LIKE | One-to-many | A post can receive multiple likes. |
| POST → POST | Self-referencing | A post can have multiple nested replies. |
| POST → MEDIA | One-to-many | A post can contain multiple media files. |

## Database Constraints and Deletion Rules

- Username and email must be unique.
- Each user can have at most one profile.
- A user cannot follow themselves or follow the same user twice.
- A user cannot like the same post twice.
- Use `CASCADE` for dependent profile, follow, like and media records.
- For the initial version, deleting a post also deletes its nested replies and associated likes and media records. This behavior should be confirmed before implementation.
- Deleting database media records does not automatically delete stored files; implement storage cleanup separately.
- Authorization must be enforced in Django views or API permissions, not only in the frontend.

## Design Decisions

- Replies use the POST model instead of a separate COMMENT model to support X-style threaded conversations without duplicating content fields.
- Django manages authentication and sessions; a custom SESSION entity is unnecessary for the initial version.
- Configure the custom user model before running the initial migrations.
- Verification badges, visibility boosts and edit history are excluded from the initial scope.