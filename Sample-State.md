```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        img: "url...jpg...",
        authorId: 10,
        followIds: [10, 21]
      },
      2: {
        id: 2,
        img: "url...",
        authorId: 21,
        followIds: []
      },
      3: {
        id: 3,
        img: "url...jpg...",
        authorId: 10,
        followIds: [21]
      }
    },
    users: {
      10: {
        id: 10,
        username: "best_photos",
        authoredPostIds: [1, 3],
        followedPostIds: [1],
        
      },
      21: {
        id: 21,
        username: "nice_pics",
        authoredPostIds: [2],
        followedPostIds: [1, 3],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Picture img cannot be blank"],
  },
  session: { currentUserId: 21 }
}
```