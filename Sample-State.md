``` {
  entities: {
    Groups: {
      1: {
        id: 1,
        owner_id: 1,
        name: "Group 1,
        description: "This is a group",
        lat: 1,
        lng: 23
      },
      2: {
        id: 2,
        owner_id: 1,
        name: "Group 2,
        description: "This is a group",
        lat: 42,
        lng: 24
      },
      3: {
        id: 3,
        owner_id: 1,
        name: "Group 3,
        description: "This is a group"
        lat: 78,
        lng: 213
      }
    },
    users: {
      1: {
        id: 1,
        username: "my_name",
        email: "myemail@gmail.com",
        groups: [1, 3],
        eventRSVPS: [1,2],
        lat: 89,
        lng: 98
      },
      2: {
        id: 2,
        username: "this_is_a_username",
        email: "thisisanemail@gmail.com",
        groups: [2],
        eventRSVPS: [1],
        imgUrl: "profile_image_url",
        lat: 23,
        lng: 6
      }
    },
    events: {
      1: {
        id: 1,
        owner_id: 1,
        group_id: 2,
        name: "Skiing Trip",
        description: "ski day!",
        lat: 9,
        lng: 10
      },
      2: {
        id: 2,
        owner_id: 1,
        group_id: 1,
        name: "Beach Day",
        description: "beach trip!",
        lat: 19,
        lng: 120
      },
      3: {
        id: 3,
        owner_id: 2,
        group_id: 1,
        name: "Lets Code!",
        description: "My creative medium is code!"
        lat: 29,
        lng: 130
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    groupForm: ["Must fill out all the information correctly before creation"],
    eventForm: ["Must fill out all the information correctly before creation"],
  },
  session: { currentUserId: 1 }
} 