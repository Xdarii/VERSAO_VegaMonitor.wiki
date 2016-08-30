![Logo](https://github.com/Xdarii/QGIS_Traitement_and_Pheno/blob/master/icon.png "Prétraitement et Param Pheno QGIS")

# Plugin Qgis VERSAO_VegaMonitor: 
Ce plugin a été développé dans le cadre du projet VERSAO (Vers une Estimation spatialisées des Rendements par télédétection pour la Sécurité alimentaire en Afrique de l’Ouest). Il permet de prétraiter les données de télédétection (séries temporelles NDVI et température de surface), d'extraire les métriques phénologiques et de calculer différents indicateurs décrivant le développement de la végétation et des conditions climatiques.

##  [Lien de la documentation du code source](https://xdarii.github.io/VERSAO_VegaMonitor/index.html)

#I. Installation 

Pour pouvoir profiter pleinement de ce plugin, vous devez disposer de **_scipy_** (scipy.signal.savgol_filter,scipy.stats,scipy.interpolate …).
Par exemple au moment de l'installation ou mise à jour de QGIS, deux solutions sont envisageables pour installer les librairies Python:

1. en ligne de commande en utilisant le Shell OSGeoW
2. en activant les librairies manquantes via l'interface OSGeoWSetUp avec l'option "Advance Install".

**lien utiles:**

http://qgis.org/fr/site/forusers/download.html

https://pypi.python.org/pypi/pip

http://www.portailsig.org/content/python-pour-les-sigistes-comment-installer-un-module-externe-geojson-shapely-ou-gdalogr-par-

https://trac.osgeo.org/osgeo4w/

#II. Contraintes
**Extension des fichiers images :** Actuellement seul le formatGeoTIFF est supporté en entrée(_.tif_ ).
Les données doivent être ordonnées dans le répertoire en entrée, c’est à dire être nommées pour respecter un ordre ascendant :

Ex :  image_2000, image_2001, image_2002, … ou im1, im2,im3, .. 
il faut éviter: photos_2000, images_2001,im3

**ATTENTION:**
toutes les données du répertoire doivent avoir le même nombre de bandes et une même taille (nombre de lignes et colonnes). 

**Structuration des données en entrée  :**
Le plugin supporte différentes formes de structuration des données :

* **Mono bande  (Monoband):**
Indique que votre répertoire contient des images qui sont mono-bande(1 image = 1 date) et que le nombre d’images totale est égale à la durée totale  de la série multipliée par le nombre d’images par an(ex. dans le cas de deux années de données avec 23 images/an, le dossier doit contenir 46 images)..

* **Une image par an( Yearly Image) :**
Le nombre d’images contenu dans le répertoire correspond au nombre d’années de la série avec un nombre de bandes égale aux nombre d’images par an (ex. dans le cas de deux années de données avec 23 images/an, le dossier doit contenir deux images comportant 23 bandes).

* **Pluri-annuelle (Pluri-annual) :**
Indique que votre répertoire contient un seul fichier image avec un nombre de bandes égale à la durée de la série multipliée par le nombre de bandes par an (ex. dans le cas de deux années de données avec 23 images/an, le dossier doit contenir 1 image comportant 46 bandes.

**Attention :**
dans le nom du répertoire ou dans le lien du répertoire il ne doit pas y avoir d’accent.

#III. Interface 

Le plugin dispose de trois interfaces différentes :

**1. Une interface de prétraitement**

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pretraitement.PNG)
 
**2. Une interface qui permet de détecter les métriques phénologiques (Phenology detection)**

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pheno.PNG)

**3.	UUne interface pour extraire des indicateurs relatifs aux conditions de développement et à la santé de la végétation( vegetative drought indices).**

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/indices.PNG)

#IV. Prétraitement (Pre-processing)

 L’interface de prétraitement comporte trois parties qui sont : une partie entrée/Sortie, une partie relative  aux informations liées aux données en Entrée/Sortie et une dernière partie qui correspond au choix des méthodes de prétraitements à appliquer. (découpage, interpolation et lissage).

##1. Entrée/ sortie 
![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pretraitement_3.png)
 
**Input 1 :**
 répertoire principal, il est obligatoire pour tous les types de traitement. 

**Input 2 :** 
Correspond au répertoire dans lequel se trouve le Day Of Year (DOY). Le DOY est généralement fourni pour des données distribuées sous forme de synthèse comme MODIS afin de spécifier quel est le jour retenu pour chaque pixel dans la synthèse finale. Il est obligatoire si l'on souhaite interpoler les données à un pas de temps régulier.

**Output :**
répertoire dans lequel les données doivent être enregistrées.

##2. Informations sur les données en entrée/sortie

Cette partie est subdivisée en 2. La première concerne les données en entrée et la seconde les données en sortie.

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pretraitement_1.png)

**Entrée :** l’utilisateur doit préciser :

* la date de début et de fin de sa série de données (2000-2015 par exemple), 
* la résolution temporelle (ex : 16 jours pour les données MOD13Q1 de MODIS), 
* le nombre d’images par an (ex : 23 pour le MOD13Q1 de MODIS)
* le type d’images, mono bande, une image par an ou pluriannuelle

Après ces choix, une comparaison sera effectuée entre les données disponibles dans les répertoires en entrée et les données saisies :

* Vérification si le type d’images est correcte
* Si la durée de la série correspond.

Ex :pour un répertoire contenant 100 images (_.tif_) mono-bandes  avec 5 images par an. La durée (en année) de la série correspond à 100  divisé par 5.

La résolution temporelle (Temporal resolution) est utilisée lors de la phase d’interpolation.

**Sortie:** Dans la seconde partie, l’utilisateur doit indiquer :

* la durée du traitement ce qui permet de faire le traitement sur des durées plus courtes (2002-2005 pour une série 2000-2015),
* Le préfixe du nom en sortie pour identifier rapidement les données dans le répertoire de sortie après le traitement. 

* Un paramètre de lissage (smoothing method)  qui doit être laissé par défaut « aucun » si on ne veut pas lisser les données en sortie après le traitement qui sera choisi.Dans le cas contraire on peut choisir le filtre de Savitzky Golay ou Whittaker. 

* Une valeur de ré-échantillonnage temporel (Temporal resampling), si vous disposez par exemple de données de température (MOD11A2) disponibles tous les 8 jours et végétation (MOD13Q1) disponibles tous les 16 jours. Cette option vous permettra de ramener les données de température à une résolution temporelle de 16 jours en effectuant la moyenne deux à deux si vous mettez sa valeur à « 2 ».« 1 » est la valeur par défaut et signifie qu'il n'y aura pas de ré-échantillonnage.

* Une valeur pour la réduction de la résolution spatiale (spatial aggregation factor). Elle permet de réduire la résolution spatiale à un facteur correspondant à la valeur spécifiée. Utiliser généralement pour ramener une image A à la même résolution spatiale qu’une image B, par défaut sa valeur est égale « 1 » donc pas de réduction de résolution. 
* Ex : Si on veut ramener la résolution spatiale du MOD13Q1 (250m) à la résolution spatiale du MOD11A2 (1Km) on met sa valeur à 4.

* Le type d’images en sortie. En sortie on a la possibilité d’avoir une image pour chaque année ou une image pluriannuelle.

##3. Type de traitement

Dans la troisième et dernière partie on dispose de trois sous parties.

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pretraitement_2.png)

Une première qui souhaitépermet de gérer les données de température ainsi que les éventuels facteurs d’échelle des données.

Données de température, cette option est mise à oui si on utilise des données de température. 
On précise l’unité en choisissant degré Celsius (°C) ou  degré Kelvin (°K). Si les données sont°K,  elles seront converties en degré Celsius(°C). 

En plus de l’unité des données on peut préciser la température minimale et maximale généralement rencontrée sur la zone d’étude. Ceci a pour avantage de réduire le bruit en remplaçant toute valeur inférieure respectivement supérieure à la valeur minimale (maximale) par la valeur minimale (supérieure) indiquée.

**Facteur d’échelle :** 
 si les données comportent un facteur d’échelle, il serait intéressant de les ramener à leurs  valeurs initiales en remplaçant la valeur par défaut « 1 » (sans facteur d’échelle) par le facteur en question. Par exemple, pour les données de NDVI du MOD13Q1 de MODIS on a besoin d’un facteur d’échelle égal à 0.0001 pour les ramener à leurs valeurs initiales.

 La deuxième sous partie, concerne le traitement à réaliser, elle offre la possibilité de choisir son type de traitement. 

**Découpage :** cette option permet de découper les images qui se trouvent dans le répertoire 1 par le shapefile (mask)  qui délimite la zone d’étude.

**Interpolation :** 
permet de recaler des données à un pas de temps régulier, en effectuant une interpolation linéaire. En choisissant la fonction « défaut », les images seront ramenées à un intervalle de temps correspondant à la résolution temporelle indiquée dans la partie informations sur les données (16 par exemple pour MOD13Q1). En choisissant autres, l'intervalle de temps sera égal à la nouvelle valeur qui sera choisie et cette valeur doit être un diviseur de la résolution temporelle indiquée. Ce traitement se base sur une série temporelle de DOY ou Day Of Year pour réaliser l’interpolation linéaire.


**Lissage :** 
Comme son nom l'indique, cette option permet de lisser les données par le filtre qui sera choisi dans la partie lissage image en sortie (smoothingmethod). Si le type de lissage n’a pas été précisé, les données ne seront pas lissé mais on aura la possibilité de faire une agrégation spatiale, un  ré-échantillonnage temporel, une multiplication par un facteur d’échelle, une conversion des données de température en °C et/ou un enregistrement selon l’option choisie.

La troisième et dernière partie, correspond tout simplement aux paramètres des filtres. A modifier en fonction de vos données. Par défaut, vous avez des valeurs conseillées dans la littérature pour filtrer le NDVI. 

#V Métrique phénologique (Phenologydetection)
	
Comme pour l’interface de prétraitement, l’interface de calcul de métrique phénologique (phenologydetection) se subdivise en trois parties. Une première partie qui correspond aux données en entrée/sortie, une deuxième qui correspond aux informations sur les données en entrée/sortie et une dernière qui correspond à la méthode de détection.

## 1. Entrée/ sortie 


 
**Entrée :** répertoire contenant les images du NDVI. Pour les conditions et contraintes voir le chapitre III.

**Sortie :** répertoire dans lequel  les données en sortie seront enregistrées

## 2.Informations sur les données en entrée/sortie

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pheno1.png)

Voir le chapitre IV.

## 3.Méthodes de détection

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/pheno2.PNG)

L’extraction des métriques phénologiques fournit entre autre le start of season (SOS), end of season (EOS), le Top of season (TOS), les cumuls du NDVI avant et après la date de floraison (correspondant environ au TOS) ainsi que sur l’ensemble du cycle (entre SOS et EOS)  et les anomalies associées pour chaque pixel de l’image pour toute l’année. Trois méthodes d'estimation de métriques phénologiques ont été implémentées en s’appuyant sur la littérature (1 avec un seuil absolu, 1 avec un seuil relatif et 1 utilisant la dérivée seconde (automatic)). Pour les deux méthodes de seuillage, des seuils par défaut sont fournis. Ces seuils peuvent être changés par l’utilisateur en choisissant l’option seuils personnalisés. La méthode avec seuil absolue étant moins généralisable les seuils doivent être modifiés  être modifié en fonction de la zone. Les seuils par défaut fixés pour la méthode à seuil relatif correspondent à ceux utilisés par la FAO pour la détection de métriques phénologiques .
Les valeurs par défaut : 

NDVI absolute Threshold:  SOS =0.45 et EOS=0.6. Ces seuils sont appliqués directement sur le NDVI. 

NDVI relative hreshold∶ SOS=0.25 et EOS=0.75. Ce seuil est appliqué à l’amplitude du NDVI dans la phase de croissance et décroissance.

Peu importe la méthode choisie en sortie on obtient:

Pour chaque année une image de 11 bandes :
_SOS, EOS, LOS, cumul du NDVI sur toute la saison,cumul du NDVI du début de saison au max de la saison cumul du NDVI du max à la fin de la saison, TOS (top of season) , valeur minimale du NDVI sur l’année,valeur maximale du NDVI sur l’année, la pente _entre date de début et max, la pente entre date de max et fin.

* 3 images de cumul avec un nombre de bandes égale à la durée(au nombre d’années) de la série: 1 sur l’ensemble de la saison, 1 sur la phase de croissance/végétative, 1 sur la phase productive,
 
* 4 images de métriques (SOS,EOS,TOS,LOS) avec un nombre de bande égale à la durée (au nombre d’années) de la série

* 7 images d’anomalies correspondantes. Qui correspondent aux anomalies des 4 images de métriques et les 3 images de cumul.

#VI. Calcul d’indicateurs de condition de développement de la végétation (Vegetativedrought indices)

Comme pour les deux interfaces précédentes on dispose de trois grandes parties : données entrée/sortie, une deuxième qui correspond à l’information sur les données en entrée/sortie et une dernière qui correspond aux options et aux différents types d’indicateurs que l'on pourra calculer.

## 1. Entrée/ sortie
  
![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/indices1.png)

Les contraintes sur les données sont les mêmes qu’au niveau du chapitre II.

**Entrée :**

Les données en entrée varient en fonction de l’indicateur et des options choisies dans la partie 3.
Température : lien du répertoire contenant les données de température
**NDVI :** lien du répertoire contenant les données de NDVI

**SOS :** un fichier .tif contenant les débuts de saison de toute la série. Il est obtenu à partir de l’interface métrique phénologique. 

**EOS :** un fichier .tif contenant les fins de saison de toute la série. Il est obtenu à partir de l’interface métrique phénologique. 

**TOS :** un fichier .tif contenant les maxi de saison de toute la série. Il est obtenu à partir de l’interface métrique phénologique. 

**Sortie :**

**Output :** répertoire dans lequel les données en sortie seront enregistrées.

## 2. Informations sur les données en entrée/sortie

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/indices2.png)

L’interface est la même que celle du chapitre V. Voir le chapitre IV pour plus de détails.


## 3. Choix des Indicateurs et options

![](https://github.com/Xdarii/VERSAO_VegaMonitor/blob/master/image/indices3.png)

Quatre indicateurs peuvent être calculés:
* CWSI (Crop, Water, Stress, Index) : Permet de calculer la variation dynamique spatiale de la température (normalisation spatiale de la température). 

* TCI (Temperature Condition Index): calcul le TCI ou (Temperature Condition Index). Le TCI nous permet d'avoir des informations sur l'évolution temporelle de la température (normalisation temporelle de la température).. 

* VHI (Vegetation Health Index): Cet indicateur combine végétation (NDVI) et température pour fournir des informations sur l'état de santé de la végétation.

* TVDI (Temperature-Vegetation, Dryness, Index): Comme pour le VHI, il combine informations de végétation (NDVI) et température pour fournir des informations relatives à l'humidité du sol.

En choisissant l’option avec cumul (Integration over growing season) : en plus de calculer les indicateurs on obtient un cumul des indicateurs sur la phase végétative (SOS-TOS), productive (TOS-EOS) et sur l’ensemble de la saison (SOS-EOS), comme ce qui a été fait pour le NDVI au chapitre V.

L’agrégation des données (spatial agrégation) permet de ramener les données du NDVI et ainsi que  les métriques phénologiques (SOS, EOS, TOS)  à la même résolution spatiale que les données de température si ce n’est pas déjà fait. Cette option n’a de sens que si les données de température ont une résolution plus faible que celle des données de température. Dans le cas contraire il faudra passer par la phase de prétraitement au chapitre V.


