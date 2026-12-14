# VintedTool — notes pour Claude

## Langue

- Annonces en **français** (la majorité des acheteurs sont français), pas en italien.

## Règle : titres et descriptions doivent sonner écrits par un humain

Le générateur SEO (`generate_seo()` dans `app.py`, templates dans
`DESCRIPTION_TEMPLATES`) produit un **squelette**, pas un livrable. Il sert
de point de départ pour choper les mots-clés (`data/seo_keywords.json`) et
la fourchette de prix — jamais à copier-coller tel quel dans une annonce ou
dans `notes` / `titre` de `data/stock.json`.

Avant d'enregistrer un titre/description pour un article (photo envoyée,
demande de listing, etc.), toujours réécrire à la main :

- **Phrases variées**, pas de structure figée répétée à l'identique d'une
  annonce à l'autre ("✅ État — description courte" copié tel quel = signal
  robot pour l'acheteur et pour l'algo).
- **Spécifique à l'article réel** : détails vus sur les photos (couleur
  exacte, matière, état des semelles/coutures/finitions), pas de
  remplissage générique ("coutures parfaites", "aucun défaut visible")
  sauf si vérifié sur les photos.
- **Mots-clés SEO intégrés naturellement** dans le titre et le corps du
  texte (marque, type, matière, certifications le cas échéant — ex. "S1P
  SRC" pour du matériel de sécurité), jamais en liste de tags collée à la
  fin façon spam.
- **Ton cohérent avec la manière dont Nikolai écrit** : direct, factuel,
  pas de superlatifs creux ("magnifique", "sublime").

Le format du skill `vinted-seller` (titre / prix / description / tips
photo / astuce pro) reste la structure de réponse à suivre — c'est la
rédaction à l'intérieur de chaque section qui doit être réécrite à la main,
pas générée mot pour mot par le template Flask.

## Où ça vit

- `data/stock.json` : suivi prix (affiché / cible / minimum) + statut par
  article — pas de champ description complète, `notes` reste un résumé
  court et réel de l'état.
- `data/seo_keywords.json` : banque de mots-clés par catégorie, à piocher
  dedans, pas à recopier en bloc.
- `/generate` (`generate.html`) : outil d'aide au brouillon, le résultat
  qu'il affiche doit être retravaillé avant usage réel.

## Mode opératoire par article

1. **Identifier l'article** à partir des photos : catégorie, marque (zoomer mentalement sur l'étiquette), taille, matière, couleur, coupe, état.
2. **Étiquette illisible ou marque ambiguë** → demander à Nikolai la marque/taille exacte plutôt que de deviner. C'est la seule info à lui demander ; ne pas redemander le reste (mesures, envoi, etc.), il complètera lui-même si besoin.
3. **Repérer les défauts visibles** (tache, fil qui dépasse, décoloration, accroc) et les signaler noir sur blanc, même si ça fait baisser le prix. Honnêteté > vente rapide — un défaut caché = retour + litige garanti.
4. **Ajuster le tier de la marque** avant de pricer : sans marque = entrée de gamme ; marque type Zara/Piazza Italia = entrée-milieu ; ligne premium arrêtée (ex: Zara Sartorial) ou marque reconnue (Levi's, etc.) = tier premium même si le prix Vinted classique du "basique" de la marque est bas.
5. **Prix** : toujours donner un chiffre précis + une fourchette de négociation (affiché ~15-20% au-dessus du plancher réel), jamais "mets un bon prix".

## Format de réponse — RÈGLE IMPORTANTE

**Ne pas utiliser le template avec émojis (✅📏📐🎨🧵✨⚠️📦🔁) proposé par défaut par le skill vinted-seller.** Nikolai l'a explicitement recadré : les descriptions doivent sonner comme écrites par un vrai vendeur, pas comme un formulaire généré par IA.

Réponse attendue, courte et directe :
- **Titre annonce** (une ligne, format Vinted)
- **Description** : un paragraphe fluide, ton naturel, sans puces ni émojis — marque, taille, matière, coupe, état, défaut(s) si présent(s), mention envoi/bundle glissée naturellement dans la phrase
- **Prix** : chiffre + fourchette + justification en une phrase (pourquoi ce prix, pas un autre)
- Conseils photos ou astuce pro **seulement si vraiment utile** — pas systématiquement, pas en rubriques figées

## Pricing — repères rapides (voir aussi le skill vinted-seller pour le détail complet)

- Pantalon/jean sans marque : 6-20€ ; marque premium : 25-55€ ; ligne premium arrêtée type Zara Sartorial : viser le haut de la fourchette premium
- Pull/sweat sans marque : 8-20€ ; marque reconnue (Levi's...) : 20-55€, à réduire si défaut visible
- Blazer sans marque forte mais bonne matière (coton, doublure qualitative) : 18-25€, ne pas brader sous le niveau Zara/H&M basique
- Grandes tailles (peu de concurrence) et pièces avec détail qualitatif (satiné, chiné pailleté, doublure fleurie) : ne pas sous-coter, argument de différenciation réel

## Ce que Nikolai ne veut PAS

- Pas de flatterie ni de validation creuse ("super article !")
- Pas de format robotique/checklist si une phrase suffit
- Pas de silence sur un défaut visible, même minime
