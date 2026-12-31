# User Stories

## Project: X-Clone

ISBAT means "I should be able to". Each story describes a user need and its benefit. Stories are ordered by suggested implementation priority.

## Phase 1 — Day 1: Minimum Usable Product

- **US-01:** As a visitor ISBAT view public posts so I can discover content without an account.
- **US-02:** As Sivashankara ISBAT register with a username, email and password so I can create an account.
- **US-03:** As Sivashankara ISBAT log in so I can access authenticated features.
- **US-04:** As Sivashankara ISBAT create a text post so I can share my thoughts.
- **US-05:** As Sivashankara ISBAT log out so I can end my session securely.

## Phase 2 — CRUD, Authorization and Error Handling

- **US-06:** As Sivashankara ISBAT view an individual post so I can read its content.
- **US-07:** As Sivashankara ISBAT edit my own post so I can correct its content.
- **US-08:** As Sivashankara ISBAT delete my own post so I can remove unwanted content.
- **US-09:** As Sivashankara ISBAT prevent other users from editing or deleting my posts so my content stays protected.
- **US-10:** As Sivashankara ISBAT view my profile so I can see my personal information.
- **US-11:** As Sivashankara ISBAT edit my own profile so I can keep my information updated.
- **US-12:** As a visitor ISBAT see a helpful error page when a URL does not exist so I can navigate back safely.
- **US-13:** As Sivashankara ISBAT receive clear validation and permission errors so I understand why an action failed.

## Phase 3 — Social Interactions

- **US-14:** As Sivashankara ISBAT follow another user so I can discover their posts in my feed.
- **US-15:** As Sivashankara ISBAT unfollow a user so I can customize my feed.
- **US-16:** As Sivashankara ISBAT view posts from users I follow so I can stay updated.
- **US-17:** As Sivashankara ISBAT like a post so I can show appreciation.
- **US-18:** As Sivashankara ISBAT unlike a post so I can remove my reaction.
- **US-19:** As Sivashankara ISBAT reply to a post so I can participate in a conversation.
- **US-20:** As Sivashankara ISBAT edit or delete my own reply so I can manage my contributions.
- **US-21:** As Alex ISBAT reply to an existing reply so I can participate in threaded conversations.
- **US-22:** As Alex ISBAT view my followers and following lists so I can understand my audience.

## Phase 4 — Media and Discovery

- **US-23:** As Alex ISBAT upload an image with my post so I can share visual content.
- **US-24:** As Alex ISBAT upload a video with my post so I can share video content.
- **US-25:** As Alex ISBAT update my profile picture and cover image so I can personalize my profile.
- **US-26:** As Sivashankara ISBAT search for users by username so I can find people to follow.

## Acceptance Criteria

| Feature | Completion criteria |
|---|---|
| Registration | Valid details create an account; duplicate usernames or emails and invalid inputs are rejected. |
| Authentication | Valid credentials allow login; logout ends the authenticated session. |
| Post CRUD | Authenticated users can create posts; public posts can be read; only owners can edit or delete their posts. |
| Profile | Users can view public profiles; only owners can update their own profile. |
| Follow | Duplicate follows and self-following are prevented. |
| Like | A user can like a post only once and can remove that like. |
| Replies | Replies can reference a post or another reply; only owners can edit or delete their replies. |
| Media | Unsupported file types and oversized uploads are rejected. |
| Error handling | Invalid URLs return 404; forbidden actions are rejected; invalid form inputs show helpful messages. |

## Development and Deployment Workflow

1. Initialize the Django project and Git repository.
2. Deploy the initial application to Heroku (or AWS) before feature implementation.
3. Select one prioritized user story.
4. Implement the story and write tests.
5. Verify its acceptance criteria.
6. Commit and push the changes.
7. Deploy and verify the completed story.
8. Repeat for the next story.

Day 1 is a target, not a guarantee. If time is limited, deploy the public feed first and complete registration, login and post creation incrementally.

## Out of Scope for the Initial Version

Direct messaging, paid subscriptions, verification badges, recommendation algorithms, multi-factor authentication and notifications are deferred unless required by the mentor.