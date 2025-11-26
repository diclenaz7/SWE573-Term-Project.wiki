## API Endpoints

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login/` | User login | No |
| POST | `/api/auth/logout/` | User logout | No |
| POST | `/api/auth/register/` | User registration | No |
| GET | `/api/auth/user/` | Get current user info | Yes |

### Other Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/hello/` | Hello world endpoint | No |
| GET | `/admin/` | Django admin panel | Yes (superuser) |

### API Request/Response Examples

**Login:**
```bash
POST /api/auth/login/
Content-Type: application/json

{
  "username": "user123",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "user": {
    "username": "user123",
    "email": "user@example.com"
  }
}
```

**Register:**
```bash
POST /api/auth/register/
Content-Type: application/json

{
  "username": "newuser",
  "password1": "securepassword123",
  "password2": "securepassword123"
}
```

**Get Current User:**
```bash
GET /api/auth/user/
Cookie: sessionid=<session_id>
```
