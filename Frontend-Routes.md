# Remember the Juice 🍓

## /
    Login Page with link to Signup Page

### Routes Used

    - POST to /
    - Redirect to /users page

## /signup
    Sign Up Page

### Routes Used

    - POST /users
    - Redirect to /users page

## /users
    Authentication required to access.

    Navigation bar, lists of tasks, task creation form, tasks summary, list of lists, logout.

### Routes Used (Conversion to API Routes in Future)
    - GET /lists 
    - GET /lists/:id
    - GET /tasks
    - POST /lists
    - POST /tasks
    - DELETE /lists/:id

