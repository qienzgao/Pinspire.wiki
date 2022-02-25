```
{
   entities {
     users: {
       1: {
           id: 1,
           email: "petertowler@gmail.com",
           name: "Peter Towler",
           age: 21, 
           username: "sbiderman"
           pins: [1], 
           boards: [1],
           followers: [3], 
           following: []
       },
       2: {
           id: 2,
           email: "oolongtea@gmail.com",
           name: "Paul Sweetea",
           age: 36, 
           username: "oolong_tea"
           pins: [2], 
           boards: [2],
           followers: [3], 
           following: [3]
       },
       3: {
           id: 3,
           email: "sugarcookie@gmail.com", 
           name: "Zane Coodie",
           age: 24, 
           username: "sugar_cookie"
           pins: [3], 
           boards: [],
           followers: [2], 
           following: [2]
       },
    },
     pins: {
       1: {
           id: 1,
           userId: 1,
           boardId: 1, 
           title: "Deadpool", 
           details: "He needs to take the suit off! Anyone cares about copyright here?", 
           url: ""
       },
       2: {
           id: 2,
           userId: 2,
           boardId: 2, 
           title: "No sugar should be added to tea", 
           details: "Adding sugar to tea should be forbidden!", 
           url: ""
       },
       3: {
           id: 3,
           userId: 3,
           boardId: null, 
           title: "Extra sweet for the cookie", 
           details: "Those chocolate chips taste bitter...", 
           url: ""
       },
     },
     boards: {
        1: {
           id: 1,
           userId: 1,
           public: true,
           name: "Avengers", 
           details: "How we save the world", 
        }
        2: {
          id: 2
          userId: 2,
          public: false,
          name: "Life Sharing", 
          details: "Love never ends.", 
        }
     }
   },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Image required to create a pin"]
  },
  session: { currentUserId: 1 }
  
}