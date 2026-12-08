TP Cybersécurité





preparé par

 Lubin Gorlens
 Metelus kaindail
3em annee sc imformatique
Date :  décembre 2026





## exercice 1 identifions un actifs
Organisation choisie : une petite école fictive, l’École Horizon (environ 300 élèves, 20 employés).


|Actif|Utilité|Personnes qui y accèdent|Conséquences d’une perte, d’une modification ou d’une divulgation|
|--------|--------|--------|--------|
|Base des notes et bulletins|Suivre les résultats des élèves et produire les bulletins|Direction, enseignants (leurs classes), secrétariat|Perte : résultats irrécupérables. Modification : notes falsifiées, bulletins faux. Divulgation : atteinte à la vie privée des élèves.|
|Dossiers du personnel|Gérer contrats, salaires et informations personnelles des employés|Responsable RH, direction|Perte : impossibilité de gérer la paie. Modification : erreurs de salaire. Divulgation : données personnelles exposées, risque d’usurpation d’identité.|Logiciel de comptabilité et factures|Suivre les frais de scolarité, paiements et dépenses|Comptable, direction|Perte : situation financière inconnue. Modification : fraude ou détournement. Divulgation : informations financières exposées.|
|Réseau Wi-Fi et serveur de l’école|Donner accès aux outils numériques et aux fichiers partagés|Technicien informatique (administration), personnel (utilisation)|Perte : activité bloquée. Modification : configuration piégée ou affaiblie. Divulgation : mots de passe réseau exposés, intrusions possibles.|
|Messagerie et site web de l’école|Communiquer avec les parents et informer le public|Secrétariat, direction, technicien|Perte : communication coupée. Modification : faux messages ou défiguration du site. Divulgation : fuite de coordonnées des parents.|
## Exercice 2 : analyser un message suspect

Message : « Votre compte sera désactivé dans trente minutes. Cliquez ici et saisissez votre mot de passe pour conserver votre accès. Ne contactez pas le support : cette procédure est confidentielle. »



1. Mécanismes de manipulation utilisés
•	Urgence : « dans trente minutes » pousse à agir sans réfléchir.
•	Menace : la désactivation du compte crée la peur de perdre l’accès.
•	Demande de secret : le mot de passe ne doit jamais être communiqué, même à un service légitime.
•	Isolement : « Ne contactez pas le support » empêche toute vérification auprès d’une source fiable.
2. Informations supplémentaires à vérifier
•	L’adresse de l’expéditeur (domaine exact, fautes, adresse inhabituelle).
•	La destination réelle du lien (survol sans cliquer) : domaine, protocole, orthographe.
•	Si le message est personnalisé (nom, service concerné) ou générique.
•	Si le service concerne bien un compte que j’utilise, et si d’autres personnes ont reçu le même message.
3. Action pour vérifier sans utiliser le lien
Ouvrir moi-même le site ou l’application officielle (adresse saisie à la main ou favori existant), ou contacter le service habituel par un canal connu (support officiel, administrateur) pour savoir si ma demande est réelle. Si je vois un problème sur mon compte, je le vérifie depuis ce canal, jamais depuis le message.
4. Signalement
Ne pas cliquer ni répondre. Signaler le message au responsable de la sécurité ou au service informatique de l’organisation, et utiliser la fonction « signaler l’hameçonnage » de la messagerie, puis le supprimer. Si j’ai déjà cliqué ou saisi mon mot de passe, je le change immédiatement depuis le site officiel et j’en informe le service informatique.

## Exercice 3 : attribuer des droits

Principe appliqué : moindre privilège. Chaque fonction reçoit uniquement les droits utiles à son métier. Le technicien administre le système mais n’a pas de droit métier de consultation sur les données du personnel ni sur les factures.



|Fonction|Dossiers du personnel|Factures|Administration technique|
|------|------|------|-------|
|Responsable des ressources humaines|Lecture et modification|Aucun accès|Aucun accès|
|Comptable|Aucun accès|Lecture et modification|Aucun accès|
|Technicien informatique|Aucun accès au contenu (gestion technique du stockage seulement)|Aucun accès au contenu (gestion technique du stockage seulement)|Accès complet (administrateur)|


##  Justification : un technicien peut avoir besoin de gérer les serveurs où sont stockés les dossiers, mais cela ne justifie pas de lire leur contenu. Ses actions d’administration doivent être journalisées. Les droits sont revus régulièrement et retirés au changement de poste.





## Exercice 4 : préparer une sauvegarde


Dossier de travail fictif : « Projet_Rapport_Annuel » contenant documents Word, tableurs et images.


|Élément|Choix et justification|
|-------|----------|
|Fréquence|Sauvegarde automatique quotidienne (la nuit), plus une copie à chaque jalon important. On accepte de perdre au maximum une journée de travail.|
|Emplacement des copies|Règle 3-2-1 : 3 copies, sur 2 supports différents, dont 1 hors site (disque externe rangé à part et stockage cloud chiffré).|
|Droits d’accès|Seuls le propriétaire du dossier et l’administrateur des sauvegardes peuvent restaurer. Copies protégées par mot de passe fort et chiffrées ; une copie hors ligne pour résister aux ransomwares.|
|Durée de conservation|Copies quotidiennes gardées 30 jours, hebdomadaires 3 mois, mensuelles 1 an, puis suppression sécurisée.|
|Méthode de restauration|Procédure écrite : identifier la version voulue, restaurer dans un dossier temporaire, contrôler le contenu, puis remplacer l’original.|
|Vérification de la copie|Contrôle automatique de l’intégrité (somme de contrôle) et test de restauration réel chaque mois sur quelques fichiers, avec compte rendu.|



Conclusion : avoir une copie ne suffit pas. Une sauvegarde n’a de valeur que si elle a été testée et si l’on sait rétablir les données dans un délai acceptable.





## Exercice 5 : répondre à un incident 


Scénario : un employé reçoit plusieurs demandes MFA alors qu’il ne tente pas de se connecter.
•	Interprétation : quelqu’un connaît probablement déjà son mot de passe et tente d’entrer. C’est une attaque par « fatigue MFA » : on espère qu’il finira par accepter.
•	1. Refuser toutes les demandes, sans en approuver aucune, même pour « faire cesser » les notifications.
•	2. Signaler immédiatement l’événement au service informatique ou au responsable sécurité (heure, nombre de demandes, appareil concerné).
•	3. Vérifier la sécurité du compte depuis un appareil de confiance : changer le mot de passe, fermer les sessions actives, contrôler les appareils enregistrés et l’historique de connexion.
•	4. Suivi : le service informatique surveille le compte et vérifie si le mot de passe a fuité ailleurs. Un mot de passe unique par service est conseillé.









## Exercice 6 : construire un scénario de risque


Situation : un ordinateur professionnel contenant des dossiers sensibles est laissé sans surveillance dans un lieu public. Son disque n’est pas chiffré.


|Élément|Analyse|
|-------|-------|
|Actif|L’ordinateur et les dossiers sensibles qu’il contient.|
|Menace|Vol de l’appareil ou accès par une personne non autorisée.|
|Vulnérabilité|Exposition physique de l’appareil (laissé sans surveillance) et absence de chiffrement du stockage.|
|Impact|Divulgation des dossiers sensibles, perte de l’équipement et des données non sauvegardées, atteinte à la réputation et obligations légales possibles.|
|Protections|Garder l’appareil sous contrôle physique ; chiffrer le disque ; verrouiller la session (mot de passe fort, verrouillage automatique) ; effectuer des sauvegardes régulières.|





## Exercice 7 : choisir des indicateurs


Objectif : améliorer la capacité de reprise de l’organisation. Indicateurs pertinents :
•	Proportion des services critiques ayant une procédure de reprise : montre la couverture des procédures.
•	Proportion des restaurations testées avec succès : prouve que les sauvegardes sont réellement utilisables.
•	Respect des objectifs de temps de reprise : compare le temps réel de remise en service avec le RTO fixé.
•	Actions correctives issues des tests encore ouvertes : mesure le suivi des améliorations.
Le seul nombre de sauvegardes réalisées ne permet pas d’évaluer toute la capacité de reprise : il ne dit rien de la qualité des copies, de leur restauration ni du temps nécessaire pour reprendre l’activité.







## Exercice 8 : vérifier les objectifs de reprise


Objectifs : RTO de quatre heures (délai maximal de remise en service) et RPO d’une heure (perte de données maximale acceptable).





|Objectif|Prévu|Constaté lors du test|Conclusion|
|--------|--------|-------|-------|
|RTO|4 heures|Service utilisable après 6 heures|Non respecté : 2 heures de dépassement.|
|RPO|1 heure|Dernières données récupérées datant de 30 minutes avant l’incident|Respecté : 30 minutes est inférieur à 1 heure, sous réserve que les données récupérées soient complètes et fiables.|



Recommandation : analyser les causes du retard (restauration lente, procédure incomplète, manque de personnel), corriger la procédure, puis refaire un test pour vérifier que le RTO de quatre heures est atteint