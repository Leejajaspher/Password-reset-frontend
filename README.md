# Password Reset Frontend

A simple React + Vite frontend for user authentication and password reset flows.

## Features

- User registration
- Login with JWT token storage
- Forgot password (request reset link)
- Password reset via token
- Dashboard page after login
- Responsive UI with Tailwind CSS

## Tech Stack

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Axios](https://axios-http.com/)
- [React Router](https://reactrouter.com/)

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm

### Installation

```sh
npm install
npm run dev
npm run build

### Project Structure
frontend/
  ├── public/
  ├── src/
  │   ├── api.js
  │   ├── App.jsx
  │   ├── index.css
  │   ├── main.jsx
  │   └── pages/
  │        ├── Dashboard.jsx
  │        ├── ForgotPassword.jsx
  │        ├── Login.jsx
  │        ├── Register.jsx
  │        └── ResetPassword.jsx
  ├── index.html
  ├── package.json
  ├── vite.config.js
  ├── eslint.config.js
  └── README.md