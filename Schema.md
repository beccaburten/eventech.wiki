### Users
| column name     | datatype  | constraints                | index |
|-----------------|-----------|----------------------------|-------|
| id              | integer   | not null, primary key      | Y     |
| fname           | string    | not null                   | N     |
| lname           | string    | not null                   | N     |
| e-mail          | string    | not null, uniqueness: true | Y     |
| password_digest | string    | not null                   | N     |
| session_token   | string    | not null, uniqueness: true | Y     |
| profile_pic     | string    | optional                   | N     |
| updated_at      | timestamp | not null                   | N     |
| company         | string    | optional                   | N     |
| github          | string    | optional                   | N     |
| location        | string    | optional                   | N     |

Users can have many events organized, and have many events attending through registrations.  

### Events
| column name       | datatype | constraints            | index |
|-------------------|----------|------------------------|-------|
| id                | integer  | not null, primary key  | Y     |
| title             | string   | not null, unique: true | Y     |
| description       | string   | not null               | N     |
| date              | datetime | not null               | N     |
| starttime         | datetime | not null               | N     |
| endtime           | datetime | not null               | N     |
| promo_pic         | string   | optional               | N     |
| organization      | string   | optional               | N     |
| link              | string   | optional               | N     |
| organizer_id      | integer  | not null               | Y     |
| category          | string   | not null               | Y     |
| registration_type | string   | not null               | N     |
| attendee_id       | string   | not null               | Y     |

Events may have one organizer (user), and have many attendees (users). They will have one registration type (i.e. RSVP-only, Free) and one category (FinTech, Diversity In Tech, Networking).

### Registrations
| column name | datatype | constraints           | index |
|-------------|----------|-----------------------|-------|
| id          | integer  | not null, primary key | Y     |
| user_id     | integer  | not null              | Y     |
| event_id    | integer  | not null              | Y     |

### Categories
| column name | datatype | constraints           | index |
|-------------|----------|-----------------------|-------|
| id          | integer  | not null, primary key | Y     |
| category    | string   | not null              | Y     |
| event_id    | integer  | not null              | Y     |