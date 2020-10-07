```js
{
  entities: {
    resturants: {
      1: {
        id: 1,
        name: "nacho kitchen",
        cuisine: "mexican",
        address: "1212 13th Street, San Francisco CA"
      },
    
    },
    users: {
      11: {
        id: 11,
        username: "jose1",  
           
      },
      25: {
        id: 25,
        username: "carlos",
        imgUrl: "https://gph.is/st/m7zrbQY"
      }
    },
    reviews: {
      2: { 
        id: 2
        title: "Amazing Tacos!!!!!!!!!",
        rating: 10
        body: "best Tacos in the world for sure",
        user_id: 25,
        resturant_id: 1
      },
      5: {
        id: 5
        title: "0/ 10",
        rating: 0
        body: "no sauce",
        user_id: 11,
        resturant_id: 1
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    userErrors: [],
    sessionErrors: [],
    login: ["Invalid Username or Password"],
    reviewForm: ["Review body cannot be empty", "Title cannot be empty"],
  },
  session: { currentUserId: 25 }
}