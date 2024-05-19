# Recommendation by the Subject Editor: 

Two reviewers and myself have now assessed the manuscript, we all agree that the manuscript is interesting. However, we all have major concerns about the methods used, including the data sampling and statistical approach. Both reviewers agreed the field sampling needs to be better described as does the limitation of the data. Similarly, both reviewers and myself found the results and statistical approach confusing. Reviewer 2 went further holding major concerns about the validity of using R2. These issues are nontrivial and if they can be addressed will most likely require a reanalysis of the data. For these reasons I recommend at this stage that the manuscript be rejected but with a possibility of re-submission to give the authors the time and possibility to address the issues presented in what is an interesting study.

**RE: Thank you for the feedback. We have addressed the reviewers' comments, which indeed improved the quality of the manuscript. We present the point-by-point answers below.**

# Reviewer 1:
The primary objective of this manuscript is to investigate the impact of geographical distance on the structure of a metacommunity. The authors leverage data from a prior study on pollination networks across five islands in the Canary archipelago. Employing a multilayer network framework, each island is treated as a distinct layer, allowing for an assessment of network structure. Specifically, the study examines multilayer-modularity to gauge similarity in module composition and its variation with inter-island distance. To unravel the mechanisms shaping network structure, the authors devise three null models, focusing on (1) species turnover, (2) interaction rewiring, and (3) local factors to elucidate the influence of distance on network configuration.

The methodology employed (a multilayer network approach) to test the hypothesis of distance decay -defined as a reduction in similarity in species composition and interactions with increasing distance between locations- in community structure can be regarded as innovative, although it may seem rather obvious. **That is, given that distance decay in species and interactions between islands in this system had already been evidenced (Trøjelsgaard et al., 2015) it seems ‘logical’ that the farther apart two islands are the less modules they will share**. Besides this, the developed null models are suitable for testing the hypotheses underlying the observed patterns. 
However, my primary concern lies in the suitability of the island system chosen to test these hypotheses. I am skeptical about the inclusion of such diverse islands in the same multilayer network. 

Sites with significant differences among them can obscure important patterns. Therefore, combining data on pollinator visits from various sites, such as those in Tenerife island, may yield different results compared to analyses without data pooling. This aspect warrants analysis and discussion in the paper.

**RE: Thank you for your comments. We agree that distance decay in species and interactions can lead to structural dissimilarity across communities due to a reduced sharing of modules. However, this hypothesis has not been tested previously, and distance decay in species and interactions between islands in this system has not been demonstrated before. Trøjelsgaard et al. (2015) found distance decay of species and interactions across communities in the Canary Islands by including sites within islands and sites on the mainland. Sites within islands have been subjected to similar coevolution, speciation processes, and environmental conditions as sites on other islands (Trøjelsgaard et al., 2013), which strongly influenced the pattern of distance decay they observed. While their method was correct for their goals, they did not specifically address distance decay between islands. We apologize for any misunderstanding and have revised the introduction to clarify this point (#Lines^16).


Our work pursues to assess distance decay in structure between islands and disentangle the mechanisms behind it. For that reason, we pooled the data across sites to create a network at the island level. We understand the concern regarding the inclusion of diverse islands in the same multilayer network, and we agree that significant differences among sites can obscure important patterns. However, we believe that pooling the data provides a comprehensive view of the overall network dynamics, which might be missed when analyzing sites individually. In addition, to check if sites with significant differences among them can obscure important patterns, we tested for distance decay in structure without pooling the data (site level). We also found distance decay in the structure between sites (slope = -0.0010, p = 0.0010; Figure 1) and it was slightly stronger than distance decay between islands (slope = -0.0010) than islands (slope = -0.00088)(Figure 1). This is expected because, as we explained above, sites within the same island are closer and have similar species composition than sites of different islands.

We incorporated a sentence explaining the reasoning behind pooling the data in the manuscript


1) Thank you and Support his logic.
2) Differenences between the original and our paper: Trojelsgaard et al., 2015 found distance decay across communities in the Canary Island  (but not islands, as we said!). Includes sites in within an island and also a mainland.
3) State our goal and why we chose our system (testing insular effects and not connectivity within islands).
4) Pooling sites within islands allow: 1) to reduce the 



 _Trojelsgaard et al., 2015 found distance decay across communities in the Canary Island but not necessarily between islands. Explain they consider sites within Islands (and also choose a mainland site):_

_1) Sites within islands are more similar (suffered similar processes) --> increase the pattern of distance decay_

_2) Mixed effects: by considering sites within islands, they have mixed effects between distance and connectivity (e.g., fragmentation between sites within islands)._

![Modules_DD_sites](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/assets/87443797/504552ee-19e1-40b1-80bd-e999cf5df04e)


EXPLICAR PORQUE UNIMOS SITIOS. Y DECIR QUE PARA CHEQUEARLO TAMBIEN HICIMOS EL MISMO ANALISIS A NIVEL SITIO. ACA VA DECIR QUE CORRIMOS EL MISMO MODELO PARA SITIO, Y EL PATRON ES MAS FUERTE (SLOPE = -0.0010 Y P value= 0.0010)
 
INCORPORAR TOOD ESOT EN LA ULTIMA PARTE DE STUDY SITE.


Additionally, the sampling effort for the pollination networks used in the study was very low, with only 2 days of sampling at each site. This likely led to significant underestimation of the interlinks between layers (islands), as many species, especially pollinators, may have gone unnoticed during sampling. In essence, I question to what extent a poorly resolved network could influence modular dissimilarity and interlayer link weights. A discussion on this topic would have been highly beneficial.


**RE: The reviewer makes an important point regarding the sampling effort. In the original paper, the authors constructed accumulation curves of pollinator species and estimated the sampling completeness using Chao2 estimator to assess the effort at each site (Trøjelsgaard et al., 2013). Although the curves did not reach a plateau, they exhibited similar shapes and levels across sites, indicating that the pollination networks were equally sampled (Fig. 2). Equal sampling effort is essential for cross-community comparison studies, which is a key objective of our research (Olesen et al., 2011). This observation aligns with findings from Chacoff et al. (2012), who reported detecting less than 80% of pollinator species even after four years of intensive sampling. Furthermore, Trøjelsgaard et al. (2013) demonstrated that sampling incompleteness did not vary with island characteristics.**

![image](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/assets/87443797/dfc55671-e703-4700-90e7-b69b555b406b)
##### Figure 2 (extracted from Trøjelsgaard et al., 2013). Accumulation curves visualizing the expected number of species with increasing sampling for the different replicates sampled across the Canary Islands. Observation quarters represent 15-minute observation periods devoted to a specific plant species. In this manuscript, we have excluded the sites from the mainland (Western Sahara Plot 1 and Western Sahara Plot 2) to align with our research objectives.

**Despite the sampling effort was not enough to reach the plateau at each site, the presence of distance decay in structure suggests a robust pattern signal. Additional sampling is expected to accentuate the magnitude of this decay by detecting more interactions among rare species within islands (Dorado et al., 2011; Chacoff et al., 2012), which might lead to a reduction in the similarity of partners across islands (i.e., weight of interlayer links) and, hence, to an increase in local-restricted modules in islands. This is further supported by the geological differences of the Canary Islands, whose different ages and sizes may have led to distinct coevolution and speciation processes (Trøjelsgaard et al., 2013). These processes contribute to a high level of endemism and variations in species composition (Trøjelsgaard et al., 2013; Dormann et al., 2017; Ponisio et al., 2019), which are likely influencing our observed ecological patterns. We have included information about the sampling effort in the methods section (#Line^12) and incorporated a discussion on this topic in the manuscript as the reviewer suggested (#Line^13).**

Regarding the formula used to calculate interlayer link weights, the classic formula is applied. However, shouldn’t you consider that islands further apart from each other share fewer species and interactions, leading to lower similarity values?

**RE: The way we calculated the interlayer links is appropriate to our question. If there is no distance decay, the interlayer links will be high, and we will get a big module across all islands. The modules similarity values are affected by the turnover of species and interactions, but here we also checked the mechanisms - species turnover and rewiring.** 

You found that the effect of species turnover on structure similarity depended on the trophic group, i.e. that pollinators were the driving force behind the distance decay. But, to what extent this is just due to the higher number of spp of pollinators compare to plants?

**RE: We reanalyze the data to include suggestions from reviewer 2 and the new results show that both, plants and pollinators, drive the pattern of distant decay. However, the magnitude of species turnover's effect on structure similarity still varies according to the trophic group, being pollinators the main driving force behind the pattern. This is supported by the greater number and weight of interlayer links for pollinator species compared to plants, indicating that pollinators are more widely shared across islands and share, on average, twice as many partners as plants.**

**We recognize that this pattern may result from the selection of sites based on plant criteria, the plant-focused data collection protocol, and primarily from the difference in diversity between pollinator and plant trophic groups (Trøjelsgaard et al., 2013 and 2015). For example, the selection of sites based on floral composition may partially account for the higher pollinator-driven turnover. However, since the same selection procedure was used for all sites, the relative difference in turnover should remain unbiased.**

**Additionally, the higher number of pollinator species compared to plant species is a significant factor. Previous studies have recorded a high pollinator/plant ratio in pollination networks for both continental and island systems. Specifically, the number of pollinator species can be, on average, 3.8 times higher than that of plant species on oceanic islands (Traveset et al., 2015), strongly suggesting this is the mechanism behind the observed pattern. Furthermore, we have considered only insect pollinators in the present work; however, pollination by birds and lizards has also been recorded in the Canary Islands (Rodriguez-Rodriguez et al., 2013; Ollerton et al., 2018). Including these trophic groups in the analysis is expected to magnify the pattern we found. We have incorporated this consideration into the revised manuscript to reflect its potential impact on our findings. (#Lines^14)**


Figure 2 is confusing, and it references another figure without providing a corresponding number in the legend.

**RE: We apologize for not providing the corresponding number in the caption. We have now included the reference and rewritten the caption to improve the clarity of the figure. However, a more detailed explanation of why you find the figure confusing would be desirable to properly address your suggestion.**

Considering that this manuscript extends beyond methodological aspects, the discussion should also address island biogeography issues. Currently, the discussion is lacking in depth and somewhat repetitive. I believe addressing these points will enhance the quality of the paper.

**RE: We have revised several parts of the manuscript, including the discussion, to incorporate the points addressed by both reviewers. The revised discussion now includes a more detailed explanation of the observed patterns, sampling effort, and the application of our findings to continental systems (#Line^15). Additionally, we have expanded the discussion to address island biogeography issues in greater depth. Each change we made is indicated in the point-by-point responses to the reviewers' comments.**


# Reviewer 2:

Through an innovative approach, the authors present very interesting results that will certainly be an important contribution to the field. They showed that the turnover in pollinators and plants due to the distance among oceanic islands has profound impacts on plant-pollinator network structure. However, the article has important issues that need to be addressed before it is fit to be published. Generally, the method descriptions need to be improved, especially the field sampling description and the statistical analysis, and some of the methods used need to be changed. In that regard, the authors present excessive hypothesis tests with a myriad of p-values kinds, sometimes with opposing meanings, making the interpretation of the results very convoluted. In some instances, they practically ignore some of the p-values to draw conclusions based on differences that were not tested. **The main problems are the test of the relationships of the shuffled data with the distance, and the use of the difference in R² as the benchmark to test the difference between the observed data and the null models**. I argue that testing the effect of the distance in the shuffled data does not help to answer their questions, and by doing so and presenting the results it only confuses authors and the reader. **They only need to get the fitted parameters, to use as null models for the relationship between the observed data and the distance**. Furthermore, this comparison should not be done over the differences in R², since this statistic measures the variance of the data, not the effect size. By using R² the authors essentially showed that the different kinds of shuffling produce more or less variation in the data, which has nothing to do with their objectives. **Thus, I suggest using the difference in slope rather than R² to compare the observed relationship between modularity and distance with the null models.** Therefore, my suggestion is major revisions. Attached you will find the reviewed document with specific comments on the text.


**RE: Thank you for your constructive comments. We have enhanced the methods and statistical analysis description and changed some statistical analysis as you suggested, which significantly improved the quality of the work. Below, you will find detailed responses to each of your comments.**


Comments in the file:

Line 119-120: Ok, however, a minimal description of the collection sites, such as the vegetation that was sampled, the size and conformation of sampling sites,  the equipment used for sampling, how many collectors and if there were more than one how the ability difference among them was balanced.

**RE: Following your suggestion, we included detailed information on the sites and sampling methods. We rewrote the paragraph and now it states: _"The data were collected in five major volcanic-origin islands in the Atlantic Ocean (Canary Islands, Fig. 2): El Hierro (27.804N, 17.895W), La Gomera (28.039N, 17.226W), Fuerteventura (28.564N, 13.891W), Gran Canaria (27.904N, 15.433W), and Tenerife (28.353N, 16.912W). Distances between islands ranged from 72 to 455 kilometers. In each island, pollinator-plant interactions were recorded at two sites (50 to 194 meters apart), except in Tenerife, where four sites were examined (Table S1). Sites were selected based on the presence of a large population of the shrub Euphorbia balsamifera. Additionally, these sites shared several perennial plants, such as Launaea arborescens, Fagonia albiflora, Kleinia neriifolia, Periploca laevigata, and Rubia fruticosa (Trøjelsgaard et al., 2013; Trøjelsgaard et al., 2015). The sites covered an area of 5,686 ± 930 m² (average ± sd), designed to include most of the plant species in the region. Each site was sampled twice between January and March in 2010. During each visit, 15-minute censuses were conducted for every flowering perennial species present. Plant individuals were randomly selected for survey, and sampling effort per species varied depending on whether species flowered once (four censuses) or during both visits (eight censuses). In total, 270 observation hours were performed. Sites were equally sampled according to the accumulation curves and Chao2 estimates (see Trøjelsgaard et al.,2013 for more details)."_ (#Line^11). Unfortunately, some specific information you requested, such as the number of people involved in collecting the data, is not available in the original paper.**

Line 124-125: This is not clear. This sentence implies that the four sampling sites in Tenerife were considered as two islands, however, the results show it as one island. Please indicate the coordinates of the sampling sites and the aggregation in the supplementary material.

**RE: We meant that the four sampling sites in Tenerife were aggregated as one island. We rewrote the sentence to improve clarity. Now it states: _"Therefore, we aggregated data from adjacent sites within an island by creating island-level networks that are the union of site-level interactions"_. #Line^9. Additionally, we included the coordinates of the sampling sites in Table S1 in the supplementary material. It is important to mention that sites within the same island have the same coordinates in the original paper (Trøjelsgaard et al., 2013), likely because they were close (max distance = 194 m), and the difference in coordinate decimal degrees is non-substantial, except for Tenerife. The coordinates of the aggregated sites are included in the manuscript.(#Lines ^10)**

Line 198-199:  “This null model changes species labels and interlayer structure but not the intralayer structure”. This is not clear. Will the exchanged species maintain the interactions of the species they are replacing in the network?
Please, clarify that in the text also.

**RE: Yes, the exchanged species maintain the interaction of the species they are replacing in the network. We now added it to the text. It reads: "_This null model alters the species labels and the interlayer structure, but it preserves the intralayer structure. This is because the species that are swapped retain the interactions of the species they replace in the network._" #Line ^2**



---

Line 224-245: This set of hypothesis tests needs to be differentiated from the main one. In the way that it is explained through your paper, it is hard for the reader to follow. Especially because of the interpretation of the results, e.i. If the relationship between the shuffled data and the distance is not significant, and the difference between the observed and the null model is significant the mechanism "X" is true.

This is a convoluted way to test and present the results, and I encourage you to review this and find a way to simplify the reasoning.

I think you do not need to test the relationship between the shuffled data and the distance. You only need the null model parameter for comparison with the observed data.

More importantly, you should test the difference between the slopes, not the R². The R² denotes variation, not effect size. You are showing that the different kinds of shuffling produce more or less variation in the data. Is that what matters to ensure your questions?

Line 249: You are creating a mess for the readers by uneceçarely presenting two kinds of p-values with inverted meanings.

You do not need to present a p-value for the null model. Only the p-value of the comparison between the null model and the empirical result is necessary.

I strongly suggest eliminating all the hypothesis testing of distance over the shuffled data. If there is something crucial to be shown in that regard, you need to do it separately from the comparison between the observed and the null model.

Line 252: Your use of p-values is confusing. You need a way to differentiate the kinds of p-values you have.

Line 261-262: What is the meaning of this comparison... You should only be asking the question: "Is the slope parameter observed significantly different from the null model?" All the additional hypothesis testing just adds confusion.

Line 266-269: So, you made a bunch of hypothesis testing to ignore these results and draw a conclusion based on the slope difference to which you do not present a p-value? This goes to show that the only result that matters for your study is the difference in the slope from the empirical data to the null models. You should test these hypotheses, and not the others.


**RE: Thank you for the constructive comments. We have incorporated your suggestions into our manuscript. We removed all tests assessing distance decay from the shuffle data and opted to use the difference in slopes rather than R² for comparing the observed relationship between modularity and distance with the null model (#lines ^5). These modifications led to changes in the methods and results section. Specifically, the number of p-values reported in the manuscript has been reduced to six: one from testing distance decay in the empirical data (#line ^6) and the others from comparing slopes between the empirical data and each null model (#lines ^7). Additionally, we introduced acronyms for each test before describing its outcome in the results section. We believe these changes have made the manuscript easier to read.**

---

Line 219-220: Is that how the p-values of the null models were calculated? It is not clear in the text.

**RE: The sentence you referenced details how we calculated the mean of slope values across simulated networks. In the revised version of the manuscript, we have removed this parameter along with the models that tested distance decay from shuffled networks.**

Line 250: This is not an adequate way to describe this result in the text. You should explain the pattern without mentioning the colours in the figure, then cite the figure.

**RE: We rewrote the results and now we described the patterns without mentioning the colors in the figure. (#Line ^8)**

Line 260: Which p-value is this? The different kinds of p-values are very confusing. This result is not clear in "Fig. 4B".

**RE: The p-value refers to the MRM (Multiple Regression on Matrices) model we used to test for distance decay in the null model. As previously explained in the letter, we have removed this analysis from the manuscript.**


---

Fig. 3:This is very confusing. What panels? Is the empirical model a type of Null Model? Why do you use the letter "M" to indicate the null models? I suggest you change the legend title to "Models", and use the letter "N" to indicate the null models, or even an acronym to help the reader's memory.

**RE: Thank you for the suggestion. We changed the legend title and letters representing the null models in figure 3 and along the manuscript in #lines [^1]**

Fig. 4: The R² denotes variation, not effect size. You are showing that the different kinds of shuffling produce more or less variation in the data. Is that what matters to ensure your questions?

**RE: We have incorporated the analysis you previously suggested. Figure 4 shows the comparison of slopes between the empirical network and null models in the new version of the manuscript.**

Table 2: Standardized parameters would be more meaningful. You can obtain those by fitting the models with scaled variables in the table. You can leave the raw values to the plots.

Your use of p-values is confusing. You need a way to differentiate the kinds of p-values you have.

I suggest you put the true p-value within four decimal places.

Since you calculated different kinds of p-values, it is unclear which one is this. Please clarify this.

You have to add the legend of all codes and abbreviations in the table's footnote to facilitate the interpretation of your results.

**RE: Following your advice, we recalculated each model with standardized variables. We have included these results in this response letter for you to review.**

**Although the standardized results change the numerical values of the coefficients, they do not change the overall pattern and conclusions of our analysis. In our manuscript, we have chosen to present the results with the original, non-standardized variables. We believe this approach makes it easier for readers to understand the actual impact of distance decay in structure. Below, we have included both the standardized and non-standardized results in this response to illustrate the robustness of our findings across both scales and to show that the main conclusions are consistent irrespective of the approach used.**

![image](https://github.com/Ecological-Complexity-Lab/spatial_modularity_in_the_canary_islands/assets/87443797/9c4766f0-2e0e-4191-a8ad-d9547f4f4b5d)

##### Figure 3. Comparison of slopes between the empirical network and null models with and without scaling the predictor variable. Colored density plots represent the distribution of slopes values resulting from linear regressions on distance matrices, performed on shuffled networks. The slope of the empirical network is depicted with the red vertical dashed line. Each column represents a different type of null model. In (A), plants ($NM_1^P$, green), pollinators ($NM_1^A$, purple) or both species ($NM_1^{AP}$, light blue) were shuffled between islands. In (B) and (C), interactions were shuffled between islands ($NM_2$, yellow) and within each island ($NM_3$, pink), respectively. The top and bottom rows of plots show results with and without scaling the predictor variable, respectively.

**Furthermore, following your suggestion in previous comments to focus on the comparison between each null model and the empirical results, we have removed some analysis, which led to the removal of Table 2 from the manuscript. This change emphasizes the essential comparisons, making the manuscript easier for readers. In addition, we put the p-value within four decimal places along the manuscript as you suggested (Line^3).**





# References

Chacoff, N.P., Vázquez, D.P., Lomáscolo, S.B., Stevani, E.L., Dorado, J., & Padrón, B. (2012). Evaluating sampling completeness in a desert plant–pollinator network. Journal of Animal Ecology, 81, 190-200.

Dorado, J., Vázquez, D.P., Stevani, E.L., & Chacoff, N.P. (2011). Rareness and specialization in plant–pollinator networks. Ecology, 92, 19-25.

Dormann, C.F., Fründ, J. & Martin Schaefer, H. (2017). Identifying causes of patterns in ecological networks: Opportunities and limitations. Annual Review of Ecology, Evolution, and Systematics, 48, 559-584. 

Olesen, J.M., Bascompte, J., Dupont, Y.L., Elberling, H., Ras- mussen, C. & Jordano, P. (2011) Missing and forbidden links in mutualistic networks. Proceedings of the Royal Soci- ety B: Biological Sciences, 278, 725–732.

Ollerton, J., Cranmer, L., Stelzer, R., Sullivan, S., & Chittka, L. (2008). Bird pollination of Canary Island endemic plants. Nature Precedings, 1-1.

Ponisio, L.C., Valdovinos, F.S., Allhoff, K.T., Gaiarsa, M.P., Barner, A., Guimarães, P.R., Hembry, D.H., Morrison, B. & Gillespie, R. (2019). A network perspective for community assembly.  Frontiers in Ecology and Evolution, 7, 103.

Rodriguez-Rodriguez, M. C., Jordano, P., & Valido, A. (2013). Quantity and quality components of effectiveness in insular pollinator assemblages. Oecologia, 173, 179-190.

Traveset, A., Tur, C., Trøjelsgaard, K., Heleno, R., Castro‐Urgal, R., & Olesen, J.M. (2016). Global patterns of mainland and insular pollination networks. Global Ecology and Biogeography, 25, 880-890.

Trøjelsgaard, K., Báez, M., Espadaler, X., Nogales, M., Oromí, P., Roche, F.L. & Olesen, J.M. (2013). Island biogeography of mutualistic interaction networks. J. Biogeogr. 40, 2020–2031.

Trøjelsgaard, K., Jordano, P., Carstensen, D. W., & Olesen, J. M. (2015). Geographical variation in mutualistic networks: similarity, turnover and partner fidelity. Proceedings of the Royal Society B: Biological Sciences, 282, 20142925.