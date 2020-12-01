# Remember the Juice Frontend Routes 🍓

## /login
    Login Page

### API Routes Used

    - POST /api/session

## /signup
    Sign Up Page

### API Routes Used

    - POST /api/users

## /home
    Authentication required to access.

    Navigation bar, lists of tasks, task creation form, tasks summary, drop down menu for each task (edit, delete, move to list), list of lists, logout.

### API Routes Used
    - GET /api/lists
    - GET /api/lists/:id
    - GET /api/tasks
    - GET /api/tasks/:id
    - POST /api/lists
    - POST /api/tasks
    - PUT /api/tasks/:id
    - DELETE /api/tasks/:id

