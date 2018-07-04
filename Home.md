Hello Ti mal!

Petite présentation technique du projet.
Codeigniter est un frameork MVC.
Models : application/models
Controllers : application/Controllers
Views : application/views

L'appli se décompose en 3 parties.
* Players
* Teams
* Games

Concrètement, tu aura un menu qui permettra d'accéder à ces 3 parties.
Chaque partie est structuré de manière identique.
Visuellement, tu as une liste d'items (players, teams ou games), lorsque tu clique sur un item, le détail de cet item s'affiche (les stats).
On appellera la section où le détail s'affiche une "card" (/views/teams/TeamsCardView)
Il est possible d'ajouter, modifier supprimer un item uniquement pour les admins (toi et moi :) on sera les seules à pouvoir augmenter nos stats ahah).

Voilà en gros! Prends exemple sur ce que j'ai déjà mis en place (partie Teams)
On peut déjà développer les principales fonctionnalités sur les 3 parties (create read update delete) puis on verra après pour la gestion des comptes et la saisies des stats etc...
