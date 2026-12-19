# WebBlogger – Spring Boot REST API

REST backend for a blogging platform. Users can register, log in and manage their own blogs, and admins can block or unblock users.

**Tech stack:** Java 21 · Spring Boot 3.3 · Spring Data JPA (Hibernate) · MySQL · Lombok · Maven

## Features
- User registration and login (email + password)
- Roles: `USER` and `ADMIN`
- Admins can block and unblock users
- Blog CRUD with title, content, category, author and date
- List all blogs, or only the logged-in user's blogs
- Sort blogs by date (oldest or newest first)
- Every endpoint returns the same response wrapper: `{ message, httpStatusCode, data }`

## Project structure
```
src/main/java/com/edu/webblogger/
├── controller/   # UserController, BlogController
├── service/      # business logic
├── repository/   # Spring Data JPA repositories
└── entity/       # User, Blog, Role, Response<T>
```

## API
| Method | Endpoint | Description |
|---|---|---|
| POST | `/user` | Register a user |
| GET | `/user` | Log in (email + password in the body) |
| PUT | `/user` | Update a user |
| DELETE | `/user` | Delete a user |
| GET | `/users` | List all users |
| GET | `/user/block?user_id=` | Block a user |
| GET | `/user/unBlock?user_id=` | Unblock a user |
| POST | `/blog` | Create a blog |
| GET | `/blogs` | List all blogs |
| GET | `/myblogs?user_id=` | List one user's blogs |
| GET | `/blog/{id}` | Get one blog |
| PUT | `/blog` | Update a blog |
| DELETE | `/blog?blog_Id=&user_Id=` | Delete a blog |
| GET | `/blog/sort/{index}` | Sort blogs (`0` = ascending, `1` = descending) |

## Run locally
Prerequisites: JDK 21 and a running MySQL server.

1. Set your MySQL username and password in `src/main/resources/application.properties`. The `webblogger` database is created automatically.
2. Start the app:
   ```bash
   ./mvnw spring-boot:run
   ```
3. The API runs at `http://localhost:8082`.
