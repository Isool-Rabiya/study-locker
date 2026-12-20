# Study Locker

Study Locker is a secure study goal management application where users can create an account, sign in, and manage their personal study goals. Each user can view and manage only their own goals.

**Live App:** https://study-locker-9a54.onrender.com

**GitHub Repository:** https://github.com/Isool-Rabiya/study-locker

**Built for:** Workora Full Stack Development – Task 6 (User Authentication & JWT)

## Features

- User registration and login.
- Password encryption using bcrypt hashing.
- JWT-based authentication using HTTP-only cookies.
- Protected API routes using authentication middleware.
- Add, view, and remove personal study goals.
- Users can access and manage only their own goals.
- Secure logout functionality.
- Account deletion functionality.

## Technologies Used

- Node.js
- Express.js
- JavaScript
- HTML
- CSS
- bcrypt
- JSON Web Token (JWT)
- HTTP-only Cookies

## How to Run Locally

1. Install Node.js 22 or newer.
2. Clone this repository.
3. Open the project folder in VS Code.
4. Run `npm install`.
5. Create a `.env` file and add a secure JWT secret:

   `JWT_SECRET=your_long_random_secret`

6. Run the application:

   `npm run dev`

7. Open http://localhost:3000 in your browser.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Create a new account |
| POST | /api/auth/login | User login |
| POST | /api/auth/logout | User logout |
| GET | /api/auth/me | Get current user |
| DELETE | /api/auth/me | Delete account |
| GET | /api/goals | View study goals |
| POST | /api/goals | Add a new goal |
| PATCH | /api/goals/:id | Update goal status |
| DELETE | /api/goals/:id | Delete a goal |

## Testing

The application was tested successfully.

- Created a new user account.
- Tested login and logout functionality.
- Added new study goals.
- Verified that goals were displayed correctly.
- Tested goal removal.
- Logged in again and verified that saved goals were still available.
- Tested the deployed application successfully on Render.

## What I Learned

Through this project, I learned how to implement user authentication using Node.js, Express.js, bcrypt, and JWT. I also learned how to protect API routes, manage user sessions using HTTP-only cookies, and ensure that each user can access only their own data.

I gained practical experience in testing APIs, managing projects with GitHub, and deploying a web application using Render.

