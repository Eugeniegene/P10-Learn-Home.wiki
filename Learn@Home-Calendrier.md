### L’espace calendrier est accessible par l’élève et par l’enseignant. Elle permet de consulter les évènements à venir sur un calendrier interactif. 
### Il est également possible pour l’enseignant comme pour l’élève d’ajouter ou de supprimer un évènement. 
### Le mois du calendrier peut être changé, de même que son affichage : planning quotidien, planning hebdomadaire, planning mensuel et planning annuel. 

# Diagramme de cas d'usage
![image](https://user-images.githubusercontent.com/97299297/190190856-4f50c7af-fd28-40b6-886b-fa5f185a6da0.png)


# User stories

### En tant qu’utilisateur, je souhaite changer le mois apparaissant sur le calendrier. 
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique l’une des deux flèches entourant le mois. 
Alors je peux passer au mois précédent (flèche de fauche) ou au mois suivant (flèche de droite).

### En tant qu’utilisateur, je souhaite changer le type de calendrier et le passer en calendrier mensuel. 
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur « Mois », dans l’espace en haut à droite du calendrier où sont indiquées les options d’affichage.
Alors je peux changer le type du calendrier et le passer en calendrier mensuel. Cette fonctionnalité reste la même pour toutes les options d’affichage.

### En tant qu’utilisateur, je souhaite consulter un évènement en le déployant.  
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur un évènement désiré. 
Alors ce dernier changera de couleur et se déploiera pour afficher toutes les informations demandées. 

### En tant qu’utilisateur, je suis sur mobile et je souhaite consulter un évènement en le déployant.  
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur le point coloré, dans le calendrier. 
Alors ce dernier changera de couleur et se déploiera pour afficher toutes les informations demandées. 

### En tant qu’utilisateur, je souhaite supprimer un évènement.  
Etant donné que j’ai cliqué sur un évènement et que ce dernier s’est déployé. 
Quand je clique sur « … ». 
Alors l’option « Supprimer l’événement » s’affiche. 
Quand je clique sur « Supprimer l’événement ». 
Alors l’évènement sélectionné sera effacé du calendrier. Il n’apparaîtra plus sur le tableau de bord. 

### En tant qu’utilisateur, je souhaite ajouter en évènement.  
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur « Ajouter un évènement ». 
Alors une modale s’affichera pour me permettre d’ajouter un titre, une date et un horaire, un lieu et une description. 
Quand je clique sur « Ajouter ». 
Alors le nouvel évènement sera ajouté au calendrier, à la date qui a été indiquée. 

### En tant qu’utilisateur, j’ai cliqué sur ajouter un évènement, je ne souhaite finalement pas en ajouter. 
Etant donné que je suis dans la modale pour ajouter un évènement. 
Quand je clique sur « Annuler ». 
Alors je reviens sur le calendrier sans que l’évènement n’ait été ajouté.  

### En tant qu’utilisateur, je souhaite me déconnecter. 
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur l’icone rouages. 
Alors je peux me déconnecter de la plateforme.
