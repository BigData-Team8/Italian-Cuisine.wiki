The part of Data Exploration on the final dataset was implemented through the integration of:

* **Cypher**, Neo4j's query language;
* **Python Libraries** + **R libraries**.

1. Neo4j Internal Representation of Italian Cuisine's Regional Clusters

```java
    MATCH (rec:Recipe)-[:REGIONALITY]->(reg:Region)
    RETURN rec.name, reg.name
```
The graph view corresponds to the internal representation of Neo4j in terms of the Entity-Relationship model. The 20 regional clusters are identifiable.

2. Recipes per Region

To highlight a different distribution of the number of recipes by region, after formulating the cypher query on Neo4j, we used the _Geopandas_ module in Python. 

3. Ingredients Wordcloud

Cypher Query:

```java
    MATCH (r:Recipe)-[:HAS_INGREDIENT]->(i:Ingredient)
    RETURN i.name, count(i)
```
Also for this step, we have benefited from the libraries available in Python: _WordCloud_, _Pandas_

4. Seaborn Histograms and Probability Density Functions

This time, with the goal of tying frequencies relative to the number of ingredients per recipe and the 3 difficulty classes Easy-Medium-Difficult, we used the module _Seaborn_, in Python. Through this representation it is possible to observe a slight distinguishability of PDFs on the 3 classes, but at the same time, an overlap of the areas below the curves.

5. Bubble Chart of: rating, reviews, recipes per region, category of dish

We initially exported the data from Neo4j in its purest form, carrying out some manipulation later on Python, via Pandas.
A double groupby, by category and by region, was made, deciding to synthesize the numerical variables of ratings and reviews on their average. The graph was plotted on a logarithmic scale. The library used is _Plotly_.


```python
    import plotly.express as px

    df = pd.read_csv(path+"recipes_cat.csv")

    final = df.groupby(["category", "region"],as_index = False)["name"].count()
    tmp2 = df.groupby(["category", "region"], as_index = False)["score"].mean()
    tmp3 = df.groupby(["category", "region"], as_index = False)["reviews"].mean()
    final["score"] = tmp2["score"]
    final["reviews"] = tmp3["reviews"]


    fig = px.scatter(final, x="reviews", y="score",
	             size="name", color="category",
                     hover_name="region", log_x=True, size_max=50)

```
6. Kcal Distributions

For this visual exploration, we adopted the _ridgelines_ module of _ggplot2_, in R. We decided to plot also the quartiles' lines, for a better comprehension of internal distributions. 

```r
    ggplot(
      df, 
      aes(x = `kcal`, y = fct_reorder(`region`, `kcal`, mean))
    ) +
      geom_density_ridges_gradient(
        aes(fill = ..x..), scale = 3, size = 0.3, quantile_lines = TRUE
      ) +
      scale_fill_gradientn(
        colours = c("#0D0887FF", "#CC4678FF", "#F0F921FF"),
        name = "kcal"
      )+
      labs(title = 'Calories in Italian Regional Recipes') 

```
