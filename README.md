Technologies utilisées

Langage : Python 3

Base de données : MongoDB (NoSQL)

API : Reddit (via PRAW – Python Reddit API Wrapper)

Analyse de texte : NLTK, VADER pour l’analyse de sentiment

Visualisation : Matplotlib, Seaborn, Folium pour cartes interactives

Autres : Langdetect et Translator pour l’homogénéisation linguistique

Projet 1 – Tourisme Marocain
Objectifs

Collecter les publications Reddit mentionnant des villes marocaines.

Analyser les sentiments exprimés (positifs, neutres, négatifs).

Identifier les villes les plus discutées et les subreddits les plus actifs.

Visualiser les résultats via graphiques et cartes interactives.

Méthodologie

Collecte des données : Recherche par mots-clés multilingues dans les subreddits liés au voyage (r/travel, r/Morocco, etc.).

Stockage : Insertion dans MongoDB sous forme de documents JSON.

Prétraitement : Traduction automatique vers l’anglais pour uniformiser les textes.

Analyse de sentiment : Utilisation de VADER pour classifier les publications.

Agrégation et visualisation : Analyse par ville, fréquence des requêtes et auteurs les plus influents. Carte interactive des sentiments par ville.

Résultats clés

Villes les plus mentionnées : Marrakech (528 mentions), Essaouira (220), Casablanca (197).

Subreddits dominants : r/travel avec 172 publications, score moyen 78.5.

Sentiments : 90% des publications positives, 1% neutres, 9% négatives.

Auteurs les plus influents : Classement basé sur le score moyen et le nombre de publications.

Carte interactive : Visualisation du sentiment par ville avec code couleur (vert = positif, rouge = négatif) et taille proportionnelle au volume de posts.

Précision et observations

L’analyse de sentiment est fiable pour capturer la tonalité générale des discussions, mais peut être sensible aux textes courts ou ironiques.

La collecte multilingue et la traduction automatique ont permis d’uniformiser les données pour une meilleure analyse globale.

Projet 2 – IA et Business au Maroc
Objectifs

Étudier les discussions Reddit sur l’IA et son impact sur les affaires au Maroc.

Identifier les thématiques principales (topics) et les tendances.

Réaliser une analyse de sentiment sur les publications.

Présenter des visualisations synthétiques des tendances et scores moyens par subreddit.

Méthodologie

Collecte des données : Sélection de subreddits pertinents et extraction par mots-clés liés à l’IA, business et digitalisation.

Stockage : Insertion dans MongoDB pour traitement et agrégation.

Prétraitement : Nettoyage des textes, normalisation et traduction automatique en anglais.

Analyse exploratoire : Distribution des langues, fréquence des requêtes et score moyen par subreddit.

Analyse de sentiment et thématiques : Classification VADER et extraction des topics les plus mentionnés.

Résultats clés

Subreddits les plus actifs : r/artificial, r/MachineLearning, avec un score moyen élevé par publication.

Sentiments globaux : Majorité de publications positives (>85%), neutres (10%), négatives (5%).

Top thématiques : Digitalisation, adoption de l’IA dans les entreprises, opportunités économiques, défis technologiques.

Score moyen par requête : Permet de prioriser les sujets les plus discutés et impactants.

Précision et observations

L’analyse capture correctement les tendances générales et opinions des utilisateurs.

Les résultats sont représentatifs mais dépendent de l’échantillon Reddit et de la fréquence de publication sur ces thématiques.