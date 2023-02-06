## Sprints 63

**Horaire :** 2023-02-07, 10h15

**Lieu :** Zoom:  https://us02web.zoom.us/j/81895467064?pwd=bDhUVkZSY3R2TmZJanpkdWdEZHVuQT09 

**Timebox :** 2h max

**Objectifs :** 

- Présenter et inspecter les incréments de valeur ajoutés pendant le sprint.
- Discuter ce qui est considéré comme "Done" et ce qui ne l'est pas.
- Discuter des points techniques qui se sont bien passés, ceux qui ont été plus compliqués durant le sprint.
- Inspecter comment le sprint goal a été rempli.

**Plan :**

- Intro (@PascalRepond)
- Add additional fees manually : https://github.com/rero/rero-ils/issues/3143 (@PascalRepond)
- Specify for serial issues a delivery date different from the expected date https://github.com/rero/rero-ils/issues/2921 (@zannkukai)
- Permissions https://github.com/rero/rero-ils/issues/2779 (@zannkukai)
- Synchro MEF RERO ILS https://github.com/rero/rero-ils/issues/2849 (@jma & @rerowep)
- Enhance login security https://github.com/rero/rero-ils/issues/3168 (@PascalRepond)
- Search items by current number of pending requests https://github.com/rero/rero-ils/issues/2708 (@PascalRepond)
- Questions, discussion (tous)

---

## Sprints 56-58 (`v1.13.0`)

**Horaire :** 2022-09-19, 10h30

**Lieu :** Zoom:  https://us02web.zoom.us/j/88403941727?pwd=N0Y2bzVPdUpZc01BYnlPZVFKV2haUT09

**Timebox :** 2h max

**Objectifs :** Présenter les nouveautés du système aux utilisateur·trice·s.

- Accueil et intro (@PascalRepond)
- @jma
    - **Mention** [The title parts Number and Names should be displayed in the order of the editor](https://github.com/rero/rero-ils/issues/3050)
    - **Démo** [Correct the handling of alternate graphics in Title proper fields (display and indexing)](https://github.com/rero/rero-ils/issues/2591)
    - **Démo** [Only one mainTitle is indexed in a partOf document field](https://github.com/rero/rero-ils/issues/2730)
    - **Mention** [Search containing character "&" not consistent](https://github.com/rero/rero-ils/issues/2972)
    - **Mention** [Some sub-fields should be indexed so that expert searches can target them](https://github.com/rero/rero-ils/issues/3027)
    - **Mention** [Wrong display of the Variant Title's Part name](https://github.com/rero/rero-ils/issues/2906)
- @vgranata:
    - **Démo** [Facettes](https://github.com/rero/rero-ils/issues/2763)
- @Lauren-d
    - **Démo** [Export acquisitions](https://github.com/rero/rero-ils/issues/2899)
    - **Mention** [SIP2 without email](https://github.com/rero/rero-ils/issues/2987)
- @zannkukai
    - **Démo** [Loans brief view](https://github.com/rero/rero-ils/issues/2903)
- @Garfield-fr
    - **Démo** [Global ILL button](https://github.com/rero/rero-ils/issues/2950)
    - **Démo** [Holdings request improve UX](https://github.com/rero/rero-ils/issues/2943)
- @PascalRepond
    - **Démo** [Acquisition date quick access](https://github.com/rero/rero-ils/issues/3032)
    - **Démo** Improve help module
- @pronguen
    - **Démo** [Inventory list improvements](https://github.com/rero/rero-ils/issues/2704) & [#2793](https://github.com/rero/rero-ils/issues/2793)
    - **Mention** [Subtype "projected image" "pictorial book"](https://github.com/rero/rero-ils/issues/2884)
- Questions, discussion (tous)

---

## Sprint 54-55 (`v1.11.0` et `v1.12.0`)

**Horaire :** 2022-07-20, 10h30

**Lieu :** Zoom: https://us02web.zoom.us/j/88034566804?pwd=dklSMEtxREVHYisvbFBNQUJJcW5wZz09 (Code secret : 972909)

**Timebox :** 2h max

**Objectifs :** Présenter les nouveautés du système aux utilisateur·trice·s.

- Accueil et intro (@PascalRepond)
- @jma
  - **Démo** [Nouvelle version de l'éditeur, et optimisation](https://github.com/rero/rero-ils/issues/2766)
- @zannkukai
  - **Démo** [Indexation des item local fields et temporary circulation category](https://github.com/rero/rero-ils/issues/2211)
  - **Démo** [At desk notification](https://github.com/rero/rero-ils/issues/2695)
  - **Démo** [Extend all lines in patron account](https://github.com/rero/rero-ils/issues/2839)
  - **Démo** [nested identifiedBy](https://github.com/rero/rero-ils/pull/2909)
  - **Démo** [Filtre des demandes par localisation](https://github.com/rero/rero-ils/issues/2923)
  - **Démo** [Informations manquantes dans les templates de commande](https://github.com/rero/rero-ils/issues/2647)
- @vgranata
  - **Démo** [Entering a patron barcode doesn't work when the checkin form contains one or more lines](https://github.com/rero/rero-ils/issues/2735)
  - **Démo** [Display due date at checkin](https://github.com/rero/rero-ils/issues/2637)
- @Garfield-fr
  - **Démo** [ILL request, lieu de retrait par défaut](https://github.com/rero/rero-ils/issues/2772)
  - **Démo** [icônes mobile](https://github.com/rero/rero-ils/issues/2733)
  - **Mention** [Erreur 400](https://github.com/rero/rero-ils/issues/2705) 
- @pronguen
  - **Démo** [Indexation des identifants GND et IdRef](https://github.com/rero/rero-ils/issues/1547)
  - **Démo** [ebooks affiliations](https://github.com/rero/rero-ils/issues/2902)
  - **Démo** [ISBN duplicate check, recherche par identifiant](https://github.com/rero/rero-ils/issues/2407)
  - **Démo** [Export RIS](https://github.com/rero/rero-ils/issues/2780)
- @PascalRepond
  - **Démo** [Instances de test](https://github.com/rero/rero-ils/issues/2762)
  - **Mention** [ProvisionActivity dates 9999](https://github.com/rero/rero-ils/issues/2948)
  - **Mention** [Mise à jour du canal de communication et notifications](https://github.com/rero/rero-ils/pull/2889)
- Questions, discussion (tous)

---

## Sprint 52-53 (`v1.9.0` et `v1.10.0`)

**Horaire :** 2022-04-25, 10h30

**Lieu :** Zoom: https://us02web.zoom.us/j/87611490535?pwd=OHZwTTNJQWUrMDVvaCs1QnNxcFZ0QT09 (Code secret : 852207)

**Timebox :** 2h max

**Objectifs :** Présenter les nouveautés du système aux utilisateur·trice·s.

- Accueil et intro (@PascalRepond)
- `v1.9.0` (mars 2022)
  - **Démo** [Amélioration vue détaillée des holdings](https://github.com/rero/rero-ils-ui/pull/796) (@zannkukai)
  - **Démo** [Éditeur: type matériel d'enseignement](https://github.com/rero/rero-ils/pull/2668) (@zannkukai)
  - **Démo** [Amélioration de la vue détaillée de la bibliothèque](https://github.com/rero/rero-ils-ui/pull/799) (@zannkukai)
  - **Mention** [Correction des paramètres de recherche par défaut](https://github.com/rero/rero-ils-ui/pull/802) (@jma)
- `v1.10.0` (avril 2022)
  - **Démo** [Holdings request](https://github.com/rero/rero-ils/pull/2651) (@vgranata)
  - **Démo** [Statistiques](https://github.com/rero/rero-ils/pull/2661) (@vgranata)
  - **Démo** Profil-lecteur : [afficher 20 prêts](https://github.com/rero/rero-ils-ui/pull/824), [trier par date d'échéance](https://github.com/rero/rero-ils-ui/pull/774), [garder le viewcode dans l'URL](https://github.com/rero/rero-ils/pull/2681) (@Garfield-fr et @vgranata)
  - **Démo** Vue brève des documents: [Mention d'édition](https://github.com/rero/rero-ils/issues/2429) ; [Complément de titre](https://github.com/rero/rero-ils/issues/2335) (@zannkukai)
  - **Mention** [Calcul des dates à l'heure d'été](https://github.com/rero/rero-ils/pull/2760) (@jma)
  - **Démo** [Mise à jour des items avec l'état de collection parent](https://github.com/rero/rero-ils/pull/2747) (@BadrAly, backup @zannkukai)
  - **Mention** [Comportement lors de l'annulation des demandes](https://github.com/rero/rero-ils/pull/2756) (@BadrAly, backup @zannkukai)
- Questions, discussions (tous)

