### **`HTML`**
- `GET /` - StaticPagesController#root

### **`session`**
- `POST /api/session` - log in user
- `DELETE /api/session` - log out user

### **`users`**
- `POST /api/users` - sign up user
- `GET /api/users/:id` - show user profile
- `PATCH /api/users/:id` - update user's account
- `DELETE /api/users/:id` - delete user's account
- `GET /api/authenticate` - authenticate user e-mail prior to redirecting to login v. signup page

### **`events`**
- `GET /api/events` - return all events, with front-end options to filter
- `GET /api/events/:id` - return event
- `POST /api/events` - create new event
- `PATCH /api/events/:id` - update event 
- `DELETE /api/events/:id` - delete event

### **`registrations`**
- `POST /api/events/:event_id/registrations` - create registration, linking user to event
- `DELETE /api/registrations` - delete registration, removing association between user and event

### **`bookmarks`**
- `POST /api/events/:event_id/likes` - create bookmark, linking user to event
- `DELETE /api/likes` - delete bookmark, removing association between user and event