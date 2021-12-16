# SD701_Projet : Analyse d'un dataset d'accident de la route

**SD-701 : Projet de Data Mining**
_Analyse d’une base de données des accidents corporels de la circulation routières_

## Sommaire


**1. Présentation du projet** <br>
**2. Objectif du projet** <br>
**3. Présentation du Dataset** <br>
**4. Pre-processing** <br>
**5. Exploration des données** <br>
**6. Sélection des variables** <br>
**7. Application de l'algorithme Apriori (règles d'associations)** <br>
**8. Application de l'algorithme Regression Logistique** <br>
**9/ Conclusion & Discusion** <br>


## 1/ Présentation du projet

Dans le cadre du projet SD 701 nous souhaitons analyser une base de données des accidents corporels de la circulation routières. 
En appliquant différentes méthodes de DataMining sur un ensemble de jeux de données relatifs aux accidents de la route nous souhaitons déterminer les facteurs qui influencent la gravité d’un accident. 
Le contexte de l’étude pourrait être la suivante : 
Il s’avère que la plupart des personnes impliquées dans un accident de la route ne sont pas blessés ou ne présentent que des blessures artificielles. Cependant, il se peut que des personnes gravement blessées nécessitent une prise en charge à l’hôpital. Dans une situation de crise sanitaire, où tous les hôpitaux se retrouvent en surcharge de patients, il peut être utile de diminuer les accidents graves admis en soins intensifs. Pour ce faire, une campagne de prévention s’appuyant sur les facteurs influençant la gravité pourrait aider a diminuer le nombre d’accidents graves. 
Pour connaître les facteurs influençant la gravité d’un accident, l’option retenu serait de diminuer la probabilité qu’une personne ait un accident sachant que cette dernière à déjà eu un accident. (Formule de Bayes). En ce sens connaître les facteurs influençant la gravité des accidents permettraient des diminuer la probabilité qu’une personne soit hospitalisée. 


## 2/ Objectif du projet

L'objectif de ce projet est de déterminer les facteurs influençant la gravité des accidents. Sur la base de cette analyse l’agence régional de santé pourra alors fixer les orientations de sa future campagne nationale de lutte contre les accidents de la route. 


## 3/ Présentation du « Dataset »

Pour chaque accident corporel (soit un accident survenu sur une voie ouverte à la circulation publique, impliquant au moins un véhicule et ayant fait au moins une victime ayant nécessité des soins), des saisies d’information décrivant l’accident sont effectuées par l’unité des forces de l’ordre (police, gendarmerie, etc.) qui est intervenue sur le lieu de l’accident. Ces saisies sont rassemblées dans une fiche intitulée bulletin d’analyse des accidents corporels. L’ensemble de ces fiches constitue le fichier national des accidents corporels de la circulation dit " Fichier BAAC1" administré par l’Observatoire national interministériel de la sécurité routière "ONISR". Les bases de données, extraites du fichier BAAC, répertorient l'intégralité des accidents corporels de la circulation intervenus durant une année précise en France métropolitaine ainsi que les départements d’Outre-mer (Guadeloupe, Guyane, Martinique, La Réunion et Mayotte depuis 2012) avec une description simplifiée. Cela comprend des informations de localisation de l’accident, telles que renseignées ainsi que des informations concernant les caractéristiques de l’accident et son lieu, les véhicules impliqués et leurs victimes.
Description des bases de données annuelles des accidents corporels de la circulation routière - Années de 2005 à 2018

Source Dataset : data.gouv.fr (ministère de l’intérieur)

•	https://www.data.gouv.fr/fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2019/

Notre base de données est composée de 4 fichiers csv :


•	**Caractéristique.csv** (58440 lignes) 

o	Décrit les circonstances générales de l’accident (types de collisions, luminosité, date)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/carac_table.png)


•	**Lieux.csv** (58440 lignes)

o	Décrit le lieu principal de l’accident (catégorie route, nb de voies, régime de circulation, surface de la chaussée,…)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/lieux_table.png)

•	**Véhicules.csv** (100710 lignes)

o	Décrit les véhicules impliqués dans l’accident (n° plaque immatriculations, type de véhicule, localisation du choc, manœuvre,…)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/vehic_table.png)


•	**Usagers.csv** (132978 lignes)

o	Décrit les usagers impliqués dans l’accident (place de l’usager dans le véhicule, gravité, trajet de l’usager,…)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/usag_table.png)

Chacune des variables contenues dans une rubrique est reliée aux variables des autres rubriques. Le n° d'identifiant de l’accident (Cf. **"_Num_Acc_"**) présent dans ces 4 rubriques permet d'établir un lien entre toutes les variables qui décrivent un accident. Quand un accident comporte plusieurs véhicules, il est également possible de relier chaque véhicule à ses occupants. Ce lien est fait par la variable **_Num_veh_**.

## 4/ Pre-processing

L'objectif de la phase de pre-processing est d'étudier la distrution des valeurs de chaque covariable afin d'effectuer un choix sur les variables à garder et celle à rejeter et ce tout en prenant en compte le contexte de notre étude. Il s'avère que pour la plupart des variables ont été re-encodées en suivant la stratégie one-hot encoding. 

Voici un exemple pour le ré-encodage de la variable **_catu_** de la table **_Usagers_**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/one_hot_encoding.png)

Les choix que nous avons entrepris pour ré-encoder chacune des variables sont décrits dans le notebook **Projet_EGVD_PreProcessing**

**Distribution des variables de la table **_Caractéristique_**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_carac1.png)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_carac2.png)

**Distribution des variables de la table **_Lieux_**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_lieux1.png)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_lieux2.png)

**Distribution des variables de la table **_Usagers_**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_usag.png)

**Distribution des variables de la table Véhicules**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_vehic1.png)

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/distrib_table_vehic2.png)


**Jeu de données nettoyé**

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/dataset_cleaned.png)

## 5/ Exploration des données

Pour la section fouille de données nous avons choisi d'effectuer des analyses descriptives plus poussées qui sont les suivantes

### 1ère Visualisation : Carte de France interactive du nombre d\'accident par département en 2019

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/acc_dep.png)

### 2ème Visualisation : Carte de France interactive pour localiser tous les accidents d'un département en particulier en 2019

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/carte_acc.png)

### 3ème Visualisation : Evolution du nombre des accidents en 2019 en fonction de la saison

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/acc_saison.png)

### 4ème Visualisation : Evolution du nombre des accidents en 2019

![](https://github.com/hugo-mi/SD701_Projet_Analyse_Accident_De_La_Route/blob/development/img/evolution_acc_2019.png)

## 6/ Sélection des variables

## 7/ Application de l'algorithme Apriori (règles d'associations)

Afin de répondre à l'objectif de notre étude qui on le rappel est de trouver les facteurs aggravant d'un accident, nous avons choisi d'appliquer l'algorithme Apriori. En utilisant cet algorithme nous espérons pouvoir déterminer les ensembles des éléments fréquents causant des accidents graves. 
Pour ce faire, il procède en identifiant les éléments individuels fréquents dans la base de données et en les étendant à des ensembles d'éléments de plus en plus grands tant que ces ensembles d'éléments apparaissent suffisamment souvent dans la base de données.
Les itemsets fréquents déterminés par **Apriori ** peuvent être utilisés pour déterminer des règles d'association qui mettent en évidence des tendances générales dans la base de données : cela a des applications dans des domaines tels que  l'analyse du panier de commandes pour un site de e-commerce.

L'algorithme Apriori fait intervenir, 3 métriques qui sont les suivantes : 

**Le support :** il représente la fiabilité. Ce critère permet de fixer un seuil en dessous duquel les règles ne sont pas considérées comme fiables. le support est utilisé pour mesurer l'abondance ou la fréquence (souvent interprétée comme une signification ou une importance) d'un ensemble d'éléments dans une base de données. Il est nécéssaire de fixer un seuil de support minimal à respecter pour éviter de sélectionner des règles d’association qui seraient trop rares. 
Le support se calcul de la manière suivante :


**La confiance :** elle représente la précision de la règle et peut être vue comme la probabilité conditionnelle Conf(A -> C) = P(A|C). En clair La confiance d'une règle A -> C est la probabilité de voir le conséquent dans une transaction étant donné qu'elle contient aussi l'antécédent. La métrique n'est ni symétrique ni dirigée ; par exemple, la confiance pour A -> C est différente de la confiance pour C->A. La confiance est de 1 (maximale) pour une règle A->C si le conséquent et l'antécédent se produisent toujours ensemble. 
La confiance se calcul de la manière suivante :

**Le lift :** il caractérise l’intérêt de la règle, sa force. Un lift > 1 indique qu’il existe bien un lien entre les 2 éléments. La métrique lift est couramment utilisée pour mesurer combien de fois l'antécédent et la conséquence d'une règle A->C se produisent ensemble par rapport à ce à quoi nous nous attendrions s'ils étaient statistiquement indépendants. 
Le lift se calcul de la manière suivante : 


Une « Bonne règle » correspond à un règle dont le support et la confiance sont élevées. 

Nous avons utilisé l'algorithme _**Apriori**_, de la librairie **_Apyori_**. Nous avons appliqué l'algorithme sur l'ensemble des variables qui ont été sélectionné par l'algorithme des sélections de variables. Ensuite, les valeurs de ces variables ont été ré-encodé en variable catégorielle pour faciliter l'interprétation du résultat généré par Apriori. A noter que chaque ligne de notre jeu de données correspond à une transaction. Etant donné que nous souhaitons obtenir les règles d'association qui ont comme conséquence notre variable cible binaire, nous avons sélectionné les lignes dont la valeur de de notre variable cible était égale à 1. 

Pour un support minimum fixé à 0.0045, une confiance minimum fixé à 0.2 et un lift minimum fixé à 4 et 2 éléments minimums engagés dans la transaction nous avons obtenu le résultatc suivant:


**Interprétation**

Tout d'abord, il faut savoir que nous n'avons pas pu executer l'algorithme Apriori sur l'ensemble de notre jeu de données car le temps de calcul est long. Nous nous sommes contentés d'analyser les 200 premières lignes de notre jeu de données. L'inconvénient est que cet échantillon peut ne pas être représentatif de l'ensemble de note dataset. 

Les informations que nous pouvons tirer du résultat généré par Apriori sont que première lorsque plusieurs véhicules sont impliqués dans un accident (entre 3 à 5 véhicules) la conséquence peut être accident grave provoquant des blesées grave ou même des morts. Cela se comprend facilement car plus de véhicules sont engagés dans un accident plus les chocs sont violents. Cela correspond en fait à un carambolage. Une autre information importante ressort du résultat qui est que lorsque le choc entre les véhicules n'est pas un choc arrière, l'accident à plus de chance d'être grave. Il serait interessant alors de voir si le choc avant peut être un facteur important dans le degré de gravité d'un accident. Enfin, en analysant le résultat de l'algorithme nous nous apercevons qu'en province, les accidents sont plus généralement plus grave qu'en région île de france. Cela peut s'expliquer par le fait que les routes départementale là où la vitesse est plus elevée qu'en agglomération (ville). Et cela est d'autant plus parlant car malgré le fait que notre analyse exploratoire montre qu'il se produit beaucoup plus d'accident en île-de-france que dans l'ensemble des autres régions, les accidents graves se situent hors de l'île de france. 

Globalement, les résultats généré par Apriori ne sont pas choquant et auraient pu être déduit facilement par un expert métier dans le domaine de la sécurité routière. Autrement dit, l'algorithme Apriori ne permet par de révéler des informations qui ne sont pas encore connues. 

## 8/ Application  de l'algorithme Regression Logistique

## 9/ Conclusion & Discusion

A travers l'enseignement SD701, nous avons réalisé conjointement un pré-traitement des données, une exploration des données avec la réalisation de différentes visualisation permettant de mieux comprendre le dataset ainsi que l'application de deux algorithmes de machine learning. 
Les résultats de l'algorithme Apriori 