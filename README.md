# Elricsonn.github.io — portail

Page d'accueil qui mène aux sites d'Elricsonn. Publiée par GitHub Pages à `https://elricsonn.github.io/`, directement depuis la branche `main` : ce qui est dans le dépôt est ce qui est servi (le fichier `.nojekyll` est nécessaire).

| Fichier | Rôle |
|---|---|
| `index.html` | le lanceur : trois familles de liens |
| `404.html` | page affichée pour une adresse absente de ce site |
| `ds/` | feuille de style commune (jetons, base, composants, mise en page), partagée avec d'autres sites ; `index.html` n'y ajoute que quelques règles propres au lanceur |
| `rclone/` | deux pages techniques (confidentialité), hors index des moteurs de recherche |

## Ajouter ou retirer un projet

Dans `index.html`, une ligne par projet à l'intérieur de sa famille (`<section class="famille">`) :

```html
<a href="/nom-du-depot/" class="btn"><span><span aria-hidden="true">✦&nbsp;</span>Titre affiché</span></a>
```

Les sites hébergés par GitHub Pages s'écrivent `/nom-du-depot/` ; la simulation de loge, hébergée ailleurs et à accès réservé, a son adresse complète. Road Trip EV, privé, ne figure pas sur le portail.
