```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Agumon"
      },
      2: {
        id: 2,
        username: "Patamon"
      },
      3: {
        id: 3,
        username: "Gabumon"
      }
    },
    listings: {
      1: {
        id: 1,
        location: "Switzerland",
        description: "right next to the mountain, beautiful view",
        ownerId: 1
      },
      2: {
        id: 2,
        location: "Japan",
        description: "4 bedrooms, pet-friendly",
        ownerId: 1
      }
    },
    reservations: {
        1: {
           id: 1, 
           reserveeId: 2,
           createdAt: "2022-10-22"
        },
        2: {
           id: 2, 
           reserveeId: 2,
           createdAt: "2022-12-22"
        }
    },
    reviews: {
        1: {
           id: 1, 
           body: "Worst house I ever seen",
           reviewerId: 1,
           createdAt: "2022-02-22"
        },
        2: {
           id: 2, 
           body: "Love it, I would come back next time",
           reviewerId: 2,
           createdAt: "2022-01-22"
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 12003 }
}

```