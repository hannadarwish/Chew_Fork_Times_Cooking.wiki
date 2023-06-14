```js
{
  entities: {
    notes: {
      1: {
        id: 1,
        body: "loved this recipe!",
        authorId: 11,
        reviewer_name: Mario
      },
      2: {
        id: 2,
        body: "needed more mushrooms",
        authorId: 14,
        reviewer_name: Luigi
      },
      3: {
        id: 3,
        body: "substituted meat for tofu",
        authorId: 8,
        reviewer_name: Peach
      }
    },
    users: {
      11: {
        id: 11,
        email: "mario@mushroomkingdom.com"
      },
    },
    recipes: {
      1: {
        id: 1,
        name: "Chorizo Tacos",
        photoUrl: "https://static01.nyt.com/images/2023/06/06/multimedia/11EAT-chorizo-taquitos-btlj/11EAT-chorizo-taquitos-btlj-master768.jpg?w=1280&q=75"
        cooking_time: 60,
        description: "Chorizo taquitos are quick, filling and endlessly customizable.",
        ingredients: "1 tablespoon neutral oil, 1 small onion, 4 flour tortillas, 1/2 pound raw chorizo",
        preparation: "Step 1
                      Heat a medium skillet over medium. Add oil, then stir in onion and garlic, and cook, stirring 
                      occasionally, until softened, about 4 minutes. Stir in jalapeño and cook until softened, about 2 
                      minutes more.

                      Step 2
                      Crumble chorizo into the pan; sprinkle with chili powder, cumin and black pepper and stir to combine. 
                      Cook, stirring occasionally and breaking up chorizo into small chunks, until chorizo is cooked 
                      through, 4 to 5 minutes.",
        difficulty: "easy",
      },
    },
    ratings: {
        1: {
           id: 1, 
           userId: 2,
           recipeId: 1,
           rating: 3
        }
    },
    saved_recipes: {
        1: {
           id: 1, 
           userId: 11,
           recipeId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    noteForm: ["Note body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```