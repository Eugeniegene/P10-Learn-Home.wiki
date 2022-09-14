### La page de messagerie est accessible aux élèves. Elle permet d’y consulter ses conversations en cours, de rechercher une conversation et de marquer comme lu, voir le profil ou supprimer la conversation désirée. 
### L’interface de chat comporte la possibilité d’ajouter un média, d’écrire un message et d’ajouter une émoticône. Selon le statut de l’utilisateur, l’élève peut aussi l’appeler, lancer un appel vidéo ou voir ses informations. Chaque message est accompagné de la photo de profil de chacun des utilisateurs. 
### Les messages des contacts possèdent un euro-datage qui permet de visualiser quand et à quelle heure leurs messages ont été envoyés. 

# Diagramme de cas d'usage 
![image](https://user-images.githubusercontent.com/97299297/190190119-e0126f84-eef5-4a5c-9499-8bfabe7b217c.png)

# User stories 

### En tant qu’élève, je souhaite parler avec un de mes contacts.  
Etant donné que je suis dans ma messagerie. 
Quand je clique sur le contact désiré.
Alors l’interface de chat à ma droite se mettra à jour et affichera les messages propres au contact choisi.  

### En tant qu’élève, je ne retrouve pas une conversation et souhaite la rechercher.  
Etant donné que je suis dans ma messagerie. 
Quand je tape le nom ou le prénom du contact recherché.
Alors l’interface des contacts se met à jour et m’affichera en premier le contact correspondant à ma recherche.  

### En tant qu’élève, je souhaite écrire un nouveau message.   
Etant donné que je suis dans ma messagerie. 
Quand je clique sur l’icône crayon.
Alors je serai amené à l’interface de chat où je pourrais choisir à quel contact je pourrais envoyer un nouveau message. 

### En tant qu’élève, je souhaite marquer une conversation comme lue. 
Etant donné que je suis dans ma messagerie. 
Quand je clique sur « … ». 
Alors trois options s’affichent : « Marquer comme lu », « Voir le profil » et « Supprimer la conversation ». 
Quand je clique sur « Marquer comme lu ». 
Alors la conversation sera marquée comme étant lue. 

### En tant qu’élève, je souhaite voir le profil de la personne sélectionnée. 
Etant donné que je suis dans ma messagerie. 
Quand je clique sur « … ». 
Alors trois options s’affichent : « Marquer comme lu », « Voir le profil » et « Supprimer la conversation ». 
Quand je clique sur « Voir le profil». 
Alors je serai amené au profil utilisateur du contact choisi. 

### En tant qu’élève, je souhaite supprimer la conversation sélectionnée. 
Etant donné que je suis dans ma messagerie. 
Quand je clique sur « … ». 
Alors trois options s’affichent : « Marquer comme lu », « Voir le profil » et « Supprimer la conversation ». 
Quand je clique sur « Supprimer la conversation ». 
Alors la conversation sélectionnée sera supprimée et n’apparaîtra plus dans l’interface liée aux contacts. Je n’y aurai plus accès. 

### En tant qu’élève, je désire retrouver une conversation sans avoir à passer par la case recherche. 
Etant donné que je suis dans ma messagerie. 
Quand je clique sur « … » en bas à droite de la colonne de contacts. 
Alors cette colonne se mettra à jour pour afficher les contacts qui n’apparaissaient pas jusque-là. 

### En tant qu’élève, je suis dans l’interface de chat et je désire envoyer un message.  
Etant donné que je suis dans l’interface de chat avec un autre élève/enseignant et que j’ai écrit mon message dans l’input. 
Quand je clique sur l’icône avion en papier. 
Alors mon message sera envoyé à son destinataire. 

### En tant qu’élève, je suis dans l’interface de chat et je désire envoyer une photo sans message.  
Etant donné que je suis dans l’interface de chat avec un autre élève/enseignant. 
Quand je clique sur l’icône appareil photo. 
Alors je serai amené à sélectionner dans mes fichiers le média désiré. Il sera chargé et sera envoyé sans message, sans avoir besoin de cliquer sur le bouton envoyer. 

### En tant qu’élève, je suis dans l’interface de chat et je désire appeler mon contact.   
Etant donné que je suis dans l’interface de chat avec un autre élève/enseignant. 
Quand je clique sur l’icône téléphone. 
Alors, si l’élève/enseignant concerné est en ligne, je serai en mesure de l’appeler. Si c’est impossible, l’icône sera grisée.

### En tant qu’élève, je suis dans l’interface de chat et je désire effectuer une conversation vidéo.   
Etant donné que je suis dans l’interface de chat avec un autre élève/enseignant. 
Quand je clique sur l’icône caméra. 
Alors, si l’élève/enseignant concerné est en ligne, je serai en mesure d’effectuer une conversation vidéo. Si c’est impossible, l’icône sera grisée.

### En tant qu’utilisateur, je souhaite me déconnecter. 
Etant donné que je suis connecté en tant qu’utilisateur, enseignant ou élève. 
Quand je clique sur l’icone rouages. 
Alors je peux me déconnecter de la plateforme. 
