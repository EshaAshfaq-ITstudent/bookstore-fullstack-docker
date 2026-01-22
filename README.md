# Used Book Store - Full Stack Docker Application

A complete full-stack application for buying and selling used course books, containerized with Docker.

## 🚀 Quick Start

### Prerequisites

- Docker Desktop installed and running
- Git

### Setup and Run

1. **Clone the repository** (if not already done):
   ```bash
   git clone https://github.com/EshaAshfaq-ITstudent/bookstore-fullstack-docker.git
   cd bookstore-fullstack-docker
   ```

2. **Build and start all services**:
   ```bash
   docker-compose up --build
   ```

3. **Access the application**:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - API Docs: http://localhost:8000/docs
   - MongoDB: localhost:27017

### Stop the application

```bash
docker-compose down
```

### Stop and remove volumes (clean slate)

```bash
docker-compose down -v
```

## 📁 Project Structure

```
bookstore-fullstack-docker/
├── Bookstore-frontend/          # React frontend application
│   ├── src/                     # Source code
│   ├── Dockerfile              # Frontend Docker configuration
│   └── nginx.conf              # Nginx configuration
├── Internship Project Backend/  # FastAPI backend application
│   ├── main_enhanced.py        # Main backend application
│   ├── requirements.txt        # Python dependencies
│   └── Dockerfile              # Backend Docker configuration
└── docker-compose.yml          # Docker Compose orchestration
```

## 🛠️ Services

### Frontend (React + Vite)
- **Port**: 3000
- **Technology**: React 18, Redux Toolkit, Tailwind CSS
- **Features**: 
  - User authentication (Admin/User)
  - Book listing and search
  - Book upload functionality
  - Admin and User dashboards
  - Security features (CSRF, rate limiting)

### Backend (FastAPI)
- **Port**: 8000
- **Technology**: FastAPI, MongoDB, JWT
- **Features**:
  - RESTful API
  - JWT authentication
  - User and Admin roles
  - Book CRUD operations
  - Image upload support

### MongoDB
- **Port**: 27017
- **Database**: bookstore_db
- **Collections**: Book_inventory, users

## 🔐 Default Credentials

After first run, you'll need to register:
- Create an account via the frontend
- Choose Admin or User role during registration

## 📝 Environment Variables

### Backend
- `MONGO_URI`: MongoDB connection string (default: `mongodb://mongodb:27017/bookstore_db`)
- `SECRET_KEY`: JWT secret key (change in production!)

### Frontend
- Configured via Vite proxy to `/api` endpoint

## 🐛 Troubleshooting

### Port already in use
If ports 3000, 8000, or 27017 are already in use:
1. Stop the conflicting services
2. Or modify ports in `docker-compose.yml`

### MongoDB connection issues
- Ensure MongoDB container is running: `docker-compose ps`
- Check logs: `docker-compose logs mongodb`

### Frontend not loading
- Check nginx logs: `docker-compose logs frontend`
- Verify backend is running: `docker-compose logs backend`

### Rebuild after code changes
```bash
docker-compose up --build
```

## 📦 Development

### Running services individually

**Backend only:**
```bash
cd "Internship Project Backend"
docker build -t bookstore-backend .
docker run -p 8000:8000 bookstore-backend
```

**Frontend only:**
```bash
cd Bookstore-frontend
npm install
npm run dev
```

## 🔒 Security Notes

- Change `SECRET_KEY` in `docker-compose.yml` for production
- Update CORS origins in `main_enhanced.py` for production
- Use environment variables for sensitive data
- Enable HTTPS in production

## 📄 License

MIT License

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
