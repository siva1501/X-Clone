# User Personas and Features

## Project Overview

X-Clone is a microblogging social networking application built using Django. Users can publish posts, discover content and interact with other users.

## Sivashankara (The Consumer)

A regular user who wants to discover interesting content, share short thoughts and connect with other people.

### Goals

- Discover posts from other users.
- Share thoughts and participate in conversations.
- Manage personal information and account access securely.

### Core Features

- **Authentication:** Register, log in and log out.
- **Profile Management:** View and edit personal profile information.
- **Content Creation:** Create, view, edit and delete own posts.
- **Social Interactions:** Follow and unfollow users.
- **Engagement:** Like, unlike and reply to posts.
- **Discovery:** View the home feed and search for users.

## Alex (The Content Creator)

An active user who regularly publishes content, shares media and builds an audience.

### Goals

- Publish useful and engaging content.
- Build a community of followers.
- Participate in discussions and manage published content.

### Core Features

- **Content Management:** Create, view, edit and delete own posts.
- **Media Upload:** Attach images and videos to posts.
- **Audience Management:** View followers and following lists.
- **Threaded Conversations:** Reply to posts and existing replies.
- **Profile Customization:** Update bio, profile picture and cover image.

## Access and Permissions

Both personas use the same account type and permissions. A content creator is a behavioral persona, not a Django administrator or superuser. Guests can view public posts but must register and log in to create content or interact with posts.