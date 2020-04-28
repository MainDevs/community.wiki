# **Introduction to GitHub**

***

## **I. Introduction**

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **1. Qu'est ce que Github?**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; GitHub est une plateforme de collaboration et de stockage qui permet aux developpeurs de travailler ensemble et d'avoir un contrôle plus appuyé sur les differentes versions de leurs codes sources.  
Il est plus facile de comprendre GitHub en faisant une comparaison avec une forêt dans laquelle chaque arbre est un projet sur lequel travaille une equipe de programmeurs. Sur chaque arbre, une branche représente les codes d'un dévelopeur ou une fonctionalité majeure. Les fonctionalités ou les codes acceptés sont validés et intégrés dans le tronc de l'arbre. Tous les développeurs autorisés à travailler sur un arbre peuvent acceder aux branches d'autres collaborateurs sur le même arbre, télécharger leurs codes, faire des changements et remettre en ligne.  
GitHub permet aussi de voir tous les changements qui ont été fait sur un fichier, donnant la possibilité de remonter dans le temps et restaurer la base de code à une version antérieure.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2. Qu'est ce qu'un repository?**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Un repository est une collection de fichiers et documents qui appartienent au même projet. Dans la definition de GitHub ci-dessus, un repository correspond à un arbre. Il est possible de travailler en équipe ou seul sur un repository. Quand on travaille en équipe sur un repository, le chef d'équipe est responsable. Il a le contrôle sur les actions de tous les membres de l'équipe.  
Il y a deux types de repository possible. Le **private repository** qui n'est visible qu'aux personnes autorisées et le **public repository** dont le contenu est disponible et accessible à tout le monde. Le type de repository est spécifié au moment de sa création mais Il est possible de changer un private repository en private repository et vice-versa après sa création. 

## **II. Installation**

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **1. Téléchargements**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Télécharger Git sur le [site officiel](https://git-scm.com/downloads). Choisir la version qui correspond à votre système d'exploitation.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2. Installation**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Installer le fichier téléchargé avec les privilèges d'administrateur. Appuyer sur le boutton "Next" continuellement sans changer les options et laisser l'installation suivre son cours normal.  
Pour vérifier si l'installation a réussi, ouvrez l'invite de commande et tapez la commande `git --version` . Si la version actuelle de Git apparait, c'est que l'installation s'est bien passe, au cas contraire vous recevrez un message expliquant que la commande `git` n'est pas reconnue. Redémarrez votre ordinateur et recommencez l'installation.

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **3. Configuration**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Créez un compte avec votre email sur le [site officiel](https://github.com/join) de GitHub. Assurez-vous de choisir un mot de passe bien sécurisé.  
Ouvrez l'invite de commande et configurez votre nom et email en tapant les commandes  
`git config --global user.name "votre nom"`  
`git config --global user.email "votre email"`.

## **III. Utilisation**
