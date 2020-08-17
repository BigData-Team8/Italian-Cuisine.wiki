### Application Programming Interfaces (API) Endpoint: http://bigdata2020-api.byteriot.it/api

## 1. GET /api/ingredient/ner

### Overview

**Input:** a raw italian cuisine ingredient, eventually expressed in a "messy" format and/or composed as a triplet of field <amount, unit, ingredient> (e.g. "100 gr di burro", "5 melanzane tagliate a fette". "qualche foglia di basilico").

**Output:** a clear separation between the ingredient component and the amount+unit component (processed by our NER model); a matching of the ingredient component with our italian cuisine ingredients ontology (processed by our similarity layer).

### Request

| Query string param | Description |
| -------------------| ----------- |
| ingredient (string) | a rough string to be filtered by our NER algorithm and matched to our ingredients ontology. |
| threshold (float) [0,1] | similarity threshold (rejects all the results with a score lower than the threshold). |
| algorithm (string) [levenshtein,jarowinkler] | string metric to be used to compute the similarity. |
| limit (integer) [0,10] | the amount of entities to return. |

### Response

    {
      "data": {
        "entities": [
          {
            "ingredient": "A matching with our ingredients ontology", 
            "score": "[0,1] The 'degree of confidence' of the matching (based on the chosen string similarity algorithm)"
          },
        ], 
        "neo4j": {
          "query": "Raw query performed on Neo4j graph database instance"
        }, 
        "ner": {
          "amount": "'Amount' component of the string provided by the user, computed by our NER algorithm", 
          "ingredient": "'Ingredient' component of the string provided by the user, computed by our NER algorithm"
        }, 
        "request": {
          "ingredient": "Rough string (ingredient) provided by the user", 
          "query_string": "Raw GET query string"
        }
      }, 
      "status": "Success or fail: outcome of the API request"
    }

## 2. GET /api/ingredients

### Overview

**Output:** the API call returns the complete list of italian cuisine ingredients that are composing our database.

### Response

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


