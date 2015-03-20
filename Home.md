Welcome to the OSS2014Plants wiki! We will us this page as an open lab notebook to share progress updates and preliminary results with group members (and the world!)

# 3/20/15 Update from Katie
Megan just finished the monumental task of cleaning up plot data, so I should be ready to go with that next week! In the mean time, I decided to re-run the climate-only models using a more realistic set of climate variables (as in not all 65 variables that were included in my original PCA transformations). I also found a cool tool for creating markdown tables (http://www.tablesgenerator.com/markdown_tables) and wanted to try it out, so here is a table of the new variable set I will be using:

| Variable Code | Description                    |
|:--------------|:-------------------------------|
| MAT           | mean annual temperature        |
| MWMT          | mean warmest month temperature |
| MCMT          | mean coldest month temperature |
| TD            | temperature differential       |
| MAP           | mean annual precipitation      |
| MSP           | mean summer precipitation      |
| AHM           | annual heat-moisture index     |
| SHM           | summer heat-moisture index     |
| DD>5          | growing degree days            |
| DD>18         | cooling degree days            |
| PAS           | precipitation as snow          |
| EMT           | extreme minimum temp           |
| EXT           | extreme maximum temp           |
| CMD           | climatic moisture deficit      |

# 3/16/15 Update from Katie
I now have 6 models that have converged: a null (intercept only) and climate model for each of the 3 plot size classes. I used the same set of tree species for all models. This consisted of the 12 most common trees across the entire study area. Some species are more prevalent in the data for a specific plot size, which I suspect is due to the fact that plot sizes are typically related to a specific study and might not be well-dispersed throughout the study area. It would be interesting to map all of our plots and color-code by plot size to get a sense of the distribution. For the models, I'm eliminating plots that don't have any of the target species in them. Here is a table of the species I am using and the # of plots that each is found in for the 3 size classes:

|Tree Species	      |# plots 400|# plots 1000|# plots 7854|TOTAL|
|:--------------------|-----------|-------------|-----------|-----|
|Abies concolor	      |1027	  |83	        |435	    |1545 |
|Pinus contorta	      |331	  |44	        |723	    |1098 |
|Pinus jeffreyi	      |400	  |72	        |451	    |923  |
|Calocedrus decurrens |589	  |103	        |227	    |919  |
|Pinus ponderosa      |725	  |76	        |80	    |881  |
|Abies magnifica      |738	  |22	        |25	    |785  |
|Pinus lambertiana    |481	  |43	        |181	    |705  |
|Pinus monticola      |221	  |24	        |350	    |595  |
|Juniperus occidental.|119	  |43	        |187	    |349  |
|Tsuga mertensia      |83	  |19	        |216	    |318  |
|Pinus albicaulis     |28	  |17	        |198	    |243  |
|Populus tremuloides  |46	  |42	        |75	    |163  |

Typing that table was extremely time-consuming... hopefully I can find a better way to share tables on this platform.


# 3/2/15 Update from Katie
I've been exploring the plot and climate data that we now have. There are 3 different plot sizes that we have a large enough sample size for to run models. These are 7,854 m2, 1,000 m2, and 400.68 m2. So far I have been working with the largest plot size, for which we have an n of 1978. In terms of species, I am working with the 10 most common trees. We can add additional species and model complexity once everything seems to be working properly.

Using climate normals from 1971-2000, I initially tried to fit a distribution model using two predictors: mean annual temperature and mean annual precipitation. I could not get this model to converge, and suspect that part of the problem may be related to parameter trade-offs between temperature and precipitation, which are highly correlated.

I next took a different approach, and transformed all seasonal and annual climate variables (68 total) into principle components. The first two axes together explained 97% of the variance in climate space, so I proceeded to re-fit the model using these as predictors. With an absurdly-long burn-in of 
150,000 iterations, saving 4,000 iterations per chain, this model is close to convergence- but not quite. Parameter estimates for the principle components seem to be fine, but estimates of the residual correlation are iffy (Gelman-Rubin diagnostic values ~1.1, with upper CI ~1.2. Solidly under 1.1 would make me more comfortable).

Still, the results are promising! Here's a plot of residual correlations vs. correlation due to the environment for all species pairs:
![rplot](https://cloud.githubusercontent.com/assets/8228937/6451791/2d468e90-c0ee-11e4-8bd8-cd6e38b54b56.png)

As a specific example, here's a plot of lodgepole pine's residual correlation with the other 9 species. Those of you more familiar with Sierra Nevada forests will have to tell me if this makes sense ecologically.
![lodgepole](https://cloud.githubusercontent.com/assets/8228937/6451868/bf66964e-c0ee-11e4-86a9-2920bc5ee05c.png)