```js
{
  entities: {
    resturants: {
      1: {
        id: 1,
        name: "nacho kitchen",
        cuisine: "mexican",
        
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
        
      },
      5: {

      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}