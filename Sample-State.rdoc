{
  entities: {
    videos: {
      1: {
        id: 1,
        body: "",
        authorId: 5,
      },
      2: {
        id: 2,
        body: "",
        authorId: 10,
      },
      3: {
        id: 3,
        body: "",
        authorId: 5,
      }
    },
    users: {
      5: {
        id: 11,
        username: "steve",
        authoredVideos: [1, 3],        
      },
      10: {
        id: 25,
        username: "joe",
        authoredVideos: [2],
      }
    },
    videoLikes: {
      10: {
        likerId: 5,
        videoId: 1,
      },
      11: {
        likerId: 10,
        videoId: 1,
      },
      12: {
        likerId: 10,
        videoId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Video body cannot be blank"],
  },
  session: { currentUserId: 25 }
}