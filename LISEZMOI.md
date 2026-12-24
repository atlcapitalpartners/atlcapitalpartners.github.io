# Site ATL (atlcapitalpartners.com)

Site statique, en anglais à la racine et en français sous `/fr/`. **Ce dépôt est public** : n'y mettez que ce qui peut être lu par tous. L'historique reste visible même après une correction.

## Modifier le site

Les pages sont dans `site/`, une par fichier `.html`. Modifiez toujours la version anglaise et la version française. Chaque changement qui arrive sur `main` est publié automatiquement en quelques minutes (onglet Actions).

## À savoir

- `site/404.html` : page affichée pour une adresse inconnue. Elle renvoie aussi les adresses terminées par `/` vers la bonne page.
- `site/equipe.html` : renvoi de `/equipe` vers `/fr/equipe`.
- Langue : les navigateurs en français arrivent sur la version française. Le lien EN / FR garde le choix du visiteur.
- Images d'aperçu de partage : `site/assets/og-atl-en.png` et `og-atl-fr.png`.
- Domaine : ne touchez jamais aux enregistrements MX et TXT, ils font fonctionner les e-mails.
