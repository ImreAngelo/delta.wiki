Nettsiden bruker AWS i production. Endringer som pushes til `main` blir automatisk lastet opp på utviklings serveren. Når disse endringene pushes til `release` blir endringene automatisk lastet opp til en AWS EC2 instans som kjører AWS Linux 2023 med Docker installer.

## Koble til AWS
Du får din egen AWS bruker med visse rettigheter.

## Lag ny service
Hver microservice er en Docker container. For å lage en ny microservice, opprett en ny container i ECR og konfigurer Teamcity CI/CD.

## Sett opp server
Production kjører på AWS EC2 med operativsystemet AWS Linux 2023. For å sette opp en lignende server:
(Fra https://www.cyberciti.biz/faq/how-to-install-docker-on-amazon-linux-2/)
- Lag ny EC2 instans
- Lag nøkkel for sikker tilkobling og SSH inn i server
- Sett opp Docker på server:
  1. Installer: `sudo yum install docker`
  2. Gi bruker privilegier: `sudo usermod -aG docker ec2-user && newgrp docker`
  3. Installer pip: `sudo yum install python3-pip`
  4. Installer Compose med pip: `pip3 install --user docker-compose`
  5. Start Docker ved oppstart: `sudo systemctl enable docker.service`
  6. Start Docker nå: `sudo systemctl start docker.service`
- Gi server tilgang til ECR
  1. `aws ecr get-login-password --region eu-north-1 | docker login --username AWS --password-stdin https://<id>.dkr.ecr.eu-north-1.amazonaws.com` 
  2. Dette steget må gjøres flere ganger
- Sett opp MySQL klient
  1. `sudo dnf install mariadb105`
  2. Lag en setup.sql fil for å sette opp database
  2. Sett opp database med `mysql -h $DB_ENDPOINT -P 3306 -u $DB_USERNAME --password=$DB_PASSWORD < "setup.sql"`