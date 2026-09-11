# Developer Insights

**Developer Insights** est le journal de bord de Michaël, étudiant en génie logiciel à Kinshasa, en République démocratique du Congo.

Le site documente le processus réel de construction de projets numériques : les décisions, les bugs, les essais, les raccourcis, les corrections et les leçons qui restent. Ce n'est pas un portfolio finalisé, mais une archive honnête du travail en cours.

## Ce que contient le site

- **Manifeste** : cinq principes qui donnent sa direction au journal.
- **Chapitres** : les arcs de projets suivis dans le temps, dont le site lui-même et *Python & Docs*.
- **Logs** : un journal chronologique allant du log #0 au log #9, avec une pagination de deux entrées par page.

Les logs parlent notamment de HTML sémantique, de CSS, de responsive design, de GitHub Pages, de débogage et de la place de l'IA dans l'apprentissage du développement.

## Technologies

- HTML sémantique
- CSS personnalisé, responsive et sans framework
- JavaScript natif pour la pagination des logs
- GitHub Pages pour l'hébergement

Les polices JetBrains Mono et Inter sont chargées depuis Google Fonts. Les captures et autres médias du journal se trouvent dans le dossier `images/`.

## Structure

```text
.
├── index.html          # Page complète : manifeste, chapitres et logs
├── images/              # Captures et médias associés aux logs
├── static/
│   ├── script.js       # Pagination côté client
│   └── styles.css      # Design et responsive
├── _config.yml         # Métadonnées GitHub Pages / Jekyll
└── README.md
```

## Lancer le site en local

Le site ne nécessite ni compilation ni serveur applicatif. Ouvre `index.html` dans un navigateur pour le consulter.

Pour tester le comportement comme sur un hébergement statique, un serveur local peut aussi être utilisé :

```bash
python -m http.server
```

Puis ouvre `http://localhost:8000`.

## Statut

Le chapitre consacré au site est terminé. Le chapitre *Python & Docs* est en cours et les prochains arcs seront ajoutés au fil du développement.
