![Docaposte](https://github.com/guillaumeFAGOT/Docaposte/blob/main/Docaposte.JPG)

=============== JOUR 1 =============:
9h00

Présentation générale de Power BI


•	Descriptif
•	Diagnostic
•	Prédictif
•	Prescriptif
•	Cognitif

•	Analyste d’entreprise Répond aux questions de l'entrerprise grace à l'analyse des données
•	Analyste de données (transforme la donnée brute en donnée interpretable)
•	Ingénieur Données (récupération des données, optimisation du data model)
•	Scientifique des données (hypothése expérimentation)
•	Administrateur de base de données (intégrité des données)




• Les modules de Power BI • Power BI Desktop 
Power BI Mobile
• Power BI Online (Service)

10h30 Pause
Obtenir les données
• Connexion aux données
• Nettoyage et transformation des données

ListeClients.csv : A Integrer en découpant correctement les  données (latitude/long IPV6)
AFiltrer.csv :  Fichier a intégrer, faire un pivotement sur les catégories de couleur

MIDI Pause


• Traiter des données dont la mise en forme n'est pas régulière

Pivoter / Depivoter FichierDépivoter

Dépivoter.xlsx : Fichiers Excel à intégrer et à dépivoter
ClientsMerge et CommandeMerge : Réalisation d'un merge sur ces deux fichiers.


15h00 
Modélisation dans Power BI

• Modèle de données et relations • Table de faits et dimensions Exercice

Création de colonnes calculées • Création de mesures
GenerateSeries (1,100,1) Sum(Table(Value))
Transition  de contextes.

https://microsoftlearning.github.io/PL-300-Microsoft-Power-BI-Data-Analyst/Instructions/Labs/03-configure-data-model-in-power-bi-desktop.html




============ JOUR 2 ================
9h00 :

• Cas des données temporelles

• Fonctions Time Intelligence • Création de tables calculées

https://microsoftlearning.github.io/PL-300-Microsoft-Power-BI-Data-Analyst/Instructions/Labs/04-create-dax-calculations-in-power-bi-desktop.html


10h30

Création des restitutions avec Power BI

• Création d'une restitution simple 

• Graphiques combinés

• Utilisation des segments

• Utilisation des cartes


Midi

• Tables et matrices

• Nuages de points

• Graphiques avancés, option de visualisations supplémentaires. Diagramme de Gantt

• Jauges

15h30

• Gestion des couleurs, mise en forme conditionnelle.

• Améliorer la mise en forme fichier  JSON.

• Création d'Interactions entre visualisations 


• Gérer des hiérarchies et le drill-down



JOUR 3 :

Matin

Découvrir les données
Calcul Implicite différentes possibilités
Calcul explicite pour gagner en performance.

Exploration des donnees

Création de groupe sur des champs
Créer un groupe sur les données positionnées dans  un graphique
Recherche de clusters dans les nuages de points.

10h30
Analyse de donnnes 

microsoftlearning.github.io/PL-300-Microsoft-Power-BI-Data-Analyst/Instructions/Labs/08-perform-data-analysis-in-power-bi-desktop.html

• Créer et configurer un tableau de bord • Poser des questions en langage naturel • Créer des Q&R personnalisées Ex: Sales Amount by Category

Midi

Publication et partage à partir de Power BI Desktop

• Publier des rapports à partir de Power BI Desktop dans le service Power BI • Imprimer et exporter des tableaux de bord

• Publication et actualisation des données

Row Lever Security



JOUR 4

Matin
Introduction à DAX (Data AnalysisExpressions)

• Types de calculs

• Fonctions DAX

Manipulons le contexte de filtre
https://microsoftlearning.github.io/PL-300-Microsoft-Power-BI-Data-Analyst/Instructions/Labs/05-create-dax-calculations-in-power-bi-desktop-advanced.html

Midi
• Les variables en DAX

Comment faire une moyenne roulante

• Relations de tables et DAX • Tables DAX et filtrage
	Table = GENERATESERIES(1,100,2)
	Colonne = mod('Table'[Value],8)
	evaluate(filter(
	ADDCOLUMNS( (SUMMARIZE(
    	'Table',
    	'Table'[Colonne],                  -- Colonne par laquelle vous regroupez
    	"elements", SUM('Table'[value])    -- Calcul de la somme
	)),"tt",[elements]),[elements]>100))



Calculs Visuels.e to the Docaposte wiki!
