# ER-diagram:
![recipe_book_db (1)](https://github.com/user-attachments/assets/57c1b87e-10ea-443a-9edb-7375d7d72162)

# Tables descriptions:
## Table: User
Description: Contains user account information.

* id: Unique identifier for each user (primary key).
* login: User's login name.
* email: User's email address.
* photo: URL of the user's profile picture.
* password: Hashed password for user authentication.

## Table: Recipe
Description: Stores recipes created by users.

* id: Unique recipe identifier (primary key).
* name: Name of the recipe.
* user_id: Reference to the user who created the recipe.
* category_id: Reference to the category of the recipe.
* photo: URL of the recipe image.
* likes_number: Number of likes the recipe has received.
* instructions: Detailed cooking instructions.
* time_needed: Estimated time to prepare the recipe (in minutes).
* created_at: Timestamp when the recipe was added.

## Table: Category
Description: Stores categories for recipes.

* id: Unique identifier for the category (primary key).
* name: Name of the category (e.g., Desserts, Salads).

## Table: Ingredient
Description: Contains the list of available ingredients.

* id: Unique identifier for the ingredient (primary key).
* name: Name of the ingredient.

## Table: Comment
Description: Stores user comments on recipes.

* id: Unique comment identifier (primary key).
* user_id: Reference to the user who made the comment.
* recipe_id: Reference to the recipe being commented on.
* created_at: Timestamp when the comment was added.
* text: The content of the comment.

## Table: Like
Description: Tracks likes for recipes by users.

* id: Unique like identifier (primary key).
* user_id: Reference to the user who liked the recipe.
* recipe_id: Reference to the liked recipe.
* created_at: Timestamp when the like was added.

## Table: Ingredients_for_recipes
Description: Maps ingredients to recipes with details.

* id: Unique identifier for the record (primary key).
* ingredient_id: Reference to the ingredient used.
* recipe_id: Reference to the recipe.
* amount: Quantity of the ingredient used.
* measure: Unit of measurement (e.g., tablespoons, grams).

# Security Considerations

**1. Sensitive Fields:**
* Ensure the password field in the User table is hashed and not stored in plaintext.
* Protect email and user_id fields to maintain privacy.

**2. Access Control:**
* Implement role-based access control (RBAC) for admin, user, and public access levels.
* Restrict access to modify or delete records to authorized users.

**3. Data Moderation:**
* Implement moderation for text fields in Comment to avoid inappropriate content.

# Retention policy by table
## User table
* Active Users: Retain data indefinitely while the user account is active.
* Inactive Users: Delete accounts and associated data after 2–3 years of inactivity unless the user requests deletion sooner.
* Deleted Accounts: Anonymize or delete personal data immediately or within 30–90 days after account deletion. Retain transaction logs (e.g., comments, recipes) without personal identifiers.
## Recipe table
* Active Recipes: Retain indefinitely unless the creator deletes them.
* Deleted Recipes: Retain for a grace period (e.g., 30 days) to allow recovery in case of accidental deletion. Afterward, permanently delete.
## Category table
* Categories can be retained indefinitely as they are non-sensitive and reusable.
## Ingredient table
* Ingredients can be retained indefinitely since they are non-sensitive.
## Comment table
* Active Comments: Retain indefinitely unless flagged for moderation or deleted by the user.
* Deleted Comments: Anonymize user information and retain only for statistical or moderation purposes (e.g., 30 days before permanent deletion).
## Like table
* Retain indefinitely or until the associated recipe/user account is deleted. 
* For deleted accounts, anonymize user data.
## Ingredients_for_recipes table
* Retain as long as the associated recipe exists. 
* Delete when the recipe is deleted.
