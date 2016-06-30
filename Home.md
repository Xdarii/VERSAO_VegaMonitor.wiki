![Logo](https://github.com/Xdarii/QGIS_Traitement_and_Pheno/blob/master/icon.png "Prétraitement et Param Pheno QGIS")

# Plugin Qgis VERSAO_P2I: 
Ce plugin a été dévélloppé dans le cadre du projet VERSAO (Vers une Estimation spatialisées des Rendements par télédétection pour la Sécurité alimentaire en Afrique de l’Ouest).
Il permet de prétraiter les données, d'extraire les métriques phénologiques et de calculer differents indicateurs décrivant l'évolution de la végétation et des condidtions climatiques.
##Prétraitement
1. **Découper**
Les données  téléchargées étant dans la majeur partie des cas trop grandes pour notre zone d'étude nous avons pris soin de fournir à l'utilisateur la possibilité de découper sa zone en fonction d'un fichier shape (.shp) qui délimite sa zone d'études.

2.  **Interpolation**
Permet de Récaler des données à un pas de temps régulier. En choisissant la fonction défaut, les images seront ramenée à un intervalle de temps correspondant à la fréquence jour spécifiée (16 par exemple). En choisissant autres l'intervalle de temps sera égale à la valeur qui sera choisie avec cette option. 

3. **Lissage**
Lissage comme son nom l'indique, cette option permet de lisser les données par le filtre qui sera choisi dans la partie lissage image en sortie. Deux types de filtres ont été implémenté le filtre de Whittaker et Savitzky Golay. 


##Métrique Phénologique 
L’extraction des métrique phénologique fournit entre autre la détermination du start of season (SOS), end of season (EOS), le lenght of season (LOS), les cumuls du NDVI avant et après la date de floraison et les anomalies associées pour chaque pixel de l’image pour toute l’année.
4 methodes d'estimation de métrique phénologique ont été implementé, pour chaque méthode le seuil par défaut correspond généralement aux seuils utilisés dans l'article d'origine de la méthode.
* white: SOS =0.5 et EOS=0.5  
* TRS: SOS=0.3 et EOS=0.6
* Vito: SOS =0.3 et EOS=0.6
* seuil variable *(13)*

##Calcul d'indicateurs:

Quatre indicateurs ont été calculés qui sont:

1. **CWSI (Crop, Water, Stress, Index) :**
Permet de calculer la variation spatiale de la temperature. 
2. **TCI (Temperature Condition Index):**
calcul le TCI ou (Temperature Condition Index). Le TCI nous permet d'avoir des informations sur l'évolution temporelle de la temperature.
3. **VHI (Vegetation Health Index):**
Cet indicateur combine végétation (NDVI) et température pour fournir des informations sur l'état de santé de la végétation.

4. **TVDI (Temperature-Vegetation, Dryness, Index):**
Comme pour le VHI, il combine informations de végétation (NDVI) et température pour fournir des informations rélatives l'humidité du sol.

[Lien de la documentation du code source](https://xdarii.github.io/VERSAO_P2I/index.html)


#Références

1. Araya, S. et al., 2016. Phenologic metrics derived from MODIS NDVI as indicators for Plant Available Water-holding Capacity. Ecological Indicators, 60, pp.1263–1272.
2. Baron C., Sultan B., Balme M., Sarr B., Traoré S.B., Lebel T., Janicot S., D.M., 2005. From GCM grid cell to agricultural plot : Scale issues affecting modelling of climate impact.
3. Bhuiyan, C., 2004. Various Drought Indices For Monitoring Drought Condition In Aravalli Terrain Of India.
4. Bhuiyan, C., Singh, R.P. & Kogan, F.N., Monitoring drought dynamics in the Aravalli region (India) using different indices based on ground and remote sensing data.
5. Bolton, D.K. & Friedl, M.A., 2013. Forecasting crop yield using remotely sensed vegetation indices and crop phenology metrics. Agricultural and Forest Meteorology, 173, pp.74–84.
6. Brown, M.E. & de Beurs, K.M., 2008. Evaluation of multi-sensor semi-arid crop season parameters based on NDVI and rainfall. Remote Sensing of Environment, 112(5), pp.2261–2271.
7. Chen, J. et al., 2004. A simple method for reconstructing a high-quality NDVI time-series data set based on the Savitzky–Golay filter. Remote Sensing of Environment, 91(3), pp.332–344.
8. Huete, A. et al., 2002. Overview of the radiometric and biophysical performance of the MODIS vegetation indices.
9. Kogan, F., 2002. World droughts in the new millennium from AVHRR-based vegetation health indices. Eos, Transactions American Geophysical Union, 83(48), p.557. Available at: http://doi.wiley.com/10.1029/2002EO000382 [Accessed May 25, 2016].
10. Leroux, L., 2015. Suivi et caractérisation des dynamiques de la production agricole en Afrique de l’ouest par télédétection à moyenne résolution spatiale.
11. Li, Z. et al., 2008. Spatiotemporal variability of land surface moisture based on vegetation and temperature characteristics in Northern Shaanxi Loess Plateau, China. Journal of Arid Environments, 72(6), pp.974–985.
12. Meng, L. et al., 2008. the Calculation of Tvdi Based on the Composite Time of Pixel and. , 38, 
13. Tang H, Li Z, Zhu Z, Chen B, Zhang B, Xin X. Variability and climate change trend in vegetation phenology of recent decades in the Greater Khingan Mountain area, Northeastern China. Remote Sens [Internet]. Multidisciplinary Digital Publishing Institute; 2015 Sep 16 ;7(9):11914–32. 