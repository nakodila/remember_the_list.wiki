# Remember The List
## Frontend Routes

    /login
    /signup
    /lists - all lists
    /lists/:listId - specific list page displaying list's tasks
    /lists/:listId/taskId - task page

## API Endpoints
### users 

    GET /api/user/:id - returns the user information for the User Search feature
    POST /api/users - sign up

### lists 

    GET /api/lists - returns list of lists
    GET /api/lists/:list_id - returns the list with tasks
    POST /api/lists - creates a new list
    PATCH /api/lists/:list_id - edit a list
    DELETE /api/lists/:list_id - remove a list

### tasks

    GET /api/lists/:list_id/tasks/ - returns tasks of a list
    GET /api/lists/:list_id/tasks/:task_id - returns a specific task
    POST /api/lists/:list_id/task - create a new task
    PATCH /api/lists/:list_id/tasks/:task_id - edits a task
    DELETE /api/lists/:list_id/tasks/:task_id - delete the task

### notes

    POST /api/lists/:list_id/tasks/:task_id/note - create a new note
    PATCH /api/lists/:list_id/tasks/:task_id/note/:note_id - edit a note
    DELETE /api/lists/:list_id/tasks/:task_id/note/:note_id - delete a note