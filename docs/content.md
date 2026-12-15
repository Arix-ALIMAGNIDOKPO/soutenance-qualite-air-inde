<!-- .slide: class="title-slide" data-state="titre" -->

<div class="logo-top"><img src="img/logos/uspn.png" alt="Université Sorbonne Paris Nord"></div>
<h1>Suivi et prévision de la qualité de l'air<br>dans les grandes villes indiennes (2015-2020)</h1>
<p class="subtitle">Soutenance de projet</p>
<p>Présenté par :</p>
<p>Ange ALIMAGNIDOKPO<br>Ornella KINTOMONHO<br>Yani HAFID<br>Wilen YAICI</p>
<p class="annee">Année universitaire 2026-2027</p>

Note:
Durée indicative : 15 s.
Présenter le groupe et le sujet : l'analyse des mesures quotidiennes de pollution de 26 villes indiennes, de 2015 à 2020.

---

<p class="part">Plan</p>
<h2>Plan de la présentation</h2>
<ol class="plan">
<li>Introduction générale</li>
<li>Généralités et concepts fondamentaux</li>
<li>Matériel et méthodes</li>
<li>Résultats et discussion</li>
<li>Conclusion générale et perspectives</li>
</ol>

Note:
Durée indicative : 10 s.
Annoncer les cinq parties, sans les détailler.

---

<p class="part">Introduction générale</p>
<h2>Contexte</h2>
<p>Une agence environnementale souhaite mieux connaître la pollution de l'air dans 26 grandes villes indiennes. Elle attend :</p>
<ul>
<li>une description de son évolution ;</li>
<li>des groupes de villes aux profils de pollution semblables ;</li>
<li>un outil de suivi et d'alerte lisible par un non-spécialiste.</li>
</ul>
<p>Données : mesures quotidiennes de 12 polluants et de l'indice de qualité de l'air (AQI), publiées par le Central Pollution Control Board (CPCB).</p>

Note:
Durée indicative : 30 s.
Le commanditaire est une agence environnementale fictive : il attend des résultats interprétables, pas seulement des modèles.
Le CPCB gère le réseau national de surveillance de la qualité de l'air.

---

<p class="part">Introduction générale</p>
<h2>Problématique</h2>
<p>Les mesures sont abondantes mais hétérogènes : couverture inégale, valeurs manquantes, réseau de stations qui évolue.</p>
<p>Elles doivent être fiabilisées avant d'éclairer une décision.</p>
<p class="question">Comment caractériser, prévoir et surveiller la pollution aux particules fines dans les grandes villes indiennes à partir des mesures quotidiennes du réseau national ?</p>

Note:
Durée indicative : 20 s.
La couverture des mesures varie selon les villes et les polluants.
Lire la question centrale.

---

<p class="part">Introduction générale</p>
<h2>Objectifs</h2>
<p>L'objectif principal est de construire une chaîne d'analyse reproductible, des données brutes au tableau de bord. De manière spécifique, il s'agira de :</p>
<ul>
<li>établir une typologie des villes selon leur profil de pollution ;</li>
<li>décrire l'évolution du PM2.5 et étudier la stationnarité de sa série ;</li>
<li>prévoir le PM2.5 de 1 à 7 jours et comparer le modèle à une référence naïve ;</li>
<li>détecter les pics anormaux et évaluer le taux de fausses alertes.</li>
</ul>

Note:
Durée indicative : 25 s.
Les quatre objectifs spécifiques correspondent aux quatre questions du sujet : regroupement des villes, stationnarité, prévision contre un modèle naïf, anomalies et fausses alertes.
Ils structurent toute la partie Résultats.

---

<p class="part">Généralités et concepts fondamentaux</p>
<h2>Polluants mesurés et indice de qualité de l'air</h2>
<p class="caption above">Tableau 1 : variables du jeu de données, regroupées par famille, et leurs principales sources.</p>
<table class="full large">
<tr><th>Famille</th><th>Variables</th><th>Principales sources</th></tr>
<tr><td>Particules</td><td>PM2.5, PM10</td><td>combustion (trafic, charbon, bois, brûlis), poussières</td></tr>
<tr><td>Oxydes d'azote</td><td>NO, NO2, NOx</td><td>trafic routier, moteurs, centrales thermiques</td></tr>
<tr><td>Autres gaz</td><td>CO, SO2, NH3</td><td>combustion incomplète, charbon et pétrole, agriculture</td></tr>
<tr><td>Ozone</td><td>O3</td><td>formé au soleil à partir des oxydes d'azote</td></tr>
<tr><td>Composés aromatiques</td><td>benzène, toluène, xylène</td><td>carburants, solvants, industrie chimique</td></tr>
<tr><td>Indice</td><td>AQI</td><td>calculé à partir des polluants, borné à 500</td></tr>
</table>
<p>Variable principale : le PM2.5 (particules de moins de 2,5 µm), le polluant le plus nocif et le plus influent sur l'AQI.</p>

Note:
Durée indicative : 30 s.
Retenir trois choses : les polluants se regroupent en familles de sources, l'AQI n'est pas un polluant mais un indice, et le PM2.5 est notre variable principale.
Le PM2.5 sert à l'étude de l'évolution, à la prévision et à la détection des pics. L'ozone n'est pas émis directement. Les poussières viennent des routes et des chantiers.

---

<p class="part">Généralités et concepts fondamentaux</p>
<h2>Concepts fondamentaux</h2>
<p class="caption above">Tableau 2 : notions mobilisées dans l'étude.</p>
<table class="full large">
<tr><th>Notion</th><th>Définition</th></tr>
<tr><td>Stationnarité</td><td>moyenne, variance et autocorrélations constantes dans le temps ; condition des modèles ARIMA</td></tr>
<tr><td>Décomposition MSTL</td><td>séparation d'une série en tendance, saisons hebdomadaire et annuelle, et résidu</td></tr>
<tr><td>ACP</td><td>résumé de variables corrélées par quelques axes non corrélés</td></tr>
<tr><td>K-means, CAH de Ward</td><td>regroupement d'individus proches, par partition ou par fusions successives</td></tr>
<tr><td>ARIMA(p, d, q)</td><td>modèle autorégressif et à moyenne mobile, appliqué à la série différenciée d fois</td></tr>
<tr><td>Validation à origine glissante</td><td>à chaque date d'origine, le modèle ne voit que le passé et prévoit les jours suivants</td></tr>
<tr><td>Z-score robuste</td><td>écart d'un jour à la médiane des jours précédents, rapporté à l'écart absolu médian (MAD)</td></tr>
</table>

Note:
Durée indicative : 30 s.
Ne pas lire le tableau : insister sur la stationnarité (condition des ARIMA) et sur la validation à origine glissante, qui garantit qu'aucune prévision n'utilise l'avenir.

---

<p class="part">Matériel et méthodes</p>
<h2>Données et environnement de travail</h2>
<div class="cols">
<div>
<p class="caption above">Tableau 3 : jeu de données étudié.</p>
<table class="full">
<tr><th>Élément</th><th>Description</th></tr>
<tr><td>Source</td><td>CPCB, jeu « Air Quality Data in India » publié sur Kaggle</td></tr>
<tr><td>Période</td><td>1er janvier 2015 – 1er juillet 2020</td></tr>
<tr><td>Couverture</td><td>26 villes, 29 531 lignes ville × jour</td></tr>
<tr><td>Variables</td><td>12 polluants et l'AQI, en moyennes journalières</td></tr>
<tr><td>Compléments</td><td>mesures par station ; coordonnées et calendrier d'événements saisis à la main</td></tr>
</table>
</div>
<div>
<ul>
<li>Python : pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, seaborn.</li>
<li>Cinq notebooks Jupyter exécutés dans l'ordre ; fonctions regroupées en modules.</li>
<li>Six tables partagées relient les parties.</li>
<li>Un script exécute toute la chaîne de bout en bout.</li>
<li>Power BI pour le tableau de bord.</li>
<li>Git et GitHub : une branche par partie, revue par pull request.</li>
</ul>
</div>
</div>

Note:
Durée indicative : 35 s.
Les données brutes sont publiques. Toute l'analyse est reproductible : chaque notebook écrit une table dans data/processed, que lisent les notebooks suivants et le tableau de bord.
Ordre des notebooks : prétraitement, villes, séries temporelles, prévision, anomalies. Les six tables, au format fixé à l'avance : mesures, villes, décomposition, prévisions, scores, anomalies. Le script régénère toutes les tables.

---

<p class="part">Matériel et méthodes</p>
<h2>Prétraitement : contrôles et valeurs suspectes</h2>
<p>Structure saine : 29 531 lignes ville × jour, aucun doublon, calendrier continu.</p>
<p>Principe : n'écarter que les valeurs impossibles ou erronées, garder les pics réels.</p>
<p class="caption above">Tableau 4 : traitement des valeurs suspectes.</p>
<table class="full">
<tr><th>Cas</th><th>Diagnostic</th><th>Décision</th><th class="num">Valeurs</th></tr>
<tr><td>Zéros exacts</td><td>appareils à l'arrêt, pas un air pur</td><td>convertis en manquants</td><td class="num">11 478</td></tr>
<tr><td>CO d'Ahmedabad</td><td>copie exacte du NO jusqu'au 9 avril 2020</td><td>CO et AQI exclus</td><td class="num">1 317 et 1 246</td></tr>
<tr><td>SO2 d'Ahmedabad</td><td>élevé mais plausible, aucune copie</td><td>conservé</td><td class="num">—</td></tr>
<tr><td>AQI supérieur à 500</td><td>vrais épisodes extrêmes hors Ahmedabad</td><td>plafonné à 500</td><td class="num">131</td></tr>
<tr><td>PM2.5 supérieur au PM10</td><td>physiquement impossible</td><td>les deux valeurs exclues</td><td class="num">256 jours</td></tr>
</table>
<p>Au total, 3 075 valeurs exclues (1,1 % des mesures), marquées dans la table et non supprimées.</p>

Note:
Durée indicative : 40 s.
Exemple à citer : le CO d'Ahmedabad est égal au NO au centième près pendant 1 317 jours ; il faussait aussi l'AQI de la ville.
Le nettoyage reste ciblé : 1,1 % des mesures.
1 374 lignes sans aucune mesure sont conservées. Les pics réels sont gardés, car ce sont eux que la détection cherche. 3 075 valeurs sur 288 618 mesures ; elles restent dans la table pour garder la trace de chaque correction.

---

<p class="part">Matériel et méthodes</p>
<h2>Prétraitement : valeurs manquantes, imputation et normalisation</h2>
<div class="cols fig-left">
<figure class="h400">
<img src="img/figures/manquants_ville_variable.png" alt="Part de valeurs manquantes par ville et par variable">
<p class="caption">Figure 1 : part de valeurs manquantes par ville et par variable.</p>
</figure>
<div>
<p class="caption above">Tableau 5 : types de manquants selon la longueur du trou.</p>
<table class="full">
<tr><th>Type</th><th class="num">Part</th><th>Traitement</th></tr>
<tr><td>Jamais mesuré (≥ 90 %)</td><td class="num">35,9 %</td><td>série retirée</td></tr>
<tr><td>Long bloc (&gt; 30 jours)</td><td class="num">47,8 %</td><td>laissé vide</td></tr>
<tr><td>Trou moyen (4 à 30 jours)</td><td class="num">11,4 %</td><td>laissé vide</td></tr>
<tr><td>Trou court (1 à 3 jours)</td><td class="num">4,8 %</td><td>imputé</td></tr>
</table>
<ul>
<li>Manquants MAR : liés à la ville et à l'année, pas au niveau de pollution.</li>
<li>Interpolation linéaire, la plus précise au test de masquage : 20,8 % d'erreur, contre 25,6 % pour les KNN.</li>
<li>Normalisation : log(1 + x) puis standardisation ; asymétrie du PM2.5 ramenée de 3,32 à 0,06.</li>
</ul>
</div>
</div>

Note:
Durée indicative : 40 s.
Un quart des valeurs manque. 84 % des manquants sont des stations arrêtées pendant des mois ou des appareils absents : on ne les invente pas.
Seuls les trous de 1 à 3 jours sont comblés, par interpolation linéaire, la méthode la plus précise au test de masquage et la seule fiable quand toute la station s'arrête.
Test de masquage sur 3 899 valeurs : la moyenne saisonnière fait 47,1 % d'erreur.

---

<p class="part">Matériel et méthodes</p>
<h2>Prétraitement : changements de stations et période de travail</h2>
<div class="cols left-wide">
<figure>
<img src="img/figures/delhi_stations_constantes.png" alt="PM2.5 mensuel de Delhi selon les stations utilisées">
<p class="caption">Figure 2 : PM2.5 mensuel de Delhi, série officielle et moyenne des 3 stations présentes de 2015 à 2019.</p>
</figure>
<div>
<p class="caption above">Tableau 6 : stations ayant mesuré le PM2.5 dans l'année.</p>
<table class="full">
<tr><th>Ville</th><th class="num">2015</th><th class="num">2017</th><th class="num">2018</th><th class="num">2019</th></tr>
<tr><td>Delhi</td><td class="num">10</td><td class="num">17</td><td class="num">37</td><td class="num">37</td></tr>
<tr><td>Bengaluru</td><td class="num">2</td><td class="num">2</td><td class="num">8</td><td class="num">8</td></tr>
<tr><td>Kolkata</td><td class="num">0</td><td class="num">0</td><td class="num">2</td><td class="num">7</td></tr>
<tr><td>Mumbai</td><td class="num">0</td><td class="num">0</td><td class="num">1</td><td class="num">10</td></tr>
</table>
</div>
</div>
<ul class="small">
<li>Valeur d'une ville = moyenne de ses stations : un changement de réseau modifie sa série.</li>
<li>Delhi : série officielle 1,5 à 6,4 % plus basse que celle des 3 stations historiques (11,1 % en 2018), au même rythme.</li>
<li>Période retenue : 2015-2020 pour les séries ; 2019 pour comparer 18 villes bien couvertes.</li>
</ul>

Note:
Durée indicative : 35 s.
Ce travail utilise le second fichier du jeu, station_day.csv. Les nouvelles stations de Delhi sont en moyenne dans des zones un peu moins polluées : une partie de la baisse mesurée en 2018 vient du réseau, pas de l'air (voir les limites).
Corrélation de 0,997 entre la valeur de la ville et la moyenne de ses stations. 15 villes sur 26 n'ont qu'une station. Même rythme à Delhi : pas de fausse tendance. 2019 est la seule année complète où 18 villes sont bien couvertes.

---

<p class="part">Matériel et méthodes</p>
<h2>Méthodes d'analyse et d'évaluation</h2>
<p class="caption above">Tableau 7 : démarche suivie pour chaque objectif spécifique.</p>
<table class="full large">
<tr><th>Objectif</th><th>Données</th><th>Méthodes</th><th>Évaluation</th></tr>
<tr><td>Typologie des villes</td><td>18 villes, 2019 ; 5 polluants</td><td>ACP, K-means, CAH de Ward, analyse discriminante</td><td>silhouette, indice de Rand ajusté, tests de sensibilité</td></tr>
<tr><td>Évolution et stationnarité</td><td>PM2.5 journalier de Delhi et de Chennai</td><td>MSTL ; Mann-Kendall, pente de Sen ; ADF, KPSS, Zivot-Andrews ; lissages</td><td>ACF, PACF, BIC ; MAE des lissages</td></tr>
<tr><td>Prévision de J+1 à J+7</td><td>mêmes séries, test sur 2019</td><td>persistance, naïf saisonnier, ARIMA, Holt-Winters</td><td>MAE, RMSE, MAPE ; couverture des intervalles</td></tr>
<tr><td>Détection des pics</td><td>PM2.5 de 5 villes</td><td>z-score glissant, classique et robuste</td><td>événements connus, comparaison au hasard, alertes par an</td></tr>
</table>

Note:
Durée indicative : 40 s.
Chaque méthode est jugée par un critère chiffré : stabilité des groupes, gain par rapport à une référence naïve, détection d'événements connus comparée au hasard.
Delhi et Chennai sont les deux villes suivies depuis 2015, aux climats opposés.
Détails : moyenne et écart-type de 5 polluants par ville ; MSTL sur le logarithme ; Mann-Kendall saisonnier ; 4 tests de sensibilité. Prévision : 371 origines en 2019, ARIMA choisi par l'AIC et le BIC, intervalles à 95 %, 2020 évalué à part. Détection : fenêtres de 14, 30 et 60 jours, seuils de 2 à 3 ; événements : Diwali, brûlis, confinement.

---

<p class="part">Résultats et discussion</p>
<h2>Analyse exploratoire des polluants</h2>
<div class="cols">
<figure class="h340">
<img src="img/figures/distribution_polluants.png" alt="Distribution des 12 polluants">
<p class="caption">Figure 3 : distribution des valeurs quotidiennes (échelle logarithmique).</p>
</figure>
<figure class="h340">
<img src="img/figures/correlations_polluants.png" alt="Corrélations de Spearman entre polluants">
<p class="caption">Figure 4 : corrélations de Spearman entre polluants.</p>
</figure>
</div>
<ul class="small">
<li>Delhi, 2015-2020 : 72 % des jours au-dessus de la norme journalière de PM2.5 (60 µg/m³).</li>
<li>2019 : 17 villes sur 23 au-dessus de la norme annuelle (40 µg/m³).</li>
<li>Distributions très asymétriques : passage au logarithme.</li>
<li>Polluants corrélés par famille ; l'ozone, le CO et le SO2 apportent une information propre.</li>
</ul>

Note:
Durée indicative : 40 s.
La pollution aux particules fines est un problème massif et durable, en particulier dans le Nord.
Conséquence directe : pour comparer les villes, nous gardons un polluant par famille, soit PM2.5, NO2, CO, SO2 et O3.
À Delhi, 116 µg/m³ en moyenne de 2015 à 2020, soit 2,9 fois la norme annuelle. Asymétrie de 1,3 pour l'ozone à 18,9 pour le benzène. Corrélations : particules et AQI 0,87 à 0,89 ; NOx–NO 0,77 ; benzène–toluène 0,71.

---

<p class="part">Résultats et discussion</p>
<h2>Typologie des villes : analyse en composantes principales</h2>
<div class="cols right-wide">
<figure class="h400">
<img src="img/figures/acp_cercle_correlations.png" alt="Cercle des corrélations">
<p class="caption">Figure 5 : cercle des corrélations.</p>
</figure>
<figure class="h400">
<img src="img/figures/groupes_villes.png" alt="Projection des villes et groupes du K-means">
<p class="caption">Figure 6 : projection des 18 villes et groupes du K-means (0 : plaine du Gange, 1 : villes minières, 2 : autres villes).</p>
</figure>
</div>
<ul class="small">
<li>Axe 1 (41,8 %) : niveau général de pollution, porté par le PM2.5.</li>
<li>Axe 2 (24,5 %) : type de pollution, le CO s'opposant à l'ozone et au NO2.</li>
</ul>

Note:
Durée indicative : 40 s.
Chaque ville est décrite par dix indicateurs standardisés : moyenne et écart-type de cinq polluants en 2019. Les trois premiers axes conservent 79,3 % de l'information ; le troisième sépare les villes côtières des villes de la plaine du Gange.
Lecture du plan : à droite les villes les plus polluées (Patna, Delhi, Gurugram), en haut les villes minières (Talcher, Brajrajnagar), à gauche les villes du Sud.
Corrélations aux axes : PM2.5 0,84 sur l'axe 1 ; CO 0,78, ozone −0,68 et NO2 −0,50 sur l'axe 2. Les deux axes conservent 66,3 % de l'information.

---

<p class="part">Résultats et discussion</p>
<h2>Typologie des villes : trois profils de pollution</h2>
<p class="caption above">Tableau 8 : les trois profils (K-means, k = 3, profils 2019 des 18 villes).</p>
<table class="full">
<tr><th>Profil</th><th>Villes</th><th class="num">PM2.5 moyen</th><th>Signature</th></tr>
<tr><td>Plaine du Gange</td><td>Delhi, Gurugram, Kolkata, Lucknow, Patna</td><td class="num">94,7 µg/m³</td><td>pollution la plus forte et la plus variable</td></tr>
<tr><td>Villes minières</td><td>Brajrajnagar, Talcher</td><td class="num">53,7 µg/m³</td><td>CO et SO2 élevés, peu d'ozone et de NO2</td></tr>
<tr><td>Autres villes</td><td>11 villes, dont Mumbai, Chennai, Bengaluru, Hyderabad</td><td class="num">41,2 µg/m³</td><td>niveaux plus faibles et plus stables</td></tr>
</table>
<div class="cols3">
<figure class="h210">
<img src="img/figures/cah_dendrogramme.png" alt="Dendrogramme de la classification hiérarchique">
<p class="caption">Figure 7 : dendrogramme de la CAH (méthode de Ward).</p>
</figure>
<figure class="h210">
<img src="img/figures/profils_saisonniers_groupes.png" alt="PM2.5 moyen par mois et par groupe">
<p class="caption">Figure 8 : PM2.5 moyen par mois et par groupe (2015-2019).</p>
</figure>
<ul>
<li>Silhouette maximale pour k = 3 (0,313).</li>
<li>CAH de Ward identique au K-means (ARI = 1).</li>
<li>K-means stable : même partition sur 20 essais.</li>
<li>Analyse discriminante : 17 villes sur 18 reclassées.</li>
<li>Groupes inchangés dans les 4 tests de sensibilité.</li>
</ul>
</div>
<p class="small">Une logique d'abord géographique (plaine du Gange), puis économique (activité minière) : trois profils distincts et robustes.</p>

Note:
Durée indicative : 45 s.
Réponse à la première question : trois profils, et ce n'est pas un artefact statistique (deux méthodes concordantes, quatre tests de robustesse : ajout des PM10, seuil de 70 %, année 2018, sans Patna).
Le premier clivage est géographique : la plaine du Gange, loin de la mer. Le second est économique : l'activité minière d'Odisha, et non l'industrie en général, puisque Mumbai et Chennai sont dans le troisième groupe.

---

<p class="part">Résultats et discussion</p>
<h2>Évolution du PM2.5 : saisonnalité et tendance</h2>
<div class="cols right-wide">
<figure>
<img src="img/figures/decomposition_delhi.png" alt="Décomposition MSTL du PM2.5 à Delhi">
<p class="caption">Figure 9 : décomposition MSTL du logarithme du PM2.5 à Delhi.</p>
</figure>
<div>
<p class="caption above">Tableau 9 : saisons, tendance et effet du confinement.</p>
<table class="full">
<tr><th></th><th>Delhi</th><th>Chennai</th></tr>
<tr><td>Mois le plus pollué</td><td>novembre (× 2,15)</td><td>janvier (× 1,33)</td></tr>
<tr><td>Mois le moins pollué</td><td>août (× 0,43)</td><td>septembre (× 0,73)</td></tr>
<tr><td>Pente de Sen, 2015-2019</td><td>−5,0 µg/m³ par an</td><td>−4,4 µg/m³ par an</td></tr>
<tr><td>p-valeur corrigée</td><td>0,09</td><td>0,09</td></tr>
<tr><td>Résidu en avril 2020</td><td>−25 %</td><td>−36 %</td></tr>
</table>
<ul>
<li>Modèle multiplicatif : la variabilité croît avec le niveau.</li>
<li>Baisse d'environ 5 µg/m³ par an, significative seulement au seuil de 10 %.</li>
</ul>
</div>
</div>

Note:
Durée indicative : 45 s.
À Delhi, la saison domine : le PM2.5 double en hiver (air froid et stable, brûlis, chauffage) et est divisé par deux pendant la mousson. À Chennai, ville côtière, les variations d'un jour à l'autre dominent.
La p-valeur est corrigée de la corrélation entre mois (Hirsch et Slack, 1984). Le confinement apparaît dans le résidu.
Écart-type mensuel corrélé à la moyenne mensuelle : 0,85 à Delhi.

---

<p class="part">Résultats et discussion</p>
<h2>Évolution du PM2.5 : stationnarité de la série</h2>
<div class="cols">
<div>
<p class="caption above">Tableau 10 : conclusion croisée des tests ADF et KPSS (seuil de 5 %).</p>
<table class="full">
<tr><th>Version testée</th><th>Delhi</th><th>Chennai</th></tr>
<tr><td>Série brute</td><td>stationnaire (*)</td><td>à préciser</td></tr>
<tr><td>Logarithme</td><td>stationnaire (*)</td><td>à préciser</td></tr>
<tr><td>Logarithme différencié</td><td>stationnaire</td><td>stationnaire</td></tr>
<tr><td>Logarithme désaisonnalisé</td><td>à préciser</td><td>à préciser</td></tr>
<tr><td>Résidu</td><td>stationnaire</td><td>stationnaire</td></tr>
</table>
<p class="caption above">(*) Conclusion des tests, contredite par la saison visible. « À préciser » : les deux tests rejettent.</p>
</div>
<div>
<p>La série n'est pas stationnaire. Trois transformations la rendent stationnaire :</p>
<ul>
<li>le logarithme, car la variance croît avec le niveau ;</li>
<li>le retrait des saisons, car la moyenne dépend de la période de l'année ;</li>
<li>le retrait de la tendance, rompue en 2020 (test de Zivot-Andrews).</li>
</ul>
<p>Pas de racine unitaire (ADF, p &lt; 0,03) : différenciation inutile.</p>
</div>
</div>

Note:
Durée indicative : 40 s.
Réponse à la deuxième question. Les tests seuls sont trompeurs à Delhi : sur 5,5 cycles, la saison annuelle ressemble pour eux à une oscillation lente.
Ruptures (Zivot-Andrews) : 28 février 2020 à Delhi, 26 mars 2020 à Chennai. La rupture de Delhi précède d'un mois le confinement national du 25 mars 2020 ; celle de Chennai tombe le lendemain.
L'ADF rejette la racine unitaire pour toutes les versions testées.

---

<p class="part">Résultats et discussion</p>
<h2>Évolution du PM2.5 : autocorrélations et lissages</h2>
<div class="cols fig-left">
<figure class="h400">
<img src="img/figures/previsions_lissages.png" alt="Prévisions mensuelles de 2019 par les lissages">
<p class="caption">Figure 10 : prévisions des moyennes mensuelles de 2019, apprises sur 2015-2018.</p>
</figure>
<div>
<p class="caption above">Tableau 11 : MAE (µg/m³) des prévisions mensuelles.</p>
<table class="full">
<tr><th>Ville, année</th><th class="num">Simple</th><th class="num">Holt</th><th class="num">Holt-Winters</th><th class="num">Naïf saisonnier</th></tr>
<tr><td>Delhi, 2018</td><td class="num">83,2</td><td class="num">84,2</td><td class="num">11,8</td><td class="num">17,8</td></tr>
<tr><td>Delhi, 2019</td><td class="num">121,1</td><td class="num">129,8</td><td class="num">9,8</td><td class="num">10,6</td></tr>
<tr><td>Chennai, 2018</td><td class="num">8,3</td><td class="num">8,4</td><td class="num">11,6</td><td class="num">8,6</td></tr>
<tr><td>Chennai, 2019</td><td class="num">21,1</td><td class="num">19,3</td><td class="num">14,5</td><td class="num">9,5</td></tr>
</table>
<ul>
<li>Résidu autorégressif (ACF, PACF) : candidats ARIMA(1, 0, 0) à Delhi et ARIMA(1, 0, 1) à Chennai.</li>
<li>À Delhi, un écart à la normale s'efface presque en une semaine.</li>
<li>Holt-Winters retenu pour Delhi ; à Chennai, le naïf saisonnier reste la référence.</li>
</ul>
</div>
</div>

Note:
Durée indicative : 40 s.
Les lissages sont appliqués au logarithme des moyennes mensuelles. Le lissage simple et Holt prolongent le niveau de décembre et surestiment tout le printemps et l'été : ils ne conviennent pas à une série saisonnière.
Ces résultats sont transmis à la prévision : ordres ARIMA candidats et Holt-Winters.
Ordres candidats choisis par le BIC. Coefficient autorégressif de 0,64 à Delhi.

---

<p class="part">Résultats et discussion</p>
<h2>Prévision du PM2.5 de 1 à 7 jours</h2>
<p class="small">Modèle : ARIMA(1, 1, 2) sur le logarithme, ordre choisi sur les données antérieures à 2019. Validation à origine glissante sur les 365 jours de 2019.</p>
<figure class="h210">
<img src="img/figures/mae_par_horizon.png" alt="MAE par horizon des quatre modèles en 2019">
<p class="caption">Figure 11 : erreur absolue moyenne (MAE) par horizon des quatre modèles en 2019.</p>
</figure>
<p class="caption above">Tableau 12 : MAE en 2019 (µg/m³) et écart à la persistance.</p>
<table class="full mid">
<tr><th>Modèle</th><th class="num">Delhi J+1</th><th class="num">J+4</th><th class="num">J+7</th><th class="num">Chennai J+1</th><th class="num">J+4</th><th class="num">J+7</th></tr>
<tr><td>Persistance</td><td class="num">27,95</td><td class="num">48,98</td><td class="num">53,15</td><td class="num">13,49</td><td class="num">19,20</td><td class="num">21,27</td></tr>
<tr><td>Holt-Winters</td><td class="num">28,09</td><td class="num">47,94</td><td class="num">50,82</td><td class="num">13,07</td><td class="num">17,56</td><td class="num">18,73</td></tr>
<tr class="sel"><td>ARIMA(1, 1, 2)</td><td class="num">27,91</td><td class="num">42,83</td><td class="num">43,93</td><td class="num">12,34</td><td class="num">15,04</td><td class="num">15,38</td></tr>
<tr><td>Écart ARIMA / persistance</td><td class="num">−0,2 %</td><td class="num">−12,6 %</td><td class="num">−17,3 %</td><td class="num">−8,5 %</td><td class="num">−21,6 %</td><td class="num">−27,7 %</td></tr>
</table>

Note:
Durée indicative : 45 s.
Réponse à la troisième question. La référence est la persistance : « demain sera comme aujourd'hui ».
L'ARIMA a la plus petite MAE dans les deux villes et à tous les horizons, et son avance grandit avec l'horizon. À J+1, la persistance est presque aussi bonne à Delhi.
L'ordre est choisi sur les données jusqu'au 25 décembre 2018 seulement : un modèle plus complexe n'est retenu que si l'AIC et le BIC s'accordent. Le naïf saisonnier est le moins bon modèle de J+1 à J+5.
Résidus contrôlés par le test de Ljung-Box ; coefficients réestimés chaque lundi.

---

<p class="part">Résultats et discussion</p>
<h2>Prévision : robustesse en 2020 et intervalles de prévision</h2>
<div class="cols">
<div>
<p class="caption above">Tableau 13 : écart de la MAE de l'ARIMA à la persistance, par fenêtre (%).</p>
<table class="full">
<tr><th>Ville</th><th>Fenêtre</th><th class="num">n</th><th class="num">J+1</th><th class="num">J+4</th><th class="num">J+7</th></tr>
<tr><td>Delhi</td><td>2019</td><td class="num">365</td><td class="num">−0,2</td><td class="num">−12,6</td><td class="num">−17,3</td></tr>
<tr><td></td><td>2020 avant</td><td class="num">84</td><td class="num">−8,0</td><td class="num">−19,3</td><td class="num">−18,2</td></tr>
<tr><td></td><td>2020 confinement</td><td class="num">99</td><td class="num">−5,8</td><td class="num">−15,2</td><td class="num">−15,3</td></tr>
<tr class="sep"><td>Chennai</td><td>2019</td><td class="num">323</td><td class="num">−8,5</td><td class="num">−21,6</td><td class="num">−27,7</td></tr>
<tr><td></td><td>2020 avant</td><td class="num">70</td><td class="num">+2,3</td><td class="num">−17,2</td><td class="num">−30,8</td></tr>
<tr><td></td><td>2020 confinement</td><td class="num">81</td><td class="num">−6,7</td><td class="num">+12,7</td><td class="num">+13,5</td></tr>
</table>
</div>
<div>
<ul>
<li>À Delhi, l'ARIMA reste le meilleur modèle dans toutes les fenêtres.</li>
<li>À Chennai, pendant le confinement, il fait moins bien que la persistance à J+4 et J+7.</li>
<li>Intervalles à 95 % trop étroits : couverture de 87 à 92 % en 2019.</li>
</ul>
</div>
</div>
<figure class="h200">
<img src="img/figures/arima_delhi_novembre_2019.png" alt="Prévisions de l'ARIMA à Delhi en novembre 2019">
<p class="caption">Figure 12 : prévisions de l'ARIMA à J+1 et J+7 et intervalle à 95 % à Delhi en novembre 2019, le mois le plus difficile.</p>
</figure>

Note:
Durée indicative : 40 s.
Les fenêtres de 2020 sont petites (70 à 99 jours) : ce sont des observations, sans test de significativité. Une hypothèse est que la rupture de niveau de 2020 gêne davantage l'ARIMA ; nous ne l'avons pas vérifiée.
À Chennai pendant le confinement, Holt-Winters fait mieux que la persistance. Un élargissement des intervalles calibré sur 2018 ne corrige pas la couverture.

---

<p class="part">Résultats et discussion</p>
<h2>Détection des pics anormaux : choix du réglage</h2>
<div class="cols fig-left">
<figure class="h400">
<img src="img/figures/compromis_detection.png" alt="Diwali retrouvés en fonction du nombre d'alertes">
<p class="caption">Figure 13 : Diwali retrouvés en fonction du nombre d'alertes, selon la méthode et la fenêtre.</p>
</figure>
<div>
<p>Référence : calendrier d'événements connus (Diwali, brûlis, confinement).</p>
<p class="caption above">Tableau 14 : extrait de l'évaluation sur les 5 villes (22 Diwali).</p>
<table class="full">
<tr><th>Réglage</th><th class="num">Diwali</th><th class="num">Hasard</th><th class="num">Alertes / an</th></tr>
<tr><td>z-score, 14 j, seuil 2,5</td><td class="num">73 %</td><td class="num">21 %</td><td class="num">18,7</td></tr>
<tr><td>z-score, 30 j, seuil 2</td><td class="num">82 %</td><td class="num">39 %</td><td class="num">24,6</td></tr>
<tr><td>z-score, 60 j, seuil 3</td><td class="num">73 %</td><td class="num">28 %</td><td class="num">10,7</td></tr>
<tr class="sel"><td>robuste, 30 j, seuil 3</td><td class="num">82 %</td><td class="num">32 %</td><td class="num">19,2</td></tr>
<tr><td>robuste, 60 j, seuil 2</td><td class="num">95 %</td><td class="num">72 %</td><td class="num">41,3</td></tr>
<tr><td>seuil fixe de 60 µg/m³</td><td class="num">100 %</td><td class="num">—</td><td class="num">222,6</td></tr>
</table>
<p>Retenu : méthode robuste, fenêtre de 30 jours, seuil de 3.</p>
<p>78 % des alertes hors des événements connus : un majorant des fausses alertes.</p>
</div>
</div>

Note:
Durée indicative : 45 s.
Réponse à la quatrième question. Tous les réglages font mieux que le hasard, c'est-à-dire que des fenêtres de quatre jours prises à la même période de l'année.
La fenêtre de 60 jours retrouve plus de Diwali, mais en partie parce qu'elle signale la remontée d'automne elle-même. Le seuil fixe de 60 µg/m³ alerte presque tout l'hiver : il mesure un dépassement de norme, pas une anomalie.
Calendrier construit pour l'étude : Diwali 2015-2019, brûlis d'automne à Delhi et Gurugram, confinement de 2020. Méthode robuste : médiane et MAD au lieu de la moyenne et de l'écart-type.

---

<p class="part">Résultats et discussion</p>
<h2>Détection des pics anormaux : événements retrouvés</h2>
<div class="cols left-wide">
<figure>
<img src="img/figures/alertes.png" alt="PM2.5 de Delhi et de Chennai, alertes et événements">
<p class="caption">Figure 14 : PM2.5 de Delhi et de Chennai en 2018-2019, alertes du z-score glissant (30 jours, seuil 2,5) et fenêtres des événements.</p>
</figure>
<div>
<ul>
<li>Diwali : retrouvé 18 fois sur 22, et en 2019 dans les cinq villes.</li>
<li>Brûlis agricoles : alertes 1,5 à 3,2 fois plus fréquentes qu'en moyenne.</li>
<li>Confinement : non détecté, la méthode ne cherche que les hausses.</li>
<li>Alertes hors liste : fêtes locales probables, comme Bhogi à Chennai.</li>
<li>Table des anomalies : 451 alertes, dont 96 pendant Diwali ou les brûlis.</li>
</ul>
<p>Bilan : exploitable en partie, environ 19 alertes par an et par ville, la plupart à vérifier une par une.</p>
</div>
</div>

Note:
Durée indicative : 40 s.
La table des anomalies compte 451 alertes, dont 96 pendant Diwali ou les brûlis et 15 pendant le confinement.
La plupart des alertes restent inexpliquées par notre liste d'événements : elles sont à vérifier une par une.
Brûlis : Delhi et Gurugram. La baisse du confinement se lit dans le résidu de la décomposition. Le réglage retrouve les grands événements.

---

<p class="part">Résultats et discussion</p>
<h2>Intégration des résultats dans un tableau de bord</h2>
<div class="cols grid-left">
<div class="grid4">
<div><img src="img/dashboard/01_ou_agir.png" alt="Page Où agir"><p class="caption">(a) Où agir ?</p></div>
<div><img src="img/dashboard/02_quand_agir.png" alt="Page Quand agir"><p class="caption">(b) Quand agir ?</p></div>
<div><img src="img/dashboard/03_quels_pics_surveiller.png" alt="Page Quels pics surveiller"><p class="caption">(c) Quels pics surveiller ?</p></div>
<div><img src="img/dashboard/04_anticiper.png" alt="Page Anticiper"><p class="caption">(d) Anticiper</p></div>
</div>
<div>
<ul>
<li>(a) Carte des villes colorée par profil et classement du PM2.5 en 2019.</li>
<li>(b) Courbe interactive d'un polluant et sa tendance.</li>
<li>(c) Pics anormaux signalés sur la série, avec leur cause probable.</li>
<li>(d) Prévision ARIMA à 7 jours avec intervalle à 95 %.</li>
</ul>
<p>Le tableau de bord lit directement les tables produites par les notebooks.</p>
</div>
</div>
<p class="caption">Figure 15 : les quatre pages du tableau de bord Power BI.</p>

Note:
Durée indicative : 45 s, ou démonstration en direct.
Il couvre les trois attendus du sujet : carte des villes colorée par cluster, courbe interactive d'un polluant avec sa décomposition, prévision à court terme avec intervalle et anomalies signalées. Les titres et les unités sont lisibles par un non-spécialiste.
Filtres : ville, polluant, période. Page Anticiper : à Delhi en 2019, 215 dépassements sur 243 annoncés 3 jours avant, pour 34 fausses alertes.

---

<p class="part">Résultats et discussion</p>
<h2>Discussion : limites de l'étude</h2>
<p class="caption above">Tableau 15 : principales limites et leur effet sur les résultats.</p>
<table class="full">
<tr><th>Limite</th><th>Effet sur les résultats</th></tr>
<tr><td>Changements du réseau de stations</td><td>une partie de la baisse de Delhi vient du réseau</td></tr>
<tr><td>Règle « PM2.5 supérieur au PM10 »</td><td>68 jours exclus, dont 9 parmi les plus forts</td></tr>
<tr><td>Absence de données météorologiques</td><td>saisons et alertes mêlent météo et émissions</td></tr>
<tr><td>Année 2020 atypique</td><td>rupture de niveau ; tendance significative à 5 % seulement avec 2020</td></tr>
<tr><td>Peu d'événements de référence</td><td>22 Diwali, pour choisir et pour évaluer le réglage</td></tr>
<tr><td>Intervalles de prévision</td><td>couverture de 87 à 92 % au lieu de 95 %</td></tr>
<tr><td>Portée</td><td>18 villes en 2019 ; 2 villes pour la prévision, 5 pour la détection</td></tr>
</table>

Note:
Durée indicative : 35 s.
Ces limites ne remettent pas en cause les résultats mais en fixent la portée. La plus importante est l'absence de météo : le vent et la pluie pèsent autant que les émissions sur le PM2.5.
Réseau : Delhi passe de 10 à 37 stations, 15 villes sur 26 n'en ont qu'une ; série de Delhi 5 % plus basse (11 % en 2018). Règle PM2.5 > PM10 : 68 jours de PM2.5 exclus dans les 5 villes de la détection.

---

<p class="part">Conclusion générale et perspectives</p>
<h2>Conclusion générale et perspectives</h2>
<p>Une chaîne d'analyse reproductible, des mesures brutes au tableau de bord, qui répond aux quatre objectifs.</p>
<div class="cols">
<div>
<p><b>Principaux résultats</b></p>
<ul>
<li>Données fiabilisées : 1,1 % des mesures exclues, trous courts imputés, effet des stations mesuré.</li>
<li>Trois profils de villes, d'abord géographiques (plaine du Gange), puis économiques (villes minières).</li>
<li>Série non stationnaire : logarithme, retrait des saisons et de la tendance.</li>
<li>ARIMA(1, 1, 2) : erreur à J+7 réduite de 17 % à Delhi et de 28 % à Chennai par rapport à la persistance.</li>
<li>Détection robuste : 18 Diwali sur 22, environ 19 alertes par an et par ville.</li>
</ul>
</div>
<div>
<p><b>Perspectives</b></p>
<ul>
<li>Intégrer les données météorologiques : vent, pluie, hauteur de la couche de mélange.</li>
<li>Enrichir la liste d'événements : autres fêtes, tempêtes de poussière, feux détectés par satellite.</li>
<li>Apprendre les modèles sur 2015-2019 et traiter 2020 à part.</li>
<li>Étendre l'analyse aux villes dont les séries deviendront assez longues.</li>
</ul>
</div>
</div>

Note:
Durée indicative : 40 s.
Reprendre la question centrale : on peut caractériser (trois profils), prévoir (mieux que la persistance au-delà de J+1) et surveiller (Diwali retrouvé 18 fois sur 22), dans les limites présentées.

---

<p class="part">Références</p>
<h2>Références</h2>
<div class="cols">
<div>
<p class="refs-head">Bibliographie</p>
<ul class="refs">
<li>Bandara, K., Hyndman, R. J. et Bergmeir, C. (2021). MSTL: A seasonal-trend decomposition algorithm for time series with multiple seasonal patterns. arXiv:2107.13462.</li>
<li>Central Pollution Control Board (2009). National Ambient Air Quality Standards. Gazette of India, 18 novembre 2009.</li>
<li>Dickey, D. A. et Fuller, W. A. (1979). Distribution of the estimators for autoregressive time series with a unit root. Journal of the American Statistical Association, 74(366), 427-431.</li>
<li>Hirsch, R. M. et Slack, J. R. (1984). A nonparametric trend test for seasonal data with serial dependence. Water Resources Research, 20(6), 727-732.</li>
<li>Hubert, L. et Arabie, P. (1985). Comparing partitions. Journal of Classification, 2, 193-218.</li>
</ul>
</div>
<div>
<p class="refs-head">&nbsp;</p>
<ul class="refs">
<li>Kwiatkowski, D., Phillips, P. C. B., Schmidt, P. et Shin, Y. (1992). Testing the null hypothesis of stationarity against the alternative of a unit root. Journal of Econometrics, 54, 159-178.</li>
<li>Rousseeuw, P. J. (1987). Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. Journal of Computational and Applied Mathematics, 20, 53-65.</li>
<li>Sen, P. K. (1968). Estimates of the regression coefficient based on Kendall's tau. Journal of the American Statistical Association, 63(324), 1379-1389.</li>
<li>Zivot, E. et Andrews, D. W. K. (1992). Further evidence on the great crash, the oil-price shock, and the unit-root hypothesis. Journal of Business and Economic Statistics, 10(3), 251-270.</li>
</ul>
<p class="refs-head">Webographie</p>
<ul class="refs">
<li>Rao, R. (2020). Air Quality Data in India (2015-2020). Kaggle. https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india</li>
<li>Central Pollution Control Board. https://cpcb.nic.in</li>
</ul>
</div>
</div>

Note:
Durée indicative : 5 s.
Slide à laisser affichée si une question porte sur une méthode.

---

<!-- .slide: class="end-slide" -->

<p>Merci de votre attention</p>

Note:
Ouvrir les questions (5 minutes).
