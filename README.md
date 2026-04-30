# Social Connect

Social Connect is a Django-based social networking app where users can register, build profiles, publish posts, follow other users, react to content, reply to comments, and receive notifications. It also includes a customized Django admin experience for managing the platform.

## What Users Can Do

- Create an account and sign in.
- Edit a profile with a bio and profile picture.
- Create text posts with optional images.
- Edit your own posts.
- Follow and unfollow other users.
- View a feed of all posts or only posts from people you follow.
- Like and dislike posts.
- Comment on posts and reply to existing comments.
- Receive notifications for follows, posts, comments, and replies.
- Browse individual post pages and user profile pages.

## What Developers Get

- A custom user model with profile fields and follower relationships.
- Post, Comment, and Notification models.
- AJAX-driven interactions for comments, profile updates, following, and unread notification counts.
- Media upload support for profile pictures and post images.
- A customized admin site with list views, filters, inlines, counts, and bulk actions.

## Features

### Authentication

- Register, log in, and log out with standard Django auth.
- Logged-in users are redirected into the app experience.

### Profiles

- Username, bio, and profile picture support.
- Profile pages show the user’s posts and social stats.
- Users can update profile details without leaving the page flow.

### Posts

- Create posts with a title, body, timestamp, and optional image.
- Edit post content and replace the attached image.
- Image validation is enforced for type and size on post creation and editing.

### Feed

- **All Posts** view lists every post in reverse chronological order.
- **Following** view shows posts from accounts you follow.
- Pagination is built in for both feeds.

### Reactions

- Posts support likes and dislikes.
- Reactions are mutually exclusive per user per post.

### Comments and Replies

- Users can comment on posts.
- Comments can be threaded through replies.
- Comment creation is handled asynchronously and returns JSON.

### Notifications

- Notifications are created for follows, comments, replies, and new posts.
- Notification pages mark unread notifications as read when viewed.
- A dedicated endpoint exposes unread notification counts for real-time UI updates.

### Admin

- The admin dashboard is customized for social-network moderation.
- Admins can review users, posts, comments, and notifications.
- The admin interface includes counts, recent activity, filters, search, and inline related data.

## Screenshots

Add screenshots for the actual app surfaces below. Keep each image framed to show the page chrome and the main interaction area.

- `Landing / Home` - `/` - `network/templates/network/index.html`
  - `Screenshot placeholder`
- `Register` - `/register` - `network/templates/network/register.html`
  - `Screenshot placeholder`
- `Login` - `/login` - `network/templates/network/login.html`
  - `Screenshot placeholder`
- `All Posts feed` - `/all-posts/1` - `network/templates/network/all_posts.html`
  - `Screenshot placeholder`
- `Following feed` - `/following` or `/following/1` - `network/templates/network/all_posts.html`
  - `Screenshot placeholder`
- `New Post` - `/new-post` - `network/templates/network/new_post.html`
  - `Screenshot placeholder`
- `Individual Post` - `/post/<post_id>` - `network/templates/network/individual_post.html`
  - `Screenshot placeholder`
- `Edit Post` - `/edit-post/<post_id>` - `network/templates/network/edit_post.html`
  - `Screenshot placeholder`
- `Profile` - `/user-profile/<user_id>` - `network/templates/network/user_profile.html`
  - `Screenshot placeholder`
- `Notifications` - `/notifications` - `network/templates/network/notifications.html`
  - `Screenshot placeholder`
- `Admin` - `/admin/` - Django admin with the custom `network/admin.py` configuration
  - `Screenshot placeholder`

Capture notes:

- Use one screenshot per interface unless a second state adds real value, such as an empty feed, unread notifications, or an owned profile with edit controls.
- For the profile screen, capture the current user view if you want to show edit affordances, or another user’s profile if you want to show the follow button.
- For the individual post screen, include the comments area if possible because it is part of the core interaction flow.
- For admin, capture the dashboard or a representative model list view if you document operator workflows.

## Tech Stack

- Python
- Django
- SQLite
- HTML templates
- CSS
- Django messages framework
- Django media uploads

## Project Structure

- `project4/` - Django project configuration, URL routing, settings, ASGI, and WSGI
- `network/` - Main app with models, views, URLs, templates, static files, and admin config
- `media/` - Uploaded profile pictures and post images
- `create_admin.py` - Helper script for creating a superuser
- `ADMIN_README.md` - Admin-focused usage notes

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/carnosys/social-connect.git
cd social-connect
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\\Scripts\\activate
```

### 3. Install dependencies

This project uses Django and Pillow for image uploads.

```bash
pip install django pillow
```

If you already maintain a `requirements.txt` file in your environment, install from that instead.

### 4. Run migrations

```bash
python manage.py migrate
```

### 5. Create an admin user

Use the helper script:

```bash
python create_admin.py
```

Or create one manually:

```bash
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open:

- App: `http://127.0.0.1:8000/`
- Admin: `http://127.0.0.1:8000/admin/`

## Usage Guide

### For regular users

1. Register an account.
2. Add a bio and profile picture on your profile page.
3. Create posts from the new post page.
4. Follow people to populate your following feed.
5. Like, dislike, comment, and reply on posts.
6. Check notifications for new activity.

### For developers and maintainers

1. Inspect the main app in `network/`.
2. Review the data model in `network/models.py`.
3. Review request handlers in `network/views.py`.
4. Review routes in `network/urls.py` and `project4/urls.py`.
5. Review admin customization in `network/admin.py`.
6. Extend templates in `network/templates/network/`.
7. Extend CSS in `network/static/network/`.

## Main Routes

- `/` - Home page or redirect into the feed for signed-in users
- `/login` - Sign in
- `/register` - Create an account
- `/logout` - Sign out
- `/all-posts/<page_number>` - All posts feed
- `/following/<page_number>` - Following feed
- `/new-post` - Create a post
- `/post/<post_id>` - View a single post
- `/post/<post_id>/comment` - Add a comment or reply
- `/edit-post/<post_id>` - Edit a post
- `/user-profile/<user_id>` - View a user profile
- `/update-profile` - Update profile details
- `/toggle-follow` - Follow or unfollow a user
- `/reaction/<action>/<post_id>` - Like or dislike a post
- `/notifications` - View notifications
- `/notifications/unread-count` - Get unread notification count

## Data Model Overview

- `User`
  - Extends Django’s `AbstractUser`
  - Adds `user_bio`, `profile_pic`, and `followers`
- `Post`
  - Stores title, body, author, date, time, image, likes, and dislikes
- `Comment`
  - Stores comment text, author, post, reply target, and creation time
- `Notification`
  - Stores the source user, target user, related post/comment, message content, read state, and timestamp

## Notes

- Media uploads are stored under `media/`.
- SQLite is the default database.
- The app uses Django templates rather than a separate frontend framework.
- Some interactions use JSON endpoints so the UI can update without full page reloads.

## Troubleshooting

### Image upload errors

- Make sure Pillow is installed.
- Upload only supported formats where enforced by the app.
- Check that the file is under the 5 MB limit.

### Migration issues

- Confirm the virtual environment is active.
- Run `python manage.py migrate` again after pulling changes.

### Admin access issues

- Verify the user is marked `is_staff` and `is_superuser`.
- Confirm you are logging in at `/admin/`.

## License

No license file is currently included in the repository.
