Welcome to the OSS2014Plants wiki! We will us this page as an open lab notebook to share progress updates and preliminary results with group members (and the world!)


# 3/2/15 Update from Katie
I've been exploring the plot and climate data that we now have. There are 3 different plot sizes that we have a large enough sample size for to run models. These are 7,854 m2, 1,000 m2, and 400.68 m2. So far I have been working with the largest plot size, for which we have an n of 1978. In terms of species, I am working with the 10 most common trees. We can add additional species and model complexity once everything seems to be working properly.

Using climate normals from 1971-2000, I initially tried to fit a distribution model using two predictors: mean annual temperature and mean annual precipitation. I could not get this model to converge, and suspect that part of the problem may be related to parameter trade-offs between temperature and precipitation, which are highly correlated.

I next took a different approach, and transformed all seasonal and annual climate variables (68 total) into principle components. The first two axes together explained 97% of the variance in climate space, so I proceeded to re-fit the model using these as predictors. With an absurdly-long burn-in of 
150,000 iterations, saving 4,000 iterations per chain, this model is close to convergence- but not quite. Parameter estimates for the principle components seem to be fine, but estimates of the residual correlation are iffy (Gelman-Rubin diagnostic values ~1.1, with upper CI ~1.2. Solidly under 1.1 would make me more comfortable).

Still, the results are promising! Here's a plot of residual correlations vs. correlation due to the environment for all species pairs:
![rplot](https://cloud.githubusercontent.com/assets/8228937/6451791/2d468e90-c0ee-11e4-8bd8-cd6e38b54b56.png)

As a specific example, here's a plot of lodgepole pine's residual correlation with the other 9 species. Those of you more familiar with Sierra Nevada forests will have to tell me if this makes sense ecologically.
![lodgepole](https://cloud.githubusercontent.com/assets/8228937/6451868/bf66964e-c0ee-11e4-86a9-2920bc5ee05c.png)