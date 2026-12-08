---
name: chaine
description: Chaîne de design complète, étape par étape — cadrer → direction → construire → mouvement → vérifier → finir — qui fait travailler TOUS les skills de design ensemble, avec Impeccable qui choisit le monde visuel et apple-design qui fixe la barre de finition (plus UI/UX Pro Max, Emil Kowalski, improve-animations, mobile-native, frontend-design, design-system, ui-styling, break-ui…), chacun avec un rôle précis à chaque étape. Garde l'état dans .design/chaine.md pour reprendre où on s'est arrêté. Use when the user types /chaine or wants the full design pipeline. For a targeted fix, use /tout instead.
argument-hint: "[ce que tu veux construire ou refaire]"
---

# Chaîne — tous les skills de design, chacun à sa place

Demande : **$ARGUMENTS**

## Principe
Tous les skills participent, mais **pas tous de la même façon** :
- **Décideur** (un par étape) : tranche quand les avis divergent.
- **Contributeurs obligatoires** : toujours lus et appliqués à l'étape, leurs apports sont intégrés et tracés.
- **Spécialistes** : appelés quand le cas se présente (gestes, Expo, iOS, graphiques, toasts…).

C'est ce qui donne le meilleur des deux mondes : la richesse de tous les skills sans le compromis tiède de skills qui se contredisent.

## Le duo de tête : Impeccable choisit le monde, Apple fixe la barre
Le goût de l'utilisateur : **la propreté d'Apple** (précision, retenue, typo soignée, réactivité) **et la nouveauté d'Impeccable** (un monde visuel qui ne ressemble à rien de généré). Les deux ne jouent pas le même rôle :
- **Impeccable décide du monde visuel** : palette, voix typographique, composition, matières. Son vrai moteur anti-IA, c'est le tirage `concept-seed` + la page de décision de `new-work-world.md` : on ne le saute jamais, et aucune autre source (UI/UX Pro Max compris) ne propose de look avant lui.
- **Apple fixe la barre de finition**, quel que soit le monde : technique typographique (§15), hiérarchie par la retenue (§16 Simplicité ≠ minimalisme), réactivité (§1), cohérence spatiale (§7), sensation du mouvement (§2-§11). C'est exactement ce qu'Impeccable appelle un produit de référence : il fixe le niveau de finition, pas le monde (`new-work-world.md`).
- Résultat visé : **un monde neuf exécuté avec une rigueur Apple**. Jamais un clone d'Apple (verre partout, police système, blanc et gris) : c'est un des looks par défaut que l'IA produit.

Conflits connus et comment les trancher :
| Point | Apple dit | Impeccable dit | Règle de la chaîne |
|---|---|---|---|
| Police | police système par défaut (§15) | refuser la police système comme voix d'affichage d'un monde propre | Impeccable choisit la police ; Apple règle son approche, son interlignage, sa taille optique et la hiérarchie par la graisse. Police système seulement en mode Operate ou en iOS natif. |
| Verre / flou | barres et feuilles translucides (§12) | refuser le verre décoratif | Le verre seulement comme matière fonctionnelle (barre, feuille, panneau au-dessus d'un contenu qui défile), jamais en décor de cartes ou de héros. |
| Couleur | retenue, hiérarchie par la matière | s'engager (Committed, Drenched…) en Persuade | Impeccable choisit la stratégie couleur ; Apple vérifie que la hiérarchie reste lisible d'un coup d'œil. |
| Mouvement | ressorts, interruptible (§3-§4) | un seul moment signé, ease-out exponentiel | Ressorts pour tout ce qui répond à un geste ou un clic ; un seul moment signé pour les entrées de page. |

Ce goût s'écrit une fois dans PRODUCT.md (étape 1) pour qu'Impeccable le relise à chaque session.

## Qui fait quoi, à chaque étape

| Skill | 1 Cadrer | 2 Direction | 3 Construire | 4 Mouvement | 5 Vérifier | 6 Finir |
|---|---|---|---|---|---|---|
| **Impeccable** | **Décide** (context, init, critique) | **Décide** (new-work → `concept-seed` → page de décision) | **Décide** (contrat de direction, craft-floor) | contribue (animate, ton, craft-floor) | contribue (audit, critique, bolder/quieter/distill/typeset) | **Décide** (polish + revue de fin) |
| **apple-design** | §16 Purpose et Simplicité (ce qu'on ne fait pas) | **barre de finition** : §15 technique typo, §12 matières fonctionnelles, §16 | §1, §7, §16 tactiques (orientation, regroupement, libellés), §17 | **Décide** avec Emil (§2-§11, §13) | relecteur « barre Apple » | §17 + Quick Reference |
| **UI/UX Pro Max** | `--domain product` | **après** le choix du monde : alternatives de polices, contraste, tokens | `--stack`, `ux`, `icons`, `chart` | `--domain ux` motion, `gsap` si GSAP | `quick-reference.md` P1→P10 | `pro-rules.md` checklist |
| **frontend-design** | — | contrôle anti-générique de la direction choisie | lu avec craft-floor | — | relecteur anti-générique | — |
| **design-taste-frontend** (plugin) | — | 2e avis (Persuade) | — | — | — | — |
| **brand** | si identité à définir | voix + identité | — | — | cohérence | — |
| **design-system** | — | tokens 3 couches | tokens appliqués | tokens de mouvement | noms/valeurs en dur | `extract`/`document` |
| **ui-styling / pick-ui-library / ask-sonner** | — | — | composants | — | — | — |
| **prototype** | — | 2-3 pistes si doute | — | — | — | — |
| **Emil** (animate, choreograph, gestures, emil-design-eng…) | — | — | emil-design-eng (états) | **Décide** | review-animations, animation-performance | — |
| **improve-animations** | — | — | — | audit du mouvement existant + plan (refonte / affinage) | relecteur du mouvement de tout le projet | — |
| **mobile-native** (web) | — | — | règles de base appliquées en construisant | gestes tactiles, sheets, carrousels | relecteur | — |
| **break-ui** | — | — | — | — | contribue | — |
| **design:*** (plugins) | user-research | — | ux-copy | — | accessibility-review, design-critique | design-handoff |
| **grilling** | brief flou → interrogatoire | — | — | — | — | — |
| **Marketing** (product-marketing, site-architecture, copywriting, marketing-psychology, cro, seo-audit, schema, ai-seo, launch) | Persuade : product-marketing, site-architecture | — | copywriting (**décide des mots**), marketing-psychology, signup/onboarding | — | cro, seo-audit, schema, ai-seo | launch |
| **humanizer** | — | — | passe finale sur les textes | — | relecteur | — |
| **handoff** | — | — | — | — | — | si reprise ailleurs |
| **learn-taste** | — | — | — | — | — | contribue |

## Fichier d'état : `.design/chaine.md`
À la racine du projet. Chaque étape le **lit** au début et **ajoute** sa section : décisions, et une ligne **« Apports »** par skill contributeur (ce qu'il a apporté, ou pourquoi il n'avait rien à dire ici). Si le fichier existe au lancement, reprendre à la première étape non cochée.

```
# Chaîne — <sujet>
- [x] 1 Cadrer — <résumé>
- [ ] 2 Direction
## 1 Cadrer
Décisions : …
Apports : Impeccable → … · UI/UX Pro Max → … · …
```

## Déroulé
1. Skills : `.claude/skills/<nom>/SKILL.md` du projet s'il existe, sinon `~/.claude/skills/<nom>/SKILL.md` (= `<skills>`). Plugins (`design:*`, `design-taste-frontend:design-taste-frontend`, `dataviz`) via le Skill tool s'ils sont listés, sinon on passe en le disant.
2. UI/UX Pro Max : toujours `python3 <skills>/ui-ux-pro-max/scripts/search.py` (pas le chemin `${CLAUDE_PLUGIN_ROOT}`), en suivant son Query Contract.
3. Lire le SKILL.md de chaque étape **au moment de l'étape**, puis toutes ses lectures obligatoires **en parallèle**.
4. Seul point d'arrêt obligatoire : fin de l'étape 2, sur la **page de décision d'Impeccable** (pas une présentation en texte à la place).
5. **Impeccable dans toutes les étapes** : nouvelle session → relancer `<skills>/impeccable/scripts/impeccable context` en début d'étape (une fois par session). **Avant toute modification d'interface, aux étapes 3 à 6** (corrections comprises) : lire `<skills>/impeccable/reference/craft-floor.md`.
6. Entre deux étapes : « Étape N faite — <résultat>. Étape N+1 : <quoi>. »
7. Fin : tableau étape → ce qui a été fait → skills qui ont contribué → statut.

## Arbitrage
Brief de l'utilisateur > décideur de l'étape > contributeurs. Visuel : Impeccable tranche le monde, Apple tranche la finition (tableau des conflits ci-dessus) ; UI/UX Pro Max complète après coup, frontend-design contrôle. Mots d'une page qui doit convaincre : copywriting tranche, Impeccable garde la mise en forme. Mouvement et sensation : Emil + apple-design tranchent, y compris sur l'`animate` d'Impeccable. Un contributeur qui contredit le décideur est noté dans « Apports » avec la raison du rejet, jamais ignoré en silence.
