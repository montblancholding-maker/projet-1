# Plan de requêtes Semrush : essai de 7 jours

*Objectif : récupérer un maximum de données en 7 jours, sur 3 sujets :*
1. *Quels annuaires racheter (trafic, mots-clés, liens, prix).*
2. *Le potentiel de trafic de PatrimoineCheck (volumes et coût par clic de chaque famille de requêtes).*
3. *Qui occupe aujourd'hui les résultats Google (concurrents et autres cibles de rachat).*

**Base de données Semrush : toujours `fr` (Google France).**

> **Point à vérifier le jour 1 :** le connecteur Semrush pour Claude peut consommer des « unités API », qui ne sont pas toujours incluses dans l'essai.
> Si le connecteur refuse, on bascule sur les **exports CSV depuis l'interface** : pour chaque requête ci-dessous, le chemin dans l'interface est indiqué entre crochets.
> Tu me transmets les CSV et je fais l'analyse.

---

## Bloc A : les domaines à analyser

**A1. Cibles de rachat**
- annuaire-cgp.fr
- gestionnaires-patrimoine.fr
- experts-du-patrimoine.fr
- cgp.site
- conseillerpatrimonial.fr
- aurigin.fr

**A2. Concurrents (mise en relation / classements par ville)**
- advisor-index.fr
- monconseillerpatrimoine.com
- perlib.fr
- cleerly.fr
- reassurez-moi.fr
- neofa.com

**A3. Annuaires des associations (référence, pas à racheter)**
- cncgp.fr
- anacofi.asso.fr
- cncef.org
- lacompagniedescgpi.fr

**A4. Médias et blogs patrimoniaux (pour comparer et repérer des partenaires)**
- sinvestir.fr
- avenuedesinvestisseurs.fr
- ideal-investisseur.fr
- legare.fr
- corrigetonimpot.fr

---

## Bloc B : analyse de chaque domaine (A1 en priorité, puis A2, puis A3 et A4)

Pour **chaque domaine** :

| # | Donnée | Outil Semrush [chemin dans l'interface] | Pourquoi |
|---|---|---|---|
| B1 | Vue d'ensemble : Authority Score, trafic organique, nombre de mots-clés, domaines référents, trafic payant | `domain_overview` [Vue d'ensemble du domaine] | Première comparaison |
| B2 | **Historique** du trafic organique et des mots-clés sur 24 mois ou plus | `domain_overview` avec historique [Vue d'ensemble → graphique « Trafic organique », période « Tout »] | Site en croissance, stable ou abandonné ? Chute brutale = pénalité possible |
| B3 | **Tous les mots-clés positionnés** (top 100) avec position, volume, coût par clic, URL, intention | `organic_research` → positions [Recherche organique → Positions → Exporter] | Savoir ce qu'on rachète vraiment |
| B4 | Mots-clés **en top 10** uniquement | Filtre position ≤ 10 | Le trafic réel vient d'ici |
| B5 | Mots-clés contenant **« cgp », « patrimoine », « conseiller », « gestionnaire »** + un nom de ville | Filtre « contient » | Vérifier s'il se positionne sur le cœur de cible |
| B6 | **Top pages** (pages qui rapportent le plus de trafic) | `organic_research` → pages [Recherche organique → Pages] | Quel type de page fonctionne (ville, fiche cabinet, guide) |
| B7 | **Évolution des positions** (gains et pertes récents) | [Recherche organique → Changements de position] | Dynamique récente |
| B8 | **Concurrents organiques** | `competitors_research` [Recherche organique → Concurrents] | Découvrir d'autres annuaires inconnus (→ ajouter à A1) |
| B9 | Résumé des liens entrants : backlinks, domaines référents, ratio follow/nofollow | `backlinks_research` → overview [Analyse des backlinks → Vue d'ensemble] | Qualité du profil de liens |
| B10 | **Liste des domaines référents** avec leur Authority Score | `backlinks_research` → referring domains [Domaines référents → Exporter] | Liens de vrais sites (presse, associations) ou spam ? |
| B11 | **Ancres** des liens | [Analyse des backlinks → Ancres] | Ancres suroptimisées ou spam = risque |
| B12 | Liens **gagnés et perdus** sur 12 mois | [Analyse des backlinks → Backlinks → nouveaux / perdus] | Le site vit-il encore ? |
| B13 | Pages les plus liées | [Analyse des backlinks → Pages indexées] | Les pages à conserver absolument lors d'une migration |
| B14 | Trafic total, sources, temps passé (si disponible dans l'essai) | Traffic Analytics [.Trends → Traffic Analytics] | Le module .Trends est souvent payant à part : à tenter, sans bloquer |
| B15 | Mots-clés payants (Google Ads) | [Recherche publicitaire] | Le site achète-t-il du trafic ? Dépense estimée |
| B16 | Visibilité dans les réponses IA (si disponible) | [AI SEO / AI Visibility] | Le site est-il cité par ChatGPT, Gemini, AI Overviews ? |

---

## Bloc C : comparaison entre domaines (Keyword Gap et Backlink Gap)

| # | Comparaison | Outil [chemin] |
|---|---|---|
| C1 | **Keyword Gap** entre les 5 meilleures cibles du bloc A1 : mots-clés communs, mots-clés uniques à chacun | [Gap de mots-clés] |
| C2 | Keyword Gap : la meilleure cible face à perlib.fr, cleerly.fr et advisor-index.fr | [Gap de mots-clés] |
| C3 | **Backlink Gap** entre les cibles et les concurrents : sites qui font des liens vers les concurrents mais pas vers la cible | [Gap de backlinks] → liste de sites à démarcher plus tard |
| C4 | Chevauchement de mots-clés entre 2 cibles | Keyword Gap → « communs » | Si on rachète deux sites, gagne-t-on vraiment plus ? |

---

## Bloc D : volumes et coût par clic des requêtes épargnants

Pour chaque liste : **volume mensuel France, difficulté (KD %), coût par clic, intention, tendance sur 12 mois, fonctionnalités SERP** (AI Overview, pack local, FAQ).
Outil : `keyword_research` [Vue d'ensemble des mots-clés → saisie en masse jusqu'à 100 mots-clés], puis [Keyword Magic Tool] pour élargir.

### D1. Famille « CGP + ville »
Tester les 5 formulations pour chaque ville :
`cgp {ville}` · `cgpi {ville}` · `conseiller en gestion de patrimoine {ville}` · `gestion de patrimoine {ville}` · `gestionnaire de patrimoine {ville}`

Villes (40) : Paris, Marseille, Lyon, Toulouse, Nice, Nantes, Montpellier, Strasbourg, Bordeaux, Lille, Rennes, Reims, Toulon, Saint-Étienne, Le Havre, Grenoble, Dijon, Angers, Nîmes, Villeurbanne, Clermont-Ferrand, Aix-en-Provence, Le Mans, Brest, Tours, Amiens, Limoges, Annecy, Perpignan, Metz, Besançon, Orléans, Rouen, Caen, Nancy, Avignon, Pau, La Rochelle, Bayonne, Neuilly-sur-Seine

→ 200 mots-clés (2 saisies en masse). Le Keyword Magic Tool sur « gestion de patrimoine » + filtre « contient ville » complètera.

### D2. Famille « CGP + profil »
`cgp médecin` · `gestion de patrimoine médecin` · `conseiller patrimoine chef d'entreprise` · `gestion de patrimoine dirigeant` · `cgp expatrié` · `gestion de patrimoine non résident` · `conseiller patrimoine frontalier suisse` · `gestion de patrimoine frontalier luxembourg` · `cgp fonctionnaire` · `gestion de patrimoine jeune actif` · `gestion de patrimoine retraité` · `conseiller patrimoine profession libérale` · `gestion de patrimoine agriculteur` · `gestion de patrimoine sportif` · `conseiller patrimoine famille recomposée` · `gestion de patrimoine cession d'entreprise` · `conseiller patrimoine stock options` · `cgp lmnp` · `gestion de patrimoine investisseur immobilier` · `gestion de patrimoine avocat` · `gestion de patrimoine pharmacien` · `gestion de patrimoine dentiste` · `gestion de patrimoine kiné`

### D3. Famille « situation de vie »
`que faire d'un héritage` · `placer un héritage` · `que faire de 100000 euros` · `que faire de 50000 euros` · `placer 500000 euros` · `vente entreprise fiscalité` · `réinvestir le produit de la vente de son entreprise` · `préparer sa retraite à 50 ans` · `préparer sa retraite` · `divorce partage patrimoine` · `transmettre son patrimoine à ses enfants` · `protéger son conjoint` · `réduire ses impôts` · `défiscalisation` · `payer moins d'impôts` · `donation aux enfants` · `donation de son vivant` · `succession sans testament` · `achat résidence principale apport` · `investir sa prime` · `épargne enfant` · `expatriation fiscalité` · `retour en france fiscalité`

### D4. Famille « simulateurs »
`simulateur droits de succession` · `simulateur succession` · `simulateur donation` · `simulateur frais de succession` · `simulateur ifi` · `simulateur per` · `simulateur per économie d'impôt` · `simulateur démembrement` · `simulateur usufruit` · `simulateur assurance vie succession` · `simulateur retraite` · `simulateur impôt sur le revenu` · `simulateur plus value immobilière` · `simulateur lmnp` · `simulateur scpi` · `simulateur pinel` · `simulateur capacité d'épargne` · `simulateur rente viagère` · `bilan patrimonial gratuit` · `bilan patrimonial en ligne`

### D5. Famille « confiance / choix du conseiller »
`comment choisir son cgp` · `choisir un conseiller en gestion de patrimoine` · `cgp honoraires` · `cgp rémunération` · `cgp commissions` · `cgp ou banque` · `cgp avis` · `cgp arnaque` · `vérifier orias` · `orias recherche` · `cgp indépendant` · `cgpi c'est quoi` · `cif amf vérifier` · `meilleur cgp` · `meilleur cabinet gestion de patrimoine` · `conseiller en gestion de patrimoine c'est quoi` · `combien coûte un cgp` · `cgp gratuit` · `conseiller patrimoine en ligne`

### D6. Famille « produits » (pour mesurer, priorité basse)
`assurance vie` · `meilleure assurance vie` · `per` · `meilleur per` · `scpi` · `meilleure scpi` · `scpi ou assurance vie` · `assurance vie luxembourgeoise` · `contrat de capitalisation` · `démembrement de propriété` · `sci familiale` · `holding patrimoniale` · `pea ou assurance vie` · `produits structurés` · `private equity particulier`

### D7. Élargissement automatique
Lancer le **Keyword Magic Tool** sur chacun des 6 mots-clés racines : `cgp`, `gestion de patrimoine`, `conseiller patrimoine`, `simulateur succession`, `héritage`, `donation`.
Exporter tout (filtres : volume ≥ 20).
[Keyword Magic Tool → Exporter]
→ Onglet **« Questions »** à exporter aussi : c'est la matière des pages FAQ et des réponses pour les LLM.

---

## Bloc E : qui occupe les résultats Google (analyse des SERP)

Pour les **30 mots-clés les plus importants** de D1 à D5 (sélectionnés après le bloc D) :

| # | Donnée | Outil [chemin] |
|---|---|---|
| E1 | Top 10 des URL classées pour chaque mot-clé | [Vue d'ensemble du mot-clé → Analyse des SERP] |
| E2 | Présence d'un AI Overview, d'un pack local Google Maps, de FAQ | Même écran (fonctionnalités SERP) |
| E3 | Liste de tous les domaines qui apparaissent → **nouveaux annuaires et cibles de rachat** | Compilation |

Priorités : `cgp paris`, `cgp lyon`, `cgp bordeaux`, `conseiller en gestion de patrimoine`, `cgp médecin`, `cgp expatrié`, `simulateur droits de succession`, `simulateur donation`, `que faire d'un héritage`, `comment choisir son cgp`, `vérifier orias`, `meilleur cabinet gestion de patrimoine`.

---

## Bloc F : la marque et le nom de domaine

- F1. Volume de `patrimoinecheck`, `patrimoine check`, `check patrimoine`, `vérifier conseiller patrimoine`.
- F2. Le domaine `patrimoinecheck.fr` / `.com` a-t-il un historique dans Semrush (ancien site, liens, pénalité) ?

---

## Planning sur 7 jours

| Jour | Tâches |
|---|---|
| **J1** | Connexion du connecteur et test sur un domaine. Si refus, passage aux exports CSV. Bloc B (B1 à B6) sur les 6 cibles A1. |
| **J2** | Bloc B (B7 à B16) sur A1. Bloc B (B1, B3, B6, B9) sur A2. |
| **J3** | Bloc C (Gaps). Bloc B rapide (B1, B9) sur A3 et A4. Ajouter les nouveaux annuaires trouvés en B8. |
| **J4** | Bloc D1 et D2. |
| **J5** | Bloc D3, D4, D5, D6. |
| **J6** | Bloc D7 (Keyword Magic Tool, exports complets) et bloc F. |
| **J7** | Bloc E (SERP). **Tout exporter en CSV** avant la fin de l'essai. Résiliation. |

> **Avant la fin de l'essai : tout exporter.** Les données ne seront plus accessibles après la résiliation.

---

## Livrables que je produirai à partir de ces données

1. **Classement des annuaires à racheter** : score (trafic × pertinence des mots-clés × qualité des liens × fraîcheur), estimation de valeur et risques.
2. **Carte des mots-clés chiffrée** : volume et coût par clic par famille, puis priorisation selon (volume × coût par clic) / difficulté.
3. **Estimation du potentiel de trafic et de la valeur des prospects** de PatrimoineCheck à 12 et 24 mois.
4. **Liste des concurrents et des sites à démarcher** (liens et partenariats).
5. **Plan des 50 premières pages** à créer (URL, mot-clé cible, type de page).
