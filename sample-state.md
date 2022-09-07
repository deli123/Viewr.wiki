```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        description: "my first photo",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        userId: 11,
        albumId: nil
      },
      2: {
        id: 2,
        title: "bluebirds also like blue potatoes",
        description: "caught on the way home",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        userId: 25,
        albumId: nil
      },
      3: {
        id: 3,
        title: "bluebirds are more like fruit",
        description: "mood",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        userId: 11,
        albumId: 1,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        imageUrl: nil  
      },
      25: {
        id: 25,
        username: "blue_toucan",
        imageUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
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
    likes: {
        1: {
           id: 1, 
           userId: 11,
           photoId: 1,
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