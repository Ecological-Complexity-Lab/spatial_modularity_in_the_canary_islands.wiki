# Background for project:
Our goal is to test for distance decay in structure between communities using spatial modularity and disentangle the factors that generate this pattern. In multilayer networks, a module can span several local communities \cite{Pilosof2017-fn,Timoteo2018-so}. Therefore, distance decay in structure is a pattern in which the farther apart two local communities are, the less they share modules. We use data from local plant-pollinator networks in the Canary Islands, which we represent as a spatial multilayer network. This data set is particularly suitable because a previous study showed distance decay in species and interactions in this system \cite{Trojelsgaard2015-pr}. Distance decay in species composition should strongly affect spatial modularity because if two locations are remote and do not share species, they are unlikely to share modules. We hypothesized that species turnover ($H_1$) and/or interaction rewiring ($H_2$) across locations drive distance decay in structure at the regional scale because both are processes that contribute to shape structure \cite{Poisot2012-yd,CaraDonna2017-wi}. We further hypothesized that factors occurring within each location (i.e., local factors) could affect structure distance decay ($H_3$) because they influence processes that favor modular structure, such as resource partitioning and coevolution \cite{Dormann2017-lh,Ponisio2019-cg}. Finally, we tested whether species' partner similarity across space triggers distance decay in modular structure ($H_4$) because it could increase the chances of sharing modular structures between locations. To test these alternative and not mutually exclusive hypotheses, we developed a set of four null models, which alter different components of the spatial multilayer network. These models allowed us to disentangle local vs regional drivers in spatial modularity.

# Folder breakdown:
* R- All used code.
* csvs- Every notable output saved as a csv.
* graphs- Every graph created as a part of this project.
* HPC- Every csv and piece of code needed for running code portions on the HPC.
* not_used- Every analysis we ended up discarding (code and graphs).

# R (utility):
## functions
fixed distance decay in modules
### Functions used for multiple analysis
This portion of code is meant to run prior to most analysis as it contains function used in more than one analysis. 
* The functions are organized by their main goal (comparing regressions lines or analysis having to do with modularity for example).
* Before every function there is an explanation of the intention of the function or what it calculates.  

# R (pipeline):
## 1_organization_dryad_network 
### Organization code
This portion of code organizes data sets produced by the original research for us to use.
* Gets an interactions csv organized by Noa Fridman based on the interactions recorded and documented in the original research. Also gets a csv of the distanced between the different sites (layers). 
* Interlayer edges are created based on spatial locations each species is found in. Every two layers a species is found in will be connected by an interlayer edge connecting the state nodes to one another with a value that reflects the distance between the layers. 

***

## 2_dryad_multilayer
fixed distance decay in modules
### Multilayer building code
This portion of code normalizes the interlayer edges and intralayer edges on the same scale and creates a multilayer network on which is conducts modularity analysis.
* Gets the interlayer and intralayer data organized prior and normalizes the weights of the intralayer edges so both interlayer edges and intralayer edges are found between 0 and 1. 
* Contains basic analysis for richness in layers and islands alongside interlayer distribution and intralayer distribution.
* Interlayers, intralayers, nodes and layers are combined into a multilayer network with 14 layers and 288 species (nodes 1-39 are plants and 40-288 are pollinators). 
* Modularity analysis is conducted on the multilayer network (divided into 43 modules).
* Contains basic analysis regarding modules such as number of shared modules between islands, distribution of module sizes, how far modules span in the spatial network.
* Maps showcasing the biggest (10%) and smallest (15%) modules in the network.

***

## 3_shuf_pols_plants_both
fixed distance decay in modules- uses functions
### Empirical vs shuffle comparing code
This portion of code comes to compare patterns observed in the empirical network to null model versions where the species are switched between layers to assess whether the patterns might appear in random.
* Shuffles the empirical network between layers to create 3 versions of the null model where shuffling is conducted between layers:
1. pols- a version where only pollinators are shuffled among themselves.
2. plants- a version where only plants are shuffled among themselves.
3. both- a version where both plants are shuffled among themselves and pollinators are shuffled among themselves. 
* The hypothesis for this null model is that shuffling species between layers would break the pattern of distance decay as species will be dispersed in random in space. If distance decay in species is related to distance decay in modules we would expect to see a break in both patterns. 
* Each null model has 1000 iterations, each organized as an edge list and then turned into a multilayer network for further modularity analysis. 
* The pattern of distance decay found in the empirical network is checked against all 3 version of the null models to asses whether the pattern in random.
* Includes distance decay in modules for layers as well (not used).
* Includes NMI, partner comparison and number of modules (all not used).
* includes several statistical tests (for all 3 version):
1. correlation analysis (not used)
2. linear regression analysis
* The R squared was compared between the empirical network and each of the 3 null model versions and the results suggest that pollinators have a stronger effect on the distance decay of modules than plants.

***

## 4_classic_shuffle_within_layers
### Empirical vs shuffle within layers comparing code
This portion of code comes to compare the empirical network to a null version network where interactions are shuffled within their layers in order to prove that the interlayer shuffling that breaks the distance decay in species is the reason for the break in distance decay in modules.
* Each layer is shuffled within itself using r00_samp which preserves the total sum of interactions. 1000 iterations are created this way.
* Edge lists are built based on the newly created networks and intralayers are re-calculated.
* Multilayer networks are built based on the edge lists. 
* distance decay in the empirical network is compared to the distance decay shown in the 1000 iterations.
* Statistical analysis is conducted to compare the R squared distribution of the null model versions and the empirical.

***

## 5_uniform_vs_empirical
### Empirical vs uniform comparing code
This portion of code comes to show the effect of distance on modularity in a different way when all interlayer edges have a uniform value (as if all layers are the same distance from one another). 
* Interlayer edges are set to a uniform value (the median) and a multilayer network is created. 
* Distance decay in modules is then compared between the empirical network and the null model one with no significant distance (perhaps because the interlayer edge distribution is narrow and not very different from the median).

***

## 6_shuf_interactions_between_layers
### Shuffling interactions between the different layers
beta diversity is based both on turnover of species and turnover of interactions. the previous null models presented where species were shuffled among the different layers comes to test the first half of the factors affecting beta diversity, while this analysis comes to test the second half- the interactions half.
* We established the number of layers each species is found in and their identities.
* For each pair of plant-pollinator species interacting with one another we compared those identities to see the number of co-occurrences they had and the number of times they interacted out of those co-occurrences (co-occurrences will always be equal or greater than interactions for a pair).
* We shuffled the interactions among all co-occurrences so, for example, if a pair co-occurred in layers 1,3,4,6 and interacted only in layers 1,4, after the shuffling perhaps they interact now in layers 3,4 instead.
* A multilayer network is built based on the new interactions and tested against the empirical network.
* distance decay in the empirical network is compared to the distance decay shown in the 1000 iterations.
* Statistical analysis is conducted to compare the R squared distribution of the null model versions and the empirical.
* The null model version where interactions are shuffled is compared to the null model version where pollinators are shuffled to assess 
the contribution of both beta diversity components- turnover in species and turnover in interactions.


***

## 7_hierarchical_analysis
### Hierarchical network for the empirical network
This portion of the code comes to create a hierarchical version for the network by allowing the algorithm to find modules within modules. 
* A hierarchical multilayer network is created based on the empirical data.
* The data is organized in several ways (graphs and dendrogram) to showcase the spatial distribution of the different hierarchical levels, as well as to show the hierarchy itself.
* The modules and sub-modules are then shown on a map to show their distribution.

***

## 8_hierarchical_shuf_analysis
### Hierarchical empirical vs shuffle comparing code
This portion of code comes to compare the empirical network when hierarchy analysis is allowed to the 3 null model versions of the network where species are shuffled between layers. 
* Hierarchical networks are created based on the 3 shuffled edge lists. 
* The number of modules each version was divided into is then compared to the empirical network.
* The version where both plants and pollinators are shuffled is then compared with the spatial distribution of the modules in the empirical network.
* Distance decay of the sub-modules in the empirical network is compared to the distance decay of the sub-modules in the null model network where both plants and pollinators were shuffled.
* * includes several statistical tests:
1. correlation analysis (not used)
2. linear regression analysis
* The R squared was compared between the empirical network and each of the null model version and were found to be significantly different.

***

## 9_hierachical_uniform_vs_empirical
### Hierarchical empirical vs uniform comparing code
This portion of code comes to compare the modular structure of the empirical network to that found in the null model version where all the interlayer edges are uniform.
* Interlayer edges are set to a uniform value (the median) and a hierarchical multilayer network is created. 
* Distance decay in sub-modules is then compared between the empirical network and the null model (not used because the numbers are too different).
* The modular structure (number of modules compared to sub modules) is compared between the null model and empirical networks.

***
## layers_as_islands
fixed distance decay in modules
### the entire pipeline where the sites are aggregated into islands
Every two adjacent sites were aggregated to reflect the number of interactions every pair of species had in the island. for example, if species 1 and 40 interacted 3 times in site 1 and 5 more times in site 2 that is adjacent to site 1, they interacted a total of 8 times in the entire island. after aggregating the interactions new intralayer weights were created to reflect the new total number of interactions every species had in the island and the new number of interactions it had with each partner. interlayer weights were also changed- interlayer edges between adjacent sites were deleted as they become an island. in addition, interlayer edges between islands were created based on the average between all 4 sites present in those 2 islands:
* the distance between site 1 in island A and site 1 in island B.
* the distance between site 2 in island A and site 1 in island B.
* the distance between site 1 in island A and site 2 in island B.
* the distance between site 2 in island A and site 2 in island B.
the actual distances between sites 1 and 2 in each island are negligable compared to the distances between islands (~50 meters compared to ~250 km) so using an average of all 4 distances should not affect the results too much. 
The interlayer edge distribution changed due to these changes as the new shortest distance in the network is now much bigger and thus much closer to the distances between the other islands. 
![interlayers_island_site](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/blob/main/graphs/layers_as_islands_and_not_sites/interlayer%20edges%20distribution%20as%20sites%20and%20islands.png)

Distance decay in species between the islands was not very different from the distance decay between the sites and still showed a similar slope.

![distance_decay_in_species](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/blob/main/graphs/layers_as_islands_and_not_sites/distance_decay_in_species_islands_as_layers.png)

There were a total of 88 modules in the new version. distance decay in modules showed a similar slope to the data where sites are layers.

![distance_decay_in_modules](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/blob/main/graphs/layers_as_islands_and_not_sites/distance%20decay%20in%20modules%20islands%20as%20layers.png)

### shut_pols_plants_both
found inside the same code file as the rest of the analysis. The same 3 versions of the network were created (shuffling plants, pollinators and both) using islands instead of sites here as well. Shuffling the species still showed the same trend in distance decay of species- plants contribute less to the breakage of distance decay in species, pollinators contribute more and only when both plants and pollinators are shuffled distance decay breaks completely. 

![distance_decay_nulls](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/blob/main/graphs/layers_as_islands_and_not_sites/distance%20decay%20in%20species%20null%20vs%20empirical%20islands%20as%20layers.png)

***

## only_islands_analysis- do not use.
analysis was done incorrectly. if you want to create a new one use the base in layers_as_islands and delete the mainland.
### modularity analysis when only the islands are taken into consideration
This portion of code deletes the mainland and only observes the islands while using hierarchical analysis for the modules. 
* The mainland is deleted and only islands remain.
* The islands were divided into 41 modules, two of which had sub-modules. 
* The modules in the islands show a weak pattern of distance decay.

Shuffling was not done for this analysis to test whether it is random (yet).

*** 

## taxonomic_data
### taxonomic data on the species of the network for modularity analysis
Does not have to be run unless research would want to include taxonomic analysis as a way to explain modularity. This part was not complete as we shifted from it a little while after checking this direction. 
* Uses the ncbi database to find the family and order of each species in the network.
* Graphs were produced where the plants and pollinators are organized by order in their respective modules. 
* Several phylogenetic papers were used to view relatedness between orders:
1. [Trautwein et al 2012](https://pubmed.ncbi.nlm.nih.gov/22149269/)- Hexapoda.
2. [Lozano-Fernandez et al 2019](https://academic.oup.com/gbe/article/11/8/2055/5528088)- Distinction between Hexapoda and Chelicerata.
3. [Zeng et al 2017](https://pubmed.ncbi.nlm.nih.gov/28294342/)- Monocots and Eudicots.

# Not used
Different ideas we ended up discarding:

* Deleting nodes found in all 14 layers- There is one species in the network (Euphorbia balsamifera) found as 2 nodes (male and female) that was found in all 14 layers. This species was the basis for choosing which sites to incorporate in the original research. However, deleting this species and all species who were interacting with it exclusively did not prove fruitful (did not change the network in a significant way) and therefore this analysis was discarded. Was done for "regular" network and hierarchical modularity version.

* Older shuffled and fixed network before revisiting the shuffling and uniform methods- Older shuffling was done wrong as interlayer edge weights were shuffled in the data frame (vs the current way of shuffling which is shuffling species in the layer matrices), thus checking a completely different hypothesis. Older uniform version was not done once on using the median but was dome several times using values raging from 0 to 1 (in 0.05 intervals). This Uniform version might still be useful, but maybe on the hierarchical modularity version, as it did not change much in the "regular" version (except for the edges where interlayer edges were either 0 or 1).

* Module sharing- Changes in module composition between layers while trying to exclude changes caused due to species turnover. This analysis was a little clunky and did not show useful results, maybe due to the number or severity of the rules chosen for this analysis.

The analysis had several rules to try and exclude disturbances (too small or local modules or species turnover):
1. Only modules found in 5 or more layers (out of 14)- This rule excludes very local modules.
2. Each module must have at least 4 species in the 1st layer- This rule excludes modules that are too small.
3. At least 4 species found in the focal module and 1st layer must be found in the 2nd layer- This rule excludes changes caused due to species turnover as we have a minimum number of species found in both layers and the difference we're seeking to find would emerge if the species are found in both layers but not necessarily in the same module.

For example: 

![](https://github.com/Ecological-Complexity-Lab/sierras_spatial_multilayer/blob/main/dryad_network/module%20sharing.jpg)

The two layers have 4 species in common (green, orange, blue, yellow) and the focal module is the blue module. 3/4 of the species found in the focal module in layer 1 are also found in the focal module in layer 2 while 1 species (yellow) moved to a different module in layer 2. The module sharing value foe the blue module in these two layers would be 3/4.



