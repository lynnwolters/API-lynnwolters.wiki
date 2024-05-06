# Week 1

## Eerste concept 

Ik ben allereerst gaan kijken naar leuke en originele API's omdat ik van te voren al had bedacht om er iets creatiefs van te maken. Ik vind design even belangrijk en leuk als development en ik wil graag beter worden in creative coding, gezien de vrijheid die bij deze opdracht wordt gegeven is dit een mooi moment om daarmee te experimenteren. De API's met de bijhorende ideeën waren als volgt: 

* Rijksmuseum API (elke dag een random gegenereerde galerij om de kunstwerken te ontdekken)
* COLOURlovers API (kleur inspiratie opdoen voor bijvoorbeeld designs, interieur, schilderen etc.)
* Unsplash API (reis inspiratie opdoen door random natuur foto's van bepaald gebied)
* Fruityvice API (een educatieve tool om te leren over de verschillende soorten fruit)
* Google Book API (boek aanbevelingen op basis van voorkeuren)
* Calendarific API (feestdagen ontdekken in verschillende landen)
* Musixmatch Developer API (quotes uit songteksten halen)
* TVmaze API (eigen blog over favo series)
* Edamam Food and Grocery Database API (nutrition app)

Ik heb uiteindelijk voor de Fruityvice API gekozen omdat ik dat het meest originele idee vond en het nuttig kan zijn, daarnaast is er veel ruimte voor creativiteit met dit onderwerp.

### Functionaliteiten eerste concept 

* Fruit soort opzoeken
* Eigenschappen van fruit soorten inzien
* Ranking op eigenschappen zoals suiker, calorieën, vitamines etc.

### Naam eerste concept 

* The Fruit Basket App
* Let's Talk Fruit ✅
* The Digital Fruit Basket

## Tweede concept 

Ik kwam erachter dat de Fruityvice API toch niet zoveel interessante informatie bezat. Ik miste bijvoorbeeld belangrijke dingen als vitamines, mineralen en vezels. Ik ben daarom verder gaan kijken en brainstormen naar een ander interessant idee en kwam al gauw uit op het volgende:

Een app voor mensen die moeite hebben met aankomen, ondergewicht hebben, ziek zijn, zichzelf daardoor niet zo mooi vinden etc. en op een gezonde manier aan willen komen maar niet weten hoe ze dit moeten aanpakken. Hiervoor wil ik de Edamam Food and Grocery Database API gaan gebruiken. De nadruk ligt vaak op het afvallen bij veel artikelen, apps en social media waardoor het lastiger navigeren is voor iemand die graag wil aankomen. Je weet vaak niet waar je moet beginnen, wat de do's en dont's zijn en je mist de support. Ik wil hiervoor een product ontwikkelen zodat de stap minder groot wordt om eraan te beginnen en je het niet allemaal zelf op hoeft te zoeken maar dat het op één plek beschikbaar is.

### Functionaliteiten tweede concept 

* Een intro waarin alle belangrijke dingen wat betreft aankomen wordt uitgelegd (vooral de berekening voor aankomen, aanrader om calorieën bij te houden, elke week te wegen etc.)
* Gezonde producten aanbevelen, op kunnen zoeken en lijstjes van maken
* Gezonde recepten / drankjes aanbevelen, op kunnen zoeken en lijstjes van maken
* Blogs / tips 
* Functie om producten, recepten / drankjes en blogs / tips op te slaan

### Naam tweede concept

* The Weight Gain Assistent
* Nutrify ✅
* Ready Set Gain
* Superfoodie
* Nourishing Approach

### Uitgebreide functionaliteiten tweede concept 

#### Startscherm (could have)
* Intro over app

#### Intro 1 (inleiding) (should have)
* Blogje met de verschillende gebruikers die baat bij deze app hebben en waarom je moeite hebt met aankomen

#### Intro 2 (tips) (should have)
* Blogje met tips

#### Home (must have)
* Twee producten
* Recept
* Drankje
* Zoekfunctie

#### Product pagina (must have)
* Foto
* Titel
* Ingrediënten 
* Waardes
* Bereidingswijze
* Opslaan 

#### Filteren / zoeken (must have)
* Filteren / zoeken op producten, recepten of drankjes 
* Standaard lijstjes met producten, recepten of drankjes gebaseerd op bepaalde waardes (calorie, eiwit, onverzadigd vet rijk)

#### Opgeslagen (must have)
* Recepten, drankjes en producten die je hebt opgeslagen komen hier te staan
* Verwijder functie

#### General (could have)
* Intro terug kijken
* Disclaimer
* Stijl
* Privacy & rights
* Meldingen

### Low-fi design tweede concept 

![low-fi design](https://github.com/lynnwolters/API-lynnwolters-2/assets/47858242/4829c401-9f14-4079-b2b0-7881d535ebd9)

### Hi-fi design tweede concept 

![hi-fi design](https://github.com/lynnwolters/API-lynnwolters/assets/47858242/5e6ecdf0-181d-40b0-a55f-a6995ba633c1)

# Week 2

## Project opzetten en API testen

In week 2 ben ik begonnen met het opzetten van het project en het testen van de API. Cyd heeft mij hierbij erg goed geholpen. Ik vond het namelijk best lastig. Ik heb precies dezelfde opdracht gemaakt bij het vak back-end development, hier snapte ik toen echt niks van. Gelukkig snapte ik er wat meer van na de helderde uitleg van Cyd. Na deze basis ben ik begonnen aan het bouwen van het design.

## Beginnen met het bouwen van het skelet

Ik werk graag gestructureerd en ik ben daarom als eerste begonnen met het toevoegen van de HTML, CSS en JS. Dit zodat ik de server-side functies later er makkelijk aan kon koppelen en ik werk graag in een chronologische volgorde: concept > design > front-end > back-end. Achteraf gezien had ik liever deze volgorde aangenomen: concept > design > back-end > front-end. Ik merkte al gauw dat ik veel tijd kwijt was aan het concept, design en het perfectioneren van de front-end, samen met de drukte van de andere vakken en het feit dat ik de back-end kant best moeilijk vond heeft dit ervoor gezorgd dat ik moest herkansen. Dit is een les die ik voor de volgende keer meeneem, niet alleen om het binnen de deadline te halen maar ook om er een gewoonte van te maken om eerst voor de moeilijke dingen te gaan.

Bij het bouwen van de HTML, CSS en JS heb ik gebruikt gemaakt van liquid layouts / components, css imports / nesting en specifieke classes voor elke view. Ook heb ik een aantal JS functies geschreven op een manier dat ik ze later met elkaar kon laten communiceren (vanilla object oriented programming). Deze manier heb ik bij mijn stage bij Lama Lama geleerd en vind ik erg fijn omdat de code overzichtelijk blijft en alles netjes is gegroepeerd. 

### Dit is een functie

<img width="875" alt="Scherm­afbeelding 2024-05-06 om 11 17 05" src="https://github.com/lynnwolters/API-lynnwolters/assets/47858242/13257c50-7040-44b6-8579-cc3cfe14b605">

### Hier worden alle functies geïnitialiseerd 

<img width="603" alt="Scherm­afbeelding 2024-05-06 om 11 18 08" src="https://github.com/lynnwolters/API-lynnwolters/assets/47858242/c72a69cf-f520-424c-9f20-735376581164">

### De app wordt bij elke load geladen

<img width="402" alt="Scherm­afbeelding 2024-05-06 om 11 20 47" src="https://github.com/lynnwolters/API-lynnwolters/assets/47858242/9bdb59fe-7b41-4ab5-9618-9ce932efcf02">

# Week 3 / Herkansingsweek

## Beginnen met de back-end

Vanaf week 3 ben ik begonnen met de back-end. Als eerste wou ik de homepage vullen met ingrediënten. Ik had een opzet gemaakt d.m.v. een GET request naar de API te maken en vervolgens met liquid in de HTML in te laden. Dit werkte enigszins en ik had ook customImages aan elk ingredient geplakt alleen er waren hier en daar wat problemen. Cyd heeft een soort van opzet gemaakt op basis van de code die ik al had waardoor ik weer verder kon. 

## Even helemaal terug naar start

Ik merkte al snel dat ik bij veel dingen problemen had, ik ben toen de hele server.js gaan uitpluizen zoals alle packages die worden geïmporteerd en hoe de templates worden gerenderd. Ik was dit namelijk allemaal vergeten en het was erg onduidelijk waar het allemaal goed voor was. Ik heb overal comments bij gezet en vanaf toen kon ik weer verder.

<img width="637" alt="Scherm­afbeelding 2024-05-06 om 11 30 37" src="https://github.com/lynnwolters/API-lynnwolters/assets/47858242/e01cd50a-454f-4f51-8f88-a99d4955de15">
<img width="1034" alt="Scherm­afbeelding 2024-05-06 om 11 30 45" src="https://github.com/lynnwolters/API-lynnwolters/assets/47858242/5e384150-6c9f-4020-b04b-7d6a89acd8a4">

## Verder met de functies

Na de opzet van Cyd en het uitpluizen van de server.js ben ik verder gegaan met uitwerken van de functies. Veel principes kwamen vaak terug zoals het parsen van de data door bijvoorbeeld van een spatie een underscore te maken of het fetchen van de data. De functies die nu in de applicatie zitten zijn de random gegenereerde ingrediënten op de homepage, het opzoeken van ingrediënten in de search bar met een autocomplete functie en de detailpagina's van de ingrediënten met daarin de bijhorende images, nutrients en eigen gemaakte labels zoals rich in protein of fiber. 

## Conclusie

Ik vind het jammer dat ik door tijdsnood en een slechte planning naar mijn idee 'the bare minimum' heb kunnen doen. Toen ik aan deze opdracht begon wou ik graag alle functies uitwerken en er een 'echte webapp' van maken. Zoals ik net al zei had ik achteraf beter kunnen beginnen met de back-end om dit te bereiken en had ik toch misschien voor een ander idee / API gekozen. De API had hier en daar wat errors en de documentatie was vaak niet helemaal helder, dat maakt het toch minder lekker werken, zeker omdat ik al moeite had met dit vak de vorige keer. Verder heb ik wel veel geleerd over het gebruik van een API, het maken van HTTP requests en hoe een ontwikkelingsserver als Vite werkt.