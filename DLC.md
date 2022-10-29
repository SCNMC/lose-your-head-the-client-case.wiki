## 🔬 Analyseren 

Wij zijn begonnen met een content analyse. Dit houd in dat je gaat kijken wat je nodig hebt om deze opdracht te maken. Bij een content analyse bepaal je en onderzoek je het volgende:
 - Het data model
 - De document outline 
 - Pagina layout 
 - Onderzoek voor CMS types

Uitkomst van dit onderzoek staat in de wiki van de content analyse repo:

Daarnaast heb ik samen met mijn team die dezelfde opdrachtgever had job stories gemaakt. We hebben gekozen voor job stories ipv van user stories nadat wij na een college van Berat een artikel hebben doorgenomen waarin word uitgelegd dat user stories soms teveel aannames heeft. 

Wij hebben deze afbeelding als referentie genomen om een andere aanpak te nemen in het maken van user stories.

<img width="500" alt="Schermafbeelding 2022-10-01 om 13 35 54" src="https://user-images.githubusercontent.com/90189750/193407622-f0970665-7739-4bc3-bd73-53724b12cf27.png">

Het is beter om concreet te zijn door een situatie te benoemen, de motivatie (dus geen actie) en de verwachte uitkomst. Met deze informatie hebben wij jobs stories gemaakt ipv user stories. 

De job stories zijn hier te vinden:
* [Job stories](https://github.com/SCNMC/lose-your-head-the-client-case/wiki/Job-stories)


## ✏️ Ontwerpen
Wij zijn daarna verder gegaan met het bedenken van een datamodel op basis van de content analyse. Ik heb verschillende digitale variaties gemaakt voor een herdesign op de website. Wij hebben gekozen voor een herdesign omdat het huidige design nog al saai oogt. Dit motiveert de bezoeker ook niet om de content ervan te zien. Ons doel met het herdesign is dus om de website aantrekkelijker te maken en content uitnodigend maken zodat dit prettig te lezen is. 

Nandita heeft componenten designed voornamelijk voor content waar veel tekst staat. Dit zorg ervoor dat veel tekst op een overzichtelijke manier weergeven word. Ook kan de gebruiker een beetje interactie hebben met de website. 

## Schetsen

### Data modelen:
* [Shauri](https://github.com/SCNMC/lose-your-head-content-first/wiki/Data-model)
* [Nandita](https://github.com/NBadeloe/lose-your-head-content-first/wiki/content-analyse#datamodel-cms-en-document-outline)


Omdat de opdracht gever al een bestaande cms heeft hebben wij dit gebruikt inplaats.

### Digitale ontwerpen



## ⚒️ Bouwen

Wij hebben de taken verdeelt.

Shauri:

- Homepage
- Homepage data inladen vanuit prisimic
- Easter eggs 

Nandita:

- Detailpage
- Detail page data vanuit prismic inladen
- Easter eggs 

Wij zijn algemeen begonnen door een sveltekit project op te zetten in vs code. Wij hebben daarna alle dependecies geïnstalleerd. Omdat wij met components hebben gewerkt hebben wij alles in een components mapje gezet. Alle components hebben wij ingeladen door middel van import te gebruiken. 

### Shauri

Ik ben begonnen door middel van alles static te bouwen. Ik ben hiermee begonnen omdat in het begin wij nog niet gebruik konden maken van de de bestaande prismic repo. Ik heb components gemaakt van de volgende dingen:

- Animated hamburger
- Header
- Intro CMD
- Standard
- Standard section
- Standard Chapter
- Footer
- Back to top button

Deze components heb ik ingeladen in +page.svelte door gebruik te maken van import. 

Voorbeeld:

<img width="482" alt="Schermafbeelding 2022-10-13 om 21 10 20" src="https://user-images.githubusercontent.com/90189750/195688090-31e2f307-5656-40d7-9745-0ea55fd61f63.png">

Nandita:
Ik heb gewerkt aan de detail page. Hier heb ik de tekst verdeeld in losse componenten. daarna heb ik op basis van een each loop alle data via prismic ingeladen.





 

## 🖥️ Integreren 

Integreren hebben wij gedaan via Vercell




## ✅ Testen  

