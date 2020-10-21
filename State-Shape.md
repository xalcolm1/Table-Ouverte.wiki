```js
{
  entities: {
    restuarants: {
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
        firstname: "jose",
        lastname: "enrique",
        email: "jose1@123.com",  
           
      },
      25: {
        id: 25,
        firstname: "carlos",
        lastname: "lectorus",
        email: "carlos@lol.com",
        imgUrl: "https://gph.is/st/m7zrbQY"
      }
    },
    reviews: {
      2: { 
        id: 2,
        title: "Amazing Tacos!!!!!!!!!",
        rating: 10,
        body: "best Tacos in the world for sure",
        userId: 25,
        restuarantId: 1
      },
      5: {
        id: 5,
        title: "0/ 10",
        rating: 0,
        body: "no sauce",
        userId: 11,
        restuarantId: 1
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid Username or Password"],
    reviewForm: ["Review body cannot be empty", "Title cannot be empty"],
  },
  session: { currentUserId: 25 }
}