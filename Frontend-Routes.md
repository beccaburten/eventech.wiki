Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar`
    - _`Main Component`_
    - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
- `/`
  - Splash with Events Index
- `/signin/login` **AUTH**
  - LogInForm
- `/signin/signup` **AUTH**
  - SignUpForm
- `/u/:user_id` **PROTECTED**
  - UserProfile, displays Registrations 
- `/u/:user_id/bookmarks` **PROTECTED**
  - BookmarkedEvents 
- `/events/:eventId`
  - EventShow
  - Registration Modal **PROTECTED**
- `/events/:eventId/edit` **PROTECTED**
  - EditEventForm
- `/events/create/` **PROTECTED**
  - CreateEventForm

