Welcome to the INet-MinutesMaker wiki!
# Les models :
* Link
* Point
* Projet
* ProjectContainer
* Seance
* SeanceType
## Link :
Lien d'un point d'une séance vers un autre Objet (séance, projet ou autres dans l'avenir) 

## Point 
Point d'une séance
 * Title
 * Content (PV)
 * Status (reported, done, dismiss)
 * is_important (Pour l'affichage éventuel sur la page d'accueil)
 * Order (ordre d'apparition dans l'OJ)
 * **Child** ~ hasMany Point  =>nullable() : suivi d'un point dans le temps
 * **Parent** ~ belongsTo Point =>nullable() : suivi d'un point dans le temps
 * **Seance** ~ belongsTo Seance  

## Projet (commission ou projet - passage 1234, ou autres)
 * Date
 * Edition (année) 
 * Team
 * Team_leader
 * **Deadlines** ~ HasMany Deadlines : implémenté par la suite
 * **Projet** ~ belongsTo ProjetConainer : suivis des projets d'années en années

## Projet_type (séance de maîtrise, projet, comission)
Groupe de category 
... Upcoming 