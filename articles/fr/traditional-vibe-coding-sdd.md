# Du développement traditionnel au Vibe Coding, puis au Spec-Driven Development

**Noreddine DAMANE** — Architecte SI

Synthèse bibliographique professionnelle. Version de travail reprise du texte préparé pour LinkedIn. [Publication LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7537502372009324546/).

L’intelligence artificielle transforme notre manière de développer des logiciels. Mais au-delà de la vitesse de génération du code, comment conserver la maîtrise du besoin métier, de l’architecture et de la qualité ?

## 1. Le développement traditionnel : maîtriser la conception et l’implémentation

Depuis plusieurs décennies, le génie logiciel s’appuie sur des méthodes et pratiques comme Waterfall, Agile, TDD ou BDD pour structurer le développement [\[1\]](https://arxiv.org/abs/2608.25202v5). Le développeur traduit les exigences en code, en s’appuyant sur des pratiques de conception, de test et de validation.

Cette approche permet de maîtriser l’implémentation, mais nécessite du temps et des compétences techniques.

## 2. Le Vibe Coding : accélérer le développement

Avec les agents IA, il devient possible de décrire un besoin en langage naturel, de générer du code et d’ajuster progressivement le résultat. Cette approche est particulièrement intéressante pour le prototypage et l’exploration de nouvelles idées.

Cependant, lorsque le logiciel devient plus complexe, plusieurs difficultés peuvent apparaître : conservation du contexte métier, cohérence architecturale, maintenabilité et validation du code généré [\[1\]](https://arxiv.org/abs/2608.25202v5), [\[2\]](https://doi.org/10.1145/3793302.3793349).

Produire rapidement du code ne signifie pas nécessairement livrer rapidement un logiciel fiable. Une étude sur Cursor observe une accélération initiale accompagnée d’une hausse persistante de la complexité et des alertes d’analyse statique [\[2\]](https://doi.org/10.1145/3793302.3793349). Dans un autre contexte, une expérimentation de METR observe un allongement de 19 % du temps de réalisation des tâches avec les outils IA du début de 2025 [\[3\]](https://arxiv.org/abs/2507.09089v2). Ces études ne portent pas exclusivement sur le Vibe Coding.

## 3. Le Spec-Driven Development : structurer la délégation

Le SDD propose de formaliser le besoin dans des spécifications que les agents IA utilisent pour guider leur travail. Des outils comme [Spec Kit](https://github.com/github/spec-kit), [OpenSpec](https://openspec.dev/) ou [Kiro](https://kiro.dev/) structurent cette démarche autour des exigences, de la conception technique, des tâches et de l’implémentation [\[1\]](https://arxiv.org/abs/2608.25202v5), [\[4\]](https://arxiv.org/abs/2606.04967v1).

L’objectif est de bénéficier des capacités de génération de l’IA tout en conservant la maîtrise des décisions structurantes. Cette approche présente néanmoins des contraintes : temps de préparation, relecture des spécifications et maintien de leur cohérence avec le code [\[1\]](https://arxiv.org/abs/2608.25202v5), [\[4\]](https://arxiv.org/abs/2606.04967v1).

![Comparaison conceptuelle des trois approches](../../assets/three-development-approaches.png)

*Figure 1 — Schéma conceptuel des trois approches, inspiré de [1] et [4]. Il ne constitue pas un classement de performance.*

## Que dit la recherche ?

Dans une prépublication de 2026, des chercheurs de Carnegie Mellon University et de Google ont recensé plus de 73 000 dépôts GitHub contenant des fichiers de spécification, étudié 266 dépôts en profondeur et interrogé 21 praticiens [\[1\]](https://arxiv.org/abs/2608.25202v5).

Ces derniers rapportent une meilleure fiabilité des agents, mais également un effort supplémentaire de planification et de validation. Les chercheurs avancent une hypothèse intéressante : les bénéfices du SDD pourraient provenir de la clarification du besoin avant la délégation, plutôt que de la seule présence d’un fichier de spécification [\[1\]](https://arxiv.org/abs/2608.25202v5).

Sa supériorité en matière de productivité reste toutefois à démontrer expérimentalement dans une comparaison directe des trois approches.

## Quelle approche privilégier ?

Le développement traditionnel offre une maîtrise directe de l’implémentation. Le Vibe Coding facilite l’exploration rapide. Le SDD cherche à structurer le développement agentique pour des projets nécessitant davantage de coordination, de traçabilité et de maintenabilité.

En tant qu’architecte SI, je considère ces approches comme complémentaires. Leur pertinence dépend de la complexité du projet, de sa criticité et des exigences de qualité.

**L’enjeu n’est pas uniquement d’accélérer l’écriture du code, mais de réduire le temps nécessaire pour livrer un logiciel fiable, maintenable et conforme au besoin métier.**

## Références

1. Agarwal et al. (2026). [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/abs/2608.25202v5). Prépublication, v5.
2. He et al. (2026). [Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects](https://doi.org/10.1145/3793302.3793349). MSR 2026.
3. Becker et al. (2025). [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089v2). Prépublication, v2.
4. Macedo (2026). [From Prompt to Process: a Process Taxonomy and Comparative Assessment of Frameworks Supporting AI Software Development Agents](https://arxiv.org/abs/2606.04967v1). Prépublication, v1.
