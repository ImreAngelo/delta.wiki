Nettsiden bruker AWS i production. Endringer som pushes til `main` blir automatisk lastet opp på utviklings serveren. Når disse endringene pushes til `release` blir endringene automatisk lastet opp til en AWS EC2 instans som kjører AWS Linux 2023 med Docker installer.

## Koble til AWS
Du får din egen AWS bruker med visse rettigheter.

## Lag ny service
Hver microservice er en Docker container. For å lage en ny microservice, opprett en ny container i ECR og konfigurer Teamcity CI/CD.

## Sett opp server
Production kjører på AWS EC2 med operativsystemet AWS Linux 2023. For å sette opp en lignende server:
- Lag ny EC2 instans
- Lag nøkkel for sikker tilkobling og SSH inn i server
- Installer Docker på server:
  1. https://www.cyberciti.biz/faq/how-to-install-docker-on-amazon-linux-2/
- Gi server tilgang til ECR
  1. aws ecr get-login-password --region eu-north-1 | docker login --username AWS --password-stdin https://<id>.dkr.ecr.eu-north-1.amazonaws.com 
