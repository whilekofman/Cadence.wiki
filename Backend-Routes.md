## `HTML`

+ `GET /` - `StaticPagesController#root`

## API Endpoints

+ `GET /api/users` - returns the users 
+ `POST /api/users` - Create account

### Session 
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### Activities
+ `GET /api/activities` - returns relevant activities (filtered by `data`/`params`)
+ `GET /api/activities/:id` - returns specific activity 
+ `POST /api/activities/` - creates a activity
+ `PATCH /api/activities/:id` - edit a activity
+ `DELETE /api/activities/:id` - delete activity 

### Comments
+ `POST /api/comments` creates a comment 
+ `PATCH /api/comments/:id` edits a comment
+ `DELETE /api/comments/:id` removes a comment


### Props
+ `POST /api/props` - give props for an activity
+ `DELETE /api/props/:id` - remove props

### Follow 
+ `POST /api/follow` - start following for an athlete
+ `DELETE /api/follow/:id` - stop following an athlete