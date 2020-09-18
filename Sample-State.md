```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "bb@gmail.com",
        fname: "Becca",
        lname: "Bu",
        organizedEvents: [2, 3],
        attendingEvents: [1, 2, 3],
        bookmarkedEvents: []
      },
      2: {
        id: 2,
        email: "jy@gmail.com",
        fname: "Jose",
        lname: "Yul",
        organizedEvents: [1],
        attendingEvents: [1, 2],
        bookmarkedEvents: [3]
      },
      3: {
        id: 3,
        email: "gb@gmail.com",
        fname: "Gabo",
        lname: "Barrios",
        organizedEvents: [],
        attendingEvents: [1],
        bookmarkedEvents: [2]
      },

    },
    events: {
      1: {
        id: 1,
        title: "CLEANTECH VENTURE WEEK",
        description: "for innovators and investors looking for climate-positive solutions",
        date: 2020-11-04,
        starttime: 18:30:00,
        endtime: 21:30:00,
        organization: "Tech For Good",
        link: 'techforgood.global/events',
        organizer_id: 2,
        category: Activism,
        registration_type: "Free",
        attendee_ids: [1, 2, 3]
      },
       2: {
        id: 2,
        title: "VIRTUAL CAREER FAIR",
        description: "connect job seekers with companies seeking to hire diverse tech talent",
        date: 2020-09-04,
        starttime: 09:00:00,
        endtime: 13:00:00,
        organization: "Tech Women Network ",
        link: 'techwomennetwork.com',
        organizer_id: 1,
        category: Networking,
        registration_type: "Free",
        attendee_ids: [1, 2]
      },
      3: {
        id: 3,
        title: "WALKTHROUGH OF A CODING INTERVIEW",
        description: "how to ace a technical interview, step by step with top recruiters",
        date: 2020-12-14,
        starttime: 09:30:00,
        endtime: 12:30:00,
        organization: "Tech Stack'd",
        link: 'techstackd.com/workshop-recordings',
        organizer_id: 1,
        category: Workshops,
        registration_type: "RSVP-only",
        attendee_ids: [1]
      },
    },
  ui: {
    loading: boolean,
    modals: 'eventRegistration',
    dark-mode: boolean
  },
  errors: {
    signup: ["Please enter a valid email", "Password must be a minimum of 6 characters"],
    login: ["Incorrect username or password"],
    event_form: ["Title cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```