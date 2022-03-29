## Sprint 53 (2-29 mars 2022)

**Horaire**: 2022-03-29, 14:00

**Time Box**: 1h30 max RERO ILS / 30min max SONAR

**Objectifs**: Inspecter l'équipe (individus, interactions, processus, définitions) ; Identifier ce qui se passe bien ainsi que ce qui pourrait être amélioré ; Prendre des mesures directes pour adapter les processus dans le prochain sprint

### RERO ILS

**Bien**

* Retour d'Aly (IIIII)
* Bien avancé dans le sprint, bonne dynamique, bonne communication
* Le workflow RT s'améliore (II)
* Travail sur l'amélioration du processus de release
* Malgré la charge de travail d'UCL, bonne disponiblité de l'équipe en soutien (paires, reviews, etc.)
* Retour de Renaud sur le travail de dev
* Pascal Scrum Master (IIIIIII)
* Travail sur le nouveau dossier lecteur
* Scripts de déploiement
* Workshops RERO ILS bientôt
* Le projet BN, le système RERO ILS fonctionne en tant que tel pour BN (I)

**À améliorer**

* Digressions lors des Scrum events
* Manque de précisions sur certaines specs d'issues du sprint backlog
* Préciser la priorisation des issues
* Problèmes d'estimations, issues qui prennent trop de temps (exemple: Holdings requests estimée à 1, a pris tout le sprint)
* Ne pas vouloir aller trop vite pour les quick-fix, on finit par perdre du temps, et on doit faire trop de quick-fix
* Ne pas oublier la Definition of Done
* Manque des GND dans MEF, à vérifier
* Diversifier les tâches de Valeria, intégration dans l'équipe
* Monitoring du matin, tournus à mettre en place, affiner l'analyse des erreurs Sentry
* Pas entamé l'US Data management (II)

**Plan d'action - mesures à prendre**

* Se lancer sur l'US Data Management
* Amélioration de la procédure de priorisation des issues
* Standardiser, documenter le processus de monitoring

### SONAR

**Bien**

* Workshops SONAR par JMA et NPR (IIII)
* Documentation et scripts de déploiement (II)
* Quand même de l'avancement malgré le peu de ressources
* Gestion des dépendances et maintenance (poetry, invenio-records-resources)

**À améliorer**

* Manque de clarté du scrum process (rôles) (III)
* Pas assez d'importance par rapport à RERO ILS
* Issues à mieux spécifier (II)
* Il faudrait planifier des issues simples pour aider les débutants dans le projet à s'impliquer (II)
* Toujours des lenteurs de tests et de reviews, lié au manque de ressources (II)
* Enchaînements des events (RERO ILS suivi de SONAR) lourd (II)
* US data management pas entamée

**Plan d'action - mesures à prendre**

* Mise en œuvre plus stricte des règles pour les events Scrum = réduire les digressions
* Décaler les sprints entre RERO ILS et SONAR?

## Sprint Retrospective 52

**Time**: 2022-03-01, 14:00

**Time Box**: 1h½ max, 1h is better!

**Goal**: What went good, what went bad. Think about people, relationships, workflows, tools.

### RERO ILS

**Good**

* \[iii\] Accueil de REP, formation, prise en main des dossiers
* \[iiii\] Gestion de la release bien anticipée
* Beaucoup de problèmes relevés sur la RC corrigés rapidement
* \[iiii\] Scripts de déploiement, permet de prendre la main pour les développeurs sans déranger l'IT
* Retour de BAA
* Nouvelle instance de MEF, gros travail fait par Peter
* \[ii\] Le crash a permis d'apprendre qu'on est capable d'extraire des données même avec un événement comme celui-là
* \[ii\] Le crash a permis de prendre des mesures en amont pour anticiper, mise en place de checklists et procédures de contrôle
* Instance de prod UCL stable
* Les améliorations dans SONAR amènent de la stabilité et améliorent l'image des projets

**Bad**

* \[iii\] Avancement des issues/US (peut-être lié au passage en prod d'UCL)
* Mise en prod d'UCL a pris du temps et des ressources à Louvain
* Pas beaucoup de tests faits par les clients sur bib.test
* \[ii\] Crash de la DB
* \[ii\] Absences qui repoussent des réunions importantes (exemple: création de module de scripts pour les corrections)
* \[ii\] Documentation éparse (Github dans un projet, Gitlab, intranet) ; infos de login, etc
* Réunions beaucoup trop longues, notamment le grooming
* Responsabilité de la mise en prod laissée à JMA ou WEP
* RT/Sentry/issues difficile de savoir comment procéder
* Pas mal de temps pris par des besoins d'améliorations sur l'instance UCL
* Beaucoup de temps passé sur certaines issues (holdings request et statistiques), pas pu être mis en production

**To be improved**

* Disponibilité pour former nouveaux arrivés
* Se recentrer sur les issues priorisées par le PO
* Découpler le code pour plus de modularité (formly, traductions)
* Aller de l'avant malgré les absences de certaines personnes-clés
* Redonner de l'importance au time-boxing des événements Scrum
* \[ii\] Répartir le travail de mise en prod
* Mettre au point une marche à suivre pour la gestion des tickets RT/Sentry et la création des issues
* Avec l'expérience des nouveaux outils et processus en phase d'apprentissage, on va pouvoir redistribuer les tâches

### SONAR

* ZUB un petit peu seul sur SONAR
* Trop de PR en test en même temps, on ne sait plus diagnostiquer le problème s'il y en a
* Lenteurs sur les reviews
* \[ii\] Connaissance encore faible du produit mène à ne pas bien comprendre l'objectif des issues
* Ce serait bien de revenir sur certains développements qui pourraient être améliorés grâce à la montée en compétence
* \[iii\] Mettre en place un workshop/démo interne pour SONAR

## Sprint Retrospective 51

**Time**: 2022-02-01, 14:00
**Time Box**: 1h½ max, 1h is better!
**Goal**: What went good, what went bad. Think about people, relationships, workflows, tools.

### RERO ILS

**Good**

* \[ iiiiiiiii \]Le passage en production de l'UCL
* Le temps de migration des données UCL
* La migration était bien préparée et c'est très bien passée (UCL)
* \[ iiiiii \] Le module acquisition est en production
* \[ iiiiiiiii \] L'arrivée de REP pour renforcer notre équipe
* De nouveaux clusters
* \[ iiii \] Module de statistiques en production
* Faire du marketing autour de la mise en production de l'UCL
* Intégration de GRV dans notre équipe
* \[ ii \] Nouvelle technique d'indexation de ES
* Prise de contact avec Invenio pour certains modules
* Avancement de SONAR
* Une version assez stable qui n'a pas eu besoin d'un quick fix

**Bad**

* \[ ii \] Pas assez de temps pour faire des révisions et du codage
* On n'avance pas beaucoup depuis quelques sprints
* \[ iii \] Les 2 dernières démos n'avaient pas beaucoup de choses à montrer
* \[ ii \] Issue fixing: Faire attention si c'est bien une `issue` ou `US`
* On ne prend assez pas en compte les issues proposés par le groupe PO
* Pas assez de préparation pour les démos (par manque de temps)
* Les déploiements prennent passablement de temps (test)
* Aly n'est plus vraiment présent dans le dev, car il est occupé sur les tâches de données
* Les tests de version ont pris du temps. Cela fait perdre du temps sur les autres déploiements
* Absence de personnes (récupération d'heures + maladie)

**To be improved**

* Les notifications Sentry. Il y a trop de bruit (Ex: module de prêt)
* Zabbix: problème avec les notifications (+ de 200 sms) quand on a une panne
* Zabbix: mettre en maintenance lorsque l'on a pris le cas
* Quand on appelle des gens à révision sur github, il faut passablement de temps pour la validation ou les commentaires
* Infrastructure ça bouge pour les backups
* Le processus de release est trop lent (organisation du processus)
* Automatiser le process de release (à étudier). Weblate pourrait être automatisé
* Se pencher sur Github Actions pour voir s'il est possible de déployer des versions plus simplement
* Mise à jour de MEF
* Idée: Préparer une video pour la présentation de fonctionnalité(s)
* Lorsqu'une issue est grosse (beaucoup de points), il faudrait la transformer en US (discussion lors du grooming)
* Voir si l'intérêt des démos est toujours présente pour nos clients ? (Groupe Système)
* Démo en interne des avancées des produits (à fixer le cadre) << bien clôturer un sprint
* Cycle des releases et des démos ?
* Pour développer certaines fonctionnalités, avoir des données de production
* Trouver un bon équilibre entre le développement de RERO-ILS et SONAR
* \[ iiiiiiii \] Mettre en place des réunions techniques pour présenter de nouvelles choses
* Centraliser des libs pour en faire un module Tools + documentation
* Le suivi des projets: Ebook et MEF

### SONAR

* Difficile de trouver le même code entre RERO-ILS et SONAR (les méthodes ne sont pas identiques)
* Faire un module qui permettrait de centraliser du code entre les 2 projets
* Uniformiser les choses (par exemple setup ou fixtures)
* Lorsque l'on fait des tests, ça serait bien de faire une fonctionnalité à la fois
* Mettre en place une méthodologie de déploiement avec la cascade (NG-Core, UI, Backend)
