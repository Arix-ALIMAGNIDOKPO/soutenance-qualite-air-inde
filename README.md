# Soutenance : qualité de l'air dans les grandes villes indiennes

Slides de la soutenance du projet [Air-Quality-in-India](https://github.com/Arix-ALIMAGNIDOKPO/Air-Quality-in-India) : suivi et prévision de la qualité de l'air dans 26 grandes villes indiennes (2015-2020).

Voir les slides : https://arix-alimagnidokpo.github.io/soutenance-qualite-air-inde/

Format : 15 minutes de présentation, puis 5 minutes de questions. Les annexes, sous la dernière slide (flèche du bas), servent pour les questions.

## Modifier les slides

Tout le contenu est dans [docs/content.md](docs/content.md), en Markdown :

- une ligne `---` seule (avec une ligne vide avant et après) crée une nouvelle slide ;
- une ligne `--` seule crée une slide verticale, sous la précédente ;
- `Note:` en début de ligne ouvre les notes de l'orateur (touche `S` pendant la présentation), avec la durée prévue pour chaque slide ;
- `class="fragment"` sur un élément le fait apparaître au clic suivant ;
- `<!-- .slide: class="section" -->` sert aux ouvertures de partie, `class="statement"` aux slides « phrase forte ».

Les figures viennent du dossier `figures/` du projet et les captures du tableau de bord du dossier `dashboard/` ; elles sont copiées dans [docs/img/](docs/img/).

Les styles sont dans [docs/dist/theme/masterclass.css](docs/dist/theme/masterclass.css) et [docs/css/custom.css](docs/css/custom.css).

## Voir les slides en local

Le Markdown est chargé par le navigateur, il faut donc passer par un petit serveur :

```sh
cd docs
python -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Crédits

- Moteur de présentation : [reveal.js](https://revealjs.com) (licence MIT)
- Icônes : [Lucide](https://lucide.dev) (licence ISC, voir `docs/img/icons/LICENSE`)
- Structure et thème repris des slides [carlosolarte/java-dist](https://github.com/carlosolarte/java-dist)
