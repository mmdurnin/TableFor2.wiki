```
{
    entities: {
      restaurants: {
        1: {
          id: 1,
          name: "Cheesecake Factory",
          summary: "Popular San Francisco chain with delicious cheesecakes and generous portions",
          city_id: 1,
          pricing_id: 2,
          reviews: [23, 1, 65, 3],
          cuisine_types: [1, 3, 4],
        },
        2: {
          id: 2,
          name: "The Italian Homemade Company",
          summary: "Delicious Italian joint. The pasta is actually homemade!",
          city_id: 1,
          pricing_id: 2,
          reviews: [4, 87, 90],
          cuisine_types: [1, 2],
        }
      },
      user: {
        id: 23,
        username: "i_eat_theWorld",
        favorite_restaurants: [1, 2],
        reservations: [3],
        reviews: [],
      },
      cities: {
        1: {
            id: 1,
            name: "San Francisco",
            state: "California"
        },
        2: {
            id: 2,
            name: "Chicago",
            state: "Illinois"
        },
      },
      pricings: {
        1: {
            id: 1,
            name: "$",
        },
        2: {
            id: 2,
            name: "$$",
        },
        3: {
            id: 3,
            name: "$$$",
        },
      }
      cuisine_types: {
          1: {
              id: 1, 
              name: "Italian",
          },
          2: {
            id: 2, 
            name: "Sushi",
          },
        }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 23 }
  }
```