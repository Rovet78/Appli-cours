---
name: chaine-3-construire
description: Étape 3 de /chaine — construire l'interface selon le contrat de direction validé, avec Impeccable (décideur), apple-design (barre de finition), UI/UX Pro Max (stack, UX, icônes, graphiques), frontend-design, emil-design-eng, mobile-native, design-system, copywriting + humanizer pour les textes, et les bons composants (ui-styling, pick-ui-library). Animations à l'étape 4. Use when running /chaine or when the user types /chaine-3-construire.
argument-hint: "[écran ou composant]"
---

# Étape 3 — Construire

**Décideur : Impeccable** (contrat de direction + craft floor). **Barre de finition : apple-design.** Contributeurs obligatoires : UI/UX Pro Max, frontend-design, emil-design-eng, design-system, mobile-native (web). Spécialistes selon la stack et le contenu.

## 1. Lectures (en parallèle, juste avant la première modif d'UI)
- `.design/chaine.md`, DESIGN.md, tokens, et le **contrat de direction** du surface brief (`impeccable surface-brief read <cible>`) avec sa ligne APPLE BAR.
- Impeccable `reference/new-work.md` §6 (construire : comp-led ou code-led, selon ce que la page de décision a fixé) et `reference/craft-floor.md` (+ `ios.md` / `android.md` en natif, `visualize.md` s'il y a des données ou un comp à suivre).
- frontend-design SKILL.md (exigences de réalisation : typographie, détails, pas de défauts génériques).
- emil-design-eng (états hover / press / focus / disabled, tooltips, popovers).
- apple-design §1 Réponse, §7 Cohérence spatiale, §16 règles tactiques (orientation : où suis-je, où aller, comment sortir ; regroupement et correspondance ; libellés précis), §17 Process (interaction et visuel conçus ensemble).
- **mobile-native** (web) : « Baseline » et « Never Ship ».

## 2. UI/UX Pro Max (obligatoire)
- `python3 <skills>/ui-ux-pro-max/scripts/search.py "<composants clés>" --stack <stack>` pour les règles d'implémentation de la stack.
- Une requête `--domain ux` par comportement important (formulaires, validation, navigation, états vides…) : chercher le **résultat attendu** d'abord, la stack ensuite.
- `--domain icons` pour le jeu d'icônes ; `--domain chart` s'il y a des graphiques ; `--domain react` en React/Next.

## 3. Composants
- Toute dépendance (dialog, dropdown, drawer, command menu, drag & drop, graphique, OTP, virtualisation) → `pick-ui-library` d'abord.
- shadcn / Tailwind → `ui-styling`. Toasts → `ask-sonner`. Graphiques / KPI → `dataviz`. iOS natif → `write-swift`. Widgets iOS → `widgetkit:widgetkit` si listé.
- Toutes les valeurs passent par les tokens de `design-system` : aucune couleur, taille ou espacement en dur.

## 4. Construire
- Construire **le contrat de direction**, pas une version adoucie : en comp-led, le comp approuvé fait loi ; en code-led, FIRST VIEWPORT et l'interaction signature font loi.
- **Barre Apple pendant la construction** : retour visuel au moment de l'appui (jamais au relâchement), tracking typographique selon la taille (jamais une valeur unique), hiérarchie par graisse + taille + interlignage, chaque espacement défendable, verre uniquement là où la ligne APPLE BAR l'autorise.
- **mobile-native** (web) : appliquer sa Baseline dès maintenant (hauteur `dvh`, champs à 16px minimum, `touch-action`, survol seulement sur appareil qui le permet, pas de flash au toucher), plus sa correction n° 7 pour l'encoche dès qu'une mise en page va jusqu'aux bords. Prévenir coûte moins cher que corriger à l'étape 5.
- Pas d'animation décorative (étape 4), seulement les transitions d'état indispensables.
- Textes : **mode Persuade** → `copywriting` décide des mots (titre, promesse, sections, appels à l'action ; s'appuie sur `.agents/product-marketing.md`) et `marketing-psychology` pour la preuve sociale et l'ordre des arguments, sans manipulation. **Autres modes** → Impeccable `clarify` + `design:ux-copy` si listé. Dans tous les cas, passe finale `humanizer` sur chaque texte visible.
- Inscription / essai → `signup`. Premier lancement : Impeccable `onboard` + `onboarding` (moment « aha », temps jusqu'à la valeur).
- États vides : Impeccable `onboard`.
- Regarder le rendu bureau + téléphone, corriger par lots.

## 5. Sortie
Section « 3 Construire » + « Apports » dans `.design/chaine.md` : fichiers, composants, règles UX appliquées. Cocher.
