# Macro de calcul des corrélations entre une cible binaire et des variables qualitatives

L'objectif de cette macro est d'obtenir les correlations (V de Cramer) entre une cible binaire et des variables qualitatives.

### Chargement des librairies

Charger la librairie contenant votre table de données

`libname MALIB "/mutu/xxx/malibrairie;`

### Appel de la macro

Lancez la macro en executant le code : 

`%macro freqcorel(tabin, cible, nbvar, var, exclus);`

* tabin : nom de la table en entrée
* cible : colonne contenant la variable binaire à discriminer
* nbvar : [optionnel] nombre de variable quali dont on cherche a tester les correlations
* var   : [optionnel] liste des variables quali a tester
* exclus: [optionnel] liste des variables a exclure de l etude. N'est pas utilisé quand *var* est renseigné

### Output de la macro :

3 tables en work : 
1. Vcramer qui contient le V de Cramer entre chaque variable de *var* et la *cible*
1. Vcramer2a2 qui contient les V de Cramer entre variables 2 a 2
1. Freq qui fournit des elements de volumétries



```javascript 
var s = "JavaScript syntax highlighting"; alert(s); 
``` 

```R 
DF <- read.csv(file, header = T)
``` 

```sas
proc sort data=TITI nodupkeys; by TOTO;run; 
``` 
