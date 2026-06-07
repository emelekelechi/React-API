# User Application Management System

A React + TypeScript application that fetches user data from an external API, stores it in Redux Toolkit, and provides full user management functionality including viewing, adding, editing, and deleting users.

## Features Involved

* Fetch users from JSONPlaceholder API
* Global state management using Redux Toolkit
* View all users
* View individual user details
* Add new users
* Edit existing users
* Delete users
* Loading state while fetching data
* Client-side routing with React Router
* TypeScript support
* Local CRUD operations managed entirely in Redux after initial data fetch

---

## Tech Stack

* React
* TypeScript
* Redux Toolkit
* React Redux
* React Router DOM
* Vite

---

## Project Structure

```text
src/
│
├── app/
│   └── store.ts
│
├── store/
│   └── userSlice.ts
│
├── components/
│   ├── UserCard.tsx
│   └── UserForm.tsx
│
├── pages/
│   ├── UserList.tsx
│   ├── UserDetails.tsx
│   ├── AddUser.tsx
│   └── EditUser.tsx
│
├── types/
│   └── user.ts
│
├── App.tsx
├── main.tsx
└── routes.tsx
```

---

## Redux Implementation

The application uses Redux Toolkit for state management.

### State Structure

```typescript
{
  users: {
    users: [],
    loading: false,
    error: null
  }
}
```

### Async Thunk

The application uses `createAsyncThunk` to fetch users from:

```text
https://jsonplaceholder.typicode.com/users
```

### Available Redux Actions

* fetchUsers()
* addUser()
* updateUser()
* deleteUser()

---

## Application Routes

| Route            | Description             |
| ---------------- | ----------------------- |
| `/users`         | Display all users       |
| `/users/:id`     | Display a specific user |
| `/add-user`      | Add a new user          |
| `/edit-user/:id` | Edit an existing user   |

---

## User Operations

### Fetch Users

Users are fetched from the JSONPlaceholder API when the application loads.

### Add User

Users can be added through the Add User form and are stored in Redux state.

### Edit User

Existing user information can be updated through the Edit User form.

### Delete User

Users can be removed from the Redux store without making API requests.

---

## Important Note

The JSONPlaceholder API is used **only for the initial fetch operation**.

All subsequent operations are handled locally within Redux Toolkit:

* Add User → Redux State
* Edit User → Redux State
* Delete User → Redux State

No POST, PUT, PATCH, or DELETE requests are sent to the API.

---

## Screens

### User List

Displays all users fetched from the API.

### User Details

Displays detailed information about a selected user.

### Add User

Provides a form for creating a new user.

### Edit User

Provides a pre-filled form for updating user information.

---


## Learning Outcomes

This project demonstrates:

* React fundamentals
* TypeScript integration
* Redux Toolkit state management
* Async data fetching with createAsyncThunk
* CRUD operations
* React Router navigation
* Component-based architecture
* State-driven UI updates

---

## Author

Developed by **Kelex Technologies** as part of a React API PROJECT.
