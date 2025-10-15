---

## 🧩 *4. API Reference*

markdown
# API Reference

Below are the main API endpoints used in the project.

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/users` | Get all users |
| POST | `/api/login` | Authenticate user |
| PUT | `/api/users/:id` | Update user details |
| DELETE | `/api/users/:id` | Remove a user |

### Example Request
bash
curl -X GET https://api.myproject.com/api/users