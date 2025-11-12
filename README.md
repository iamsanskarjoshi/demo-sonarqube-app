# Node.js + Jenkins + SonarQube (Docker)

This repository is a minimal sample to show how to run a Node.js app CI pipeline with Jenkins and SonarQube using Docker Compose.

What's included
- Simple Node.js app (`index.js`) with one endpoint.
- `package.json` and a small Jest test.
- `Jenkinsfile` showing a declarative pipeline that runs tests and triggers SonarQube analysis via the official Sonar Scanner Docker image.
- `sonar-project.properties` to configure the Sonar analysis.
- `docker-compose.yml` to bring up Jenkins and SonarQube.
- `jenkins/Dockerfile` to provide Docker CLI inside the Jenkins container.

Prerequisites (on your machine)
- Docker Desktop installed and running (Windows WSL2 recommended).
- Enough memory: SonarQube needs at least ~2GB; Docker Desktop should be configured accordingly.

Quick steps (high-level)
1. Start services: `docker compose up -d`
2. Open Jenkins at http://localhost:8080 and follow unlock steps.
3. Install recommended plugins and create the first admin user.
4. Configure SonarQube in Jenkins (Manage Jenkins -> Configure System) with URL `http://sonarqube:9000` and add a secret text credential for Sonar token.
5. Create a pipeline job that points to this repository (push it to GitHub or use your local Git server) and run it.

Detailed step-by-step is below.

## How to run locally (detailed)

1) From this folder run:

```bash
# start Jenkins and SonarQube
docker compose up -d
```

2) Open Jenkins in a browser:
- URL: http://localhost:8080
- To get the initial admin password run:

```bash
# On your machine (where docker runs):
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Follow the UI to install suggested plugins and create your admin user.

3) Install required Jenkins plugins (from Plugin Manager):
- Pipeline
- Docker Pipeline
- SonarQube Scanner
- Git (if you will pull code from Git)

4) Add SonarQube server in Jenkins:
- Manage Jenkins -> Configure System -> SonarQube servers -> Add SonarQube
  - Name: `Local SonarQube`
  - Server URL: `http://sonarqube:9000`
  - Server authentication: leave empty (we'll use token in pipeline)

5) Create a global credential for Sonar token:
- Manage Jenkins -> Credentials -> System -> Global credentials (unrestricted) -> Add Credentials
  - Kind: Secret text
  - Secret: (create a token in SonarQube web UI: http://localhost:9000 -> log in -> My Account -> Security -> Generate Token)
  - ID: `sonar-token`

6) Create a new Pipeline job in Jenkins:
- New Item -> Pipeline
- In Pipeline section set: Definition: Pipeline script from SCM (Git)
- Repository URL: (your repo with these files, e.g., GitHub)
- Branch: main
- Script Path: `Jenkinsfile`

7) Run the job. It will:
- npm ci
- npm test
- Run SonarScanner using the Docker image and send results to SonarQube

## Notes / Troubleshooting
- If Sonar analysis fails, ensure the `sonar.login` value in the pipeline is set to the credential ID you added to Jenkins.
- If Jenkins can't run Docker commands from within pipeline, ensure the Jenkins container has the Docker socket mounted and docker client installed (this compose does both).
- SonarQube might take ~1-2 minutes to start the first time.

Enjoy! If you want, I can also push this to a GitHub repo structure or adapt the pipeline to run SonarScanner CLI installed inside the Jenkins image.
