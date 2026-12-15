# Soutenance : qualité de l'air dans les grandes villes indiennes

Slides de la soutenance du projet [Air-Quality-in-India](https://github.com/Arix-ALIMAGNIDOKPO/Air-Quality-in-India) : suivi et prévision de la qualité de l'air dans 26 grandes villes indiennes (2015-2020).

Voir les slides : https://arix-alimagnidokpo.github.io/soutenance-qualite-air-inde/

Format : 15 minutes de présentation, puis 5 minutes de questions.

## Structure

Les 27 slides suivent le plan d'un mémoire scientifique :

1. Introduction générale : contexte, problématique et objectifs ;
2. Généralités et concepts fondamentaux : polluants, indice de qualité de l'air, notions utilisées ;
3. Matériel et méthodes : données, prétraitement, méthodes d'analyse et d'évaluation ;
4. Résultats et discussion : typologie des villes, évolution du PM2.5, prévision, détection des pics, tableau de bord, limites ;
5. Conclusion générale et perspectives, puis références.

Les figures et les tableaux sont numérotés ; les chiffres viennent des notebooks et du rapport du projet.

## Modifier les slides

Tout le contenu est dans [docs/content.md](docs/content.md) :

- une ligne `---` seule (avec une ligne vide avant et après) crée une nouvelle slide ;
- `Note:` en début de ligne ouvre les notes de l'orateur (touche `S` pendant la présentation), avec la durée prévue pour chaque slide ;
- chaque slide commence par sa rubrique (`<p class="part">`) puis son titre (`<h2>`) ;
- les légendes s'écrivent `<p class="caption">` sous une figure et `<p class="caption above">` au-dessus d'un tableau.

Les figures viennent du dossier `figures/` du projet et les captures du tableau de bord du dossier `dashboard/` ; elles sont copiées dans [docs/img/](docs/img/).

Les styles sont dans [docs/dist/theme/masterclass.css](docs/dist/theme/masterclass.css) et [docs/css/custom.css](docs/css/custom.css).

## Voir les slides en local

Le contenu est chargé par le navigateur, il faut donc passer par un petit serveur :

```sh
cd docs
python -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Crédits

- Moteur de présentation : [reveal.js](https://revealjs.com) (licence MIT)
- Structure et thème repris des slides [carlosolarte/java-dist](https://github.com/carlosolarte/java-dist)
