```javascript
{
  entities:{
    photos: {
      1: { 
        id: 1, 
        user_id: 10, 
        img_url: "www.example.com", 
        album_id: 2
      },
      2: { 
        id: 2, 
        user_id: 10, 
        img_url: "www.example2.com", 
        album_id: 2
      },
      3: { 
        id: 3, 
        user_id: 30, 
        img_url: "www.example3.com", 
        album_id: 4
      }
    },
    users: {
      10: {
        id: 10,
        username: "wesley_cheung",
        email: "wcheung@gmail.com"
      },
      30: {
        id: 30,
        username: "wcheungg",
        email: "weeeeeeeeez@gmail.com"
      }
    },
    albums: {
      2: {
        id: 2,
        user_id: 10,
        title: "Yosemite 12/20/21",
        description: "I love the snow!"
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 30,
        img_id: 1,
        body: "wow what a beautiful photo!"
      }
    },
    tags: {
      1: {
        id: 1,
        author_id: 10,
        photo_id: 1,
        tag_name: "nature"
      }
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
