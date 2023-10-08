Hovednettsiden bruker CI/CD, eller _continuous integration and deployment_, som betyr at...

Hver gang en endring gjøres i `main` blir nettsiden automatisk bygget, testet og lastet opp til en utviklings server. Når teamet er fornøyd med endringene og har forsikret seg om at den nye nettsiden fungerer som den skal, kan endringene automatisk lastes opp til produksjons serveren. Disse endringene blir da også lagret automatisk i `release`-branchen.

I prinsippet betyr dette at du skal gjøre små endringer i koden hver gang du comitter.

## Teamcity
Vi bruker teamcity som platform.


[Mer info på wikipedia](https://en.wikipedia.org/wiki/CI/CD)