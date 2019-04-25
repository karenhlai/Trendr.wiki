```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "I found this great lunch spot over the weekend.",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "Cats are favorite pets.",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "I went sailing yesterday.",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Splashzone",
        authoredPostIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "Guacamole",
        authoredPostIds: [2],
      }
      33: {
        id: 33,
        username: "aAStudent",
        authoredPostIds: [1],
      }
    },
    postNotes: {
      10: {
        noteId: 11,
        postId: 1,
      },
      11: {
        noteId: 25,
        postId: 1,
      },
      12: {
        noteId: 25,
        postId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Post body can't be blank"],
  },
  session: { currentUserId: 33 }
}