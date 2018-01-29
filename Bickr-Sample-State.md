```{
  ui: {
      loading: true/false
    },
  errors: {
      login: ["Incorrect username/password combination"],
      loginForm: ["Login body cannot be blank"]
    },
  entities: {
    users: {
      10: {
        id: 10,
        username: "dahveed15",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      }
      15: {
        id: 15,
        username: "achong",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      }
    },
    
    photos: {
      1: {
        id: 1,
        body: "users are cool",
        author_id: 11,
        faves: 12,
        current_user_faves: false
      },
      2: {
        id: 2,
        body: "users like photos",
        author_id: 15,
        faves: 10,
        current_user_faves: true
      }
    },
    
  }
}