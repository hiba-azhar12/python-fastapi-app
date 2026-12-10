# TP6 – Déploiement continu d'une API FastAPI sur OpenShift

Q1. Un cluster kind vit uniquement le temps du job et est détruit ensuite : pas d'URL publique, pas d'application persistante à ouvrir dans un navigateur, donc aucun moyen de constater une mise à jour dans la durée.

Q2. Le kubeconfig contient un token équivalent à un mot de passe : dans le dépôt il serait lisible par tous. Un secret d'Environment est chiffré, masqué dans les logs et réservé à l'environnement production. Un secret n'est plus lisible après création, une variable reste visible en clair (ici le nom du projet, non sensible).

Q3. Les dépendances changent rarement et le code souvent. En copiant requirements.txt puis en installant avant de copier le code, Docker réutilise la couche en cache et ne refait que la copie du code à chaque build.

Q4. Un conteneur root donne à un attaquant qui compromet l'application des droits étendus et facilite l'évasion. OpenShift refuse par défaut les conteneurs root (UID aléatoire imposé), donc une image qui exige root ne démarre pas.

Q5. Le job k8s-validate (kubeconform) l'arrête. L'erreur est détectée en quelques secondes dans la CI, avant que le CD ne touche au cluster, au lieu de provoquer un échec de déploiement.

Q6. Il garantit que le CD déploie exactement le commit validé par la CI. Sans cela, checkout prendrait le dernier commit de main : un second push pendant le CD pourrait déployer un code qui n'a pas passé la CI.

Q7. Le tag SHA identifie une version précise (traçabilité, retour arrière, nouveau rollout à chaque commit), alors que latest est mobile et ne dit pas ce qui tourne.

Q8. Dans l'étape avec id: meta, la valeur est écrite dans $GITHUB_OUTPUT. Le job l'expose avec outputs: image_tag, et un autre job qui déclare needs: docker-build-push la lit avec needs.docker-build-push.outputs.image_tag.

Q9. validate vérifie la syntaxe et la cohérence sans accéder au cluster. plan compare description, state et réalité : il doit lire le state et interroger le cluster.

Q10. Le robot ne peut pas répondre yes à la confirmation interactive. Le garde-fou est le plan enregistré avec -out=tfplan : apply applique exactement le plan calculé et visible dans les logs.

Q11. Le state local (terraform.tfstate) était sur le robot, détruit après le premier run. Le second run repart sans mémoire, tente de créer la ConfigMap déjà existante et échoue. Le state contient la liste des ressources gérées avec leurs identifiants et attributs.

Q12. Dans un Secret Kubernetes du projet OpenShift (tfstate-default-fastapi-state). Il peut contenir des données sensibles en clair, c'est pourquoi le .gitignore exclut *.tfstate : il ne doit jamais être versionné.

Q13. readinessProbe : le pod est-il prêt à recevoir du trafic ? Sinon il est retiré du Service sans être redémarré. livenessProbe : le pod est-il vivant ? Sinon il est redémarré. C'est la readinessProbe qui empêche un pod défectueux de recevoir du trafic.

Q14. maxUnavailable: 0 interdit d'avoir moins de pods disponibles que prévu : un nouveau pod doit être prêt avant l'arrêt d'un ancien, donc aucune coupure pour les utilisateurs.

Q15. Un job ne peut lire que les outputs des jobs listés directement dans son needs. k8s-deploy doit donc citer docker-build-push pour utiliser image_tag.

Q16. Le Service est une adresse interne stable devant les pods. La Route expose ce Service sur une URL publique via le routeur OpenShift. La Route a besoin du Service comme cible.

Q17. La Route n'avait pas de bloc tls : le routeur ne savait pas servir l'HTTPS pour elle et répondait « Application is not available ». Les pods étaient sains, seul le HTTP était configuré.

Q18. Le déclencheur workflow_run lance le CD à la fin de la CI quel que soit son résultat. C'est la ligne if: ${{ github.event.workflow_run.conclusion == 'success' }} du job docker-build-push qui l'ignore, et les autres jobs sont ignorés par leur needs.

Q19. Une application lit ses variables d'environnement au démarrage du processus. La ConfigMap modifiée n'est prise en compte que par les nouveaux pods créés lors du déploiement.

Q20. rollout status échoue après 120 s, l'étape et le job deviennent rouges. Les utilisateurs ne voient rien : la readinessProbe empêche le trafic vers le pod défectueux et maxUnavailable: 0 conserve les anciens pods.

Q21. rollout undo ne corrige que le cluster : Git contient toujours la faute et le prochain push redéploierait la version cassée. Il faut un git revert (ou une correction) puis un push, car Git est la source de vérité.

## Application déployée

https://fastapi-route-azhar-hiba-dev.apps.rm1.0a51.p1.openshiftapps.com

## Relevé avant / après (partie 8)

Avant :
    Message de l'API : {"message":"Bonjour de Hiba - version 2"}
    Image deployee   : hibaazhar/fastapi-app:f6448cf
    Pods :
    fastapi-deployment-5f8b5b5b46-wk2vw   Running
    fastapi-deployment-5f8b5b5b46-x999c   Running
    Historique des revisions :
    deployment.apps/fastapi-deployment 
    REVISION  CHANGE-CAUSE
    2         <none>
    4         <none>
    6         <none>
    8         <none>
    9         <none>
    10        <none>
    

Après expérience A :
    Message de l'API : {"message":"Bonjour de Hiba - version 2"}
    Image deployee   : hibaazhar/fastapi-app:12db2ad
    Pods :
    fastapi-deployment-5958d75d67-t7bhs   Running
    fastapi-deployment-5958d75d67-xx467   Running
    Historique des revisions :
    deployment.apps/fastapi-deployment 
    REVISION  CHANGE-CAUSE
    2         <none>
    4         <none>
    6         <none>
    8         <none>
    10        <none>
    12        <none>
    13        <none>
    14        <none>
    

Après expérience B :
    Message de l'API : {"message":"Bonjour de Hiba - version 2"}
    Image deployee   : hibaazhar/fastapi-app:3b74037
    Pods :
    fastapi-deployment-5f559bb795-jh6zh   Running
    fastapi-deployment-5f559bb795-v5scp   Running
    Historique des revisions :
    deployment.apps/fastapi-deployment 
    REVISION  CHANGE-CAUSE
    2         <none>
    4         <none>
    6         <none>
    8         <none>
    10        <none>
    12        <none>
    14        <none>
    15        <none>
    16        <none>
    

## Preuves

Les sorties de commandes et extraits de logs sont dans docs/preuves-tp6/.
