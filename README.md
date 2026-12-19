# Lab 2-30 — Jenkins CI/CD

Pipeline Windows pour le projet Spring Boot du TP. Le projet Maven et le Dockerfile sont dans `POV-JAVA`. Le contrôleur répond sur le port 8282 dans le conteneur et sur le port 8585 sur la machine.

## Vérifier le projet en local

- **Ouvrir le dossier du TP dans IntelliJ et démarrer Docker Desktop.**
- **Ouvrir le terminal PowerShell et lancer Maven.**

  ```powershell
  mvn -f POV-JAVA/pom.xml clean install
  ```

- **Construire et lancer le conteneur.**

  ```powershell
  docker build -t lab-2-30-pos:local POV-JAVA
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\deploy.ps1
  ```

- **Ouvrir l’application.** [App locale](http://localhost:8585/)

Le projet de départ désactive l’auto-configuration de la source de données. Les routes de ce TP fonctionnent sans serveur PostgreSQL.

## Configurer Jenkins

- **Démarrer Jenkins LTS avec Java 21.** Utiliser le compte Windows qui a accès à Docker Desktop. [Installation Windows](https://www.jenkins.io/doc/book/installing/windows/)
- **Ouvrir le tableau de bord.** [Jenkins local](http://localhost:8080/)
- **Vérifier les plugins.** Dans **Manage Jenkins → Plugins**, installer **Pipeline**, **Git**, **GitHub** et **Pipeline: Stage View**. Le plugin **GitHub** fournit le déclencheur utilisé dans le `Jenkinsfile`. [Plugin GitHub](https://plugins.jenkins.io/github/)
- **Ajouter Maven.** Aller dans **Manage Jenkins → Tools → Maven installations**, cliquer sur **Add Maven**, choisir le nom `maven` et la version `3.9.6`, puis enregistrer.
- **Créer le job.** Cliquer sur **New Item**, entrer `lab-2-30`, puis choisir **Pipeline**.
- **Renseigner le dépôt.** Dans **Pipeline → Definition**, sélectionner **Pipeline script from SCM**, puis **Git**. Entrer l’URL HTTPS de votre dépôt, choisir les identifiants Jenkins si le dépôt est privé, saisir `*/main` dans **Branch Specifier** et `Jenkinsfile` dans **Script Path**. [Pipeline depuis Git](https://www.jenkins.io/pipeline/getting-started-pipelines/)
- **Cliquer sur Save puis Build Now.** Vérifier **Git Clone**, **Build**, **Create Docker Image** et **Run** dans **Stage View**. Le premier build applique aussi le déclencheur déclaré dans le `Jenkinsfile`.

## Relier GitHub à Jenkins via ngrok

- **Démarrer un tunnel HTTPS vers le port 8080.** Pour un tunnel limité au webhook Jenkins, utiliser une politique ngrok qui accepte le chemin `/github-webhook/` et vérifie la signature GitHub. [Configuration ngrok pour Jenkins](https://ngrok.com/docs/gateway/webhooks-to-on-prem/github-to-jenkins)
- **Dans GitHub, ouvrir Settings → Webhooks → Add webhook.** Renseigner l’URL HTTPS suivie de `/github-webhook/`, choisir `application/json`, entrer le secret correspondant à celui du tunnel, sélectionner **Just the push event**, puis enregistrer.
- **Pousser un commit sur main.** Dans **Recent Deliveries**, ouvrir l’événement `push` et relever le statut HTTP. Dans Jenkins, ouvrir le nouveau build et vérifier que sa cause est **GitHub push**.

## Captures à prendre

- **Jenkins → Manage Jenkins → Tools.** Montrer l’installation Maven nommée `maven`.
- **Jenkins → job lab-2-30 → Stage View.** Montrer les quatre étapes terminées et le numéro du build.
- **Navigateur → localhost:8585.** Montrer la réponse Spring Boot.
- **GitHub → Settings → Webhooks → Recent Deliveries.** Montrer le statut de la livraison `push`.
- **Jenkins → build déclenché par GitHub.** Montrer la cause du lancement et le résultat.
