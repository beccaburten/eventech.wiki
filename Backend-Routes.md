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
- `GET api/registrations` - return all registered events for logged in user
- `POST /api/events/:event_id/registrations` - create registration, linking user to event
- `DELETE /api/events/:event_id/registrations` - delete registration, removing association between user and event

### **`bookmarks`**
- `GET api/bookmarks` - return all bookmarked events for logged in user
- `POST /api/events/:event_id/bookmarks` - create bookmark, linking user to event
- `DELETE /api/events/:event_id/bookmarks` - delete bookmark, removing association between user and event