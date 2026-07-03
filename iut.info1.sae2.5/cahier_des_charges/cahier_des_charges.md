*Ce document est une structure de base, classique pour rédiger un cahier des charges. Elle est un peu différente de celle vue en séance. Elle n’est pas tout à fait standard non plus en couvrant davantage d’éléments qu’un cahier des charges normal (en particulier le Gantt est fait plus tard normalement, à part ses jalons).
Tout ce qui est en italique doit être remplacé. Chaque section doit contenir au moins un paragraphe (même une section qui contient une sous-section). Certaines choses sont à imaginer, en se documentant un minimum pour être réaliste.*

<img src=../pictures/LOGO_PRINCIPAL_IUT_NANTES_CMJN.png alt="IUT Nantes" width="200"/>

# Cahier des charges fonctionnel - *CAS_D_ETUDE*

## Entête

- Groupe de TD : 1
- Date de démarrage : 10/06/2026
- Version : *1.0*
- Destinataire : *AIME Xavier*


| Nom           | Prénom     | mail                                      |
| ------------- | ----------- | ----------------------------------------- |
| *Pissot*      | *Clément*  | *clement.pissot@etu.univ-nantes.fr*       |
| *Bernon*      | *Timothée* | *timothee.bernon@etu.univ-nantes.fr*      |
| *Laurent*     | *Arthur*    | *arthur.laurent5@etu.univ-nantes.fr*      |
| *Chamsiddine* | *Abdullah*  | *abdullah.chamsiddine@etu.univ-nantes.fr* |

# Définition:

   **ERP** (`Enterprise Resource Planning `) :
   * C’est un logiciel qui centralise et organise les principales fonctions d’une entreprise, comme la comptabilité, les achats, les stocks, les RH ou la production.

   * À quoi ça sert
Un ERP sert à avoir une base de données unique et une vision commune pour plusieurs services. 
  * Cela évite les doublons, améliore le suivi et aide à prendre de meilleures décisions.

  **SaaS** (`Software as a Service`):

  * c’est un logiciel accessible en ligne, sans installation sur ton ordinateur. 
  * Le fournisseur héberge, maintient et met à jour le logiciel pour toi, et tu y accèdes généralement via un navigateur avec un abonnement.
## Concurente Pastria:

  - **saasfood**: ARP pour artisans-commerçants, dont les pâtissiers, avec gestion de tâches, commandes et production : https://www.saasfood.fr/

  - **procake** : logiciel de gestion pour pâtissiers, avec coûts de revient, commandes et clients : https://www.procake.io/fr

  - **logibake** : logiciel de gestion boulangerie-pâtisserie avec fiches techniques, coûts, traçabilité et étiquetage: https://www.logibake.com/fr
  
  - **komia**: logiciel pour boulangerie et pâtisserie avec plannings, stocks, marges et HACCP.  https://www.komia.io/
## 1. Présentation générale du problème

### 1.1 Projet

Le projet consiste à concevoir deux modules pour **Pastria**, un SaaS (`Software as a Service`) ERP destiné aux artisans pâtissiers professionnels. Ces modules doivent couvrir le cycle d'une prestation traiteur, depuis la composition d'un menu jusqu'à la facturation du client. Le travail demandé correspond à la réalisation d'un cahier de charges fonctionnel pour un potentiel préparation d’une future développent.
Les deux modules étudiés sont :

- **Module 1 : Gestion des prestations traiteur** ;
- **Module 2 : Facturation artisan**.

le produit devra s'integrer au fonctionnalité qui existe déjà comme la gestion des recettes, stoks,fourniseur et module HACCP.

le ERP a etait développée en PHP/Laravel avec un frontend React (via Inertia.js) et Tailwind CSS. La base de données est MySQL en production et SQLite en mémoire pour les tests. L'architecture est multi-tenant pour que chaque artisan ne doit voir que ses propres donnés.

#### 1.1.1 Finalités

Les objectifs principaux que nous avons retenus sont les suivants :

1. **Réduire la charge administrative** du pâtissier-traiteur en centralisant la gestion des clients, prestations, devis, factures et paiements dans un seul outil.
2. **Sécuriser la conformité réglementaire**, notamment pour les allergènes, la facturation française, la facturation électronique et le RGPD.
3. **Améliorer la maîtrise économique** d'une prestation en calculant automatiquement les coûts matière, les prix de vente et la marge.
4. **Renforcer la traçabilité** entre recettes, stocks, allergènes, mouvements de stock et documents commerciaux.
5. **Préparer l'évolution de Pastria** vers un ERP plus complet, capable de couvrir à la fois la production culinaire, la gestion commerciale et la conformité métier.

#### 1.1.2 Espérance de retour sur investissement

Le retour sur investissement attendu ne se limite pas à un gain financier immédiat. L'intérêt principal est d'augmenter la valeur de Pastria pour ses abonnés. En ajoutant la partie traiteur et la facturation, l'artisan aurait moins besoin d'utiliser plusieurs outils séparés.

- moins de temps passé à créer manuellement les devis et factures ;
- moins d'erreurs de calcul sur les quantités, les coûts et la TVA ;
- moins de risques de non-conformité sur les mentions obligatoires et les allergènes ;
- meilleure vision de la marge par prestation ;
- meilleure relation client grâce au suivi des statuts de devis, factures et paiements.

Pour Pastria, ces modules peuvent aussi apporter plusieurs bénéfices :

- enrichissement de l'offre fonctionnelle et les PUB ;
- augmenter sa visiblilité
- réduction du risque de perte de clients vers des ERP concurrents plus complets.


### 1.2 Contexte

Pastria couvre déjà les fiches techniques, les coûts matière, les conversions, la gestion des stocks, les fournisseurs et le HACCP. Le projet se situe donc dans une logique d'extension. Il ne s'agit pas de remplacer l'existant, mais de rénover Pastria pour qu'il surpasse ses concurrences pour devoir avoir des fonctionnalités que les autres concurrences ne proposent pas.

Pastria couvre déja les fonctionnalitées:

1) La gestion des recettes (Création de fiches techniques, calcul des coûts matière, conversion de moules, outils liés aux gélifiants).
2) La gestion des stocks, fournisseurs, Expéditions, Chef à domicile.
3) Un module HACCP complet (Suivi des températures, procédures de nettoyage, journaux d’incidents, analyse organoleptique).

mais il va falloir rajoutes les deux modules  pour diversifier les fonctionnalités et qu'il se demarque des autres
#### 1.2.1 Situation du projet par rapport aux autres projets de l’entreprise


Ce projet correspond a un nouvelle depart, une nouvelle aire pour `Pastria`.

C'est un projet qui doit aboutir pour sa prosperite, il n'a pas pour but de rivalise avec les autre concurrent mais de les surpasse pour qu'il devient le seul et l'unique choix que on pense en premier lors que on cherche un `ERP` pour la pâtisserie.

Avec les modules traiteur et facturation, Pastria pourrait accompagner l'artisan de la préparation de l'offre jusqu'au paiement final.

Il nous semble donc plus prioritaire que de simples améliorations d'interface, Il touche directement la valeur du produit, la fidélisation des utilisateurs et la conformité réglementaire.

De ce fait l'aboutissement de ce projet dois passé avant tous les autre c'est notre bouteille d'oxygene.



#### 1.2.2 Études déjà effectuées

(*regarde tout les emp a destination des metier de boufe ou pareille de logiciel de facturation*)

Pastria possede dans son arsenal des options repartie en plusieur branche comme  :
  Pour que l'analyse soit plus claire, nous les avons regroupés en trois familles :

| Famille | Exemples | Apport pour l'étude |
| --- | --- | --- |
| Gestion traiteur | FTBE Traiteur, Gestion-Traiteur, Melba | Suivi des commandes, menus, production et prestations |
| Facturation / CRM | Henrri, Abby, Facture.net, Pennylane, Sellsy, Axonaut | Devis, factures, paiements, clients, Factur-X |
| Cuisine / HACCP / stocks | Koust, YouMeal, Traqfood, Eezytrace, Easilys f&b | Coûts, stocks, allergènes, traçabilité, hygiène |

Le but de Pastria serait donc de réunir ces trois dimensions dans un même outil.

#### 1.2.4 Suites prévues

(*maj ou autre fonctionaliter que l'on pourra rajouter par la suite*)*
dans le cas ou sa sera d'autre fonctionnaliter que on peux rajouter a l'avenir:
On peux rajouter les fonctionnalites que les autres concurents possedent et que nous on a pas comment :

  - Gestion des consommables : qui 
  - Planning du personnel
  - IA intégrée
  - optimisation des horaires de travail
  - Fidélité client
  - recrutement d'equipe avec aide ia

Mais aussi voire plus loin avec des fonctionnaliés que on ne trouve pas dans le domaine comme :
  - Adaptation des quantités : Adapter automatiquement une recette selon le nombre de parts ou la taille du moule.

  - Seuils minimum de stock : Déclencher une alerte quand un ingrédient devient insuffisant.

  - Gestion des DLC / DDM : Suivre les dates limites pour éviter les produits périmés et prevenir quand il reste 5 jours.

  - Relevés de température numériques : Enregistrer les températures des enceintes froides et chaudes.

  - Alertes sanitaires : Alerter en cas de température non conforme, DLC dépassée ou nettoyage oublié.

  - Suivi RH : permet de suivre les heures travaillées, les heures planifiées et certains indicateurs RH.

  - Paiement en ligne 

  - Espace client : Permettre au client de suivre ses commandes, factures et devis.

  - Boites de Dialogue : une boite qui permettre au client de propose des recettes que on peut potentielle rajouter dans le menu.


Mais dans le cas où le cahier de charge est fini, on passera à la mise en œuvre:

1. validation par une reunion au pres de tous les equipes 
2. découpage et repartitions des taches pour la réalisations
3. réalisation d'un prototype ;
4. tests fonctionnels et réglementaires ;
5. démonstration du prototype ;
6. préparation d'une future mise en production.

#### 1.2.5 Nature des prestations demandées

Dans ce WP0, notre travail porte surtout sur :

- analyse du besoin ;
- identification des fonctions de service et de contrainte ;
- modélisation des entités métier ;
- proposition de solution fonctionnelle ;
- décomposition des tâches ;
- estimation des coûts ;
- analyse des risques à la réalisation ;
- analyse des défaillances possibles ;
- proposition d'un planning prévisionnel.

#### 1.2.6 Parties concernées par le déroulement du projet et ses résultats (demandeurs, utilisateurs)

Un tableau qui représente les Parties concernée, leur rôle et leur attente.

| Partie concernée | Rôle dans le projet | Attentes principales |
| --- | --- | --- |
| Artisan pâtissier-traiteur | Utilisateur final | Gagner du temps, éviter les erreurs, produire des documents conformes |
| Client final de l'artisan | Bénéficiaire indirect | Recevoir un devis clair, une facture correcte et des informations allergènes fiables |
| Équipe SAE 2.5 | Équipe d'étude | Produire un cahier des charges cohérent et exploitable |
| Future équipe de développement | MOE future | Comprendre clairement les fonctions à prototyper |
| Enseignants R210-GPI | Encadrement / évaluation | Vérifier la maîtrise des outils de gestion de projet |
| Pastria | Demandeur fictif / entreprise support | Étendre la valeur fonctionnelle de l'ERP |

#### 1.2.7 Caractère confidentiel s'il y a lieu

Le projet touche à des données sensibles pour une entreprise : clients, devis, factures, prix, marges, paiements et coordonnées. Ces informations doivent donc rester confidentielles. 

un artisan ne doit jamais pouvoir consulter les données d'un autre artisan.

Ainsi, les données personnelles des clients seront confidentielles seulement les clients peuvent avoir accès à leur donnée a eu et non à ce des autres.

Et pour les recettes, elles seront aussi confidentielles pour garde sa prospérité face ou autre concurrent

Et pour les recettes proposent par les clients, ils seront confidentiels à leur demande



### 1.3 Énoncé du besoin

*(finalités du produit pour le futur utilisateur tel que prévu par le demandeur)*
*(ce dont a besoin le client)
Le besoin principal peut se résumer simplement : le pâtissier-traiteur veut éviter de passer d'un logiciel à l'autre pour gérer une prestation. Il doit pouvoir partir de ses recettes existantes, construire un menu, adapter les quantités au nombre de convives, calculer ses coûts, préparer les achats, vérifier les allergènes, créer un devis, le faire signer, le transformer en facture et suivre le paiement.

Mais également, un outil pour gérer l'administratif et aidées pour la gestion des ressources et de la chaine ravitaillement

Les clients auront besoin d'une espace où ils pourront consulter leur activité et une espace d’information, toutes les informations concernant leur besoin.

Et un service qui pourra répondre à leur besoin
 

### 1.4 Environnement du produit recherché

#### 1.4.1 Listes exhaustives des éléments et contraintes 

| Élément | Description | Contraintes associées |
| --- | --- | --- |
| Artisan pâtissier-traiteur | Utilisateur principal du module | Interface simple, rapide, adaptée à un usage professionnel |
| Client particulier | Client final non professionnel | Données personnelles à protéger, devis compréhensible |
| Client professionnel | Entreprise cliente | SIRET, TVA intracommunautaire, adresse, documents conformes |
| Recettes Pastria | Base existante de fiches techniques | Réutilisation obligatoire, calcul fiable des quantités |
| Ingrédients | Données utilisées pour coûts, stocks et allergènes | Unités, prix, stocks, allergènes, fournisseurs |
| Stock | Quantités disponibles | Déduction automatique et traçabilité des mouvements |
| Fournisseurs | Sources d'approvisionnement | Proposition d'achat selon disponibilité/prix |
| Documents commerciaux | Devis, factures, avoirs | Numérotation, immutabilité, PDF, Factur-X |
| Réglementation | Fiscalité, INCO, RGPD | Conformité obligatoire |
| Infrastructure SaaS | Laravel, React, MySQL, multi-tenant | Sécurité, isolation, droits d'accès |

#### 1.4.2 Caractéristiques pour chaque élément de l’environnement
Pastria sera utilisée dans un contexte professionnel où l'utilisateur n'a pas toujours beaucoup de temps. Les informations affichées doivent donc être claires et fiables, surtout pour les allergènes, les montants, les marges et la TVA. Une erreur sur ces points peut avoir des conséquences commerciales, réglementaires ou sanitaires.

Les données seront conservées dans la base de l'application. L'accès devra passer par une authentification, et certaines fonctions ne seront disponibles que pour les abonnés.
## 2. Expression fonctionnelle du besoin

*Le __Diagramme de cas d’utilisation__, à priori chaque cas d’utilisation correspond à une fonction. Le diagramme de cas d’utilisation inclut la description détaillée de chaque cas d’utilisation (cf. cours de CO-C).*

*Chaque fonction doit être classée selon différents critères :*

- *coefficient de pondération (de 1 à 5) : selon la valeur, l’importance de la fonction*
- *critère d’appréciation : comment sera apprécié le succès de la réalisation d’une fonction (« doit rendre le résultat correct en moins de x sec. »)*
- *niveau d’un critère d’appréciation (« x de 1 à 3 sec. Acceptables »)*
- *niveau de flexibilité (« 90% dans l’intervalle, 10% à 1 sec. au delà »)*
  *On peut regrouper les fonctions dans le __tableau fonctionnel__ selon ces critères puis détailler chacune des fonctions dans les sous-sections suivantes*

### Acteurs et cas d’utilisation

Le diagramme de cas d’utilisation présente les principales fonctionnalités des deux modules à ajouter dans Pastria.
Nous avons organisé le système en trois parties pour que ce soit plus lisible :

* la partie **Prestation traiteur**, qui sert à créer une prestation, composer un menu, calculer les quantités, gérer l’économat, les allergènes et les sorties de stock ;
* la partie **Devis / Facturation**, qui sert à créer les devis, les envoyer au client, les signer, les convertir en facture, créer des avoirs et suivre les paiements ;
* la partie **Administration et sécurité**, qui regroupe les fonctions liées au profil émetteur, aux droits d’accès, à l’abonnement et à l’isolation des données.

L’acteur principal est l’**artisan pâtissier-traiteur**, car c’est lui qui utilise le plus l’application.
Le **client final** intervient surtout pour consulter et signer un devis.
Les **modules existants de Pastria** interviennent aussi, car les nouveaux modules doivent utiliser les recettes, les stocks, les fournisseurs et les données HACCP déjà présents.
Le **service d’email** sert à envoyer les documents au client.
Le **système de paiement** sert à enregistrer ou vérifier les paiements.
Enfin, l’**administrateur Pastria** intervient pour gérer les accès, les abonnements et les règles de sécurité.

![diagrame](../pictures/diagramme.png)
### 2.1 Fonctions de service et de contrainte

### Acteurs et cas d'utilisation

#### Acteurs principaux

- **Artisan pâtissier-traiteur** : crée les prestations, les devis, les factures et suit les paiements.
- **Client final** : consulte et signe un devis via un lien sécurisé.
- **Administrateur Pastria** : configure les droits, les plans d'abonnement et les paramètres globaux.
- **Système Pastria existant** : fournit les recettes, stocks, fournisseurs et données HACCP.
- **Service email** : envoie les devis et documents commerciaux.

#### Diagramme de cas d'utilisation
 
#### 2.1.1 Fonctions de service principales

*(qui est la raison d’être du produit)*

##### 2.1.1.1 Description et détail

FP1 – Gérer une prestation traiteur

Le système doit permettre à l'artisan de créer, modifier et suivre une prestation traiteur. Une prestation contient notamment le client concerné, le nombre de convives, la date de l'événement, le lieu et les contraintes particulières exprimées par le client.

FP2 – Composer un menu et calculer les coûts

Le système doit permettre d'associer des recettes existantes à différents services (apéritif, entrée, plat, dessert, etc.), d'adapter automatiquement les quantités selon le nombre de convives et de calculer les coûts matière ainsi que les marges associées.

FP3 – Gérer l'économie et les stocks

Le système doit regrouper les ingrédients nécessaires à une prestation, prendre en compte les stocks disponibles et générer les besoins d'approvisionnement. Les mouvements de stock liés à la production doivent également être enregistrés.

FP4 – Assurer la traçabilité des allergènes

Le système doit identifier automatiquement les allergènes présents dans les recettes sélectionnées et fournir une synthèse conforme à la réglementation INCO.

FP5 – Gérer les clients

Le système doit permettre de créer, consulter, modifier et rechercher les clients particuliers et professionnels nécessaires à la gestion commerciale de l'entreprise.

FP6 – Produire et gérer les devis

Le système doit permettre de générer des devis détaillés, de suivre leur état et de les transmettre aux clients.

FP7 – Produire et gérer les factures et avoirs

Le système doit permettre de générer des factures conformes à la réglementation française, au format Factur-X, ainsi que les avoirs associés lorsque cela est nécessaire.

FP8 – Enregistrer et suivre les paiements

Le système doit enregistrer les paiements reçus et mettre à jour automatiquement l'état des factures afin de suivre les créances clients.

##### 2.1.1.2 Critères d’appréciation et les niveaux qui les caractérisent

| Numéro de fonction | Fonction | Pondération (1 à 5) | Critère d'appréciation | Niveau du critère | Niveau de flexibilité |
|-------------------|-----------|---------------------|------------------------|-------------------|----------------------|
| FP1 | Gérer une prestation traiteur | 5 | Création et suivi d'une prestation complète | 100 % des informations enregistrées | Aucune tolérance |
| FP2 | Composer un menu et calculer les coûts | 5 | Exactitude des calculs de quantités, coûts et marges | Écart maximal de 1 % | ± 1 % |
| FP3 | Gérer l'économat et les stocks | 5 | Génération correcte des besoins d'approvisionnement | 100 % conforme aux stocks | Aucune tolérance |
| FP4 | Assurer la traçabilité des allergènes | 5 | Exactitude des allergènes affichés | 100 % des allergènes détectés | Aucune tolérance |
| FP5 | Gérer les clients | 4 | Temps de recherche et de gestion des fiches clients | Moins de 2 secondes | ± 1 seconde |
| FP6 | Produire et gérer les devis | 5 | Génération et suivi des devis | Moins de 5 secondes | ± 2 secondes |
| FP7 | Produire et gérer les factures et avoirs | 5 | Conformité légale des documents générés | 100 % conforme | Aucune tolérance |
| FP8 | Enregistrer et suivre les paiements | 4 | Mise à jour du statut des factures | Temps réel (< 2 s) | ± 1 seconde |

*(Niveaux dont l’obtention est imposée)*

*(Niveaux souhaités mais révisables)*

#### 2.1.2 Fonctions de service complémentaires

*(qui améliorent, facilitent ou complètent le service rendu)*

##### 2.1.2.1 Description et détail

FS1 – Exporter les documents en PDF

Le système doit permettre l'export des devis, factures, avoirs et listes d'économat au format PDF.

FS2 – Importer et exporter les clients au format CSV

Le système doit faciliter la récupération ou la migration des données clients grâce à des fichiers CSV.

FS3 – Fournir un tableau de bord client

Le système doit proposer des indicateurs de suivi tels que le chiffre d'affaires généré par client ou la répartition géographique de la clientèle.

FS4 – Envoyer les devis par courrier électronique

Le système doit permettre l'envoi automatique des devis directement depuis l'application.

FS5 – Permettre la signature électronique des devis

Le client doit pouvoir accepter un devis à travers un lien sécurisé sans avoir besoin de créer un compte.

FS6 – Proposer des recettes adaptées aux contraintes clients

Le système peut suggérer automatiquement des recettes compatibles avec les goûts, allergies ou restrictions alimentaires du client.

FS7 – Proposer les meilleurs fournisseurs

Le système peut recommander les fournisseurs les plus adaptés en fonction des ingrédients nécessaires et des informations déjà présentes dans la base de données.

##### 2.1.2.2 Critères d’appréciation et les niveaux qui les caractérisent

| Numéro de fonction | Fonction | Pondération (1 à 5) | Critère d'appréciation | Niveau du critère | Niveau de flexibilité |
|-------------------|-----------|---------------------|------------------------|-------------------|----------------------|
| FS1 | Exporter les documents en PDF | 3 | Temps de génération | Moins de 5 secondes | ± 2 secondes |
| FS2 | Importer et exporter les clients au format CSV | 3 | Taux de réussite des imports/exports | 95 % minimum | ± 5 % |
| FS3 | Fournir un tableau de bord client | 2 | Temps d'affichage | Moins de 3 secondes | ± 1 seconde |
| FS4 | Envoyer les devis par courrier électronique | 3 | Réussite de l'envoi | 99 % des envois réussis | 95 % minimum |
| FS5 | Permettre la signature électronique des devis | 3 | Validation des signatures | 100 % des signatures enregistrées | Aucune tolérance |
| FS6 | Proposer des recettes adaptées aux contraintes clients | 2 | Pertinence des suggestions | 80 % minimum | ± 10 % |
| FS7 | Proposer les meilleurs fournisseurs | 2 | Pertinence des recommandations | 80 % minimum | ± 10 % |

*(Niveaux dont l’obtention est imposée)*

*(Niveaux souhaités mais révisables)*

#### 2.1.3 Contraintes

| Numéro de fonction | Fonction / Contrainte | Pondération (1 à 5) | Critère d'appréciation | Niveau du critère | Niveau de flexibilité |
|-------------------|----------------------|---------------------|------------------------|-------------------|----------------------|
| FC1 | Respect du RGPD | 5 | Conformité réglementaire | 100 % conforme | Aucune tolérance |
| FC2 | Isolation des données entre artisans (architecture multi-tenant) | 5 | Absence d'accès aux données d'un autre artisan | 100 % sécurisé | Aucune tolérance |
| FC3 | Compatibilité mobile, tablette et ordinateur | 4 | Affichage correct sur tous les supports | 100 % des fonctionnalités accessibles | ± 5 % |
| FC4 | Respect du règlement INCO sur les allergènes | 5 | Conformité réglementaire | 100 % conforme | Aucune tolérance |
| FC5 | Respect du standard Factur-X | 5 | Validation des fichiers générés | 100 % conforme | Aucune tolérance |
| FC6 | Immutabilité des factures émises et devis acceptés | 5 | Impossibilité de modification après validation | 100 % des documents verrouillés | Aucune tolérance |
| FC7 | Gestion des accès selon l'abonnement (feature flags) | 4 | Restriction correcte des fonctionnalités | 100 % des accès contrôlés | Aucune tolérance |
| FC8 | Disponibilité du service | 4 | Taux de disponibilité annuel | 99 % minimum | 98 % acceptable |

*(limitations à la liberté du concepteur-réalisateur)*

## 3. Cadre de réponse

*__Diagramme de classes métiers__ : à base de classes métiers (des concepts indépendants de la programmation, avec des attributs mais sans méthodes, ainsi que des relations entre les concepts sur les agissements des classes métiers les unes sur les autres)*

*Synthèse des jalons : __tables synthétiques des jalons__ du projet.*

Dans cette partie, nous présentons la solution que nous proposons pour répondre au besoin.

Nous avons donc fait un diagramme de classes métiers. Il représente les objets importants du projet Pastria, comme les clients, les prestations traiteur, les devis, les factures ou encore les paiements.
Les classes contiennent seulement des attributs, car ici on reste au niveau métier.

![Diagramme de classes métiers](../pictures/uml.png)

Explication du diagramme

Le diagramme montre que l’élément central est l’artisan pâtissier-traiteur.
C’est lui qui possède ses clients, ses prestations, son profil émetteur et ses documents commerciaux.

Une prestation traiteur est liée à un client. Elle contient plusieurs services de menu, par exemple apéritif, entrée, plat ou dessert. Chaque service utilise une ou plusieurs recettes déjà présentes dans Pastria. Les recettes sont composées d’ingrédients, et ces ingrédients sont liés aux stocks, aux fournisseurs et aux allergènes.

La partie facturation part du devis. Un devis peut être lié à une prestation traiteur. Quand il est accepté, il peut être transformé en facture. Une facture peut ensuite recevoir un ou plusieurs paiements. Si une correction est nécessaire, un avoir peut être créé à partir de la facture.

Le profil émetteur est aussi important, car il fournit les informations de l’entreprise qui doivent apparaître sur les documents commerciaux comme les factures.

### 3.1 *Pour chaque fonction : fonction 1*

#### 3.1.1 Solution proposée

*Tâches à réaliser pour la solution -> __WBS__*

*Description de __scénarios__ (potentiellement avec un Diagramme de séquence)*
![WBS](../pictures/WBS.png)

*__Jalon__ : date à laquelle la fonction doit être livrée.*

Pour cette fonction, nous proposons de créer un espace de gestion des prestations traiteur.
L’artisan pourra créer une prestation en indiquant le client, la date, le lieu, le nombre de convives et les contraintes particulières comme les allergies, les goûts ou les demandes spécifiques.

#### 3.1.3 Part du prix attribué à chaque fonction


### 3.2 *Pour chaque fonction : fonction 2*

#### 3.1 FP1 – Gérer une prestation traiteur
| Niveau | Tâche |
|---|---|
| 1 | Gérer une prestation traiteur |
| 1.1 | Créer le formulaire de prestation |
| 1.2 | Associer un client à la prestation |
| 1.3 | Renseigner la date, le lieu et le nombre de convives |
| 1.4 | Ajouter les contraintes du client |
| 1.5 | Enregistrer et modifier le statut de la prestation |
| 1.6 | Tester la création et la modification d’une prestation |


Scénario nominal :

* L’artisan ouvre le module traiteur.
* Il crée une nouvelle prestation.
* Il choisit ou crée un client.
* Il renseigne les informations de l’événement.
* Il sauvegarde la prestation.
* Le système affiche la prestation dans la liste des prestations.

Jalon : la gestion de base des prestations doit être livrée à la fin du premier lot fonctionnel.

#### 3.1 FP1 – Gérer une prestation traiteur

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Création complète d’une prestation | 100 % des informations importantes enregistrées | Test avec plusieurs prestations différentes |
| Modification d’une prestation | Les informations doivent être modifiables tant que la prestation n’est pas clôturée | Test de modification |
| Association à un client | Chaque prestation doit pouvoir être liée à un client | Vérification dans le scénario de test |

#### 3.1.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle
| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Création complète d’une prestation | 100 % des informations importantes enregistrées | Test avec plusieurs prestations différentes |
| Modification d’une prestation | Les informations doivent être modifiables tant que la prestation n’est pas clôturée | Test de modification |
| Association à un client | Chaque prestation doit pouvoir être liée à un client | Vérification dans le scénario de test |


#### 3.1.3 Part du prix attribué à chaque fonction

Cette fonction représente environ 12 % du coût total, car elle sert de base à tout le module traiteur.
#### 3.2 FP2 – Composer un menu et calculer les coûts

| Niveau | Tâche |
|---|---|
| 1 | Composer un menu et calculer les coûts |
| 1.1 | Créer les services du menu |
| 1.2 | Associer des recettes existantes aux services |
| 1.3 | Adapter les quantités au nombre de convives |
| 1.4 | Calculer le coût matière |
| 1.5 | Calculer le prix de vente |
| 1.6 | Calculer la marge de la prestation |
| 1.7 | Tester les calculs avec plusieurs exemples de menus |

Scénario nominal :

* L’artisan ouvre une prestation traiteur.
* Il ajoute les différents services du menu.
* Il sélectionne les recettes existantes dans Pastria.
* Le système adapte les quantités selon le nombre de convives.
* Le système calcule automatiquement les coûts, le prix de vente et la marge.
* L’artisan vérifie les montants avant de passer au devis.

Jalon : la composition du menu et le calcul des coûts doivent être livrés après la gestion de base des prestations.

#### 3.2.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Association des recettes au menu | Toutes les recettes choisies doivent être liées au bon service | Test avec plusieurs menus différents |
| Adaptation des quantités | Les quantités doivent être adaptées au nombre de convives avec un écart maximal de 1 % | Comparaison avec un calcul manuel |
| Calcul des coûts et marges | Les coûts, prix et marges doivent être cohérents avec les fiches recettes | Test avec des données connues |

#### 3.2.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **15 % du coût total**, car elle contient des calculs importants et dépend directement des recettes déjà présentes dans Pastria.

---

#### 3.3 FP3 – Gérer l’économat et les stocks

| Niveau | Tâche |
|---|---|
| 1 | Gérer l’économat et les stocks |
| 1.1 | Regrouper les ingrédients nécessaires |
| 1.2 | Additionner les quantités utiles pour la prestation |
| 1.3 | Comparer les besoins avec les stocks disponibles |
| 1.4 | Calculer les quantités à commander |
| 1.5 | Générer la liste d’économat |
| 1.6 | Enregistrer les sorties de stock |
| 1.7 | Tester la cohérence entre économat et stock |

Scénario nominal :

* L’artisan valide le menu de la prestation.
* Le système récupère les ingrédients utilisés dans les recettes.
* Le système calcule les quantités nécessaires.
* Le système compare ces quantités avec le stock disponible.
* Le système génère la liste d’économat.
* Après la production, les sorties de stock sont enregistrées.

Jalon : la gestion de l’économat et des stocks doit être livrée après la composition du menu.

#### 3.3.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Liste d’économat complète | Tous les ingrédients nécessaires doivent apparaître | Test avec une prestation complète |
| Prise en compte du stock | Les quantités déjà disponibles doivent être déduites | Comparaison avec le stock initial |
| Sorties de stock | Chaque mouvement doit être lié à une prestation | Vérification de la traçabilité |

#### 3.3.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **13 % du coût total**, car elle fait le lien entre les recettes, les ingrédients, les stocks et la préparation réelle de la prestation.

---

#### 3.4 FP4 – Assurer la traçabilité des allergènes

| Niveau | Tâche |
|---|---|
| 1 | Assurer la traçabilité des allergènes |
| 1.1 | Récupérer les allergènes présents dans les ingrédients |
| 1.2 | Identifier les allergènes présents dans chaque recette |
| 1.3 | Regrouper les allergènes par service du menu |
| 1.4 | Regrouper les allergènes pour toute la prestation |
| 1.5 | Préparer l’information allergènes pour le client |
| 1.6 | Tester les cas avec plusieurs allergènes |

Scénario nominal :

* L’artisan compose un menu pour une prestation.
* Le système récupère les allergènes des recettes sélectionnées.
* Le système affiche les allergènes par service.
* Le système affiche aussi une synthèse complète pour toute la prestation.
* L’artisan peut transmettre ces informations au client.

Jalon : la traçabilité des allergènes doit être livrée avant la génération des documents client.

#### 3.4.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Détection des allergènes | 100 % des allergènes renseignés doivent être affichés | Test avec des recettes contenant plusieurs allergènes |
| Affichage par service | Les allergènes doivent être visibles pour chaque partie du menu | Vérification sur une prestation complète |
| Synthèse client | L’information doit être claire et exploitable pour le client | Relecture manuelle du document généré |

#### 3.4.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **10 % du coût total**, car elle est importante pour la sécurité alimentaire et la conformité réglementaire.

---

#### 3.5 FP5 – Gérer les clients

| Niveau | Tâche |
|---|---|
| 1 | Gérer les clients |
| 1.1 | Créer une fiche client |
| 1.2 | Distinguer un client particulier et un client professionnel |
| 1.3 | Renseigner les informations du client |
| 1.4 | Modifier une fiche client |
| 1.5 | Rechercher un client existant |
| 1.6 | Tester la création, la modification et la recherche d’un client |

Scénario nominal :

* L’artisan ouvre le module client.
* Il crée une nouvelle fiche client.
* Il choisit si le client est un particulier ou un professionnel.
* Il renseigne les informations nécessaires.
* Il sauvegarde la fiche client.
* Le système permet ensuite de retrouver ce client dans une prestation, un devis ou une facture.

Jalon : la gestion des clients doit être livrée avant la création des devis et des factures.

#### 3.5.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Création d’un client | Les informations importantes doivent être enregistrées | Test de création d’un client particulier et professionnel |
| Recherche d’un client | Le résultat doit apparaître en moins de 2 secondes | Test avec plusieurs fiches clients |
| Modification d’un client | Les informations doivent pouvoir être mises à jour | Test de modification d’une fiche client |

#### 3.5.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **8 % du coût total**, car elle est nécessaire pour les prestations, les devis et les factures.

---

#### 3.6 FP6 – Produire et gérer les devis

| Niveau | Tâche |
|---|---|
| 1 | Produire et gérer les devis |
| 1.1 | Créer un devis |
| 1.2 | Associer le devis à un client |
| 1.3 | Ajouter les lignes du devis |
| 1.4 | Calculer les montants HT, TVA et TTC |
| 1.5 | Générer le devis en PDF |
| 1.6 | Envoyer le devis au client |
| 1.7 | Suivre le statut du devis |
| 1.8 | Tester le cycle complet d’un devis |

Scénario nominal :

* L’artisan crée un devis.
* Il sélectionne le client concerné.
* Il ajoute les lignes de détail du devis.
* Le système calcule automatiquement les montants HT, TVA et TTC.
* L’artisan génère le devis en PDF.
* Le devis est envoyé au client.
* Le statut du devis est mis à jour.

Jalon : la création et le suivi des devis doivent être livrés avant la facturation.

#### 3.6.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Création du devis | Le devis doit contenir toutes les informations nécessaires | Test avec plusieurs devis |
| Calcul des montants | Les montants HT, TVA et TTC doivent être exacts | Comparaison avec un calcul manuel |
| Suivi du statut | Le statut du devis doit être correctement mis à jour | Test du passage brouillon, envoyé, accepté ou refusé |

#### 3.6.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **12 % du coût total**, car elle est au centre du cycle commercial entre la prestation et la facture.

---

#### 3.7 FP7 – Produire et gérer les factures et avoirs

| Niveau | Tâche |
|---|---|
| 1 | Produire et gérer les factures et avoirs |
| 1.1 | Convertir un devis accepté en facture |
| 1.2 | Générer un numéro de facture séquentiel |
| 1.3 | Ajouter les mentions obligatoires |
| 1.4 | Calculer les montants HT, TVA et TTC |
| 1.5 | Générer la facture en PDF |
| 1.6 | Générer la facture au format Factur-X |
| 1.7 | Verrouiller la facture après émission |
| 1.8 | Créer un avoir lié à une facture |
| 1.9 | Tester la conformité des factures et avoirs |

Scénario nominal :

* Le devis est accepté par le client.
* L’artisan demande la conversion du devis en facture.
* Le système reprend les informations du devis.
* Le système génère un numéro de facture.
* Le système ajoute les mentions obligatoires.
* Le système génère la facture en PDF et au format Factur-X.
* La facture émise devient non modifiable.
* Si besoin, l’artisan peut créer un avoir lié à cette facture.

Jalon : la production des factures et avoirs doit être livrée après le module devis.

#### 3.7.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Numérotation des factures | Aucune rupture dans la numérotation | Test avec plusieurs factures successives |
| Conformité de la facture | Toutes les mentions obligatoires doivent être présentes | Vérification avec une grille de contrôle |
| Génération Factur-X | Le fichier doit être généré correctement | Test avec un outil de validation adapté |
| Immutabilité | Une facture émise ne doit plus être modifiable | Test de verrouillage après émission |

#### 3.7.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **18 % du coût total**, car elle est complexe et doit respecter des règles réglementaires strictes.

---

#### 3.8 FP8 – Enregistrer et suivre les paiements

| Niveau | Tâche |
|---|---|
| 1 | Enregistrer et suivre les paiements |
| 1.1 | Ajouter un paiement à une facture |
| 1.2 | Renseigner la date du paiement |
| 1.3 | Renseigner le montant payé |
| 1.4 | Renseigner le mode de paiement |
| 1.5 | Calculer le reste à payer |
| 1.6 | Mettre à jour le statut de la facture |
| 1.7 | Tester les paiements partiels et complets |

Scénario nominal :

* L’artisan ouvre une facture.
* Il ajoute un paiement reçu.
* Il indique la date, le montant et le mode de paiement.
* Le système calcule le reste à payer.
* Si la facture est totalement réglée, son statut passe à payée.
* Si elle n’est pas totalement réglée, son statut passe à partiellement payée.

Jalon : le suivi des paiements doit être livré après la production des factures.

#### 3.8.2 Niveau atteint pour chaque critère d’appréciation de cette fonction et modalités de contrôle

| Critère | Niveau attendu | Modalité de contrôle |
|---|---|---|
| Enregistrement d’un paiement | Le paiement doit être lié à la bonne facture | Test avec plusieurs factures |
| Paiement partiel | Le reste à payer doit être correctement calculé | Comparaison avec un calcul manuel |
| Mise à jour du statut | Le statut doit être mis à jour en moins de 2 secondes | Test fonctionnel après ajout du paiement |

#### 3.8.3 Part du prix attribué à chaque fonction

Cette fonction représente environ **7 % du coût total**, car elle complète le cycle de facturation et permet de suivre les règlements clients.
## 4 Prévisions de fiabilité – Gestions des risques

### 4.1 Risques à la réalisation

*__Profils de risques__ pour chaque fonction de service*

| Fonction | Risque principal | Cause possible | Impact sur le projet | Niveau de risque |
|---|---|---|---|---|
| FP1 – Gérer une prestation traiteur | Mauvaise structuration des données d’une prestation | Trop d’informations à gérer : client, date, lieu, convives, contraintes, menu, livraison | Prestation incomplète ou difficile à suivre | Élevé |
| FP2 – Composer un menu et calculer les coûts | Erreur dans le calcul des quantités, coûts ou marges | Mauvaise conversion des recettes ou prix matière incorrect | Devis faux, marge mal calculée, perte financière | Très élevé |
| FP3 – Gérer l’économat et les stocks | Mauvais calcul des besoins d’approvisionnement | Mauvaise liaison entre recettes, ingrédients et stocks | Rupture de stock, surcommande ou mauvaise préparation | Très élevé |
| FP4 – Assurer la traçabilité des allergènes | Oubli ou mauvaise détection d’un allergène | Ingrédients ou recettes mal renseignés | Risque sanitaire et non-conformité réglementaire | Très élevé |
| FP6 – Produire et gérer les devis | Devis incomplet ou incorrect | Mauvaise reprise des prestations, prix, TVA ou conditions | Litige avec le client ou perte de crédibilité | Élevé |
| FP7 – Produire et gérer les factures et avoirs | Facture non conforme ou mauvais format Factur-X | Mauvaise génération du document ou mentions obligatoires absentes | Risque légal, rejet comptable, facture inutilisable | Très élevé |
| FP8 – Enregistrer et suivre les paiements | Statut de paiement incorrect | Paiement non enregistré ou erreur de mise à jour | Mauvais suivi des créances et erreurs comptables | Élevé |
| FS5 – Permettre la signature électronique des devis | Signature non enregistrée ou non sécurisée | Mauvaise gestion du lien sécurisé ou absence de preuve | Contestation possible du devis accepté | Élevé |
### 4.2 Prévision des défaillances

*Table de défaillance pour chaque fonction de service avec un paragraphe commentant chaque défaillance et/ou chaque cause/effet/détection d’importance notable*

Les défaillances les plus critiques concernent surtout les allergènes, la facturation et l’isolation des données.  
Une erreur sur les allergènes peut avoir un impact sanitaire direct pour le client.  
Une erreur sur les factures peut provoquer un problème fiscal ou comptable.  
Enfin, une mauvaise isolation des données peut exposer les informations commerciales d’un artisan à un autre artisan, ce qui poserait un problème de confidentialité et de RGPD.

| Fonction | Défaillance possible | Cause possible | Effet potentiel | Détection possible |
|---|---|---|---|---|
| FP1 – Gérer une prestation traiteur | Une prestation est enregistrée avec des informations manquantes | Formulaire incomplet ou contrôle insuffisant des champs obligatoires | La prestation devient difficile à suivre ou à préparer correctement | Vérification automatique des champs obligatoires avant sauvegarde |
| FP1 – Gérer une prestation traiteur | Mauvais client associé à une prestation | Erreur de sélection ou clients avec des noms proches | Devis ou facture envoyé au mauvais client | Affichage clair du client avant validation |
| FP2 – Composer un menu et calculer les coûts | Mauvais calcul des quantités | Erreur dans l’adaptation au nombre de convives | Quantités trop faibles ou trop élevées pour la prestation | Comparaison avec un calcul manuel sur des cas de test |
| FP2 – Composer un menu et calculer les coûts | Coût matière incorrect | Prix ingrédient mal renseigné ou recette incomplète | Prix de vente faux et marge mal calculée | Contrôle des fiches recettes et test avec données connues |
| FP2 – Composer un menu et calculer les coûts | Marge affichée incorrecte | Mauvais coefficient de marge ou erreur de calcul | L’artisan peut vendre à perte sans s’en rendre compte | Vérification automatique du calcul coût / prix / marge |
| FP3 – Gérer l’économat et les stocks | Liste d’économat incomplète | Ingrédients oubliés dans une recette ou mauvaise liaison recette-ingrédient | L’artisan oublie d’acheter certains ingrédients | Test avec une prestation contenant plusieurs recettes |
| FP3 – Gérer l’économat et les stocks | Mauvaise prise en compte du stock disponible | Stock non mis à jour ou erreur de lecture des quantités | Surcommande ou rupture de stock | Comparaison entre stock avant et après génération de l’économat |
| FP3 – Gérer l’économat et les stocks | Sortie de stock non enregistrée | Oubli de validation ou bug lors de la production | Stock théorique différent du stock réel | Historique des mouvements de stock et contrôle après prestation |
| FP4 – Assurer la traçabilité des allergènes | Allergène non détecté | Ingrédient mal renseigné ou allergène absent de la recette | Risque sanitaire pour le client et non-conformité INCO | Test avec recettes contenant plusieurs allergènes connus |
| FP4 – Assurer la traçabilité des allergènes | Mauvaise synthèse des allergènes | Problème de regroupement par service ou par menu | Information client fausse ou incomplète | Vérification manuelle de la synthèse générée |
| FP5 – Gérer les clients | Fiche client incomplète | Champs obligatoires non contrôlés | Devis ou facture incomplet | Contrôle des champs obligatoires selon le type de client |
| FP5 – Gérer les clients | Données client incorrectes | Saisie manuelle erronée | Mauvaise adresse, mauvais SIRET ou mauvaise TVA | Relecture avant validation et format contrôlé |
| FP5 – Gérer les clients | Données personnelles accessibles à un autre artisan | Problème d’isolation multi-tenant | Violation du RGPD et perte de confiance | Test d’accès avec plusieurs comptes artisans |
| FP6 – Produire et gérer les devis | Devis généré avec un montant incorrect | Erreur dans les lignes, la TVA ou les quantités | Litige avec le client ou devis refusé | Comparaison avec un calcul manuel |
| FP6 – Produire et gérer les devis | Devis non envoyé au client | Problème avec le service email | Le client ne reçoit pas le document | Statut d’envoi et message d’erreur affiché |
| FP6 – Produire et gérer les devis | Mauvais statut du devis | Statut non mis à jour après envoi ou signature | L’artisan ne sait pas si le devis est accepté ou refusé | Historique des changements de statut |
| FP7 – Produire et gérer les factures et avoirs | Facture avec mentions obligatoires manquantes | Modèle de facture incomplet | Facture non conforme à la réglementation | Vérification avec une grille de contrôle |
| FP7 – Produire et gérer les factures et avoirs | Rupture dans la numérotation des factures | Suppression ou génération incorrecte d’un numéro | Problème comptable et fiscal | Test de génération de plusieurs factures successives |
| FP7 – Produire et gérer les factures et avoirs | Facture modifiable après émission | Verrouillage non appliqué | Risque légal et perte de fiabilité du document | Test de modification après émission |
| FP7 – Produire et gérer les factures et avoirs | Fichier Factur-X invalide | Mauvaise génération du XML ou mauvais format PDF | Facture électronique rejetée | Test avec un validateur Factur-X |
| FP7 – Produire et gérer les factures et avoirs | Avoir mal lié à la facture d’origine | Mauvaise sélection ou erreur de liaison | Mauvais suivi comptable | Vérification du lien facture / avoir |
| FP8 – Enregistrer et suivre les paiements | Paiement associé à la mauvaise facture | Erreur de sélection de facture | Statut de paiement faux | Affichage du numéro de facture avant validation |
| FP8 – Enregistrer et suivre les paiements | Paiement partiel mal calculé | Erreur dans le reste à payer | Mauvais suivi des créances | Comparaison du montant payé et du montant total |
| FP8 – Enregistrer et suivre les paiements | Statut de paiement non mis à jour | Bug après ajout d’un paiement | Facture indiquée en attente alors qu’elle est payée | Test après paiement complet et partiel |
| FC1 – Respect du RGPD | Données client conservées sans contrôle | Absence de règles de suppression ou export | Non-conformité RGPD | Vérification des droits d’accès, suppression et export |
| FC2 – Isolation des données | Un artisan accède aux données d’un autre artisan | Mauvaise gestion du multi-tenant | Fuite de données commerciales | Tests avec plusieurs artisans et plusieurs comptes |
| FC5 – Respect Factur-X | Facture électronique non conforme | Génération technique incorrecte | Rejet par les futurs systèmes de facturation électronique | Validation automatique du fichier généré |
| FC6 – Immutabilité des documents | Devis accepté ou facture émise modifiable | Verrouillage oublié | Contestation possible du document | Test de verrouillage après validation |


### 4.3 Gestion des défaillances

*La __Matrice de criticité__*
*Pour chaque défaillance critique (en zone noire ou proche), un paragraphe expliquant comment

#### Risquée Défaillance

| Code | Défaillance |
|---|---|
| D1 | Prestation enregistrée avec des informations manquantes |
| D2 | Mauvais client associé à une prestation |
| D3 | Mauvais calcul des quantités |
| D4 | Coût matière ou marge incorrecte |
| D5 | Liste d’économat incomplète |
| D6 | Mauvaise prise en compte du stock disponible |
| D7 | Allergène non détecté |
| D8 | Mauvaise synthèse des allergènes |
| D9 | Données client incorrectes ou incomplètes |
| D10 | Données personnelles accessibles à un autre artisan |
| D11 | Devis généré avec un montant incorrect |
| D12 | Devis non envoyé ou mauvais statut du devis |
| D13 | Facture avec mentions obligatoires manquantes |
| D14 | Rupture dans la numérotation des factures |
| D15 | Facture modifiable après émission |
| D16 | Fichier Factur-X invalide |
| D17 | Paiement associé à la mauvaise facture |
| D18 | Statut de paiement non mis à jour |

#### Matrice de criticité

| Gravité \ Fréquence | Rare | Modérée | Élevée | Très élevée |
|---|---|---|---|---|
| Catastrophique | D10 | D7, D13, D14, D15, D16 | **Zone inacceptable** | **Zone inacceptable** |
| Critique | D2 | D4, D8, D17 | D3, D5, D6, D11 | **Zone inacceptable** |
| Majeure | D1 | D9, D12 | D18 | D6 |
| Mineure |  |  |  |  |
|
## 5 Annexe

*Le planning ne fait pas partie de la norme car sa décomposition n’importe pas au client à cette phase du projet. Il n’est alors intéressé que par les jalons qui ponctuent la réalisation des différentes fonctionnalités.
Nous placerons donc le __diagrammes de Gantt__ ici.*

# Pour voir le diagramme complet bien visuel , vous trouverez un fichier excel sur le repertoire ressource 
![diagramme complet ](./ressource/diagramme_gantt_pastria.xlsx)


![dggd](../pictures/gantt1.png)
![dggd](../pictures/gantt2.png)
![dggd](../pictures/gantt3.png)


# Temps de travail

| prenom | heures | partie travail |
|---|---|---|
|Abdullah|21|4,5 éme partie|
|Arthur|11|1 éme partie|
|clement|11|2 éme partie|
|timothée|17|3éme partie|