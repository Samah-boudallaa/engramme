<div align="center">

# Engramme

**Une plateforme interactive pour réviser le Big Data et laisser une trace durable.**
Fiches, rappel actif, exercices corrigés et examens blancs, dans un seul fichier HTML.

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Sans build](https://img.shields.io/badge/build-aucun-34d399)

[Aperçu](#aperçu) · [Fonctionnalités](#fonctionnalités) · [Démarrage](#démarrage-rapide) · [Raccourcis](#raccourcis-clavier) · [Personnalisation](#personnalisation) · [Roadmap](#roadmap)

</div>

---

## Aperçu

Engramme transforme un cours de Big Data en **parcours actif** : on lit, on récite, on s'entraîne, puis on passe l'examen en conditions réelles.

Pas de compte, pas de serveur, pas de build : on ouvre le fichier et on travaille.

| | |
|---|---|
| **8 chapitres** de cours | **19 cartes** de rappel actif |
| **61 QCM** et **37 vrai ou faux** | **13 types d'exercices de calcul** |
| **14 questions de cours** corrigées | **7 sujets d'examen blanc** |

### Programme couvert
1. Introduction
2. Architectures
3. NoSQL
4. Hadoop, HDFS, MapReduce, YARN
5. Apache Spark
6. Data Processing et ETL
7. Streaming et Kafka
8. Cloud et visualisation

---

## Fonctionnalités

### Explorer
- **Accueil** : taux de réussite et erreurs à corriger
- **Ma carte mémoire** : les mots-clés de chaque chapitre, à réciter avant de les dévoiler

### Mémoriser
- **Session mémoire** : 10 questions, erreurs et points faibles d'abord
- **Rappel actif** : cartes à retourner, une carte ratée revient vite
- **Fiches** : l'essentiel de chaque chapitre, avec recherche intégrée

### S'entraîner
- **Études de cas** : les exercices du cours, à faire sur papier avant la correction
- **Exercices** : QCM, vrai ou faux, questions de cours et calculs à valeurs aléatoires
- **Carnet d'erreurs** pour rejouer les questions ratées
- **Mode urgence** : formules, pièges et cartes pour la veille de l'examen

### Examens blancs
- 3 contrôles, 3 examens finaux et 1 sujet aléatoire
- QCM et exercices de calcul, de **30 à 75 minutes**
- Chronomètre, navigation libre et questions à marquer
- Note sur 20, correction et chapitres à retravailler

### Confort
- Thème clair ou sombre
- Affichage adapté au mobile
- Navigation au clavier
- Confirmation avant de quitter un examen

---

## Démarrage rapide

Télécharger `engramme.html`, puis l'ouvrir dans un navigateur.

Les polices viennent de Google Fonts. Hors ligne, celles du système prennent le relais.

---

## Raccourcis clavier

| Contexte | Touche | Action |
|---|---|---|
| Question | `1` à `9` | Choisir une réponse |
| Question | `Entrée` | Valider ou continuer |
| Question | `←` `→` | Question précédente ou suivante |
| Menu et réponses | `Tab`, puis `Entrée` ou `Espace` | Sélectionner |

---

## Choix techniques

- **JavaScript vanilla** : aucune bibliothèque, aucun bundler
- **Variables CSS** pour les thèmes clair et sombre
- **`localStorage`** pour la progression
- Banques de questions déclarées en tête du script

---

## Personnalisation

### Ajouter un QCM

```js
// aq(chapitre, question, [options], [index des bonnes réponses], explication)
aq(4, "Taille de bloc HDFS par défaut ?",
  ["64 Mo", "128 Mo", "4 Ko"], [1],
  "128 Mo depuis Hadoop 2.");
```

Les index commencent à `0`.

### Ajouter un vrai ou faux

```js
// vv(chapitre, énoncé, 1 = vrai ou 0 = faux, justification)
vv(7, "Un message Kafka est supprimé dès qu'il est lu.", 0,
  "Faux : la suppression dépend de la rétention.");
```

---

## Données et confidentialité

La progression reste dans le navigateur, sur l'appareil utilisé. La plateforme n'envoie aucune réponse à un serveur.

**Réinitialiser la progression**, depuis la console du navigateur :

```js
localStorage.removeItem('bd115')
```

---

## Roadmap

- [ ] Export et import de la progression
- [ ] Courbe des notes d'examen
- [ ] Mode PWA pour l'installation sur mobile
- [ ] Nouvelles questions et études de cas

---

## Auteure

**Samah Boudallaa**
[@Samah-boudallaa](https://github.com/Samah-boudallaa)
