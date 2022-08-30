```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        description: "my first photo",
        userId: 11,
        albumId: nil
      },
      2: {
        id: 2,
        title: "bluebirds also like blue potatoes",
        description: "caught on the way home",
        userId: 25,
        albumId: nil
      },
      3: {
        id: 3,
        title: "bluebirds are more like fruit",
        description: "mood",
        userId: 11,
        albumId: 1,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",     
      },
      25: {
        id: 25,
        username: "blue_toucan",
      }
    },
    albums: {
        1: {
           id: 1, 
           title: "sightseeing",
           userId: 11,
        }
    },
    comments: {
        1: {
           id: 1, 
           body: "cool bird",
           authorId: 11,
           photoId: 3,
        }
    },
    tags: {
        1: {
           id: 1, 
           body: "bird",
           photoId: 3,
        }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```