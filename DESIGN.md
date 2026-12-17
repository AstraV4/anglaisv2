# DESIGN.md · Tournure

Direction : **Éditorial**, choisie par le propriétaire (option A sur quatre). C'est une revue d'anglais bien éditée dans laquelle on étudie, pas un jeu.
- Mode « operate » pour les écrans de l'appli.
- Mode « read » pour le lecteur et la grammaire.
- Mode « persuade » pour la page d'accueil visiteur.

## Couleurs (tokens dans `src/head.html`, `light-dark()`)
| Rôle | Clair | Sombre |
|---|---|---|
| Fond papier `--bg` | #FBF8F2 | #16140F |
| Panneau latéral `--side` | #F4EFE5 | #1A1712 |
| Carte `--card` | #FFFDF9 | #1E1B16 |
| Encre `--ink` | #1C1915 | #EDE6D8 |
| Texte secondaire `--mute` | #655D51 (6,1:1) | #A69C8A (6,8:1) |
| Filets `--line` / `--rule` | #E3DACA / #1C1915 | #2E2922 / #6E6556 |
| Accent bordeaux `--accent` | #8E2A2A | #DE7F76 |
| Juste `--ok` / Faux `--no` | #2D6A3E / #A3322E | #86C595 / #EC8C82 |
| Surligneur `--mark` | #F2E1AE | #4D4020 |

Couleurs de reliure, une par niveau (`LC` dans `src/core.js`), avec le texte papier (#F6F0E4) dessus à 6,8:1 ou plus :
- A1 forêt #29523E
- A2 marine #213B63
- B1 bordeaux #832626
- B2 ocre #6A4309
- C1 prune #553459
- C2 ardoise #38434F

## Typographie
- **Literata** (une police pensée pour les liseuses), en 400 et 500, avec l'italique :
  - le texte anglais ;
  - les titres ;
  - les traductions, en italique ;
  - les chiffres d'affichage.
- **Figtree** 400 et 500 pour l'interface : libellés, boutons, navigation.
- Échelle fixe :
  - 13 / 14 / 16 / 19 / 21 / 26 / 32 / 38 / 46 px ;
  - page visiteur : h1 60, h2 52.
- Chiffres tabulaires pour les compteurs.

## Formes
- Rayons de 8 px pour les contrôles et de 12 px pour les cartes. Pastilles rondes pour les étapes du parcours.
- La structure se fait avec des filets d'encre en tête de section plutôt qu'avec des boîtes.
- Une seule ombre floue, neutre, réservée aux éléments flottants (bulle de traduction, menu, message, cadres d'aperçu).
- Bouton principal plein en encre, bouton secondaire avec contour. Le bordeaux est réservé à l'accent : sélection, numéros, liens forts.

## Geste signature
Le parcours est présenté comme le sommaire d'un livre. Chaque niveau est un volume relié, avec une bande de toile en haut et une étiquette de tranche. Chaque unité est un chapitre numéroté qui contient ses étapes en pastilles. La page visiteur montre les six volumes rangés sur une étagère.

## Mouvement
- Courbe `cubic-bezier(.23,1,.32,1)`.
- Appui sur un bouton : `scale(.97)` en 160 ms.
- Bulle de traduction : 120 ms, ouverte depuis le mot touché.
- Feuille de correction : 260 ms.
- Mauvaise réponse : tremblement de 320 ms.
- Fin de leçon : sceau, puis les trois scores en cascade (0 / 50 / 90 ms).
- Entrée de la page visiteur : une seule fois, 700 ms.
- Les survols ne s'appliquent qu'avec une souris (`(hover:hover) and (pointer:fine)`).
- Si l'utilisateur demande moins d'animations, il ne reste que des fondus.

## Mobile
- `viewport-fit=cover`, `interactive-widget=resizes-content`, une `theme-color` par thème.
- `overscroll-behavior:none`, zones à toucher de 44 px, champs de texte en 16 px, `enterkeyhint` sur les champs.
