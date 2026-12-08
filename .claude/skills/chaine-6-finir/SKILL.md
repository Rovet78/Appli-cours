---
name: chaine-6-finir
description: Étape 6 de /chaine — finition avec Impeccable polish et sa revue de fin (contrat de direction), la barre Apple (apple-design), la checklist avant livraison d'UI/UX Pro Max (pro-rules), mobile-native, puis handoff, mise à jour du design system et learn-taste. Use when running /chaine or when the user types /chaine-6-finir.
argument-hint: "[écran ou composant]"
---

# Étape 6 — Finir

**Décideur : Impeccable** `polish` + revue de fin. **Barre de finition : apple-design.** Contributeurs obligatoires : UI/UX Pro Max, design-system, learn-taste, mobile-native (web).

1. Lire `.design/chaine.md` et le contrat de direction du surface brief. Relire Impeccable `reference/craft-floor.md` avant toute retouche.
2. Impeccable `polish` (`reference/polish.md`), vérifié aux vraies tailles, bureau + téléphone, tous les états (ouvert, fermé, survol, focus, erreur, vide, texte trop long).
3. **apple-design** : §17 Process + « Quick Reference », et le test de la barre Apple sur le rendu final :
   - chaque appui répond immédiatement ;
   - tout mouvement peut être rattrapé en cours de route ;
   - le tracking typographique change avec la taille ;
   - on comprend la hiérarchie d'un coup d'œil ;
   - le verre n'apparaît que là où il a une fonction ;
   - chaque espacement et chaque durée se justifient.
4. **UI/UX Pro Max** (obligatoire) : dérouler la checklist avant livraison de `references/pro-rules.md` (icônes, retour tactile, contraste en mode sombre, zones sûres…) et corriger chaque point manquant.
5. **mobile-native** (web) : un dernier passage sur « Never Ship », et rappeler à l'utilisateur de tester sur un vrai téléphone (règle 11 du skill).
6. **Revue de fin d'Impeccable** (`new-work.md` §7) : le rendu est-il fidèle au contrat de direction (et au comp en comp-led, avec `impeccable comp-diff`) ? Rapporter le verdict tel quel, sans l'adoucir. La ligne FINISH du contrat n'est tenue qu'avec cette revue, son verdict, DESIGN.md à jour et la provenance de chaque image livrée.
7. **design-system** : Impeccable `extract` (tokens et composants réutilisables) puis `document` pour que DESIGN.md reflète ce qui a été construit.
8. Dev qui reprend le travail ou demande explicite → `design:design-handoff` si listé.
9. **Mise en ligne prévue** → `launch` (checklist, annonce, liste d'attente). **Travail à reprendre dans une autre session** → lire `<skills>/handoff/SKILL.md` et écrire le document de passation.
10. **learn-taste** (obligatoire) : chaque correction faite par l'utilisateur pendant la chaîne devient une règle avec sa raison (DESIGN.md, skill projet ou lint). Une correction qui dit « plus Apple » ou « moins IA » s'ajoute aussi à la ligne « Barre de finition » de PRODUCT.md.
11. Cocher l'étape, puis le tableau final de `/chaine` : étape → fait → skills qui ont contribué → statut.
