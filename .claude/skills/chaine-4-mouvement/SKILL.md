---
name: chaine-4-mouvement
description: Étape 4 de /chaine — ajouter et améliorer le mouvement qui sert, décidé par les skills d'Emil Kowalski avec apple-design (ressorts, interruptibilité, gestes), improve-animations (audit et plan du mouvement existant), mobile-native (gestes tactiles sur le web), UI/UX Pro Max (règles UX du mouvement, presets GSAP) et Impeccable (ton, craft floor). Use when running /chaine or when the user types /chaine-4-mouvement.
argument-hint: "[écran ou composant]"
---

# Étape 4 — Mouvement

**Décideurs : Emil (`animate`) + apple-design**, à égalité ; Emil tranche sur les valeurs (durée, courbe), apple-design sur la physique (ressorts, interruption, élan). Contributeurs obligatoires : improve-animations (si du mouvement existe déjà), UI/UX Pro Max, Impeccable, design-system. Spécialistes : mobile-native, gestures, choreograph, animate-expo.

1. Lire `.design/chaine.md`. Étape marquée à sauter → le dire, s'arrêter.
2. Lectures (en parallèle) : `animate`, `find-animation-opportunities`, apple-design §2 à §11 et §13, Impeccable `reference/animate.md` (le ton : combien de mouvement ce mode supporte) et `reference/craft-floor.md` (règle « Motion » : un seul moment signé, pas la même entrée sur chaque section ; à relire avant toute modification).
3. **Inventaire, en deux temps** :
   - **Le mouvement qui existe déjà** (refonte, affinage, ou animations ajoutées à l'étape 3) → `improve-animations` : son audit (phases 1 à 3) classe ce qui est raté, mal réglé ou inutile, par priorité. Il écrit des plans, il ne touche pas au code : c'est cette étape qui les applique. Projet déjà trop animé → `remove-animations` sur ce que l'audit condamne.
   - **Le mouvement qui manque** → `find-animation-opportunities` liste ce qui doit bouger et rejette le reste.
   Fusionner les deux listes en une seule, triée par priorité.
4. **UI/UX Pro Max** (obligatoire) : `python3 <skills>/ui-ux-pro-max/scripts/search.py "<interaction>" --domain ux` pour chaque type de mouvement retenu (durées, interruption, réduction). Projet en GSAP → `--domain gsap` pour le preset, adapté ensuite aux valeurs d'Emil.
5. **Réaliser** chaque point de la liste avec `animate`, plus selon le cas :
   - plusieurs éléments ensemble → `choreograph` ;
   - doigt, drag, swipe, sheet → `gestures` + apple-design §5 (passage de vitesse), §6 (projection d'élan), §9 (rubber-banding) ;
   - **web sur téléphone** (sheet, carrousel, plein écran, glisser) → `mobile-native` : défilement qui part dans le mauvais sens, pull-to-refresh qui détourne le geste, sélection de texte à l'appui long, réaction au toucher ;
   - React Native / Expo → `animate-expo` à la place d'`animate` (+ haptique, apple-design §13) ;
   - effet sans nom → `animation-vocabulary`.
6. **Ressorts** pour tout ce qui répond à un geste ou un clic (apple-design §4), tout doit être interruptible (§3). Les entrées de page suivent Impeccable : un seul moment signé, ease-out exponentiel. Réduction de mouvement prévue dès maintenant (apple-design §14).
7. Durées, ressorts et courbes dans des tokens de mouvement (`design-system`).
8. Section « 4 Mouvement » + « Apports » : élément, propriété, durée/ressort, courbe, pourquoi, et ce que l'audit d'`improve-animations` a fait corriger ou retirer. Cocher.
