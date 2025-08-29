## Validateur de mot de passe
### React - vous avez dit React ?
- Chacun note (sur un post-it) son niveau de connaissance de React sur l’échelle de 1 à 10 :
  - 1 = être humain lambda sans midi-chloriens
  - 10 = Maître Yoda
- Puis, chacun partage en 1 phrase : “Mon pire mot de passe que j’ai vu ou utilisé”.

### React app
- Lire l'énoncé de la mission [ici](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week05/MISSION.md)
  - Que pensez-vous des `User Stories` ?
- Découvrir le code de l'application React dans le dossier `proposed-solution/week05`
- Lancer l'application `react`
  - Qu'est-ce qui ne va pas dans cette application ?
  - Quelles sont les améliorations que vous pouvez proposer ?

### Évolutions du système
#### [Week 6 – Sever the Signal](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week06/MISSION.md)
Ce qui était demandé ici :
- mettre la logique de validation de mot de passe dans un `Web Service` (API REST)
- connecter l'application `React` à ce `Web Service` en gérant les cas d'erreurs

Prendre connaissance du code disponible dans le dossier `proposed-solution/week06` :
- Qu'est-ce qu'une API REST ?
- Comment est-elle documentée ?
- Comment est-elle testée ?

#### [Week 7 – Rewrite the Rule Matrix](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week07/MISSION.md)
Ce qui était demandé ici :
- stocker les règles de validation dans une base de données
- changer l'implémentation du code afin de charger ces règles dynamiquement
- logger chaque tentative de validation de manière "sécurisée" (ne pas stocker en clair le mot de passe envoyé)

Prendre connaissance du code disponible dans le dossier `proposed-solution/week07` :
- Comment est gérée la base de données ?
- Qu'est-ce qui permet l'accès aux données ?
- Comment sont gérées les erreurs ?
- Qu'est-ce qui permet de logger les tentatives de validation ?

#### [Week 8 – Final Upload](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week08/MISSION.md)
Ce qui était demandé ici :
- mettre en place un pipeline d'intégration continue (se déclenche à chaque push) :
  - scanner le code avec un outil d'analyse statique de code
  - exécuter les tests / générer des rapports de couverture de code
  - compiler et mettre à disposition les artefacts de déploiement
- déployer automatiquement l'application via `github-actions`

Prendre connaissance du code disponible dans le dossier `proposed-solution/week08` (`api-ci.yml`, `front-ci.yml`) et du fichier `README.md` :
- Dessiner le pipeline d'intégration continue mis en place (avec les plate-formes utilisés)
- Quels sont les outils utilisés pour l'analyse statique de code ?
  - Qu'est-ce ce que cela apporte ?
- Quels sont les outils utilisés pour les tests unitaires ?
- Quels sont les plateformes utilisées pour le déploiement ?

> On prend du temps ensemble pour comprendre ce qui se passe

#### [Week 9 – Dock the Ship](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week09/MISSION.md)
![Mot croisés](https://github.com/coda-school/cahier-de-vacances-b3/raw/main/exercise/week09/img/crossword.webp)

- Remplir la grille de mots croisés en groupes de 4/5
- Débriefe général
  - Qu'est-ce que vous avez appris ?

### Sujets annexes
- Principes / Pratiques de CI / CD
- Analyse comportementale de code
- Pyramide de tests
- Refactorings automatisés / génération de code (Generate Code From Usage)
- Changelog / Versioning sémantique / [git-cliff](https://git-cliff.org/)

### Conclusion
Chacun·e écrit une phrase commençant par :
- “Le superpouvoir que j’ai renforcé aujourd’hui c'est…”
- “La prochaine fois que je coderai, je vais…”
- ...