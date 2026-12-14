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

# Élargissement : au-delà des annuaires de CGP

Les blocs A à F couvrent la marketplace CGP. Les blocs G à M élargissent à **tout l'écosystème patrimonial** :
les autres acteurs qui captent l'épargnant, le côté B2B (les CGP eux-mêmes, cœur du « vendeur de pelles »),
les métiers voisins, les modèles de marketplace à copier et la francophonie.

Pour ces domaines, une **analyse rapide** suffit : B1 (vue d'ensemble), B3 filtré top 10, B6 (top pages), B9 (liens), B15 (Google Ads).

## Bloc G : les autres acteurs qui captent l'épargnant

| Catégorie | Domaines | Ce qu'on cherche |
|---|---|---|
| **G1. Fintechs et gestion pilotée** | finary.com, nalo.fr, yomoni.fr, ramify.fr, goodvest.fr | Leur stratégie de contenu, leurs simulateurs, leurs requêtes payantes : ce sont les concurrents des CGP pour l'épargnant |
| **G2. Comparateurs et courtiers en placements** | meilleurtaux.com (rubrique placement), mieuxplacer.com, moneyvox.fr, assurances-vie comparateurs trouvés en B8 | Qui monétise déjà l'épargnant et à quel coût par clic |
| **G3. Grands médias argent et patrimoine** | capital.fr, boursorama.com, leparticulier.lefigaro.fr, mieuxvivre-votreargent.fr, investir.lesechos.fr | Les pages patrimoine qui rapportent le plus de trafic : modèles de contenu et partenaires presse possibles |
| **G4. Sites publics et juridiques** | service-public.fr, notaires.fr, impots.gouv.fr, legalstart.fr | Sur quelles requêtes (succession, donation) ils dominent : inutile de les attaquer de front |
| **G5. Forums et communautés** | forum.boursorama.com, reddit.com (r/vosfinances), moneyvox.fr (forum) | Les questions réelles des épargnants, et les sources très citées par les LLM |

## Bloc H : le côté CGP (B2B, cœur du « vendeur de pelles »)

**H1. Requêtes tapées par les CGP eux-mêmes** (volume, coût par clic, qui est classé) :
`logiciel cgp` · `logiciel gestion de patrimoine` · `crm cgp` · `crm gestion de patrimoine` · `logiciel bilan patrimonial` · `agrégateur patrimoine cgp` · `lettre de mission cgp` · `document d'entrée en relation cgp` · `rapport d'adéquation` · `déclaration d'adéquation modèle` · `kyc cgp` · `lcb-ft cgp` · `formation dda` · `formation continue cif` · `heures dda` · `devenir cgp` · `devenir cgp indépendant` · `créer son cabinet de gestion de patrimoine` · `statut cif` · `carte orias` · `rc pro cgp` · `rétrocessions cgp` · `honoraires cgp` · `trouver des clients cgp` · `prospection cgp` · `leads cgp` · `marketing cgp` · `site internet cgp` · `linkedin cgp` · `cession cabinet cgp` · `rachat portefeuille cgp` · `valorisation cabinet cgp` · `plateforme cgp` · `groupement cgp` · `recrutement cgp` · `salaire cgp`

**H2. Médias et acteurs professionnels** (analyse rapide) : professioncgp.com, gestiondefortune.com, les éditeurs de logiciels CGP qui apparaîtront sur `logiciel cgp` (récupérés via la SERP en H1).

**H3. Qui achète des publicités sur ces requêtes** : [Recherche publicitaire] sur `logiciel cgp`, `crm cgp`, `leads cgp`, `formation dda`.
→ Liste des éditeurs et prestataires qui paient déjà pour toucher les CGP : concurrents, partenaires ou cibles de rachat.

## Bloc I : les métiers voisins (élargir la marketplace plus tard)

Mêmes requêtes que D1 (« métier + ville », sur 10 grandes villes) et D5, pour mesurer s'il existe une demande comparable :
- **Notaire** : `notaire {ville}`, `notaire succession {ville}`
- **Avocat fiscaliste** : `avocat fiscaliste {ville}`
- **Expert-comptable** : `expert comptable {ville}`, `expert comptable lmnp`
- **Courtier immobilier et crédit** : `courtier immobilier {ville}`, `courtier crédit {ville}`
- **Conseiller en investissement immobilier** : `conseiller investissement immobilier {ville}`
- **Family office** : `family office`, `family office {ville}`

→ Permet de juger si PatrimoineCheck peut devenir à terme la plateforme de tous les conseillers du patrimoine, pas seulement des CGP.

## Bloc J : les modèles de marketplace à copier

Analyse de la **structure de pages** (B6, top pages) et des **mots-clés « métier + ville »** de marketplaces qui ont réussi :
- superprof.fr (le modèle du post LinkedIn)
- justifit.fr et les annuaires d'avocats équivalents trouvés en B8
- pagesjaunes.fr (rubrique gestion de patrimoine)
- les annuaires d'experts-comptables et de notaires trouvés en I

→ On copie leur architecture d'URL, leur nombre de pages par ville et le type de pages qui rapporte le plus.

## Bloc K : la francophonie

Bases de données Semrush **`be`, `ch`, `lu`, `ca`** sur un échantillon de 20 requêtes (`gestion de patrimoine`, `conseiller patrimoine {grande ville}`, `simulateur succession`, `planificateur financier` pour le Québec, `conseiller financier indépendant`).
→ Mesurer la taille des marchés belge, suisse, luxembourgeois et québécois avant d'y penser.

## Bloc L : la saisonnalité et les tendances

Pour les 50 requêtes principales : **tendance sur 12 mois** (colonne Tendance).
→ Repérer les pics (déclaration d'impôts en avril-mai, fin d'année pour la défiscalisation, réformes fiscales) pour caler le calendrier de contenus et de publicités.

## Bloc M : le contenu qui marche (matière pour les pages et les LLM)

- [Topic Research] sur `gestion de patrimoine`, `succession`, `donation`, `retraite`, `cgp` : sujets, titres et questions qui génèrent du trafic.
- Onglet **Questions** du Keyword Magic Tool pour chaque famille D1 à D5 et H1.
- Si le module de visibilité IA est disponible : quelles marques sont citées par les assistants IA sur « comment choisir un cgp » et « meilleur cgp {ville} ».

---

## Planning sur 7 jours (version élargie)

L'essai est court : on garde l'ordre de priorité **annuaires → requêtes épargnants → B2B → reste**.

| Jour | Tâches |
|---|---|
| **J1** | Connexion et test. Bloc B complet sur les 6 cibles A1. |
| **J2** | Bloc B rapide sur A2, A3, A4. Bloc C (Gaps). |
| **J3** | Bloc D1, D2, D3. |
| **J4** | Bloc D4, D5, D6, D7, F. |
| **J5** | Bloc H (B2B) et bloc G (analyse rapide des 20 domaines). |
| **J6** | Blocs I, J, K, L, M. |
| **J7** | Bloc E (SERP) sur les 30 requêtes clés + les 10 principales de H1. **Tout exporter en CSV**. Résiliation. |

> **Avant la fin de l'essai : tout exporter.** Les données ne seront plus accessibles après la résiliation.

---

## Livrables que je produirai à partir de ces données

1. **Classement des annuaires à racheter** : score (trafic × pertinence des mots-clés × qualité des liens × fraîcheur), estimation de valeur et risques.
2. **Carte des mots-clés chiffrée** : volume et coût par clic par famille, puis priorisation selon (volume × coût par clic) / difficulté.
3. **Estimation du potentiel de trafic et de la valeur des prospects** de PatrimoineCheck à 12 et 24 mois.
4. **Liste des concurrents et des sites à démarcher** (liens et partenariats).
5. **Plan des 50 premières pages** à créer (URL, mot-clé cible, type de page).
6. **Carte du marché B2B** : demande des CGP par besoin (logiciel, conformité, prospection, formation, cession), avec les acteurs déjà présents et ceux qui achètent de la publicité.
7. **Taille des marchés adjacents** (notaires, avocats, experts-comptables, courtiers) et de la francophonie, pour décider des extensions futures.
8. **Calendrier éditorial et publicitaire** calé sur la saisonnalité.
