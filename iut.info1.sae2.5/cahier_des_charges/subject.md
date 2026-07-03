<img src="https://www.univ-nantes.fr/medias/photo/logotype-nantes-u-noir-72dpi_1638965800927-png?ID_FICHE=1482184" alt="Nantes Université" width="200"/>
<img src=../pictures/LOGO_PRINCIPAL_IUT_NANTES_CMJN.png alt="IUT Nantes" width="200"/>

# Mini-projet de SAE 2.5 d'année BUT1-Info 2026 (R210 etc.): DEPLOIEMENT D'UNE FONCTIONNALITE DE GESTION POUR UN ERP DESTINE AUX PATISSIERS / TRAITEURS

La gestion administrative et la conformité réglementaire sont des enjeux majeurs pour les artisans pâtissiers indépendants. Entre la composition de prestations traiteur pour des événements, le chiffrage des coûts matière, la déclaration des allergènes et la facturation conforme aux exigences fiscales françaises, le professionnel jongle avec des tâches chronophages qui l'éloignent de son cœur de métier : la production en laboratoire. La réglementation INCO (Information des Consommateurs) impose une traçabilité rigoureuse des 14 allergènes majeurs, tandis que la réforme de la facturation électronique (Factur-X) rendra obligatoire l'émission de factures au format structuré pour toutes les entreprises assujetties à la TVA.

**Contexte du projet :**

Pastria (https://www.pastria.fr) est un ERP (Enterprise Resource Planning) en mode SaaS destiné aux artisans pâtissiers professionnels indépendants (BtoB). L'application couvre aujourd'hui la gestion des recettes (fiches techniques, calcul de coûts matière, conversion de moules, outils gélifiants), la gestion des stocks et fournisseurs, ainsi qu'un module HACCP complet (suivi des températures des enceintes froides, procédures de nettoyage, journaux d'incidents, analyse organoleptique). L'application est développée en PHP/Laravel avec un frontend React (via Inertia.js) et Tailwind CSS. La base de données est MySQL en production et SQLite en mémoire pour les tests. L'architecture est multi-tenant : chaque artisan ne voit que ses propres données.

Dans le cadre de la SAE 2.5, nous allons traiter la **conception de deux nouveaux modules** en mettant en œuvre l'ensemble du contenu de la ressource R210-GPI et en produisant un cahier des charges.

Imaginons que votre équipe (**obligatoirement 4-5 personnes**) est la première équipe de l'entreprise qui va réaliser toute l'étude et qui confiera ensuite le cahier des charges à une équipe chargée de développer un prototype.


## Cas d'étude

**Contexte du projet :** 

Dans le cadre d'un projet de Recherche et Développement, l'objectif est de concevoir deux modules complémentaires pour l'ERP Pastria, destinés à couvrir le cycle complet d'une prestation traiteur : de la composition du menu jusqu'à la facturation du client. Ces modules devront s'intégrer à l'existant (base de recettes, gestion des stocks, suivi HACCP) et respecter les réglementations françaises et européennes en vigueur. L'application devra offrir au pâtissier-traiteur un outil intégré lui permettant de composer ses prestations, de maîtriser ses coûts, de sécuriser sa traçabilité allergènes et de produire des documents commerciaux conformes, le tout depuis une interface unique accessible sur mobile, tablette et ordinateur.

**Description du projet :**

Ce projet se concrétisera sous la forme de deux modules applicatifs qui devront :

**Module 1 : Gestion des prestations traiteur**
Permettre au pâtissier de gérer l'intégralité d'une prestation traiteur, de la demande client jusqu'à la livraison :

Composer un menu structuré :
* Organiser la prestation par services (apéritif, entrée, plat, fromage, dessert, mignardises, etc.)
* Affecter des recettes existantes de la base Pastria à chaque service en tenant compte des contraintes clients (envisager un peu d'IA pour ça ?)
* Préciser le nombre de convives et ajuster automatiquement les quantités
* Récolter toutes les contraintes clients (gôuts, allergies, intolérances, menus spécifiques...)

Calculer les coûts et les prix :
* Calculer automatiquement le coût matière par convive à partir des fiches techniques des recettes
* Proposer un prix de vente par convive en appliquant un coefficient de marge paramétrable
* Fournir une vue synthétique : coût total, prix de vente total, marge brute

Gérer l'économat (liste d'achats) :
* Agréger les besoins en ingrédients de toutes les recettes du menu
* Prendre en compte les stocks disponibles pour calculer les quantités à commander
* Générer un export PDF de la liste d'économat pour les achats
* Proposer les meilleurs fournisseurs

Assurer la traçabilité des allergènes :
* Consolider automatiquement les allergènes présents dans l'ensemble des recettes d'un menu
* Afficher la liste complète des allergènes par service et pour l'ensemble de la prestation
* Permettre l'export de cette information pour le client final (conformité INCO)

Gérer les mouvements de stock :
* Enregistrer les sorties de stock liées à la production d'une prestation
* Tracer l'origine des mouvements (lien prestation traiteur / mouvement de stock)

Gérer un fichier clients traiteur :
* Créer et maintenir un répertoire de clients (particuliers et professionnels)
* Rechercher un client existant lors de la création d'une prestation


**Module 2 : Facturation artisan**
Permettre au pâtissier de gérer son cycle commercial complet, du devis à la facture :

Gérer un fichier clients :
* Créer et maintenir un répertoire de clients professionnels (raison sociale, SIRET, numéro de TVA intracommunautaire, adresse, code pays ISO)
* Gérer également les clients particuliers (nom, prénom, adresse)
* Importer et exporter le fichier clients au format CSV
* Fournir un tableau de bord client (indicateurs clés, répartition géographique)

Produire des devis :
* Créer des devis avec lignes de détail (désignation, quantité, prix unitaire HT, taux de TVA)
* Envoyer les devis par email au client depuis l'application
* Permettre la signature électronique du devis par le client via un lien sécurisé (page publique sans authentification)
* Suivre le statut du devis (brouillon, envoyé, consulté, accepté, refusé, expiré)
* Convertir automatiquement un devis accepté en facture

Emettre des factures conformes :
* Générer des factures avec numérotation séquentielle conforme (sans rupture de séquence)
* Inclure toutes les mentions obligatoires (article 242 nonies A du CGI annexe II)
* Calculer la TVA (régime assujetti redevable, taux à 20 %)
* Générer un PDF conforme et le rendre téléchargeable
* Produire la facture au format Factur-X (XML embarqué dans le PDF, norme CII/UBL) en vue de l'obligation de facturation électronique
* Gérer un profil émetteur unique (SIRET, TVA intracommunautaire, adresse, régime fiscal) servant de source de données pour tous les documents

Gérer les avoirs :
* Créer des avoirs (notes de crédit) liés à une facture existante
* Maintenir la cohérence de numérotation

Enregistrer les paiements :
* Enregistrer les paiements reçus (date, montant, mode de paiement)
* Suivre le statut de paiement des factures (en attente, partiellement payée, payée)

À partir de ces deux modules, l'application devra également :
* Garantir l'isolation des données entre artisans (architecture multi-tenant)
* Respecter le RGPD sur les données clients B2B (droit d'accès, de rectification, de suppression, de portabilité)
* Rendre les modules accessibles uniquement aux abonnés du plan adéquat (système de feature flags)
* Assurer l'immutabilité des documents émis (une facture émise ou un devis accepté ne peut plus être modifié)

Ce projet relève directement de la conception d'un outil de gestion commerciale pour artisans. En ce sens, il doit répondre aux réglementations fiscales françaises sur la facturation, aux exigences INCO sur l'information allergènes, et au RGPD pour le traitement des données clients. Il faut envisager : confidentialité des données commerciales, sécurité des accès, et conformité réglementaire.

**Données et entités à modéliser obligatoirement :**

Vous aurez à modéliser plusieurs entités et leurs relations. En voici une première liste, que vous pourrez potentiellement compléter :
* Clients (raison sociale, SIRET, TVA intracommunautaire, adresse, code pays ISO, type personne morale/physique)
* Prestations traiteur (date, lieu, nombre de convives, statut, client associé)
* Services/plats d'un menu (type de service, ordre, recettes associées, quantités)
* Devis (numéro, date, client, lignes de détail, montants HT/TVA/TTC, statut, conditions, validité)
* Factures (numéro séquentiel, date d'émission, client, lignes de détail, montants, statut, lien vers devis d'origine)
* Avoirs (numéro, date, facture d'origine, lignes, montants)
* Paiements (date, montant, mode, facture associée)
* Profil émetteur (SIRET, TVA, adresse, régime fiscal, coordonnées bancaires)

**Réglementation applicable**

**Facturation et obligations fiscales**

* Article 289 du CGI (obligations de facturation) : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048827413
* Article 242 nonies A annexe II du CGI (mentions obligatoires sur les factures) : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000050811276
* Mentions obligatoires sur une facture (service-public.gouv.fr) : https://entreprendre.service-public.gouv.fr/vosdroits/F31808
* Mentions obligatoires d'une facture (economie.gouv.fr) : https://www.economie.gouv.fr/entreprises/gerer-son-entreprise-au-quotidien/gerer-sa-comptabilite-et-ses-demarches/mentions-obligatoires-dune-facture-tout-savoir
* Tout savoir sur la facturation (service-public.gouv.fr) : https://entreprendre.service-public.gouv.fr/vosdroits/F23208
* Factures : quelles sont vos obligations ? (BPI France) : https://bpifrance-creation.fr/encyclopedie/gerer-lentreprise/gestion-financiere-comptable/factures-quelles-sont-vos-obligations

**Facturation électronique et Factur-X**

* Tout savoir sur la facturation électronique (economie.gouv.fr) : https://www.economie.gouv.fr/tout-savoir-sur-la-facturation-electronique-pour-les-entreprises
* Facturation électronique et plateformes agréées (impots.gouv.fr) : https://www.impots.gouv.fr/facturation-electronique-et-plateformes-agreees
* Ordonnance n° 2021-1190 du 15 septembre 2021 (généralisation de la facturation électronique) : https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000044044176
* Décret n° 2024-266 du 25 mars 2024 (calendrier et modalités) : https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000049328045
* FNFE-MPE (Forum National de la Facture Electronique) : https://fnfe-mpe.org/
* Standard Factur-X : https://fnfe-mpe.org/factur-x/
* Validateur Factur-X en ligne : https://services.fnfe-mpe.org/
* Loi anti-fraude TVA et logiciel certifié
* Champ d'application de l'obligation de logiciel de caisse sécurisé (impots.gouv.fr) : https://www.impots.gouv.fr/professionnel/questions/quel-est-le-champ-dapplication-de-lobligation-de-detenir-un-logiciel-de

**Réglementation INCO et allergènes**

* Règlement (UE) n° 1169/2011 (INCO) : https://eur-lex.europa.eu/legal-content/FR/ALL/?uri=celex:32011R1169
* Résumé INCO (EUR-Lex) : https://eur-lex.europa.eu/FR/legal-content/summary/labelling-of-foodstuffs.html
* Décret n° 2015-447 (allergènes pour denrées non préemballées) : https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000030491684
* Allergènes alimentaires (DGCCRF) : https://www.economie.gouv.fr/dgccrf/Publications/Vie-pratique/Fiches-pratiques/Allergene-alimentaire
* Etiquetage des denrées alimentaires (DGCCRF) : https://www.economie.gouv.fr/dgccrf/les-fiches-pratiques/etiquetage-des-denrees-alimentaires-les-regles-connaitre
* Hygiène alimentaire et HACCP
* Règlement (CE) n° 852/2004 relatif à l'hygiène des denrées alimentaires : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32004R0852
* Obligations de formation à l'hygiène alimentaire en restauration (agriculture.gouv.fr) : https://agriculture.gouv.fr/restauration-quelles-obligations-en-matiere-de-formation-lhygiene-alimentaire
* Guides de bonnes pratiques d'hygiène (agriculture.gouv.fr) : https://agriculture.gouv.fr/guides-de-bonnes-pratiques-dhygiene-gbph
* GBPH Restaurateur (PDF) : https://agriculture.gouv.fr/sites/default/files/gph_20165905_0001_p000.pdf

**RGPD et données clients B2B**

* Guide pratique RGPD pour TPE-PME (CNIL / BPI France, PDF) : https://www.cnil.fr/sites/default/files/atoms/files/bpi-cnil-rgpd_guide-tpe-pme.pdf
* Appliquer le RGPD dans une TPE ou PME (CNIL) : https://www.cnil.fr/fr/appliquer-le-rgpd-dans-une-tpe-ou-pme-les-questionsreponses-de-la-cnil
* Prospection commerciale B2B par courrier électronique (CNIL) : https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique
* RGPD en pratique : maîtrisez votre relation client (CNIL) : https://www.cnil.fr/fr/rgpd-en-pratique-maitrisez-votre-relation-client
* Ressources pour TPE et PME (CNIL) : https://www.cnil.fr/fr/tpe-et-pme

**Métier de traiteur**

* Fiche métier traiteur (artisanat.fr) : https://www.artisanat.fr/metiers/alimentation/traiteur

**Applications et outils existants (analyse concurrentielle)**

* FTBE Traiteur (devis, commandes, production, facturation pour traiteurs) : https://ftbe.fr/
* Gestion-Traiteur (logiciel web pour traiteurs) : https://gestiontraiteur.com/
* Melba (gestion traiteur avec IA) : https://melba.io/fr/ai/traiteur
* Koust (gestion stocks, coûts, recettes pour restauration) : https://koust.net/
* YouMeal (analyse nutritionnelle, allergènes, Nutri-Score) : https://youmeal.io/
* Henrri (facturation gratuite, Factur-X inclus) : https://www.henrri.com/
* Abby (facturation gratuite, plateforme agréée, Factur-X) : https://abby.fr/
* Facture.net (facturation 100 % gratuite) : https://www.facture.net/
* Pennylane (comptabilité et facturation, plateforme agréée DGFIP) : https://www.pennylane.com/fr
* Sellsy (CRM et facturation, PDP agréée DGFIP) : https://go.sellsy.com/
* Axonaut (CRM/ERP tout-en-un, plateforme agréée) : https://axonaut.com/
* Dolibarr (ERP/CRM open source, PHP) : https://www.dolibarr.org/
* HACCP et traçabilité (pour mémoire, module existant dans Pastria)
* Traqfood : https://www.traqfood.com/fr/
* Eezytrace : https://www.eezytrace.com/
* Easilys f&b (gestion de cuisine, commandes) : https://mapal-os.com/fr/solutions/easilys-fb

** Autres ressources**

* Sécurité sanitaire des aliments (agriculture.gouv.fr) : https://agriculture.gouv.fr/alimentation/securite-sanitaire
* Alimentation et restauration (fiches pratiques DGCCRF) : https://www.economie.gouv.fr/dgccrf/les-fiches-pratiques/alimentation-et-restauration
* Obligations comptables des entreprises (BPI France) : https://bpifrance-creation.fr/encyclopedie/gerer-lentreprise/gestion-financiere-comptable/entreprises-connaitre-vos-obligations
* Ressources FNFE-MPE : https://fnfe-mpe.org/ressources/
* Référentiel gestion des activités commerciales (CNIL, PDF) : https://www.cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf
* Règlement (CE) n° 178/2002 (principes généraux de la législation alimentaire) : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32002R0178
* Règles d'hygiène dans la restauration et les commerces alimentaires : https://entreprendre.service-public.fr/vosdroits/F32189


## Déroulement du travail.

Le travail à réaliser ici correspond au **WP0*, le premier workpackage du projet, celui qui correspond à la rédaction du cahier des charges et plus tard à la gestion du projet.

Vous devrez mettre en oeuvre l'ensemble des techniques vues en R210 - GPI en produisant un cahier des charges. C'est un travail réalisable en **60 heures.etudiants** (à répartir entre 4-5 étudiants et dont les 2/3 seront faites pendant des créneaux avec un enseignant).
La date de rendu est le **vendredi 12 juin 2026, à 19h**.

Votre travail ne sera pas à rendre explicitement, il s'agira juste d'un dépot gitlab qui sera à utiliser pour le travail en continue, selon les bonnes pratiques de génie logiciel. L'enseignant récupérera votre travail à cette date. Même si vous faites quelque chose ensuite, il peut choisir la version qu'il évalue. Si vous avez vraiment besoin qu'il considère une version en retard, il faudra lui demander et il y aura des pénalités (comme dans tout projet industriel, à priori 1 point par jour de retard).

Vous allez utiliser les outils vues en TD (youtrack et les outils de uncloud.univ-nantes.fr : traitement de texte, tableur, diagramme, mindmap/WBS) pour faire votre étude, mais le rendu se fera dans un fichier du même type que celui que vous êtes en train de lire : au format markdown (https://support.zendesk.com/hc/fr/articles/4408846544922-Formatage-de-texte-avec-Markdown#topic_xqx_mvc_43__row_ppv_wln_1n). Il s'agit d'un langage basique pour mettre en forme du texte grâce à des caractères spéciaux (cela à l'avantage d'être du texte brut facilement versionnable avec git).

Dans les "files" du "repository", vous trouverez un dossier cahier_des_charges. S'y trouve un fichier préformé de cahier des charges, nommé *cahier_des_charges.md*. Ce sera à vous de le modifier et de le versionner dans votre propre projet gitlab une fois que vous aurez fait un fork de ce projet (comme déjà fait en TD de GPI : un étudiant fait le fork et ajoute les autres membres de l'équipe, les 2 chargés de séance M. Aimé et M. El Mamouni ainsi que M. Mottu en Maintener/Chargé de Maintenance).

**A la fin des séances SAE2.5** Semaine 24, le dernier créneau sera consacré à une discussion avec un chargé de séance (M. Aimé ou M. El Mamouni) et M. Mottu où
- vous présenterez les résultats de votre équipe
- chacun présentera son travail personnel
- vous répondrez à des questions (des modalités vous seront données en séance).

Nous préférons mettre une note par équipe, mais nous aurons accès à votre travail individuel et nous vous questionnerons individuellement : des disparités anormales seront prises en compte. **Merci d'indiquer à la fin de votre document ce que chacun a fait avec son volume horaire**.

## Contraintes ##

Est-ce que vous avez le droit d'utiliser les outils d'IA génératives ? Oui, tout à fait. Mais ce qui sera évalué, ce n'est pas votre capacité à les utiliser. Vous serez évalué sur les compétences nécessaires à la gestion de projet et à la rédaction d'un cahier des charges, ainsi que vos capacités à intégrer les contraintes métier d'un client. Ce travail a de plus déjà été réalisé avec l'aide de l'IA générative, nous savons donc parfaitement ce qui peut-être généré. Ce qui nous intéresse, c'est vous et ce que vous savez faire, votre plus-value d'être humain.

Gardez toujours à l'esprit que si votre client ou votre manager peut obtenir le même résultat en posant la question à l'IA, cela lui coutera moins cher et ce sera plus rapide. Le résultat de l'IA est donc votreligne de départ. Ce qui nous intéresse, ce sont vos capaictés professionnelles et ce que vous apportez en plus.


Il s'agit d'un projet réel. Vous serez jugé sur le sérieux de votre travail, sur la qualité de votre analyse et de votre proposition. Nous ne pouvons pas vous empêcher d'utiliser des LLMs, mais il est indispensable :
* de citer les parties qui auront été réalisées avec cet outil
* de vous en servir pour apporter une réelle plus-value à votre projet
* d'apporter obligatoirement votre **plus-value humaine** à ce projet
Vous pouvez l'utiliser pour résumer des contenus ou pour avoir des idées que vous développerez ensuite dans votre projet... Utilisez-le intelligemment comme appui et non pour faire le travail à votre place. Pensez toujours à bien poser le contexte et lui donner un rôle d'expert avant de lui poser des questions. 

**Avant de confier son métier à l'IA, il faut d'abord le maîtriser** et c'est ce que nous allons évaluer.

Vous devrez dans tous les cas maitriser ce que vous écrivez ; l'exercice oral et les questions que nous vous poserons auront pour objet de vérifier cette maîtrise.

Votre état de l'art (étude de l'existant, sur la restauration collective, etc.) devra **obligatoirement** être sourcé, c'est-à-dire que nous devrons avoir les références que vous aurez trouvées.

