---
name: chaine-1-cadrer
description: Étape 1 de /chaine — comprendre le projet et la demande, fixer le brief, le mode de surface, la plateforme et le type de produit, avec Impeccable (décideur), UI/UX Pro Max, grilling (interrogatoire), product-marketing et brand. Pas de code UI. Use when running /chaine or when the user types /chaine-1-cadrer.
argument-hint: "[demande]"
---

# Étape 1 — Cadrer

**Décideur : Impeccable.** Contributeurs obligatoires : UI/UX Pro Max, apple-design (§16). Spécialistes : grilling, product-marketing, site-architecture, brand, design:user-research, design:research-synthesis.

1. Lire `.design/chaine.md` s'il existe.
2. **Impeccable** : lancer `<skills>/impeccable/scripts/impeccable context` (cwd = projet) ; en cas d'échec, règle « Launcher unavailable ». Pas de PRODUCT.md → `init` (`reference/init.md`). Interface existante → `critique` (`reference/critique.md`).
3. **UI/UX Pro Max** (obligatoire) : `python3 <skills>/ui-ux-pro-max/scripts/search.py "<type de produit> <secteur> <mots-clés>" --domain product` → récupérer le profil produit (patterns attendus, style et palette typiques, pièges). Lire la table « Rule Categories by Priority » de son SKILL.md pour savoir quelles règles pèseront le plus sur ce produit.
4. **Brief flou ou gros projet** → lire `<skills>/grilling/SKILL.md` et mener l'interrogatoire par rounds (questions numérotées + réponse recommandée) jusqu'à ce que plus rien ne soit supposé. Les faits se cherchent soi-même, seules les décisions vont à l'utilisateur.
5. **Mode Persuade** (site, landing, page de vente) → `product-marketing` : créer ou lire `.agents/product-marketing.md` (cible, positionnement, mots des clients, voix). Plusieurs pages → `site-architecture` (pages, navigation, URL).
6. Spécialistes : identité de marque inexistante → `brand` ; retours utilisateurs fournis → `design:research-synthesis` ; besoin d'enquêter → `design:user-research`.
7. **apple-design §16** (Purpose, Simplicité ≠ minimalisme) : lister ce qu'on **ne fera pas** et le chemin principal à montrer en premier. Une fonction qui ne paie pas l'attention qu'elle demande sort du brief.
8. **Goût de l'utilisateur dans PRODUCT.md** (une fois par projet, s'il n'y est pas) : ajouter en engagement de marque « Barre de finition : Apple (précision, retenue, typographie soignée, réactivité immédiate). Monde visuel : libre, à choisir par Impeccable ; jamais un clone d'Apple. » Apple sert de **référence de finition**, pas de monde imposé : ne pas l'écrire comme une esthétique épinglée, sinon le tirage d'Impeccable n'a plus rien à proposer.
9. Décider et écrire :
   - **Brief** (3 à 5 lignes) : pour qui, pour quoi, contraintes imposées.
   - **Mode** Impeccable : Persuade / Operate / Read / Experience.
   - **Plateforme** : web (stack exacte pour `--stack`), Expo, iOS natif.
   - **État** : nouveau / refonte / affinage.
   - **Réglages UI/UX Pro Max** pour l'étape 2 : `--variance`, `--motion`, `--density` (1-10) déduits du mode (ex. Operate → density haute, motion basse ; Persuade → variance haute).
   - **Spécialistes à prévoir** : gestes, Expo, iOS, graphiques, toasts, RTL, `mobile-native` si web consulté sur téléphone, `improve-animations` si le projet existant a déjà du mouvement…
10. Section « 1 Cadrer » + « Apports » dans `.design/chaine.md`, cocher.

Pas de code.
