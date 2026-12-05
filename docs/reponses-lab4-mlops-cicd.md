# Lab 4 : Pipeline CI/CD pour un projet ML

## Étape 1

### Quelle est la différence entre un dépôt local et un dépôt distant ?
Le dépôt local est sur mon ordinateur, c'est là que je code et que je fais mes commits. Le dépôt distant est sur GitHub (origin), il sert à sauvegarder, partager le code et déclencher GitHub Actions. On les synchronise avec git push et git pull.

### Pourquoi créer develop plutôt que développer directement sur main ?
main doit rester stable et prête à être livrée. develop sert à intégrer et tester les fonctionnalités avant de les envoyer vers main.

### Quel est le rôle de git push -u origin develop ?
Il envoie la branche develop sur GitHub et relie la branche locale à la branche distante. Après, git push et git pull marchent sans préciser la branche.

## Étape 2

### Pourquoi F1_GATE_THRESHOLD est-il une variable ordinaire ?
Parce que ce n'est pas une donnée sensible, c'est juste un paramètre de configuration. On veut pouvoir le lire et le modifier facilement.

### Pourquoi une clé SSH ou un token réel doit-il être stocké comme secret ?
Parce qu'ils donnent accès à un serveur ou à un service. Un secret est chiffré, masqué dans les logs et on ne peut plus le relire, donc il ne risque pas de fuiter.

### Quelle différence entre une branche Git et un environnement de déploiement ?
Une branche est une ligne d'historique du code. Un environnement (staging, production) est l'endroit où on déploie, avec ses propres variables, secrets et règles de protection.

## Étape 4

### Pourquoi faut-il se positionner sur develop avant de commiter le workflow ?
Pour que le workflow soit sur la branche d'intégration, et que les branches feature et release créées à partir de develop le récupèrent.

### Pourquoi le job cd n'est-il pas exécuté sur une branche feature/* ?
Parce que sa condition demande un push sur main. Une branche feature est du travail en cours, on ne la livre pas.

### Quel est le rôle de needs: ci ?
Il force l'ordre des jobs : ml_validation ne démarre que si ci a réussi. Si ci échoue, le job suivant est ignoré.

### Quelle différence existe-t-il entre le cache pip et les artefacts ML ?
Le cache pip accélère les installations, c'est juste une optimisation. Les artefacts ML (models, registry, reports) sont les résultats du pipeline, ils sont gardés et transmis au job cd pour la livraison.

### Que se passe-t-il si le F1-score est inférieur au seuil ?
Le script affiche Quality Gate FAILED et s'arrête avec une erreur. Le job ml_validation échoue, donc cd n'est pas exécuté et il n'y a pas de livraison.

### Pourquoi plus de contrôles sur release/* que sur feature/* ?
Sur feature on veut un retour rapide, donc seulement la vérification du code. Une release va partir en production, donc on relance le pipeline DVC et on vérifie la qualité du modèle avant main.

### Pourquoi réintégrer les corrections de release dans develop ?
Parce que les corrections faites sur la release ne sont pas sur develop. Sans réintégration, elles seraient perdues dans la prochaine version et les bugs reviendraient.

### Comment ajouter une approbation manuelle avant une livraison en production ?
Avec un environnement production dans Settings > Environments, avec l'option Required reviewers activée. Puis on met environment: production dans le job de livraison. Le job attend l'approbation avant de s'exécuter.