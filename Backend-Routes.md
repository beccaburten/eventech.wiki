### **HTML**
- `GET /` - StaticPagesController#root

### **session**
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### **users**
- `GET /api/users/:id` - returns the user's information
- `POST /api/users` - sign up
GET api/users- returns user information
POST api/users- creates new user for Sign Up.
DELETE api/users - deletes user
PUT api/users- updates user information

### **events**
- GET /api/events - returns relevant events (filtered by data/params)
- GET /api/events/:id - returns event
- POST /api/events - creates new event
- PATCH /api/events/:id - edits event
- DELETE /api/events/:id - deletes event
GET api/events- returns event information of all events or single event.
POST api/events- creates new event.
DELETE api/events - deletes event.
PUT api/events- updates event.
GET /api/events - returns list of events
GET /api/events/:event_id - returns an event
POST /api/events - create an event
PATCH /api/events/:event_id - edit an event
DELETE /api/events/:event_id - delete an event

### **registrations**
- POST /api/events/:event_id/tickets - creates ticket for event, links to user
- DELETE /api/events/:event_id/tickets - deletes ticket/cancels order
GET api/tickets- returns ticket information of all tickets or single ticket.
POST api/events- creates new ticket.
DELETE api/events - deletes ticket.
PUT api/events- updates ticket.

### **bookmarks**
- POST /api/events/:event_id/bookmarks - bookmarks an event
- DELETE /api/events/:event_id/bookmarks - removes bookmark for event
POST /api/events/:event_id/bookmarks - bookmark an event
DELETE /api/events/:event_id - unbookmark an event