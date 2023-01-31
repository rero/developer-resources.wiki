# Organisation Agile RERO+

## Acronymes et définitions

**PBI :** Product Backlog Item / **PO :** Product Owner / **SM :** Scrum Master

### Definition of ready

Un PBI est considéré comme prêt à être intégré dans le sprint (ready) lorsqu'il est :

- Restreint
- Indépendant
- Un ajout de valeur
- Compris et validé par la team

### Definition of Done

Un PBI est considéré comme terminé (done) lorsqu'il remplit tous les critères suivants :

* [ ] Le code source est rédigé est poussé sur le serveur
* [ ] Le code est accompagné de ses tests unitaires
* [ ] Le code source a été *review*
* [ ] Les tests sur Github Actions passent avec succès
* [ ] Firefox et Chromium sont compatibles
* [ ] Les *acceptance criteria* (pour les *user stories*) sont remplis
* [ ] La fonctionnalité a été testée et approuvée sur l'instance `dev` (par le groupe PO)
--> L'US est DONE et le code source peut être mergé sur la branche `staging`

## Événements

### Daily Scrum

**Objectifs :**

* Inspecter la progression du sprint actuel
* Adaptater le sprint backlog pour atteindre l'objectif du sprint
* Se poser les questions : "Sur quoi ai-je progressé hier ? Sur quoi vais-je progresser aujourd'hui aujourd'hui ? Quels sont les obstacles qui peuvent m'empêcher de progresser ?"

**Timebox :** 15min

**Présences requises :** Devs, SM

**Présences facultatives :** PO, groupe PO

**Horaire :** 10h00 du lundi au jeudi ([Zoom](https://us04web.zoom.us/j/3677813573?pwd=a1RKaURvbG9rZXZXV0V2UVRaSEV3QT09))

### Sprint planning

**Objectifs :**

* Estimer les ressources à disposition pour le prochain sprint
* Définir un sprint goal et le valider
* Remplir le prochain Sprint Backlog avec des PBI
* Estimer l'effort requis des PBI priorisés ([Scrum Poker](https://www.scrumpoker-online.org/fr/room/100211/scrum-poker))
* Prendre l'engagement de terminer les PBI durant le sprint

**Timebox :** 2h

**Présences requises :** PO, Devs, SM

**Présences facultatives :** Groupe PO

**Horaire :** Mercredi 10h

### Groupe PO

**Objectif :** Prioriser les items du Product Backlog

**Timebox :** 1h30

**Présences requises :** Groupe PO

**Présences facultatives :** Devs

**Horaire :** Mardi 10h15, une semaine avant le grooming

### Backlog grooming

**Objectifs :**

* Clarifier, préciser et adapter les spécifiations des PBI priorisés (discussion devs/PO)
* S'assurer que les PBI soient "ready" pour l'intégration au prochain sprint.
* Discuter et documenter la meilleure manière de réaliser techniquement les spécifications demandées

**Timebox :** 2h

**Présences requises :** PO, SM, Devs

**Présences facultatives :** Groupe PO

**Horaire :** Mardi 10h15, une semaine avant le planning

### Sprint review

**Objectifs :**

* Présenter et inspecter les incréments de valeur ajoutés pendant le sprint.
* Discuter ce qui est considéré comme "Done" et ce qui ne l'est pas.
* Discuter des points techniques qui se sont bien passés, ceux qui ont été plus compliqués durant le sprint.
* Inspecter comment le sprint goal a été rempli.

**Timebox :** 2h

**Présences requises :** Groupe PO, Devs, SM

**Présences facultatives :** Clients

**Horaire :** Le jour avant le planning, dernier jour du sprint (10h15)

### Sprint rétrospective

**Objectifs :**

* Inspecter l'équipe (individus, interactions, processus, définitions)
* Identifier ce qui se passe bien ainsi que ce qui pourrait être amélioré
* Prendre des mesures directes pour adapter les processus dans le prochain sprint

**Timebox :** 1h00

**Présences requises :** PO, Devs, SM

**Horaire :** Le jour avant le planning, dernier jour du sprint(14h00)
