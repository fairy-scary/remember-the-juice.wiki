# Remember the Juice 🍓

## /
    Login Page with link to Signup Page

### Routes Used

    - POST /session
    - Redirect to users/:id page

## /signup
    Sign Up Page

### Routes Used

    - POST /users
    - Redirect to users/:id page

## /users/:id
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

