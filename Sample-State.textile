{

  entities: {
    drinks: {
      1: {
        id: 1,
        drink_name: "Samuel Adams OctoberFest",
        authorId: 11,
      },
      2: {
        id: 2,
        drink_name: "Stella Artois",
        authorId: 25,
      },
      3: {
        id: 3,
        drink_name: "Harpoon IPA",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "beer_for_life",
        authoredDrinks: [1, 3],
      },
      25: {
        id: 25,
        username: "hangover",
        authoredChirpIds: [2],
      }
    },
    checkins: {
      10: {
        userId: 11,
        drinkId: 1,
      },
      11: {
        userId: 25,
        drinkId: 1,
      },
      12: {
        userId: 25,
        drinkId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    newDrinkForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 11 }
}

