# Witch — le vol de la sorcière

Course d'obstacles sur balai (web / PWA), troisième compagnon du lanceur
[« Mes Jeux »](https://pierreflory-web.github.io/jeux/).

Le joueur incarne une sorcière en vol de nuit : **45 secondes** pour traverser
un maximum d'anneaux. Appui = elle monte, relâche = elle descend.

## Règles

- Les **anneaux** défilent de droite à gauche en oscillant de haut en bas —
  la sorcière semble avancer. Anneau traversé = **+1 point** ;
  anneau **doré** (1 sur 5 environ) = **+1 pièce 🪙** en plus de son point.
  Anneau raté = pas grave, on perd juste le point.
- Les **pingouins** 🐧 sont perchés sur une ligne verticale qui défile à la même
  vitesse que les anneaux : ils se lâchent un par un, à intervalle régulier.
- Le **crapaud** 🐸 prévient (« ! » + croâ) puis bondit sur la sorcière.
- **3 vies** : un choc = -1 ❤️ et 1,5 s d'invincibilité. À 0 vie, fin du vol.
- La vitesse augmente doucement au fil du vol.

## Intégration « Mes Jeux »

Fin de vol → `MesJeux.award("witch", …)` : 1 point par anneau
(1ʳᵉ partie du jour plein tarif, ensuite 10 points), pièces dorées créditées
directement. Badges : 🧹 **Voltigeuse** (10 anneaux d'un vol) et
🥇 **Grande Voltige** (20 anneaux — offre le cadre Or de la boutique).

## Lancer le jeu

Aucune compilation : HTML/JS/CSS statique, une seule page.

```bash
python3 -m http.server 8000
```

Déployé sur GitHub Pages : https://pierreflory-web.github.io/witch/
