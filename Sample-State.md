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
        likedEvents: []
      },
      2: {
        id: 2,
        email: "jy@gmail.com",
        fname: "Jose",
        lname: "Yul",
        organizedEvents: [1],
        attendingEvents: [1, 2],
        likedEvents: [3]
      },
      3: {
        id: 3,
        email: "gb@gmail.com",
        fname: "Gabo",
        lname: "Barrios",
        organizedEvents: [],
        attendingEvents: [1],
        likedEvents: [2]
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
        attendees: [1,2,3],
        likers: []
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
        attendees: [1,2],
        likers: [3]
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
        attendees: [],
        likers: [2]
      },
    },
  ui: {
    loading: boolean,
    modals: 'eventRegistration',
    dark-mode: boolean
  },
  errors: {
    session: ["Incorrect username or password"], ["Please enter a valid email", "Password must be a minimum of 6 characters"],
    event: ["Title cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```