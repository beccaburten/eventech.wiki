Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar`
    - (main component goes here)
    - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
- `/`
  - Homepage, Events Index
- `/signin`
  - LogInForm
- `/signin/signup` (? can I integrate Facebook/Gmail button signup feature ?)
  - SignUpForm
- `/account-settings`
  - UserProfile
- `/u/:user_id`
  - Registrations
- `/u/:user_id/bookmarks/`
  - BookmarkedEvents
- `/events/:eventId`
  - EventShow
- `/events/:eventId/edit`
  - EditEventForm
- `/events/create/`
  - CreateEventForm

