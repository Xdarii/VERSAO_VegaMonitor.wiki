##Prétraitement
1. **Découper**
Les données  téléchargées étant dans la majeur partie des cas trop grandes pour notre zone d'étude nous avons pris soin de fournir à l'utilisateur la possibilité de découper sa zone en fonction d'un fichier shape (.shp) qui délimite sa zone d'études.

2.  **Interpolation**
Permet de Récaler des données à un pas de temps régulier. En choisissant la fonction défaut, les images seront ramenée à un intervalle de temps correspondant à la fréquence jour spécifiée (16 par exemple). En choisissant autres l'intervalle de temps sera égale à la valeur qui sera choisie avec cette option. 

3. **Lissage**
Lissage comme son nom l'indique, cette option permet de lisser les données par le filtre qui sera choisi dans la partie lissage image en sortie. Deux types de filtres ont été implémenté le filtre de Whittaker et Savitzky Golay. 

[Rétour à la page d'accueil](https://github.com/Xdarii/VERSAO_P2I/wiki/)