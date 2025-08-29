## Travailler sur du code existant
Dans la vraie vie, on est (le plus souvent) amené à travailler sur du code existant.

### Revue de code
- Former des groupes de 4 / 5 personnes
- Ensemble, examiner la classe `Vertical` ainsi que les tests associés de la [semaine 2](https://github.com/coda-school/cahier-de-vacances-b3/blob/main/exercise/week02/docs/MISSION.md) pour y repérer des :
  - des bonnes pratiques
  - des [Code Smells](https://refactoring.guru/fr/refactoring/smells)
  - des choses à améliorer
- Noter vos observations

### Corriger le bug
Avant de vous lancer, à votre avis comment travailler efficacement en groupe de 4 / 5 personnes ?

<details>
  <summary markdown='span'>
  Comment faire ? 🤔
  </summary>

Et si on utilisait le `Mob Programming` ?

[![Pair Programming explained](img/a-day-of-mob-programming.webp)](https://youtu.be/dVqUcNKVbYg)

- What did you see?
- What do you think about it?
- What about the roles?
- What about meetings?

![All the brilliant minds](img/brilliant-minds.webp)

> No delays, a real flow

### Use cases
- Create a new project / solution / system
    - Do it as a mob, it:
        - Involves every team member in decisions taking
        - Shares instantly knowledge inside the team
        - Allows to create the best system possible: "alone we go faster together we go further"
- Open a new `User Story`
    - You can do it as a whole team
    - Instead of having big discussions on how to split it theoretically
        - Take some times in mob and design the solution together
        - Put some `TODOs` in the code that represents the work to do
    - By doing so, you will agree before the implementation on what and how to do it
        - Spending much less time in `code reviews` later on
- On-board new joiners on your team standards

![working-effectively-with-pair-mob-programming.webp](img/working-effectively-with-pair-mob-programming.webp)

### Mob roles
Use [mobtime](https://mobti.me/) and configure below roles :
* Turn Duration : `5 minutes`
* Create the roles presented below

![mob config](img/mob-config.webp)

![Driver](img/driver.webp) 
![Navigator](img/navigator.webp)
![Scribe](img/scribe.webp)
![Architect](img/architect.webp)

</details>

Maintenant, vous êtes prêt à y aller :
- Corriger le bug dans la classe `Vertical` en `Mob Programming`
- Découvrir le concept de [Matrix Scout Rule](https://snappify.com/blog/boy-scout-rule#what-is-the-boy-scout-rule)
- Améliorer le code en appliquant cette règle
  - De quoi avez-vous besoin pour être sereins ?
  - Comment appelle-t-on le principe d'améliorer le code existant sans altérer son comportement ?
  - Quelle est la place des tests dans ce processus ?

### Prendre du recul sur la pratique #continuous-improvement
![Reflect](img/reflect.webp)

### Conclusion
Sur post-it, faire 1 tweet résumant ce que vous avez appris aujourd'hui.