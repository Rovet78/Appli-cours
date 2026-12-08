---
name: chaine-2-direction
description: Étape 2 de /chaine — définir la direction visuelle avec Impeccable comme décideur (questions produit, tirage concept-seed, page de décision), apple-design comme barre de finition (technique typo, matières fonctionnelles, principes), puis UI/UX Pro Max, frontend-design, brand et design-system pour compléter et contrôler. Use when running /chaine or when the user types /chaine-2-direction.
argument-hint: "[surface]"
---

# Étape 2 — Direction

**Décideur : Impeccable** (new-work). **Barre de finition : apple-design.** Contributeurs obligatoires : UI/UX Pro Max (après le choix), frontend-design (contrôle), design-system. Spécialistes : design-taste-frontend, brand, prototype.

L'ordre compte : **Impeccable propose le monde en premier**. Si UI/UX Pro Max sort des palettes et des polices avant lui, la direction s'ancre sur des valeurs de base de données, c'est-à-dire sur le look par défaut que l'on veut éviter.

## 1. Lectures (en parallèle)
- `.design/chaine.md` (brief, mode, plateforme, réglages) et PRODUCT.md (dont la ligne « Barre de finition : Apple »).
- Impeccable : `reference/new-work.md` en entier, + `new-work-world.md` si nouveau projet, refonte ou nouveau look, + `mode-<persuade|operate|read>.md` selon le mode. `reference/shape.md` seulement si l'expérience elle-même (parcours, écrans) n'est pas encore claire.
- apple-design : §15 Typographie, §12 Matières & profondeur, §16 Les huit principes.

## 2. Monde visuel — Impeccable (décide)
Suivre `new-work.md` à la lettre, en particulier :
- **Questions produit** d'abord (2 ou 3, outil de question structuré). Ne proposer aucun look avant le tirage.
- **État** de l'étape 1 → branche d'Impeccable : affinage = on garde l'identité existante ; refonte = l'ancien look est un anti-modèle, on le remplace entièrement, jamais à moitié.
- Nouveau monde ou refonte : dériver les sept candidats tirés de l'univers du public, puis lancer **`<skills>/impeccable/scripts/impeccable concept-seed --scope direction --mode <mode>`**. Jamais sauté : c'est ce tirage qui empêche chaque projet de converger vers le même look d'IA.
- Écran ou section dans un monde déjà établi : `concept-seed --scope surface`, ou rien pour une petite extension (voir `new-work.md` §3).
- Choisir la stratégie couleur à partir d'une phrase sur la scène réelle d'usage (qui, où, sous quelle lumière), et vérifier la liste de calibration (crème + serif + terracotta, noir + néon, éditorial à filets, aplats + ombres décalées) : tomber dedans sans que le brief le demande = recommencer.

## 3. Barre Apple appliquée à chaque carte
Avant de présenter les directions, passer chacune au filtre apple-design, **sans changer son monde** :
- **§15** : la police choisie par Impeccable reçoit une approche négative sur les grandes tailles, un interlignage serré sur les titres et plus aéré sur le texte, une hiérarchie par graisse + taille + interlignage. Police système seulement en mode Operate ou en iOS natif.
- **§12** : le verre et le flou seulement comme matière fonctionnelle (barre, feuille, panneau au-dessus d'un contenu qui défile), jamais en décor.
- **§16** : hiérarchie lisible d'un coup d'œil (Simplicité), chaque élément a une raison (Craft), l'émotion visée est nommée (Delight).
- Une carte qui ne peut pas atteindre cette barre sans perdre son monde : le signaler dans sa ligne de risque, ne pas la retirer en silence.

## 4. Contrôles (en parallèle, sur la direction, pas à la place d'Impeccable)
- **frontend-design** : signaler tout ce qui sonne « template / IA par défaut » ; Impeccable tranche.
- Mode Persuade : `design-taste-frontend:design-taste-frontend` (si listé) en second avis.
- Identité à créer ou à respecter : `brand` (voix, logo, couleurs de marque).

## 5. Point d'arrêt : la page de décision d'Impeccable
Présenter avec `impeccable serve-question` comme le décrit `new-work-world.md` (cartes, challengers, re-tirage plus sage / plus audacieux, option standard). Chaque carte porte une ligne « Barre Apple » : ce que la finition Apple y règle. **Attendre le choix.** Si la page ne peut pas tourner, utiliser l'outil de question structuré et le dire.
Direction encore incertaine après un re-tirage → `prototype` : 2 à 3 pistes **vraiment** différentes derrière un sélecteur.

## 6. Après le choix
- **Contrat de direction** d'Impeccable (THESIS, OWN-WORLD, STORY, FIRST VIEWPORT, FORM, FINISH) écrit dans le surface brief (`impeccable surface-brief write`), + une ligne **APPLE BAR** : réglages typo, matières autorisées, émotion visée.
- **UI/UX Pro Max** complète, sans redécider : `python3 <skills>/ui-ux-pro-max/scripts/search.py "<monde choisi>" --domain typography` pour des polices proches si la police choisie n'est pas disponible, `--domain color` pour vérifier contrastes et rôles. Si `design-system/<projet>/MASTER.md` existe : le lire d'abord, ne jamais `--force` sans accord.
- **design-system** (obligatoire) : tokens 3 couches (primitif → sémantique → composant) tirés du monde choisi. L'export `search.py ... --design-system --tokens css` (ou `dtcg`) peut servir de squelette, mais les valeurs viennent du contrat d'Impeccable. Persister avec `--persist --output-dir "<racine du projet>"` si l'utilisateur veut garder MASTER.md.
- DESIGN.md (Impeccable), section « 2 Direction » + « Apports » dans `.design/chaine.md` (y noter le seed, ce qui a été refusé et pourquoi), cocher.
