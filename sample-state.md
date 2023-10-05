```js
{
  entities: {
    servers: {
      1: {
        id: 1,
        name: "Fantasy Hockey",
        owner_id: 1
      },
      2: {
        id: 2,
        name: "Car Stuff",
        owner_id: 2
      }
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        server_id: 1
      },
      2: {
        id: 2,
        title: "cars",
        server_id: 2
      }
    },
    users: {
      1: {
        id: 1,
        username: "cat_guy360",
        email: "secret_dog_guy720@hotmail.com"
      },
      2: {
        id: 2,
        username: "Betsy McChetsky",
        email: "local_watch_dog@usa.gov"
      }
    }
    messages: {
      1: {
        id: 1,
        body: "Cats r smelly and so r u",
        userId: 1,
        messageableType: Channel,
        messageableId: 1
      },
      2: {
        id: 2,
        body: "cool",
        userId: 2,
        messageableType: Channel,
        messageableId: 1
      },
      3: {
        id: 3,
        body: "hi",
        userId: 1,
        messageableType: Channel,
        messageableId: 2
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    videoForm: ["Video title cannot be blank"],
  },
  session: { currentUserId: 9 }
}
```