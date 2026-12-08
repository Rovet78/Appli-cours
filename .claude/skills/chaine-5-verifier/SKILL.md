---
name: chaine-5-verifier
description: Étape 5 de /chaine — casser et revoir le travail avec toutes les revues en parallèle (Impeccable audit + critique, UI/UX Pro Max par priorités, apple-design « barre Apple », frontend-design anti-générique, break-ui, review-animations, improve-animations, mobile-native, accessibilité, brand, design-system, humanizer, cro et SEO pour les sites publics), puis corriger. Use when running /chaine or when the user types /chaine-5-verifier.
argument-hint: "[écran ou composant]"
---

# Étape 5 — Vérifier

Ici tous les relecteurs travaillent **en même temps** : ils regardent des choses différentes, donc ils ne se contredisent pas.

1. Lire `.design/chaine.md` pour la liste des fichiers.
2. Lancer en parallèle des sous-agents **en lecture seule**. Chacun reçoit le chemin de son SKILL.md (ou référence), les fichiers, et rend une liste : gravité, fichier:ligne, problème, correction proposée.

| Relecteur | Ce qu'il vérifie |
|---|---|
| Impeccable `audit` (`audit.native.md` en natif) | accessibilité, perf, responsive |
| Impeccable `critique` | hiérarchie, UX, fidélité à la direction |
| **UI/UX Pro Max** `references/quick-reference.md` | les 120 règles, dans l'ordre de priorité 1 → 10 |
| **apple-design** « barre Apple » : §1, §3, §7, §12, §14, §15, §16 | réactivité, interruptibilité, cohérence spatiale, matières fonctionnelles, réduction de mouvement, technique typo, principes ; et la ligne APPLE BAR du contrat est-elle tenue ? |
| **frontend-design** + calibration d'Impeccable (`new-work.md` §4) | anti-générique : la page tombe-t-elle dans un look d'IA connu ? Le contrat de direction a-t-il été adouci ? |
| `break-ui` (mode rapport) | données extrêmes : textes longs, zéro, énormes nombres, emoji, non-latin |
| `review-animations` (si étape 4 faite) | qualité de chaque animation |
| `improve-animations` (audit, phases 1 à 3, si étape 4 faite) | le mouvement de tout le projet : cohérence, priorités, ce qui manque encore |
| `mobile-native` (web) | sa table des symptômes et « Never Ship » : 100vh, encoche, zoom des champs, hover collant, flash au toucher, gestes |
| `design-system` / `design:design-system` | valeurs en dur, noms incohérents |
| `brand` (si identité définie) | cohérence de marque |
| `humanizer` | textes visibles : tournures d'IA, remplissage, promesses gonflées |
| `cro` (mode Persuade) | ce qui freine la conversion : clarté de la promesse, preuve, friction des formulaires, appel à l'action |
| `seo-audit` + `schema` + `ai-seo` (site public) | titres, balises, indexation, données structurées, lisibilité par les IA |
| `design:accessibility-review`, `design:design-critique` | si listés dans la session |

3. Fusionner, dédoublonner, trier : bloquant → important → détail. Deux relecteurs en désaccord → règle d'arbitrage de `/chaine`.
4. Corriger soi-même, un fichier à la fois (jamais plusieurs agents qui éditent), après avoir relu Impeccable `reference/craft-floor.md`. Quand un problème touche l'ensemble, passer par la commande d'Impeccable faite pour ça plutôt que retoucher au hasard :
   - « fait IA », fade, trop sage → `bolder` ;
   - trop chargé, pas assez « Apple » → `quieter` ou `distill` ;
   - typo faible → `typeset` ; rythme et espacements → `layout` ; couleur timide → `colorize`.
   Saccades → `animation-performance`. Cas limites → Impeccable `harden`. Lenteurs → Impeccable `optimize` + `python3 <skills>/ui-ux-pro-max/scripts/search.py "<problème>" --domain react` en React.
5. Revoir le rendu bureau + téléphone.
6. Section « 5 Vérifier » + « Apports » : trouvé / corrigé / laissé avec raison, par relecteur. Cocher.
