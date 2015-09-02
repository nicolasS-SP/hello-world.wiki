### Créer un compte Github.com

### Télécharger et installer SourceTree
Sourcetree est un client Git multiplatforme dont le principal avantage par rapport à git en ligne de commande est avant tout son interface graphique permettant de voir rapidement et facilement les modifications apportées au repo ainsi que de faire toutes les actions les plus communes en quelques clics ce qui permet d'éviter les erreurs.  
Téléchargez Sourcetree : http://www.sourcetreeapp.com/ et lancez l'installation

Pendant l'installation:
* Entrez vos informations personelles (nom, adresse mail)
* Choisissez l'option d'installer la version avec git inclus si Git n'est pas déjà installé sur votre ordinateur
* Passez l'option Mercurial
* Choisissez Putty pour l'option SSH
* Entrez vos identifiants Github

Je conseille de mettre Sourcetree en anglais car les termes traduits sont moins clairs et peuvent induire en erreur.

### Github Flow
Le Github Flow est une méthode de travail conseillée par Github pour apporter des modifications au repo.  
Il consiste à suivre ces quelques étapes à chaque modifications du repo :
* Créer une nouvelle branche (bouton "Branch" sur Sourcetree) avec un nom correspondant aux modifications qui vont être apportées
* Faire ses modifications en faisant des "commit" au fur et à mesure
* Faire un "pull request" :
	- test
* "merge" le "pull request" si il est validé
* Supprimer la branche
