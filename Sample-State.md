``` {
  entities: {
    Groups: {
      1: {
        id: 1,
        owner_id: 1,
        name: "Group 1,
        description: "This is a group",
        location_id: 1
      },
      2: {
        id: 2,
        owner_id: 1,
        name: "Group 2,
        description: "This is a group",
        location_id: 2
      },
      3: {
        id: 3,
        owner_id: 1,
        name: "Group 3,
        description: "This is a group"
        location_id: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "my_name",
        email: "myemail@gmail.com",
        groups: [1, 3],
        eventRSVPS: [1,2],
        location_id: 2
      },
      2: {
        id: 2,
        username: "this_is_a_username",
        email: "thisisanemail@gmail.com",
        groups: [2],
        eventRSVPS: [1],
        imgUrl: "profile_image_url",
        location_id: 1
      }
    },
    events: {
      1: {
        id: 1,
        owner_id: 1,
        group_id: 2,
        name: "Skiing Trip",
        description: "ski day!",
        location_id: 3
      },
      2: {
        id: 2,
        owner_id: 1,
        group_id: 1,
        name: "Beach Day",
        description: "beach trip!",
        location_id: 1
      },
      3: {
        id: 3,
        owner_id: 2,
        group_id: 1,
        name: "Lets Code!",
        description: "My creative medium is code!"
        location_id: 2
      }
    },
    location: {
      1: {
        id: 1,
        name: "Narnia"
      },
      2: {
        id: 2,
        name: "Over The Rainbow"
      },
      3: {
        id: 3,
        name: "Down the block"
      },
      4: {
        id: 4,
        name: "Mars"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    groupForm: ["Must fill out all the information correctly before creation"],
    eventForm: ["Must fill out all the information correctly before creation"],
  },
  session: { currentUserId: 1 }
} ```