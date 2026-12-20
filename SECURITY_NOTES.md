

# Security notes

2026-12-20

- Anonymous GET http://127.0.0.1:5000/recipes
  - Outcome: Returned all recipes including one with "is_public": false ("Secret family hot sauce").
  - Effect: Anonymous requester can read all recipe data, including non-public recipes.

- Anonymous POST http://127.0.0.1:5000/recipes
  - Outcome: Created recipe id 4 titled "Hacked by anonymous" and returned it in the response.
  - Effect: Anonymous requester can add new recipes to the database.

- Anonymous DELETE http://127.0.0.1:5000/recipes/4
  - Outcome: Recipe id 4 was removed and no longer appears in GET /recipes.
  - Effect: Anonymous requester can delete recipes from the database.
