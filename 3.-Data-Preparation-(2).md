After completing the first phase of Data Preparation, working on Ingredients, a second transformation was necessary, working this time on the redundancy of the recipes. We opted to perform this task directly in Neo4j. Why this choice? Well, from our perspective it's ready to solve the issue of redundancy on recipes, because of the internal representation of the nodes-relationships model, and of course because it already contains different tools for the similarity measure. Let's how we structured the task.

The computation of the similarity between each pair of recipes, and the subsequent deletion of the repeated data, was done following a triple layer, composed in order of:

1. similarity between titles: we adopted 2 similarity measure (Levenshtein and Jaro-Winkler, both provided by Neo4j Data Science Library);
2. common ingredients: Jaccard Distance Similarity (already present in Neo4j);
3. matching on recipes' categories.
