```auto{
entities: {
  users: {
    1: {
      id: 1,
      username: 'srod0010',
      email: saviofrod@gmail.com,
      }
  },
  locations: {
    1: {
      id: 1,
      name: 'New York'
    },
    2: {
      id: 2,
      name: 'San Francisco'
      }
  },
  events: {
  	1: {
    	id: 1,
        name: 'Tea House',
        date: 12/17/19,
        occurred: false,
        open: true
      user_id: 2,
      location_id: 2
    }
  },
  rsvps: {
  	1: {
    	id: 1,
      event_id: 1,
      user_id: 4,
    }
  }
}
ui: {
    loading: true/false
},
errors: {
    signUpForm:["Username is taken"],
    signUpForm:["Email is already registered"],
    login: ["Invalid login credentials"],
    eventForm: ["Fill all required fields"],
    rsvpForm: ["Number attending cannot be 0"]
},
session: { session_token: ############ }
}auto```