# Audit technique de patrimoinecheck.com : plan d'action

*Source : Semrush Site Audit, projet 32412330, audit terminé le 17 décembre 2026, croisé avec le code du site (dépôt `patrimoinecheck`, commit 2b76a2b) et la configuration Vercel.*

---

## 1. En résumé

- **Le site est techniquement sain** : 0 erreur, aucun lien cassé, HTTPS en ordre, toutes les pages à 2 clics maximum de l'accueil.
- **Les 26 pages « bloquées » le sont volontairement** : c'est la règle d'indexation du site, pas un bug (détail au point 3).
- **L'audit n'a vu que 100 pages** sur environ 250 dans le plan du site : il faut le relancer avec une limite plus haute.
- Les vrais chantiers SEO portent sur le **contenu** (pages ville trop courtes, fiches cabinets pas encore indexables) plus que sur la technique.

---

## 2. Ce que couvre l'audit

| Élément | Valeur | Conséquence |
|---|---|---|
| Pages explorées | **100 sur une limite de 100** | Limite atteinte. Le plan du site compte **253 adresses** : plus de la moitié du site n'a pas été auditée. |
| Rendu JavaScript | Désactivé | Sans conséquence ici : le site (Next.js) envoie son contenu dans le HTML. |
| Profondeur | 5 pages à 0 clic, 75 à 1 clic, 20 à 2 clics | Très bonne architecture. |
| Erreurs | **0** | |
| Avertissements / remarques | 85 / 29 | Détail ci-dessous. |
| Balisage détecté par Semrush | Open Graph et Twitter Card sur 95 pages, **Schema.org sur 0 page** | Pourtant le code ajoute des données structurées (fil d'Ariane sur les pages ville, accueil, fiches). À vérifier avec le test des résultats enrichis de Google (point 7). |

---

## 3. Les problèmes trouvés, et ce qu'ils valent vraiment

| Problème Semrush | Pages | Verdict après lecture du code |
|---|---|---|
| **Bloquées pour l'exploration** (issue 4) | 26 | **Voulu.** 24 fiches /cabinet/… sont en `noindex, follow` parce qu'elles n'ont encore ni avis publié, ni contrôle réussi, ni 4 faits déclarés (`src/lib/indexable.ts`). Les 2 fiches `exemple-…` sont les cabinets fictifs de démonstration pour la vente, volontairement hors moteurs. /mentions-legales et /confidentialite : normal. |
| Faible ratio texte / HTML (issue 112) | 61 | Remarque Semrush sans conséquence démontrée. À ignorer. |
| H1 identique au titre (issue 105) | 10 | Mineur. 8 guides, /conseillers/toulouse, /conseillers/bordeaux. |
| Titre trop long (issue 102) | 6 | Mineur. /outils, /guides, /cgp, /guides/pourquoi-un-conseiller, /guides/ce-que-rapporte-un-conseiller, /observatoire/indicateurs/nombre-de-cif. |
| **Contenu trop court** (issue 117) | 5 | **À traiter** pour /conseillers/le-havre, /conseillers/brest, /conseillers/auxerre (pages cibles « cgp + ville »). /cgp/guides et /opposition : secondaire. |
| Méta-description absente (issue 106) | 3 | /cgu, /cgv, /opposition : sans importance. |
| Une seule page fait un lien vers la page (issue 213) | 3 | URL à paramètres : /conseillers?projet=bourse, ?projet=prevoyance, ?rdv=ligne&page=3. |

**Sur la protection Vercel :** l'anti-robots est actif en mode « challenge » sur tout le site (sauf robots.txt, sitemap.xml, llms.txt). Vercel laisse passer les robots vérifiés (Googlebot, Bingbot, et Semrush puisqu'il a pu explorer). En revanche, **les outils non vérifiés sont bloqués**, et c'est le cas de certains robots d'IA. À surveiller si la visibilité dans ChatGPT ou Perplexity est un objectif.

---

## 4. Plan d'action

### À faire tout de suite

1. **Relancer l'audit sur tout le site** avec une limite de 500 pages, et le programmer chaque semaine. Le connecteur n'indique aucun coût en unités API pour cette action : elle consomme le quota de pages d'audit de l'abonnement. C'est la seule façon de voir les pages ville et les fiches au-delà des 100 premières.
2. **Mettre en place le suivi de positions** (Position Tracking, déjà activé dans le projet) sur les 50 à 100 requêtes prioritaires : « cgp + ville », « simulateur succession », questions de succession. C'est la donnée qui manquera le plus après l'essai.

### Ensuite (pages qui rapportent)

3. **Étoffer les pages ville trop courtes** (Le Havre, Brest, Auxerre, puis toutes celles dans le même cas une fois l'audit complet). Ajouter : nombre de cabinets et de CIF dans la ville, honoraires constatés, questions fréquentes locales, liens vers les villes voisines.
4. **Faire passer les fiches cabinets au-dessus du seuil d'indexation.** C'est le principal levier : le concurrent cabinet-gestion-patrimoine.fr capte du trafic sur les noms de cabinets (« valoria capital » 1 300 recherches par mois, « prosper conseil » 1 300). Une fiche devient indexable dès qu'elle a un avis publié, un contrôle réussi (ORIAS, association, RC pro, sanctions) ou 4 faits déclarés.
   - Piste rapide : les **contrôles ORIAS et association** sont faisables sans le cabinet. Si une fiche contrôlée devient indexable automatiquement, lancer ces contrôles sur toutes les fiches ouvre des centaines de pages aux moteurs.
   - Le seuil de 4 faits est noté dans le code comme une « hypothèse de départ, à revoir avec la Search Console ».
5. **URL à paramètres** (`/conseillers?projet=…`) : ajouter une balise canonique vers `/conseillers`, ou créer de vraies pages dédiées là où il existe un volume de recherche (« conseiller patrimoine prévoyance »).

### Améliorations rapides (1 heure de travail)

6. Raccourcir les **6 titres trop longs** (50 à 60 caractères, mot-clé principal en premier).
7. **Vérifier les données structurées** de l'accueil, d'une page ville et d'une fiche indexable avec le test des résultats enrichis de Google, puisque Semrush n'en détecte aucune. Ajouter `Article` et `FAQPage` sur les guides, qui n'en ont pas.
8. Différencier H1 et titre sur les 10 pages concernées, pour couvrir une variante de la requête.

---

## 5. Ce qui n'a pas pu être vérifié

- Les Core Web Vitals (vitesse réelle) : PageSpeed Insights ou Search Console.
- L'indexation réelle par Google : Search Console, rapport « Pages ».
- Les pages au-delà des 100 premières explorées.
- Le rendu final des pages : l'anti-robots Vercel bloque aussi les requêtes de Claude.

---

## 6. État d'avancement (17 décembre 2026)

| Action | État |
|---|---|
| Relancer l'audit sur 500 pages | **Fait** : limite passée à 500, audit lancé. |
| Suivi de positions | **Abandonné** : l'abonnement est coupé le 18 décembre, le suivi n'aurait collecté qu'un jour de données. |
| URL à paramètres | **Déjà en place** : /conseillers déclare une balise canonique vers /conseillers. |
| Données structurées des guides | **Déjà en place** (Article et fil d'Ariane). Le « 0 » de Semrush est un défaut de détection. |
| Titres trop longs et H1 identique au titre | **Fait** sur la branche `claude/seo-titres-audit-semrush` du dépôt patrimoinecheck (pas encore en production) : 7 guides ont un titre Google distinct du H1, et /outils, /guides, /cgp et les indicateurs de l'observatoire ont un titre de 60 caractères au plus. |
| Pages ville trop courtes | À faire : dépend des données de chaque ville. |
| Fiches cabinets indexables | À décider : lancer les contrôles ORIAS et association sur toutes les fiches. |
