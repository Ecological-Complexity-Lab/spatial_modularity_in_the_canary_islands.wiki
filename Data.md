## Raw data 
We used data from Trøjelsgaard et al (2015) (https://doi.org/10.1098/rspb.2014.2925). The data were collected in five major volcanic-origin islands in the Canary Islands: El Hierro (27.804N, 17.895W), La Gomera (28.039N, 17.226W), Fuerteventura (28.564N, 13.891W), Gran Canaria (27.904N, 15.433W), and Tenerife (28.353N, 16.912W). The relevant raw files are in the original repository in csv format (https://datadryad.org/stash/dataset/doi:10.5061/dryad.76173): 


* Some raw files contain information on plant-pollinator interactions in each site. For example, "Site3_Fuerteventura1.csv". The format of the file is:


|                          | Euphorbia balsamifera (m) | Helianthemum canariensis | Launaea arborescens |
|------------------------- |---------------------------|--------------------------|---------------------|
| Anaspis proteus          | 0                         | 0                        | 2                   |
| Anthophora alluaudi      | 0                         | 0                        | 1                   |
| Aphthona wachnitzae      | 10                        | 0                        | 1                   |
| Araneae sp. 1            | 0                         | 0                        | 0                   |
| Attagenus abbreviatus    | 0                         | 0                        | 1                   |
| Attalus olivensis        | 5                         | 0                        | 3                   |
| Aulacoderus canariensis  | 10                        | 0                        | 4                   |


These files were merged and converted into an edge list file "interactions.csv", which was used to run the analysis. The format of this file:


| interaction_id | attribute  | value                 |
|----------------|------------|-----------------------|
| 1              | node_from  | Asparagus.pastorianus |
| 1              | layer_from | WesternSahara1        |
| 1              | node_to    | Attagenus_sp._1       |
| 1              | layer_to   | WesternSahara1        |
| 1              | weight     | 2                     |



* "Distance_between_sites_Dryad.csv": contains information on distances between sites.


| From            | To              | DISTANCE (m) |
|-----------------|-----------------|--------------|
| Fuerteventura_1 | WesternSahara_2 | 305483.51    |
| Fuerteventura_1 | WesternSahara_1 | 305029.0863  |
| Fuerteventura_1 | Hierro_2        | 455736.6729  |
| Fuerteventura_1 | Hierro_1        | 455682.8693  |
| Fuerteventura_1 | GranCanaria_2   | 190493.473   |
| Fuerteventura_1 | GranCanaria_1   | 190517.2168  |


## Processed data:

Our study focuses on insularity effects (large distance between islands) rather than on within-island connectivity or the geological age of sites. Therefore, we aggregated data from adjacent sites within an island by creating island-level networks that are the union of site-level interactions.

