```javascript
{
  entities:{
    photos: {
      1: { 
        id: 1, 
        userId: 10, 
        imgUrl: "www.example.com", 
        commentIds: [1, 2],
        tagIds: [1, 2],
        albumId: 2
      },
      2: { 
        id: 2, 
        userId: 10, 
        imgUrl: "www.example2.com", 
        tagIds: [2],
        albumId: 2
      },
      3: { 
        id: 3, 
        userId: 30, 
        imgUrl: "www.example3.com", 
        albumId: 4
      }
    },
    users: {
      10: {
        id: 10,
        username: "wesley_cheung",
        fullName: "Wesley Cheung"
      },
      30: {
        id: 30,
        username: "wcheungg",
        fullName: "Wes Cheung"
      }
    },
    albums: {
      2: {
        id: 2,
        userId: 10,
        title: "Yosemite 12/20/21",
        description: "I love the snow!",
        photoIds: [1, 2]
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 30,
        photoId: 1,
        body: "wow what a beautiful photo!"
      },
      2: {
        id: 2,
        userId: 10,
        photoId: 1,
        body: "yeah isn't Yosemite awesome!???"
      }
    },
    tags: {
      1: {
        id: 1,
        userId: 10,
        photoIds: [1, 2],
        name: "nature"
      },
      2: {
        id: 2,
        userId: 10,
        photoIds: [1],
        name: "landscape"
      },
      3: {
        id: 3,
        userId: 30,
        photoIds: [2],
        name: "trees"
      },
    },
    ui: {
      loading: true/false,
      modal: true/false
    }
    errors: {
      login: ["Incorrect username or password combination"],
    },
    session: {
      currentUserId: 10
    }
}
