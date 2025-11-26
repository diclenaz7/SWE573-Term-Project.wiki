# Tech Stack

### Backend
- **Framework**: Django 5.1.2
- **Language**: Python 3.12
- **Database**: PostgreSQL 16
- **Web Server**: Gunicorn (production)
- **CORS**: django-cors-headers 4.4.0
- **Database Driver**: psycopg2-binary 2.9.9

### Frontend
- **Framework**: React 19.2.0
- **Build Tool**: Create React App (react-scripts 5.0.1)
- **Routing**: React Router DOM 7.9.6
- **Testing**: React Testing Library
- **Node Version**: Node.js 18

### DevOps
- **Containerization**: Docker & Docker Compose
- **Development**: Hot reload enabled for both services
- **Production**: Optimized Dockerfiles for deployment

# Architecture

The application follows a client-server architecture:

```
┌─────────────────┐
│   React Client  │  (Port 3000)
│   (Frontend)    │
└────────┬────────┘
         │ HTTP/REST API
         │
┌────────▼────────┐
│  Django Server  │  (Port 8000)
│   (Backend)     │
└────────┬────────┘
         │
┌────────▼────────┐
│   PostgreSQL    │  (Port 5432)
│    Database     │
└─────────────────┘
```




