# Ingredient Service
## Purpose

The ingredient service is responsible for:
1. storing information about individual ingredients that make up recipes
2. storing user _inventories_ containing owned-ingredients and their quantities

## API
### /search
`GET /search?query=...`

Perform a search on the ingredient database by name.

### /ingredient
`GET /ingredient?id=...`

Retrieve ingredient data based on an ID

`POST /ingredient`

Add an ingredient to the database

**Body**
* name
* unitCategory (1 - volume [mL, L,], 2 - weight [g, kg], 3 - units)

`PATCH /ingredient`

Modify an ingredient within the database

**Allowed Updates**
* name
* unitCategory

`DELETE /ingredient`

Delete an ingredient from the database

### /user
`POST /user`

Add a user to the database

**Body**
* externalId (corresponding user service ID)

`DELETE /user`

Remove a user from the database

### /user/ingredient
`GET /user/ingredient`

Retrieve a user's ingredient list

`POST /user/ingredient`

Add a new ingredient to a user's ingredient list

**Body**
* ingredientId
* quantity

`PATCH /user/ingredient`

Update the quantity of an ingredient to a user's ingredient list

**Allowed Updates**
* quantity

`DELETE /user/ingredient`

Remove an ingredient from a user's ingredient list
