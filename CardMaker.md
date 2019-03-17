L'entité CardMaker permet de créer des cartes à partir d'un fichier *.tsv

Les données des fichiers *.tsv sont séparés par des tabulations. Depuis la fenêtre Gmail, il suffit de télécharger le document au format désiré. 

Une fois créées, les cartes sont stockées dans une liste static.

## Exemple de fichier TSV :

`					`
	`Nom	Description	Type de capacité	Capacité	Cardinalité	Puissance	Valeur`
	`Le Duc	souverain du Continent et figure publique. Il vit dans la capitale. Il est associé à la Milice et au pouvoir Législatif, mais il ne les contrôle pas.	Conditionnelle 	Prend +4 si ni la Princesse ni le Chancelier sont en jeu. Si aucun des deux n'est en jeu mais que L'anarchiste l'est, prend -2 	Sud-Est	12	Gold`
	`La Princesse	 organise la gestion militaire du pays. Il dirige les milices de chaque marcassin et veille à l’ordre public.	Conditionnelle 	Prend +4 si ni le Duc ni le Chancelier ne sont en jeu. Si aucun des deux n'est en jeu mais que L'anarchiste l'est, prend -2	Nord-Ouest	12	Gold`
	`Le Chancelier	gère la partie juridique, qu’il s’agisse d’abroger le Code, de punir les criminels, ou de trancher sur les questions de loi.	Conditionnelle	Prend +4 si ni le Duc ni la Princesse ne sont en jeu. Si aucun des deux n'est en jeu mais que L'anarchiste l'est, prend -2	Sud	12	Gold`
	`Le Baron	ils sont tout juste sortis du peuple, grâce à leur fortune ou à une action honorable.	Conditionnelle	Si l’homme du peuple est en jeu sa puissance passe à 7	Nord	5	Bronze`
	`Le Vicomte	ils synthétisent les doléances rapportées par les Barons et se chargent de les faire confirmer par ses relations, avant de les soumettre aux Comtes.	Conditionnelle	Si le baron est en jeux sa puissance passe à 8	Nord-Est	6	Bronze`
	`La Comtesse	ils secondent les Marquis et les remplacent quand ceux-ci sont en déplacement . Ils évaluent aussi les synthèses populaires soumises par les Vicomtes.	Conditionnelle	Si le Vicomte est en jeu sa puissance passe à 11	Sud-Ouest	7	Silver`
	`La Marquise	ils sont les bras-droits du Duc. Ils résident dans la Capitale et tous les cinq ans, 6 d’entre eux sont missionnés pour aller gouverner le territoire qui lui a été attribué par le Duc (et il va vivre dans la région en question).	Conditionnelle	Si la Comtesse est en jeu sa puissance passe à 12	Nord	8	Silver`
	`L'homme du Peuple	la couche de la société la plus importante et la plus utile pour faire tourner les commerces et l’agriculture.	Conditionnelle	Si l'Anarchiste est en jeu, prend +2 	Nord	6	Bronze`
	`Le Soldat	ils obéissent aux ordres de leur inspecteur attitré. Ils sont parfois en patrouille autonome, simplement pour veiller à la sécurité des citoyens. 	Conditionnelle	Si ni l’inspectrice ni le commissaire ne sont en jeu sa puissance passe à 9	Nord	4	Bronze`
	`L'Inspectrice	sous les ordres de son commissaire, il est chargé de mener des enquêtes spécifiques avec ses hommes quand un crime a lieu.	Conditionnelle	Si le soldat est en jeu sa puissance passe à 11	Nord-Est	7	Silver`
	`La Commissaire	un commissaire la grosse ville de chaque Marcassin, il dirige ses milices et est sous les ordres directs du Prince.	Conditionnelle	Si l’inspectrice et le soldat sont en jeu sa puissance passe à 12	Sud-Ouest	8	Silver`
	`La Jurée	quatre par Marcassin, ils épaulent le Juge dans sa décision, ils ont un peu le rôle d’avocat car il n’en existe pas.	Conditionnelle	Si ni le juge ni le magistrat ne sont en jeu sa puissance passe à 7	Nord	6	Bronze`
	`La Juge	deux par Marcassin, ils réalisent la tenue des audiences et décident si le suspect est coupable ou non.	Conditionnelle	Si la juré est en jeu sa puissance passe à 7	Nord	6	Bronze`
	`Le Magistrat	un par Marcassin, ils épaulent le Chancelier pour les décisions importantes et proposent de nouvelles lois.	Conditionnelle	Si la juge et la jurée sont en jeu sa puissance passe à 10	Sud-Ouest	8	Silver`
	`L'Anarchiste	il est contre le pouvoir en place et cherche à tout prix à le compromettre.	Conditionnelle	Si aucun des membres du Conseil des Trois n’est sur le terrain, sa valeur passe à 20	Sud	6	Gold`
	`Le Conseil des Trois	le puissant Conseil des Trois est constitué de la Princesse, du Duc et du Chancelier. Si l’un  des trois manque à l’appel, le Conseil devient totalement inefficace.	Conditionnelle	si la Princesse, le Duc et le Chancelier sont déjà posés sur le terrain, cette carte prend la puissance de 20.	Nord-Ouest	0	Gold`
							
							
				`6 x 7 + 5 x 10 + 5 x 15			`