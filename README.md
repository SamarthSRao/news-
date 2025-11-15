# HN-Style Tech Blog

A production-ready tech blog platform inspired by Hacker News, built with Go backend and React frontend.

## Features

- ✅ User Authentication (Register/Login with JWT)
- ✅ Create, Edit, Delete Posts
- ✅ Three sections: News, Ask, GitHub
- ✅ Nested Comments System with threaded replies
- ✅ Voting System for posts and comments
- ✅ User Karma tracking
- ✅ Responsive Design with Tailwind CSS
- ✅ Docker Support with docker-compose
- ✅ Production Ready

## Tech Stack

### Backend
- **Language**: Go 1.21
- **Framework**: Gin Web Framework
- **Database**: PostgreSQL
- **Auth**: JWT (JSON Web Tokens)
- **Crypto**: bcrypt for password hashing

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Icons**: Lucide React

### DevOps
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Services**: PostgreSQL, Backend, Frontend

## Project Structure

```
hn-tech-blog/
├── backend/
│   ├── main.go                 # Main application entry point
│   ├── config/
│   │   └── config.go          # Configuration management
│   ├── models/
│   │   ├── user.go            # User model
│   │   ├── post.go            # Post model
│   │   └── comment.go         # Comment model
│   ├── handlers/
│   │   ├── auth.go            # Authentication handlers
│   │   ├── posts.go           # Post CRUD handlers
│   │   ├── comments.go        # Comment handlers
│   │   └── upload.go          # File upload handler
│   ├── middleware/
│   │   ├── auth.go            # JWT authentication middleware
│   │   └── cors.go            # CORS middleware
│   ├── database/
│   │   └── database.go        # Database connection
│   ├── utils/
│   │   ├── jwt.go             # JWT utilities
│   │   └── validation.go      # Input validation
│   ├── go.mod
│   ├── go.sum
│   └── Dockerfile
│
├── frontend/
│   ├── public/
│   │   ├── index.html
│   │   └── favicon.ico
│   ├── src/
│   │   ├── App.jsx            # Main React component
│   │   ├── index.jsx
│   │   ├── index.css
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   ├── PostList.jsx
│   │   │   ├── CommentTree.jsx
│   │   │   ├── AuthModal.jsx
│   │   │   └── SubmitForm.jsx
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   └── usePosts.js
│   │   └── utils/
│   │       └── api.js         # API client
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   └── Dockerfile
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (for local development)
- Go 1.21+ (for local development)

### Using Docker Compose (Recommended)

```bash
# Clone the repository
git clone <your-repo-url>
cd hn-tech-blog

# Create environment file
cp .env.example .env

# Start everything
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
# PostgreSQL: localhost:5432
```

### Local Development

#### Backend Setup
```bash
cd backend

# Install dependencies
go mod download

# Create .env file
cp ../.env.example .env

# Run the server
go run main.go
```

#### Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:8080/api" > .env.local

# Start development server
npm run dev
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Create new user
- `POST /api/auth/login` - Login user

### Posts
- `GET /api/posts` - Get all posts (supports `?type=news|ask|github`)
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create post (protected)
- `PUT /api/posts/:id` - Update post (protected)
- `DELETE /api/posts/:id` - Delete post (protected)
- `POST /api/posts/:id/vote` - Upvote post (protected)

### Comments
- `GET /api/posts/:id/comments` - Get post comments
- `POST /api/comments` - Create comment (protected)
- `POST /api/comments/:id/vote` - Upvote comment (protected)

### Upload
- `POST /api/upload` - Upload image (protected)

## Environment Variables

### Backend
- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - Secret key for JWT signing
- `PORT` - Server port (default: 8080)

### Frontend
- `VITE_API_URL` - Backend API URL (default: http://localhost:8080/api)

## Deployment

### Option 1: Railway (Recommended)

1. Push to GitHub
2. Go to [Railway.app](https://railway.app)
3. Create new project from GitHub repository
4. Add PostgreSQL database from marketplace
5. Set environment variables
6. Railway automatically deploys on push

### Option 2: Render.com

**Backend (Web Service):**
- Go to [Render.com](https://render.com)
- New Web Service
- Build Command: `cd backend && go build -o main .`
- Start Command: `./main`
- Add PostgreSQL database

**Frontend (Static Site):**
- New Static Site
- Build Command: `cd frontend && npm install && npm run build`
- Publish Directory: `frontend/dist`

### Option 3: Vercel + Railway

- Deploy backend on Railway
- Deploy frontend on Vercel:
  ```bash
  npm install -g vercel
  cd frontend
  vercel
  ```

## Development

### Running Tests

```bash
# Backend
cd backend
go test ./...

# Frontend
cd frontend
npm test
```

### Building for Production

```bash
# Backend
cd backend
go build -o main .

# Frontend
cd frontend
npm run build
```

## Database Schema

### Users
- id (primary key)
- username (unique)
- email (unique)
- password (hashed)
- karma (integer, default: 0)
- is_premium (boolean)
- created_at
- updated_at

### Posts
- id (primary key)
- title
- url (optional)
- text (optional)
- type (news, ask, github)
- image_url (optional)
- user_id (foreign key)
- points (integer, default: 1)
- comment_count (integer, default: 0)
- created_at
- updated_at

### Comments
- id (primary key)
- post_id (foreign key)
- user_id (foreign key)
- parent_id (foreign key, for nested comments)
- text
- points (integer, default: 1)
- created_at

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Support

For issues and questions, please open an issue on GitHub.

## Future Enhancements

- [ ] Real-time notifications with WebSockets
- [ ] Advanced search functionality
- [ ] User profiles and follow system
- [ ] Email notifications
- [ ] Two-factor authentication
- [ ] Rate limiting and DDoS protection
- [ ] Analytics dashboard
- [ ] Premium features with Stripe integration
- [ ] Mobile app (React Native)
- [ ] Full-text search with Elasticsearch
