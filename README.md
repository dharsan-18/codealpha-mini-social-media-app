# Social Media App

A mini social media application built with Django REST Framework and vanilla JavaScript.

## Features

✨ **User Authentication**
- User registration and login
- User profiles with bio and profile pictures

📝 **Posts & Comments**
- Create, edit, and delete posts
- Add comments to posts
- Edit and delete your comments

❤️ **Like System**
- Like/unlike posts
- Like/unlike comments
- View like counts

👥 **Follow System**
- Follow/unfollow other users
- View followers and following lists
- User feed showing posts from followed users

## Tech Stack

### Backend
- **Framework**: Django 4.2.0
- **API**: Django REST Framework 3.14.0
- **Database**: SQLite3
- **CORS**: django-cors-headers

### Frontend
- HTML5
- CSS3 (Responsive Design)
- Vanilla JavaScript (ES6+)

## Project Structure

```
socialmedia/
├── socialmedia/          # Django project settings
│   ├── settings.py       # Project configuration
│   ├── urls.py          # URL routing
│   ├── wsgi.py          # WSGI application
│   └── __init__.py
├── api/                 # Django app
│   ├── models.py        # Database models
│   ├── views.py         # API views
│   ├── serializers.py   # DRF serializers
│   ├── urls.py          # API URL routing
│   ├── admin.py         # Django admin config
│   └── migrations/      # Database migrations
├── templates/           # HTML templates
│   └── index.html       # Main frontend
├── static/              # Static files
│   ├── styles.css       # Styling
│   └── app.js           # Frontend logic
├── manage.py            # Django management
├── requirements.txt     # Python dependencies
└── db.sqlite3          # SQLite database (created after migrations)
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Steps

1. **Navigate to the project directory**
   ```bash
   cd socialmedia
   ```

2. **Create a virtual environment**
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate
   
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (admin account)**
   ```bash
   python manage.py createsuperuser
   ```
   Follow the prompts to create an admin account.

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Frontend: http://localhost:8000
   - Admin Panel: http://localhost:8000/admin

## API Endpoints

### Authentication
- `POST /api/auth/register/` - Register new user
- `POST /api/auth/login/` - Login user

### Users
- `GET /api/users/` - List all users
- `GET /api/users/{id}/` - Get user details
- `GET /api/users/me/` - Get current user
- `POST /api/users/{id}/follow/` - Follow a user
- `POST /api/users/{id}/unfollow/` - Unfollow a user
- `GET /api/users/{id}/followers/` - Get user's followers
- `GET /api/users/{id}/following/` - Get user's following list

### Profiles
- `GET /api/profiles/` - List all profiles
- `GET /api/profiles/my_profile/` - Get current user's profile
- `PUT /api/profiles/update_profile/` - Update current user's profile

### Posts
- `GET /api/posts/` - List all posts
- `GET /api/posts/feed/` - Get user's feed (posts from followed users)
- `POST /api/posts/` - Create a post
- `GET /api/posts/{id}/` - Get post details
- `PUT /api/posts/{id}/` - Update a post
- `DELETE /api/posts/{id}/` - Delete a post
- `POST /api/posts/{id}/like/` - Like a post
- `POST /api/posts/{id}/unlike/` - Unlike a post

### Comments
- `GET /api/comments/` - List all comments
- `POST /api/comments/` - Create a comment
- `GET /api/comments/{id}/` - Get comment details
- `PUT /api/comments/{id}/` - Update a comment
- `DELETE /api/comments/{id}/` - Delete a comment
- `POST /api/comments/{id}/like/` - Like a comment
- `POST /api/comments/{id}/unlike/` - Unlike a comment

### Likes
- `GET /api/likes/` - List all likes

### Follows
- `GET /api/follows/` - List all follows

## Database Models

### UserProfile
- OneToOne relationship with Django's User model
- `bio`: User's biography
- `profile_picture`: URL to profile picture
- `created_at`, `updated_at`: Timestamps

### Post
- `author`: ForeignKey to User
- `title`: Post title (max 200 chars)
- `content`: Post content
- `created_at`, `updated_at`: Timestamps

### Comment
- `author`: ForeignKey to User
- `post`: ForeignKey to Post
- `content`: Comment text
- `created_at`, `updated_at`: Timestamps

### Like
- `user`: ForeignKey to User
- `post`: ForeignKey to Post (nullable for comment likes)
- `comment`: ForeignKey to Comment (nullable for post likes)
- `like_type`: 'post' or 'comment'

### Follow
- `follower`: ForeignKey to User
- `following`: ForeignKey to User
- Unique constraint on (follower, following) pair

## Usage

1. **Register a new account**
   - Enter username, email, password
   - Click "Sign up"

2. **Login**
   - Enter your credentials
   - Click "Login"

3. **Create a Post**
   - Go to Feed
   - Enter post title and content
   - Click "Post"

4. **Interact with Posts**
   - Click "Like" to like a post
   - Click "Comment" to add a comment
   - Like comments from other users

5. **Follow Users**
   - Click on a username to view their profile
   - Click "Follow" to follow them
   - Your feed will now show their posts

6. **Update Profile**
   - Go to Profile
   - Click "Edit Profile"
   - Update bio and profile picture URL
   - Click "Save Changes"

## Features Explained

### Feed
Shows posts from all users you follow, plus your own posts. Posts are ordered by most recent first.

### User Profiles
View detailed information about any user:
- Profile picture and bio
- Post count, followers, and following count
- All their posts

### Like System
- Like/unlike posts and comments
- See like counts on each item
- Like count updates in real-time

### Follow System
- Follow/unfollow other users
- Your feed only shows posts from people you follow
- View followers and following lists on user profiles

## Admin Panel

Access the Django admin panel at `/admin/` with your superuser credentials to:
- Manage users and profiles
- View and delete posts and comments
- Manage likes and follows
- View app statistics

## Troubleshooting

### Port already in use
If port 8000 is already in use, you can specify a different port:
```bash
python manage.py runserver 8001
```

### Database errors
If you encounter database errors, reset the database:
```bash
# Delete the old database
rm db.sqlite3
# Create new database with migrations
python manage.py migrate
```

### Static files not loading
Collect static files:
```bash
python manage.py collectstatic
```

## Future Enhancements

- Direct messaging between users
- Notifications system
- Post editing history
- Comment threading (nested replies)
- Search functionality
- Hashtags and mentions
- Image uploads for posts and profiles
- Real-time updates with WebSockets
- User blocking
- Post/comment reporting

## License

This project is open source and available for educational purposes.

## Support

For issues or questions, please create an issue or contact the development team.
