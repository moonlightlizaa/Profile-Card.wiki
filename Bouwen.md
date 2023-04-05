# Bouwen

Hier hou ik mijn bouwfase bij. Ik heb gedocumenteerd hoe ik bepaalde delen van mijn nieuwe profile card heb gemaakt !  🌷

### Inhoudsopgave

[De Basics🫧🌷](https://github.com/moonlightlizaa/connect-your-tribe-profile-card/wiki/Bouwen#de-basics)
<br>
[Profile Card: Profile avatar, naam en bio 🌷🫧](https://github.com/moonlightlizaa/connect-your-tribe-profile-card/wiki/Bouwen#profile-card-profile-avatar-naam-en-bio)
<br>
[Spotify Playlist 🫧🌷](https://github.com/moonlightlizaa/connect-your-tribe-profile-card/wiki/Bouwen#spotify-playlist)


## De Basics 

Ik heb als eerste heb ik [de stappen in de instructies](https://github.com/moonlightlizaa/connect-your-tribe-profile-card/blob/main/docs/INSTRUCTIONS.md#bouwen-1) gevolgd om aan de slag te kunnen. Ik had ook mijn oude profile card even erin geplaatst om te kijken of alles werkte, daarna ging ik aan de slag met het veranderen van mijn design en het gebruiken van de informatie die beschikbaar is over mij in de API. 

<img width="1091" alt="Screenshot 2023-02-18 at 7 09 32 PM" src="https://user-images.githubusercontent.com/106411511/219881632-3b88a400-ef00-4de1-b210-3a3edc6c0bbd.png">

Deze stappen gingen wel makkelijk na de uitleg tijdens het college. 

### API Gebruiken

Ik heb tijdens de workshop geleerd hoe ik de informatie in de API kan laten zien op mijn pagina. Ik heb als eerste mijn eigen informatie toegevoegd aan de who is API. Daarna heb ik als eerste geprobeerd om mijn avatar te laten zien door `<%= member.avatar%>` te gebruiken. Vervolgens heb ik ook mijn naam en bio kunnen toevoegen. Hierna ben ik verder gegaan met de CSS van mijn kaartje. 

![wiki-bouwen-profile-card](https://user-images.githubusercontent.com/106411511/230052680-4b500121-dd48-447c-b5af-86c7a26b37eb.jpg)



## Profile Card: Profile avatar, naam en bio

Daarna was ik begonnen met het toevoegen van mijn avatar, naam en bio. Ik heb een heel groot deel van mijn profile card ingedeeld met een CSS Grid, omdat ik dit een makkelijke optie vond voor mijn indeling. Voor de informatie van mijn profile card heb ik gebruik gemaakt van de aangeleverde [WhoIs API](https://whois.fdnd.nl/). 

### Mini uitleg! 🌷 + preview 
![preview](https://user-images.githubusercontent.com/106411511/219881762-dc2e661b-c33b-4e1e-bf1a-b4f60db0c4f0.jpg)

![code copy](https://user-images.githubusercontent.com/106411511/219881420-09351904-c51a-4b17-a7ca-0070291d7de1.png)

Nu even een uitleg van hoe ik het bovenstaande resultaat heb gekregen. 

Ik heb als eerst een CSS Grid toegepast op mijn `<article>` Hiervoor heb ik gebruik gemaakt van een `grid-template-areas`. Ik heb de indeling van mijn hele profile card hierin gezet (op de footer en header na ofc). 

Ik heb mijn image en tekst in twee verschillende `<section>` gezet en ze een passende class name gegeven, zodat ik ze kan verdelen over de `grid-template-areas`. Ik probeer altijd zo duidelijk mogelijk te zijn als het gaat over mijn class names dus heb ik gekozen voor `profile-picture` en `intro-text`. 

Ik heb `profile-picture ` uiteindelijk in mijn grid geplaatst door het in mijn css een `grid-area: img` te geven. De tekst heb ik gezet in `grid-area: intro`.

Om mijn tekst in `intro-text` te verdelen heb ik nog een grid erin geplaatst (misschien niet een ideale manier om dit te doen, maar ik vond dit de makkelijkste manier op het moment van bouwen). Hiervoor heb ik twee `<section>` gemaakt voor de title en voor de bio en ook weer in mijn css de plekken aangegeven met `grid-template-areas` en `grid-area:`. 


## Spotify Playlist

Ik heb ervoor gekozen om mijn Spotify playlist op mijn profile card te zetten. Je kan dit doen via de Spotify app met de volgende stappen:

1. Selecteer een playlist
2. Open de playlist instellingen
3. Share > Embed playlist

Vervolgens kan je de kleur en grootte aanpassen en daarna kan je de code kopiëren. Het handige is dat het responsive werkt ! 🌷🫧 

<img width="1364" alt="Screenshot 2023-02-18 at 6 56 46 PM" src="https://user-images.githubusercontent.com/106411511/219881084-f2096c93-29d4-4604-8ca3-a2a03b0b9568.png">


![code copy](https://user-images.githubusercontent.com/106411511/219881053-34c5cae7-5099-4dcb-9569-60f1e03a8916.jpg)

