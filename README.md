# Sécurisation des motos de l'UNSTIM par démarrage biométrique

Devoir de maison individuel de génie logiciel (exercice final) : analyse du dispositif et modélisation UML en cinq diagrammes (cas d'utilisation, classes, séquence, activité, composants).

| | |
|---|---|
| Type de travail | Devoir de maison individuel |
| Unité d'enseignement | Génie logiciel |
| École | École Nationale Supérieure de Génie Mathématique et Modélisation (ENSGMM) |
| Université | Université Nationale des Sciences, Technologies, Ingénierie et Mathématiques (UNSTIM) |
| Classe | GMM2 |
| Enseignant | M. CAPO CHICHI Gilbert Médard Coffi |
| Réalisé par | Hortis HOUENOU |
| Année académique | 2026-2027 |
| Outil de modélisation | Lucidchart |

## Accès aux diagrammes

J'ai réalisé les diagrammes sous Lucidchart. Ils ne sont pas copiés en images dans ce dépôt : on les ouvre directement avec les liens ci-dessous. Le lien de commentaire permet d'annoter un diagramme ; le lien direct l'affiche en lecture seule.

| Document | Contenu | Lien de commentaire | Lien direct |
|---|---|---|---|
| Document 1/2 | Cas d'utilisation (page 1), classes (page 2), composants (page 3) | [Commenter](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724) | [Voir](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/view) |
| Document 2/2 | Séquence (page 1), activité (page 2) | [Commenter](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/edit?invitationId=inv_1a24f833-6143-46dd-8b40-6e872f639b06) | [Voir](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/view) |
| Schéma | Schéma du fonctionnement du dispositif | [Commenter](https://lucid.app/lucidchart/fe3ad36d-08e3-4981-94c6-2c878127d300/edit?invitationId=inv_527de28b-1537-4704-a441-bff79ca05398) | [Voir](https://lucid.app/lucidchart/fe3ad36d-08e3-4981-94c6-2c878127d300/view) |

Dans un document, on passe d'un diagramme à l'autre avec les onglets de page en bas de l'éditeur. Pour laisser un commentaire, on sélectionne un élément puis on ouvre le panneau *Commentaires*.

## Sommaire

1. [Énoncé de l'exercice](#1-énoncé-de-lexercice)
2. [Démarche : des mots-clés au thème](#2-démarche--des-mots-clés-au-thème)
3. [Composants du dispositif et rôle de chacun](#3-composants-du-dispositif-et-rôle-de-chacun)
4. [Schéma du fonctionnement du dispositif](#4-schéma-du-fonctionnement-du-dispositif)
5. [Scénario pratique possible](#5-scénario-pratique-possible)
6. [La modélisation UML du dispositif](#6-la-modélisation-uml-du-dispositif)
   - 6.1 [Diagramme des cas d'utilisation](#61-le-diagramme-des-cas-dutilisation)
   - 6.2 [Diagramme de classes](#62-le-diagramme-de-classes)
   - 6.3 [Diagramme de séquence](#63-le-diagramme-de-séquence)
   - 6.4 [Diagramme d'activité](#64-le-diagramme-dactivité)
   - 6.5 [Diagramme de composants](#65-le-diagramme-de-composants)
7. [Limites et précautions](#7-limites-et-précautions)
8. [Bonus](#8-bonus)
9. [Récapitulatif des liens par diagramme](#9-récapitulatif-des-liens-par-diagramme)

## 1. Énoncé de l'exercice

> **Sujet**
>
> L'UNSTIM a enregistré en janvier 2025 quatre cas de vol de moto. Après réflexion, la présidente des étudiants a lancé un hackathon qui consiste à mettre en place un projet de sécurisation des motos via un démarrage biométrique.
>
> Après avoir procédé à une analyse complète du dispositif, réaliser la modélisation des diagrammes suivants : le cas d'utilisation, les classes, l'activité, la séquence et le composant.
>
> **Bonus :** une chambre d'hôtel et son petit déjeuner coûtent 160 euros au total ; le petit déjeuner coûte 120 euros de moins que la chambre. Quel est le prix de chacun des composants ?

J'ai d'abord relevé les mots-clés de l'énoncé pour en dégager le thème. J'ai ensuite identifié les composants du dispositif et leur rôle, dessiné le schéma de fonctionnement et décrit un scénario d'utilisation. Les diagrammes UML demandés viennent en dernier.

## 2. Démarche : des mots-clés au thème

### I. Mots-clés

Les termes importants de l'énoncé sont : UNSTIM, janvier 2025, vol de moto, présidente des étudiants, hackathon, sécurisation, motos, démarrage biométrique, analyse complète, modélisation.

### II. Mots-clés ordonnés pour dégager le thème

UNSTIM → vols de motos → hackathon → sécurisation des motos → démarrage biométrique → modélisation.

> **Thème dégagé :** modélisation d'un dispositif de sécurisation des motos de l'UNSTIM par démarrage biométrique.

### Choix du dispositif

J'ai retenu un lecteur d'empreinte digitale fixé sur la moto : le moteur ne démarre que si l'empreinte du conducteur est reconnue. Je n'utilise qu'un seul facteur biométrique, l'empreinte digitale. Sur une moto, le conducteur porte un casque, et la reconnaissance du visage serait donc peu fiable.

## 3. Composants du dispositif et rôle de chacun

| Composant | Rôle |
|---|---|
| Lecteur biométrique d'empreinte digitale | Fixé sur le guidon, il capture l'empreinte du conducteur et la transmet à l'unité centrale. |
| Unité centrale | Elle contrôle tout le flux. Elle compare l'empreinte aux empreintes enregistrées, vérifie que le conducteur a le droit de conduire cette moto, autorise ou refuse le démarrage et compte les échecs consécutifs. |
| Relais de démarrage | Sur ordre de l'unité centrale, il ferme le circuit d'allumage pour permettre le démarrage, puis le rouvre à l'arrêt du moteur. |
| Circuit d'allumage (moteur) | Il ne fonctionne que si le relais est fermé. C'est l'élément que le dispositif protège ; il fait partie de la moto, pas du logiciel. |
| Capteur de contact | Il détecte la mise et la coupure du contact. La mise du contact réveille l'unité centrale ; la coupure lance l'enregistrement de l'arrêt et le reverrouillage. |
| Alarme | Elle se déclenche en cas de tentative de démarrage frauduleuse, c'est-à-dire après trois échecs consécutifs. |
| Base de données (embarquée) | Logée dans le boîtier de l'unité centrale, elle contient les utilisateurs autorisés, leurs empreintes de référence et l'historique horodaté des démarrages, refus, alarmes et arrêts. L'interface d'administration en consulte une copie synchronisée. |
| Batterie de la moto | Elle alimente tout le dispositif (hors du périmètre logiciel). |

Comme la base de données est embarquée sur la moto, la vérification de l'empreinte se fait sur place et la moto peut démarrer sans réseau.

## 4. Schéma du fonctionnement du dispositif

Lien : [schéma du fonctionnement dans Lucidchart](https://lucid.app/lucidchart/fe3ad36d-08e3-4981-94c6-2c878127d300/edit?invitationId=inv_527de28b-1537-4704-a441-bff79ca05398)

Le schéma enchaîne les éléments suivants.

| Élément du schéma | Ce qu'il fait | Relié à |
|---|---|---|
| Propriétaire / conducteur autorisé | Met le contact et pose son doigt | Lecteur biométrique |
| Batterie de la moto | Alimente le dispositif | Lecteur biométrique (flèche « alimente ») |
| Lecteur biométrique | Capture l'empreinte et la transmet | Unité centrale |
| Base de données embarquée | Contient les empreintes, les autorisations et l'historique horodaté | Unité centrale, dans les deux sens (« consulte / enregistre ») |
| Unité centrale | Compare l'empreinte et vérifie l'autorisation pour cette moto | Décision |
| Décision : *empreinte reconnue et conducteur autorisé ?* | Oriente vers l'une des deux branches | [oui] branche démarrage, [non] branche refus |

Branche [oui], démarrage :

1. Relais fermé : le moteur peut démarrer.
2. Contact coupé, détecté par le capteur de contact.
3. Relais ouvert : la moto est reverrouillée et l'arrêt est enregistré.

Branche [non], refus :

1. Démarrage refusé, tentative enregistrée.
2. Décision *moins de 3 échecs consécutifs ?*
   - [oui] : nouvelle tentative, retour au lecteur biométrique ;
   - [non : 3e échec] : l'alarme se déclenche et est enregistrée.

## 5. Scénario pratique possible

1. Le conducteur s'installe sur la moto et met le contact. Le capteur de contact réveille l'unité centrale.
2. Il pose son doigt sur le lecteur biométrique, qui capture l'empreinte et la transmet à l'unité centrale.
3. L'unité centrale compare l'empreinte aux empreintes de référence de la base embarquée et vérifie que ce conducteur a le droit de conduire cette moto.
4. L'empreinte est validée : le compteur d'échecs revient à zéro, le relais se ferme et le moteur peut démarrer.
5. Le démarrage est enregistré automatiquement dans la base de données.
6. À l'arrêt, le capteur de contact signale la coupure. Le relais s'ouvre, la moto est reverrouillée et l'arrêt est enregistré.
7. Si l'empreinte est refusée, le démarrage n'a pas lieu, la tentative est enregistrée et le compteur d'échecs augmente. Au troisième échec consécutif, l'alarme se déclenche et est enregistrée.

## 6. La modélisation UML du dispositif

### 6.1 Le diagramme des cas d'utilisation

Lien : [document 1/2, page 1](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724)

Ce diagramme montre qui interagit avec le dispositif et à quelles fonctions chacun a accès. Le système s'appelle *Dispositif de démarrage biométrique de la moto*.

#### Acteurs

| Acteur | Description |
|---|---|
| Conducteur autorisé | Personne autorisée à conduire la moto. |
| Propriétaire | Cas particulier de conducteur autorisé : il hérite de tous ses cas d'utilisation (généralisation). |
| Agent de sécurité | Surveille l'historique et les alertes. |
| Administrateur | Gère les utilisateurs, les empreintes et les équipements. |

#### Cas d'utilisation

| Cas d'utilisation | Acteur |
|---|---|
| Démarrer la moto | Conducteur autorisé, et donc aussi le propriétaire |
| Arrêter la moto | Conducteur autorisé, et donc aussi le propriétaire |
| S'authentifier par empreinte | Aucun acteur direct : inclus dans *Démarrer la moto* |
| Vérifier l'autorisation | Aucun acteur direct : inclus dans *Démarrer la moto* |
| Déclencher l'alarme | Aucun acteur direct : extension de *S'authentifier par empreinte* |
| Consulter l'historique | Agent de sécurité |
| Consulter les alertes | Agent de sécurité |
| Enregistrer les empreintes | Administrateur |
| Gérer les utilisateurs | Administrateur |
| Configurer les équipements | Administrateur |

#### Relations

| Relation | Source | Cible | Sens |
|---|---|---|---|
| Généralisation | Propriétaire | Conducteur autorisé | Le propriétaire est un conducteur autorisé particulier. |
| «include» | Démarrer la moto | S'authentifier par empreinte | Chaque démarrage passe par l'authentification. |
| «include» | Démarrer la moto | Vérifier l'autorisation | Chaque démarrage passe par la vérification de l'autorisation. |
| «extend» `[3 échecs consécutifs]` | Déclencher l'alarme | S'authentifier par empreinte | L'alarme ne se déclenche qu'après trois échecs consécutifs. |

#### Lecture du diagramme

Le conducteur autorisé démarre et arrête la moto. Le propriétaire est un conducteur autorisé particulier (généralisation), il hérite donc de ces deux cas. « Démarrer la moto » inclut toujours l'authentification par empreinte et la vérification de l'autorisation. « Déclencher l'alarme » étend l'authentification, car il n'arrive qu'après trois échecs consécutifs. L'agent de sécurité consulte l'historique et les alertes. L'administrateur enregistre les empreintes, gère les utilisateurs et configure les équipements.

### 6.2 Le diagramme de classes

Lien : [document 1/2, page 2](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724)

Ce diagramme décrit l'organisation interne du dispositif : les classes, leurs attributs, leurs méthodes et les relations entre elles. Je propose les classes suivantes :

1. `Utilisateur` : propriétaire, conducteurs autorisés, agent de sécurité et administrateur ;
2. `DonneeBiometrique` : gabarit d'une empreinte de référence ;
3. `LecteurBiometrique` : capture de l'empreinte ;
4. `UniteCentrale` : vérification de l'empreinte et de l'autorisation, décision de démarrage, compteur d'échecs ;
5. `Moto` : informations sur la moto protégée ;
6. `RelaisDemarrage` : commande du circuit d'allumage ;
7. `Alarme` : alerte en cas de tentatives frauduleuses ;
8. `CapteurContact` : détection de la mise et de la coupure du contact ;
9. `Evenement` : démarrage, refus, alarme ou arrêt, horodaté ;
10. `BaseDeDonnees` : base embarquée qui fournit les gabarits et stocke les événements.

Quatre énumérations fixent les valeurs possibles (`RoleUtilisateur`, `TypeEvenement`, `DecisionDemarrage`, `EtatRelais`). L'interface `EnregistreurArret` sert à enregistrer l'arrêt : l'unité centrale la réalise et le capteur de contact l'utilise.

Dans le diagramme, les classes principales sont en bleu, les équipements en vert, l'événement en rose, la base de données en gris et les énumérations en jaune.

#### Détail des classes

| Classe | Attributs | Méthodes |
|---|---|---|
| `Moto` | `- id : UUID`<br>`- immatriculation : String`<br>`- marque : String` | aucune |
| `Utilisateur` | `- id : UUID`<br>`- nom : String`<br>`- role : RoleUtilisateur` | aucune |
| `DonneeBiometrique` | `- gabarit : String`<br>`- doigt : String` | `+ correspondA(e) : Boolean` |
| `LecteurBiometrique` | `- id : UUID` | `+ capturerEmpreinte() : DonneeBiometrique` |
| `UniteCentrale` | `- compteurEchecs : Integer` | `+ reveiller() : void`<br>`+ verifierEmpreinte(e) : Boolean`<br>`+ verifierAutorisation(idU) : Boolean`<br>`+ incrementerCompteur() : void`<br>`+ reinitialiserCompteur() : void`<br>`+ enregistrerArret() : void`<br>`+ enrolerEmpreinte(idU) : void` |
| `CapteurContact` | `- contactMis : Boolean` | `+ detecterContact() : Boolean` |
| `RelaisDemarrage` | `- etat : EtatRelais` | `+ fermer() : void`<br>`+ ouvrir() : void` |
| `Alarme` | `- active : Boolean` | `+ activer() : void`<br>`+ desactiver() : void` |
| `Evenement` | `- id : UUID`<br>`- horodatage : DateTime`<br>`- type : TypeEvenement`<br>`- decision : DecisionDemarrage`<br>`- motifRefus : String` | aucune |
| `BaseDeDonnees` | `- emplacement : String` | `+ rechercherGabarits(idMoto) : DonneeBiometrique[*]`<br>`+ enregistrer(e : Evenement) : void` |

#### Interface

| Interface | Méthode | Réalisée par | Utilisée par |
|---|---|---|---|
| «interface» `EnregistreurArret` | `+ enregistrerArret() : void` | `UniteCentrale` | `CapteurContact` («use») |

#### Énumérations

| Énumération | Valeurs |
|---|---|
| `RoleUtilisateur` | `PROPRIETAIRE`, `CONDUCTEUR_AUTORISE`, `AGENT_SECURITE`, `ADMINISTRATEUR` |
| `TypeEvenement` | `DEMARRAGE`, `REFUS`, `ALARME`, `ARRET` |
| `DecisionDemarrage` | `AUTORISE`, `REFUSE` |
| `EtatRelais` | `OUVERT`, `FERME` |

#### Relations et multiplicités

| Classe A | Mult. A | Relation | Mult. B | Classe B | Type |
|---|:---:|---|:---:|---|---|
| `Utilisateur` | 1 | empreintes de référence | 1..* | `DonneeBiometrique` | Composition (losange plein côté `Utilisateur`) |
| `Utilisateur` | 1..* | est autorisé à conduire | 0..* | `Moto` | Association |
| `Utilisateur` | 0..* | se présente | 0..* | `LecteurBiometrique` | Association |
| `LecteurBiometrique` | 1 | transmet | 1 | `UniteCentrale` | Association |
| `UniteCentrale` | 1 | équipe | 1 | `Moto` | Association |
| `UniteCentrale` | 1 | commande | 1 | `RelaisDemarrage` | Association |
| `UniteCentrale` | 1 | déclenche | 1 | `Alarme` | Association |
| `UniteCentrale` | 1 | consulte et enregistre | 1 | `BaseDeDonnees` | Association |
| `UniteCentrale` | 1 | crée | 0..* | `Evenement` | Association |
| `BaseDeDonnees` | 1 | stocke | 0..* | `Evenement` | Association |
| `Evenement` | 0..* | concerne | 0..1 | `Utilisateur` | Association |
| `CapteurContact` | 1 | signale l'arrêt | 1 | `UniteCentrale` | Association |
| `UniteCentrale` | | réalise | | `EnregistreurArret` | Réalisation (pointillés, flèche creuse) |
| `CapteurContact` | | «use» | | `EnregistreurArret` | Dépendance (pointillés) |

#### Pourquoi une seule composition

Une empreinte de référence n'a pas de sens sans l'utilisateur à qui elle appartient : si on supprime l'utilisateur, ses gabarits disparaissent avec lui. C'est pour cela que j'ai mis une composition entre `Utilisateur` et `DonneeBiometrique`. La moto, les équipements et les événements existent chacun de leur côté, je les ai donc reliés par de simples associations. Un événement reste dans l'historique même si l'utilisateur concerné est supprimé, d'où la multiplicité 0..1.

#### Lecture du diagramme

- Un utilisateur possède une ou plusieurs empreintes de référence (composition 1 vers 1..*) et peut être autorisé à conduire zéro ou plusieurs motos. Chaque moto est équipée d'une unité centrale (1 vers 1).
- Le lecteur capture l'empreinte et la transmet à l'unité centrale, qui va chercher les gabarits dans la base de données.
- L'unité centrale commande le relais, déclenche l'alarme après trois échecs et crée les événements, que la base de données stocke. Un événement concerne zéro ou un utilisateur, car un refus peut venir d'une empreinte inconnue.
- Le capteur de contact signale l'arrêt à l'unité centrale, qui l'enregistre.

### 6.3 Le diagramme de séquence

Lien : [document 2/2, page 1](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/edit?invitationId=inv_1a24f833-6143-46dd-8b40-6e872f639b06)

Ce diagramme suit dans l'ordre les échanges entre le conducteur et les objets du dispositif, de la mise du contact jusqu'à l'arrêt. Le cadre `alt` sépare les deux cas. Si l'empreinte est valide et le conducteur autorisé, le compteur revient à zéro, le relais se ferme, puis le démarrage et l'arrêt sont enregistrés. Sinon, le démarrage est refusé, le compteur augmente et le refus est enregistré. Le cadre `opt` déclenche l'alarme au troisième échec consécutif.

Notation : les messages synchrones sont en flèche pleine, les signaux du conducteur en flèche ouverte et les retours en pointillés. L'unité centrale garde une barre d'activation depuis son réveil jusqu'à la fin du scénario.

Lignes de vie : `Conducteur` (acteur), `:CapteurContact`, `:LecteurBiometrique`, `:UniteCentrale`, `:BaseDeDonnees`, `:RelaisDemarrage`, `:Alarme`.

#### Phase commune : réveil et authentification

| N° | Émetteur | Destinataire | Message | Type |
|:---:|---|---|---|---|
| 1 | Conducteur | :CapteurContact | `metLeContact()` | Signal |
| 2 | :CapteurContact | :UniteCentrale | `reveiller()` | Synchrone |
| 3 | Conducteur | :LecteurBiometrique | `poseSonDoigt()` | Signal |
| 4 | :LecteurBiometrique | :LecteurBiometrique | `capturerEmpreinte()` | Auto-appel |
| 5 | :LecteurBiometrique | :UniteCentrale | `verifierEmpreinte(e)` | Synchrone |
| 6 | :UniteCentrale | :BaseDeDonnees | `rechercherGabarits(idMoto)` | Synchrone |
| 7 | :BaseDeDonnees | :UniteCentrale | gabarits | Retour |
| 8 | :UniteCentrale | :UniteCentrale | `verifierAutorisation(idU)` | Auto-appel |

#### Cadre `alt` : `[empreinte valide et conducteur autorisé]`

| N° | Émetteur | Destinataire | Message | Type |
|:---:|---|---|---|---|
| 9 | :UniteCentrale | :UniteCentrale | `reinitialiserCompteur()` | Auto-appel |
| 10 | :UniteCentrale | :RelaisDemarrage | `fermer()` | Synchrone |
| 11 | :RelaisDemarrage | :UniteCentrale | relais fermé | Retour |
| 12 | :UniteCentrale | :BaseDeDonnees | `enregistrer(DEMARRAGE)` | Synchrone |
| 13 | :BaseDeDonnees | :UniteCentrale | ok | Retour |
| 14 | :UniteCentrale | Conducteur | démarrage autorisé (voyant vert) | Signal |
| 15 | Conducteur | :CapteurContact | `coupeLeContact()` | Signal |
| 16 | :CapteurContact | :UniteCentrale | `enregistrerArret()` | Synchrone |
| 17 | :UniteCentrale | :RelaisDemarrage | `ouvrir()` | Synchrone |
| 18 | :RelaisDemarrage | :UniteCentrale | relais ouvert | Retour |
| 19 | :UniteCentrale | :BaseDeDonnees | `enregistrer(ARRET)` | Synchrone |
| 20 | :BaseDeDonnees | :UniteCentrale | ok | Retour |

#### Cadre `alt`, branche sinon : `[empreinte invalide ou conducteur non autorisé]`

| N° | Émetteur | Destinataire | Message | Type |
|:---:|---|---|---|---|
| 21 | :UniteCentrale | Conducteur | démarrage refusé (voyant rouge) | Signal |
| 22 | :UniteCentrale | :UniteCentrale | `incrementerCompteur()` | Auto-appel |
| 23 | :UniteCentrale | :BaseDeDonnees | `enregistrer(REFUS)` | Synchrone |
| 24 | :BaseDeDonnees | :UniteCentrale | ok | Retour |

Cadre `opt` imbriqué dans cette branche : `[compteurEchecs = 3]`

| N° | Émetteur | Destinataire | Message | Type |
|:---:|---|---|---|---|
| 25 | :UniteCentrale | :Alarme | `activer()` | Synchrone |
| 26 | :UniteCentrale | :BaseDeDonnees | `enregistrer(ALARME)` | Synchrone |
| 27 | :BaseDeDonnees | :UniteCentrale | ok | Retour |

Une note du diagramme précise que chaque événement est horodaté par l'horloge interne et stocké dans la base embarquée.

### 6.4 Le diagramme d'activité

Lien : [document 2/2, page 2](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/edit?invitationId=inv_1a24f833-6143-46dd-8b40-6e872f639b06)

Ce diagramme montre l'enchaînement des opérations, de la mise du contact jusqu'à la décision finale, puis jusqu'à l'arrêt.

> **NB :** le dispositif repose sur une structure conditionnelle à deux niveaux. Le premier niveau confirme que l'empreinte est valide ; le second vérifie que le conducteur a le droit de démarrer cette moto.

#### Tronc commun

1. Nœud initial (●).
2. Mettre le contact.
3. Nœud de fusion (◇), où reviennent les nouvelles tentatives.
4. Présenter le doigt sur le lecteur.
5. Capturer l'empreinte.
6. Comparer avec les empreintes de référence (base de données).
7. Décision de niveau 1, *empreinte valide ?* : `[oui]` mène au niveau 2, `[non]` mène à la branche de refus.
8. Décision de niveau 2, *conducteur autorisé pour cette moto ?* : `[oui]` mène à la branche de démarrage, `[non]` mène à la branche de refus.

#### Branche de démarrage (les deux contrôles réussissent)

1. Remettre le compteur d'échecs à zéro.
2. Fermer le relais de démarrage.
3. Enregistrer le démarrage.
4. Démarrer et rouler.
5. Couper le contact (arrêt).
6. Ouvrir le relais (moto reverrouillée).
7. Enregistrer l'arrêt.
8. Nœud final (◉).

#### Branche de refus (l'un des deux contrôles échoue)

1. Nœud de fusion des deux `[non]`.
2. Refuser le démarrage (circuit maintenu ouvert).
3. Enregistrer la tentative refusée.
4. Incrémenter le compteur d'échecs.
5. Décision *nombre d'échecs consécutifs ?*
   - `[échecs < 3]` : nouvelle tentative, retour au nœud de fusion placé avant « Présenter le doigt sur le lecteur » ;
   - `[échecs = 3]` : déclencher l'alarme, enregistrer l'alarme, puis nœud final (◉).

#### Lecture du diagramme

Si l'un des deux contrôles échoue, le démarrage est refusé, la tentative est enregistrée et le compteur d'échecs augmente. Le conducteur peut réessayer tant qu'il a moins de trois échecs consécutifs ; au troisième, l'alarme se déclenche.

Si les deux contrôles réussissent, le compteur revient à zéro, le relais se ferme et le démarrage est enregistré. Quand le contact est coupé, le relais s'ouvre et l'arrêt est enregistré : la moto est de nouveau protégée.

### 6.5 Le diagramme de composants

Lien : [document 1/2, page 3](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724)

Le projet mélange des équipements physiques et des modules logiciels. J'ai donc organisé le diagramme de composants en quatre couches, et il montre les dépendances entre ces couches plutôt qu'entre chaque composant. Chaque composant porte le symbole UML habituel : un rectangle avec deux petits rectangles sur le côté gauche.

| Couche | Composants | Interaction avec les autres couches |
|---|---|---|
| Gestion | Interface web d'administration, module de rapport (historique, alertes) | «utilise» la couche de traitement (consultation de l'historique et des alertes, gestion des utilisateurs) et «accède aux données». |
| Traitement | Reconnaissance d'empreinte digitale, contrôle du démarrage, détecteur d'arrêt, gestion de l'alarme | «pilote» la couche d'équipement / matériel (lecture de l'empreinte, commande du relais, alarme) et «accède aux données» (gabarits, événements). |
| Équipement / matériel | Lecteur biométrique, relais de démarrage, capteur de contact, alarme sonore | Reçoit les ordres de la couche de traitement et lui renvoie les mesures. |
| Données | Base de données embarquée | Sert les deux couches logicielles. Le matériel n'y accède jamais directement. |

#### Dépendances représentées

| Source | Dépendance | Cible |
|---|---|---|
| Couche de gestion | «utilise» | Couche de traitement |
| Couche de traitement | «pilote» | Couche d'équipement / matériel |
| Couche de gestion | «accède aux données» | Couche de données |
| Couche de traitement | «accède aux données» | Couche de données |

Chaque couche logicielle dépend seulement de la couche juste en dessous et de la couche des données. Avec ce découpage, on peut remplacer un équipement ou faire évoluer l'interface d'administration sans toucher aux autres couches.

## 7. Limites et précautions

Voici les précautions que j'ai prises en compte dans la conception :

- Sécurité du pilote : le relais ne s'ouvre que contact coupé et moto à l'arrêt, jamais pendant que la moto roule.
- Énergie : contact coupé, le dispositif est en veille et se réveille à la mise du contact. Le relais est ouvert par défaut, donc si on débranche la batterie, la moto reste bloquée.
- Fonctionnement hors réseau : les gabarits sont stockés dans le boîtier et une horloge interne horodate les événements.
- Secours : si le lecteur tombe en panne ou si le conducteur a le doigt blessé, l'administrateur enregistre une autre de ses empreintes.
- Anti-contournement : le boîtier est scellé et le câblage passe par l'allumage pour rendre difficile le court-circuit du relais. En revanche, le dispositif n'empêche pas de pousser la moto à la main.
- Environnement : le lecteur est étanche (indice IP65), il résiste à la pluie et à la poussière.

## 8. Bonus

> *Une chambre d'hôtel et son petit déjeuner coûtent 160 euros au total ; le petit déjeuner coûte 120 euros de moins que la chambre. Quel est le prix de chacun des composants ?*

Les deux composants sont la chambre et le petit déjeuner. Je note *c* le prix de la chambre et *p* celui du petit déjeuner, en euros. L'énoncé donne deux équations :

- la somme des deux prix : *c* + *p* = 160 ;
- l'écart entre les deux : *p* = *c* − 120.

En remplaçant *p* dans la première équation : *c* + (*c* − 120) = 160, donc 2*c* = 280 et *c* = 140. On en déduit *p* = 140 − 120 = 20.

| Composant | Prix |
|---|---:|
| Chambre | **140 €** |
| Petit déjeuner | **20 €** |

Vérification : 140 + 20 = 160 €, et le petit déjeuner coûte bien 140 − 120 = 20 €, soit 120 € de moins que la chambre.

## 9. Récapitulatif des liens par diagramme

J'ai regroupé les diagrammes en deux documents Lucidchart de plusieurs pages, auxquels s'ajoute le schéma de fonctionnement.

| Diagramme | Document | Page | Lien de commentaire | Lien direct |
|---|---|:---:|---|---|
| Cas d'utilisation | Document 1/2 | 1 | [Commenter](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724) | [Voir](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/view) |
| Classes | Document 1/2 | 2 | [Commenter](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724) | [Voir](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/view) |
| Composants | Document 1/2 | 3 | [Commenter](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/edit?invitationId=inv_57c12346-438e-4279-b10b-3049b31d7724) | [Voir](https://lucid.app/lucidchart/b6ec0705-676d-44bb-8c7d-d67a33b6af21/view) |
| Séquence | Document 2/2 | 1 | [Commenter](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/edit?invitationId=inv_1a24f833-6143-46dd-8b40-6e872f639b06) | [Voir](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/view) |
| Activité | Document 2/2 | 2 | [Commenter](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/edit?invitationId=inv_1a24f833-6143-46dd-8b40-6e872f639b06) | [Voir](https://lucid.app/lucidchart/4bee632f-d562-4324-ad42-167a6213a726/view) |
| Schéma de fonctionnement | Schéma | 1 | [Commenter](https://lucid.app/lucidchart/fe3ad36d-08e3-4981-94c6-2c878127d300/edit?invitationId=inv_527de28b-1537-4704-a441-bff79ca05398) | [Voir](https://lucid.app/lucidchart/fe3ad36d-08e3-4981-94c6-2c878127d300/view) |

Hortis HOUENOU, GMM2, ENSGMM (UNSTIM), novembre 2026.
