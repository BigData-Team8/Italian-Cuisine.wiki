After extracting the recipes, related to the 3 different websites, it was obviously necessary to normalize the salient information among the datasets. This Data Transformation phase has been implemented following 3 objectives: 
1. add information, where possible, about recipe regionality; 
2. uniform the extracted ingredients, building a kind of ontology;
3. add and standardize the information regarding the type of dish.

Now let's look at every single point.

### 1) DANDELION APIs: ENTITY EXTRACTION
To increase the number of regional recipes at our disposal, we decided to follow the path of entity extraction through the DANDELION.EU APIs. We have provided the latter with a description of the recipe, which is the only part in which there are references to its possible regionality. This entity extraction of unstructured data was implemented on the giallozafferano.it and cucchiaio.it datasets and not on the third, as ricetteregionali.net already provided this info in a structured way for each recipe. 

After some tests to adequately set the confidence interval of the extracted entity, we had to solve some syntactic problems, doing it trivially through a Regional dictionary, in which each region was associated with a different literal expression of the same, along with various adjectives. What has made us lean towards this option, perhaps even not extremely professional, excluding other options such as research in wikipedia ontology or otherwise, is that often the extracted entities did not explicitly contain the name of the region, as it is obvious that it is, but rather expressions with adjectives and non-explicit references to the region. 

```python   
    
    for recipe in final:

        if cont == 950:
            ind += 1      #when 1000 calls are get, the next token will be used
            cont = 0

        datatxt = DataTXT(token=tokens[ind])
        response = datatxt.nex(text = recipe["main"]["presentation"], min_confidence = 0.65)  #calling Dandelion API

        recipe["main"]["regions"] = []
        recipe["main"]["nation"] = []

        for annotation in response.annotations:    #for all the entities extracted by Dandelion
            splitter = annotation.label.split()    #sometimes the entity is not a single word

            for word in splitter:
                find = False
                for region,s in regions.items():
                    for adj in s:
                        score = nltk.edit_distance(word.lower(), adj)
                        if (score < 2) and (region not in recipe["main"]["regions"]):
                            recipe["main"]["regions"].append(region)
                            find = True
                            break
                    if find:
                        break


```

After that, it was obviously necessary to standardize the names of the 20 regions on the 3 datasets, being these sometimes expressed differently. Each recipe with at least one associated region was then given the property of Italian nationality. 

We chose this path purely for semantic reasons, wanting to consider as Italian recipes not all recipes that can be associated in some way with Italian ingredients, but only recipes that are part of the regional food and wine culture. 

```python
    
    final = data[:]
    cont = 0
    for recipe in final:
        if "region" in recipe["main"]:
            for region in recipe["main"]["region"]:
                for label in regions:
                    find = False
                    new = label.replace("-", " ")
                    score = nltk.edit_distance(region.lower(), new.lower())
                    if (score < 3):
                        find = True
                        recipe["main"]["region"].append(label)
                        recipe["main"]["region"].remove(region)
                    if find:
                        break
            recipe["main"]["regions"].extend(recipe["main"]["region"])
            del recipe["main"]["region"]
        recipe["main"]["regionality"] = list(set(recipe["main"]["regions"]))
        del recipe["main"]["regions"]

        recipe["main"]["nationality"] = []
        del recipe["main"]["nation"]
        if len(recipe["main"]["regionality"]) > 0:
            recipe["main"]["nationality"].append("Italy")

```
### 2) INGREDIENTS NORMALIZATION AND ONTOLOGY CREATION

At this point it was necessary to create uniformity between the ingredients, in order to do the next work. We addressed this step on 3 levels: 
* First of all, it was necessary to purify the ingredients extracted from cucchiaio.it from the additional info, i.e. quantities of the ingredient and additional adjectives. To do this, a NER model was structured. (PART OF STEFANO) 
* The clean results of the NER model were divided into tokens, in order to count the frequency, so as to combine ingredients expressed in a similar way, referring to the same ingredient entity, computing this similarity through an algorithm based on "SIMILARITY" 
* Finally, a manual check among the extracted ingredients was necessary, to implement a further normalization and creation of a small ontology, the least redundant possible and with little "noise" caused by incorrect ingredients. 
At this point, every single recipe has been updated with a "ingredients_def" list consisting of the original ingredients, updated and normalized compared to our ontology. 

This is the script that implemented this Data Transformation:

```python

```

### 3) ADDED NORMALIZED INFORMATION ABOUT THE TYPE OF DISH 
We wanted to associate with each recipe the corresponding type of dish, in a uniform way among the 3 datasets. We summarized all the types of dish extracted within 13 macro-categories, associating with each recipe the respective category, that is, type of dish.

Finally, the latest changes have been made to refine some elements related to the giallozafferano.it dataset, relative to: kcal, score and reviews of each recipe.

```python

    #CUCCHIAIO CATEGORY

    import json
    import pandas as pd
    from collections import Counter



    with open(path+"Cucchiaio-freq2.json", encoding="utf8") as file:
        data1 = json.load(file)

    final1 = data1[:]

    for recipe in final1:
        del recipe["main"]["type"]
        find = False
        recipe["main"]["type"] = []

        if "categories" in recipe["main"]:
            for el in recipe["main"]["categories"]:
                for key in dizionario:
                    if el.lower() in dizionario[key]:
                        find = True
                        recipe["main"]["type"].append(key)
                    if find:
                        break
                if find:
                    break

        if find:
            continue      

        for el in recipe["main"]["keywords"]:
            for key in dizionario:
                    if el.lower() in dizionario[key]:
                        find = True
                        recipe["main"]["type"].append(key)
                    if find:
                        break
            if find:
                break

        if find:
            continue

        if "tags" in recipe["main"]:
            for el in recipe["main"]["tags"]:
                for key in dizionario:
                    if el.lower() in dizionario[key]:
                        find = True
                        recipe["main"]["type"].append(key)
                    if find:
                        break
                if find:
                    break

    with open(path+'Cucchiaio_final.json', 'w', encoding = "utf8") as outfile:
        json.dump(final1, outfile, indent = 2, ensure_ascii = False)     

    #GIALLOZAFFERANO CATEGORY

 
    for recipe in final:
        del recipe["main"]["type"]
        find = False
        recipe["main"]["type"] = []

        if "categories" in recipe["main"]:
            for el in recipe["main"]["categories"]:
                for key in dizionario:
                    if el.lower() in dizionario[key]:
                        find = True
                        recipe["main"]["type"].append(key)
                    if find:
                        break
                if find:
                    break

        if find:
            continue

        for el in recipe["main"]["keywords"]:
            for key in dizionario:
                    if el.lower() in dizionario[key]:
                        find = True
                        recipe["main"]["type"].append(key)
                    if find:
                        break
            if find:
                break


***


    import json

    #GIALLOZAFFERANO KCAL-SCORE-REVIEWS

  
    for recipe in final:

        if "nutrition" not in recipe:
            continue

        if len(recipe["nutrition"]) > 0:

            tmp = recipe["nutrition"][0].split()
            recipe["main"]["kcal"] = []

            for el in tmp:
                if el.strip().isdigit():
                    recipe["main"]["kcal"].append(int(el))
                    break


    for recipe in final:
        cont += 1
        if "rating" in recipe["main"]:
            mod += 1
            recipe["main"]["reviews"] = int(str(recipe["main"]["rating"][1]).strip())

            try:
                recipe["main"]["score"] = int(recipe["main"]["rating"][0].strip())
            except ValueError:
                try:
                    recipe["main"]["score"] = float(recipe["main"]["rating"][0].replace(",",".").strip())
                except ValueError:
                    recipe["main"]["score"] = 0


            del recipe["main"]["rating"]

```
The extracted and transformed data has been given to Kafka. 

At this point, the data has been standardized in their relevant information. One last problem persists, which for pipeline design reasons, we decided to perform directly on Neo4j, taking advantage of its Graph Data Science Library. 

What remains to be solved is of course the redundancy of the recipes: having been extracted from 3 different sources, there are repeated recipes and therefore must be identified and eliminated and then be able to proceed to the phase of EDA, regional clustering and final layer, on the prediction of regionality and culinary suggestions given to the user on the basis of recipes provided.
