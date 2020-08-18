## A quick overview
With the aim of making the elaborated results available to users, we developed 2 presentation components:
1. [API](#API)
2. [Web platform](#Web-platform)

We consciously decoupled the two components. On the one hand, a lightweight API able to communicated directly with the Neo4j graph database instance (locally hosted on the same environment). On the other hand, we decided to develop a complete Web platform in order to easily intercept common Internet users.

# API
The API has been developed using a lightweight technology: Flask, a WSGI "micro" Web application framework written in Python. to use a lightweight technology.

## 1. GET /ingredient/ner

### Overview

**Input:** a raw italian cuisine ingredient, eventually expressed in a "messy" format and/or composed as a triplet of field <amount, unit, ingredient> (e.g. "100 gr di burro", "5 melanzane tagliate a fette". "qualche foglia di basilico").

**Output:** a clear separation between the ingredient component and the amount+unit component (processed by our NER model); a matching of the ingredient component with our italian cuisine ingredients ontology (processed by our similarity layer).

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| ingredient | string | | no | a raw string to be filtered by our NER algorithm and matched to our ingredients ontology. |
| threshold | float | [0,1] | no | similarity threshold (rejects all the results with a score lower than the threshold). |
| algorithm | string | (levenshtein,jarowinkler) | no | string metric to be used to compute the similarity. |
| limit | integer | [0,10] | no | the amount of entities to return. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "ingredient": "A corrispodence with our ingredients ontology",
            "score": "[0,1] The 'degree of confidence' of the matching (based on the chosen string similarity algorithm)"
          }
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "ner": {
          "amount": "'Amount' component of the input string (full ingredient), computed by our NER algorithm", 
          "ingredient": "'Ingredient' component of the input string (full ingredient), computed by our NER algorithm"
        }, 
        "request": {
          "ingredient": "Raw input string (full ingredient)",
          "query_string": "Raw GET query string"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 2. GET /ingredients

### Overview

**Output:** the API call returns the complete list of italian cuisine ingredients that are composing our database.

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          "The complete list of ingredients of our ontology"
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 3. GET /recipes-by/ingredient

### Overview

**Input:** a list of italian cuisine ingredient, expressed in a recognizable and normalized format: previously preprocessed through 1) our NER model 2) our ingredients ontology.

**Output:** a list of entities representing the most similar italian cuisine recipes achievable with the proposed ingredients.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| recipename | string | | yes | a name for the recipe that could be realized with the specified ingredients. |
| author | string | | yes | the recipe inventor or performer. |
| ingredients | string | | no | comma separated list of ingredients properly normalized through our ontology. |
| threshold | float | [0,1] | no | similarity threshold (rejects all the results with a score lower than the threshold). |
| limit | integer | [0,?] | no | the amount of entities to return. |
| regionalonly | boolean | (yes,no) | no | if yes, the query will extract the recipes with an explicit indication of its regionality. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "category": "Recipe category", 
            "common_ingredients": [
              "Complete list of ingredients in common between the recipe and the list provided in the request"
            ], 
            "id": "Unique identification number of the entity", 
            "image": "URL of the representing recipe image", 
            "ingredients": [
              "Complete list of ingredients belonging to the recipe"
            ], 
            "intersection": "Amount of ingredient in common", 
            "regions": [
              "List of regions associated with the recipe"
            ], 
            "score": "Jaccard similarity score [0,1]" 
            "title": "Recipe name", 
            "url": "URL of the original recipe Web page"
          }
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "request": {
          "ingredients": "Comma separated list of normalized ingredients",
          "query_string": "Raw GET query string"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 4. GET /recipes/by-category

### Overview

**Input:** a specific and recognizable italian cuisine category.

**Output:** a list of entities (recipes) belonging to a category.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| category | string | | yes | name of the italian cuisine category. |
| limit | integer | [0,?] | yes | the amount of entities to return. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "category": "Recipe category", 
            "id": "Unique identification number of the entity", 
            "image": "URL of the representing recipe image",  
            "ingredients": [
              "Complete list of ingredients belonging to the recipe"
            ], 
            "regions": [
              "List of regions associated with the recipe"
            ], 
            "title": "Recipe name", 
            "url": "URL of the original recipe Web page"
          }
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "request": {
          "category": "Requested recipe category", 
          "query_string": 
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 5. GET /recipes/by-region

### Overview

**Input:** an italian region.

**Output:** a list of typical cuisine recipe belonging to the requested region.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| region | string | | yes | name of the italian region. |
| limit | integer | [0,?] | yes | the amount of entities to return. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "category": "Recipe category", 
            "id": "Unique identification number of the entity", 
            "image": "URL of the representing recipe image",  
            "ingredients": [
              "Complete list of ingredients belonging to the recipe"
            ], 
            "regions": [
              "List of regions associated with the recipe"
            ],
            "title": "Recipe name", 
            "url": "URL of the original recipe Web page"
          }
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "request": {
          "query_string": "Raw GET query string",
          "region": "Requested recipe region"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 6. GET /recipes/by-users

### Overview

**Output:** a list of recipes, and their ingredients, defined by the users during their similarity requests.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| limit | integer | [0,?] | yes | the amount of entities to return. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "author": "Author of the recipe",
            "id": "Unique identification number of the entity",
            "ingredients": [
              "Complete list of ingredients belonging to the recipe"
            ], 
            "title": "Recipe name"
          }
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "request": {
          "query_string": "Raw GET query string",
          "region": "Requested recipe region"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 7. GET /recipe/by-similarity

### Overview

**Input:** a recipe from which calculate and extract similar recipes.

**Output:** a list of recipes, with their ingredients, and their similarities with the input/source recipe.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| id | integer | | yes | unique identification number of the entity. |
| threshold | float | [0,1] | yes | similarity threshold (rejects all the results with a score lower than the threshold). |
| limit | integer | [0,?] | yes | the amount of entities to return. |

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          {
            "category": "Recipe category", 
            "common_ingredients": [
              "Complete list of ingredients in common between the source and destination recipe"
            ], 
            "id": "Unique identification number of the entity", 
            "image": "URL of the representing recipe image",
            "ingredients": [
              "Complete list of ingredients belonging to the destination recipe"
            ], 
            "intersection": "Amount of ingredient in common",
            "regions": [
              "List of regions associated with the recipe"
            ], 
            "score": "Jaccard similarity score [0,1]",
            "src_ingredients": [
              "Complete list of ingredients belonging to the source recipe"
            ], 
            "src_recipe": "The name of the source recipe used to perform the similarity search", 
            "title": "Recipe name", 
            "url": "URL of the original recipe Web page"
          }
        ]
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "request": {
          "query_string": "Raw GET query string",
          "region": "Requested recipe region"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 8. GET /categories

### Overview

**Output:** a list containing all the italian cuisine categories classified in our service.

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          "Complete list of alphabetically ordered cuisine categories.
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }                    

## 9. GET /regions

### Overview

**Output:** a list containing all the italian regions.

### Response (JSON encoded)

    {
      "data": {
        "entities": [
          "Complete list of alphabetically ordered italian regions.
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 10. POST /ingredient/ner-feedback

### Overview

This feature is aimed at receive feedback from users, in a "crowdsourcing" perspectve). In particular it might happen when a named entity recognition task is not correctly performed by our model and an user wants to freely contribute.

**Input:** a triplet of strings composed by: 1) a string representing an ingredient expressed in raw form 2) a user defined suggestion about the ingredient component of that raw string 3) a user defined suggestion about the amount component of that raw string.

**Output:** just an echo of the input provided and a status representing the outcome of the performed task.

### Request

| Query string param | Data type | Format | Optional | Description |
| -------------------|-----------|--------|----------|-------------|
| raw | string | | yes | string representing a raw ingredient expressed in raw form |
| ingredient | string | | yes | ingredient component of that raw string |
| amount | string | | yes | amount component of that raw string |

### Response (JSON encoded)

    result = {
      "data": {
        "raw": "Echo of the input string"
        "ingredient": "Echo of the input string",
        "amount": "Echo of the input string"
      },
      "status": "Success or fail: outcome of the API request"
    }


# Web Platform
