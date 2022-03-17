# # # Project Tech - Wiki
### Marijn Molenaar

_Dit is mijn wiki. In mijn wiki beschrijf ik het verloop van dit project in detail. Ik bespreek per week wat ik gedaan heb, hoe dat ging en wat ik nog kan verbeteren. Ook bespreek ik een aantal korte onderwerpen die onderdeel uitmaken van het project._

Weekverslag

## Week 1
In deze week ben ik mij gaan oriënteren op het project. Ik heb dit project gekozen omdat het mij goed lijkt om te weten hoe de volledige infastructuur van websites werken. Dus niet alleen hoe je een site maakt maar ook live zet, onderhoud en kan updaten.

Idee: Marktplaats voor auto's in tinder-jasje. Kopers swipen auto's om op een speelse manier hun perfecte occasion te vinden.

Doelgroep: mensen die online een occasion willen kopen. 

Concurrentie: De doelgroep voor (jonge occasions) ligt tussen de 18- en 25 jaar oud (https://www.autoblog.nl/nieuws/bizar-zo-oud-is-de-gemiddelde-autokoper-92312). Deze doelgroep is al bekend met dating apps zoals Tinder, dus kaarten swipen komt ze bekend voor. 
Als mensen een occasion willen kopen kijken ze vaak op plekken zoals autotrader of marktplaats. DIt zijn pagina's waar je honderden advertenties kan zien. Dit is wel efficient, maar het wordt snel saai en vermoeiend om langs al die advertenties te scrollen. Door een speels element zoals een swipe/likesysteem toe te voegen waar mensen een bod kunnen doen en een advertentie per keer zien wordt het zoeken naar auto's leuker gemaakt. 

Wireframes:

https://photos.app.goo.gl/pVns1TBVfYp2NrZr7

## week 2
Project tech les 2
Voor mijn project kan ik de volgende onderdelen gebruiken:
- LICENSE
- README.md
- .gitignore
- package/package-lock.json

Backend les 2:

Benodigde URL's voor mijn site:
myapp/index.html
myapp/tags.html
myapp/account.html
myapp/chat.html (wordt waarschijnlijk een dummypagina)

Frontend les 2:
In deze les kregen we de introductie over API's. Een api bied een deur voor andere software in jouw applicatie om verschillende functies uit te voeren. Hierdoor kan jouw applicatie communiceren met andere systemen. Met een Google Maps API kan je bijvoorbeeld een kaart op jouw website zetten. Ook kunnen API's gebruikt worden in de gebruikservaring van de sitebezoekers verbeteren. 

## Progressie app bouwen - 
Ik ben goed op weg met het bouwen van mijn feature. Voor de template engine heb ik PUG geinstalleerd. Ik heb PUG gekozen, omdat het het voor de developer makkelijk om tags te schrijven, blokken code te herhalen en om in het algemeen mooie en nette code te schrijven. PUG zorgt er ook voor dat je makkelijk en snel data uit API's en databases kan ophalen. Ook heb ik bootstrap als standaard styling gebruikt. Ik ga het natuurlijk niet als enige styling gebruiken, maar het geeft de site een standaard uitelijk dat er beter uitziet dan HTML zonder styling.


## week 3
Project tech les 3:

Tijdens deze les hebben we een aantal zaken besproken en geinstalleerd die het leven voor developers een stuk makkelijker maken:

Text Editor thema's - Het is handig om een ander thema dan het standaardthema te gebruiken. Zelf gebruik ik voor Visual Studio Code het donker thema. Dit vind ik fijner dan het lichte thema, omdat je langer naar een donker thema kan kijken dan naar een licht thema, omdat je dan minder fel licht ziet. Ook vind ik het simpelweg gewoon mooier. 

settings.json - Binnen dit bestand kan je heel spesifiek voorkeuren aanzetten. Je kan bijvoorbeeld symbolen remappen, code consistenter maken, autosave aanzetten, ect. Als je weet wat je doet, kan je je code editor echt helemaal eigen maken.

Extentions - Veel code editors hebben support voor extentions. Dit zijn kleine plugins die extra functies aan je text editor kunnen toevoegen. Je hebt extenties voor het automatisch voltooien van codeblokken, het weghalen van willekeurige spaties, het opzetten van ssh servers, ect. Als er een software functie bestaat, bestaat er ook een downloadbare extentie voor. 

Broswerify: Dit is een bundeler die modules kan requieren in de browser. Al je dependencies worden bij elkaar gebundeld en doorgegeven naar de browser, zodat die weet wat jouw applicatie nodig heeft. 

Frontend les 3:
In deze les hebben we API's besproken. Een API is een voorgeschreven programma of applicatie die extra functionaliteit toevoegt aan je webapp. Je hebt bijvoorbeeld API's voor Google maps, locatie, drag & drop, enzovoort. 

Ook heb ik mijn feature vastgesteld en hoe progressive enhancement bij komt kijken:
Feature: Like systeem
Progressive enhancement: Tinder-achtige swipe animatie. 

Backend les 3:
Voor backend heb ik nu de routes aangemaakt. Ook heb ik de css bestanden geinclude met mijn server, zodat de pagina's een styling krijgen. Ook heb ik Lint geinstalleerd. 

## Progressie app bouwen - 
HTML pagina's aangemaakt met bijbehorende routes, settings.json aangemaakt, body-pharser (middleware) en dotenv (zorgt ervoor dat je .env bestanden kan gebruiken) geinstalleerd. 

## week 4


Backend les 4:
Voor backend heb ik deze week een database aangemaakt. Ik maak gebruik van MongoDB en Compass om de data in de database te visualiseren. Ook heb ik een CRUD systeem gemaakt. Ik ga voor mijn feature niet alle functies van het CRUD systeem gebruiken, maar ik vind het wel goed om te weten hoe ik dit moet doen en hoe het werkt. 

Frontend les 4:
In les 4 hebben we de api's verder besproken. Er was niet veel nieuwe stof, we werken in de les verder aan onze applicatie.

Project tech les 4:
In deze les hebben we het gehad over licenses. Licenses zijn een soort contracten waarin staat wie je code mag gebruiken en onder welke voorwaarden. We hebben besproken en onderzocht welke licenses bij welk project horen, en waarom je licenses zou moeten gebruiken. 

## week 5

In deze week ben ik van plan alles af te ronden. Ik heb een to-do lijst die ik nog wil afwerken:

- Progressive enhancement
- Read en Update via de browser laten werken
________________________________________________________________________________________________________________________________________



# Concept

Mijn concept: Marktplaats voor auto's in tinder-jasje. Het lijkt mij erg interessant om occasions kopen in een nieuw jasje te steken. Tegenwoordig heb je veel sites waarop je auto's kan kopen, maar deze zien er allemaal hetzelfde uit. Het zijn eindeloze lijsten met auto's waaruit je kan kiezen. Door de gebruiker steeds een listing per keer te tonen, kan je sneller door een lijst heen lopen, en kan je meteen een speels element toevoegen door dingen te liken/disliken. Hierdoor wordt het voor gebruikers leuker om auto's te zoeken, terwijl het minder vermoeiend is dan door een lange lisjt heen te scrollen.


## Job stories:
1. Wanneer ik een auto wil kopen wil ik online kunnen zoeken zodat ik een groter aanbod kan zien.
2. Wanneer ik een occasion wil kopen wil ik de eigenaar spreken zodat ik meer te weten kan komen over de auto
3. Wanneer ik een auto ga kopen wil ik een bod doen zodat ik het iniciatief kan nemen
4. Wanneer ik online een auto zoek wil ik een profiel aanmaken zodat autoeigenaren weten wie ik ben

## Requirements:
User id - om listings te kunnen liken, moet er minimaal 1 gebruiker geregistreerd staan.

swipe/like systeem - Om listings te kunnen liken moet er een manier zijn om dit binnen de browser te doen. Dit kan door middel van een button of nog beter - door een foto naar links of rechts te kunnen swipen. Dit is een onderdeel van progressive enhancement. 

## Interface:
Wireframes van de interface
https://photos.app.goo.gl/pVns1TBVfYp2NrZr7

Ik wil voor mijn app een tinder-achtig uitelijk maken, waarbij de gebruiker door een aantal listings kan swipen. Dit is een bekend uitelijk voor de meeste gebruikers, en is snel te leren voor mensen die er minder bekend mee zijn. 

## Design and styling:
Door mensen door een aantal listings te laten swipen, kunnen zij op een overzichtelijke manier veel listings zien. Ze kunnen snel listings liken of disliken. Zo raken ze niet overwelmed met informatie, en kunnen ze op hun eigen tempo de advertenties bekijken. Ook is het wat leuker om te doen, doordat het swipen een soort speels element meegeeft. 

# Configuration


## Text Editor:
Als Text editor gebruik ik Visual Studio Code. Dit is een text editor van Microsoft. Het voordeel van de teksteditor is dat ie is uitgerust met een ingebouwde terminal, console, foutendetectie en plugins. Daarnaast zijn er veel verschillende opties voor thema's, kleurenpaletten en zoekopties. 
Persoonlijk vind ik het fijner om met VSC te werken ipv Sublime Text. Toen ik begon met coderen maakte ik wel gebruik van sublime, door de simpele interface en omdat iedereen het gebruikte op het mbo. Maar naarmate de jaren verstreekte ben ik meer en meer VSC gaan gebruiken door de toegevoegde functionaliteiten, en doordat ik simpelweg toe was aan een een nieuwe werkomgeving.

## Command line:

Voor de command line interface gebruik ik windows Powershell (voor database operaties) en voor git gebruik ik Git Bash. De terminal werkt prima voor database werk, en ik weet er geen beter alternatief voor (op Windows 11). 

Ik ondervond zelf problemen als ik Git binnen powershell gebruikte, dus heb ik hiervoor een aparte terminal voor gedownload. Git Bash is een BASH emulatir die zich net als Git gedraagt. Git bash is erg lichtgewicht, en ziet er strak uit door het gebruik van verschillende kleuren in de interface. Het voordeel van Git Bash tegenover andere teminals vind ik overzichtelijkheid. Er worden kleuren gebruikt op een manier die mij erg aanspreken. Als je bijvoorbeeld een map open hebt staan wordt die als geel gemarkeerd, en je branch wordt als blauw gemarkeerd. ZO zie je in een oogopslag wat wat is. 

![image](https://user-images.githubusercontent.com/32360693/158410980-72518e4f-7ada-451e-875e-385a2b26219f.png)


## Coding standards:

Door structuur aan te brengen in mijn code, weten anderen ook wat ik aan het doen ben. Ik maak gebruik van comments waar het nodig is, probeer samenhangende code bij elkaar te zetten en maak gebruik van logische bestandsnamen. Op die manier zit er een standaard kwaliteit aan mijn werk wat voor overzicht en duidelijkheid zorgt. Ik probeer mij aan de standaarden te houden door de volgende dingen te checken tijdens coderen:

- Code nooit langer schrijven dan de pagina zelf (links uitgezonderd)
- Altijd een regel tussen variables en functies
- Classes van HTML elementen altijd als eerste schrijven direct na de tag
- Comments waar nodig
- Automatische uitlijning uitvoeren wanneer je klaar bent met schrijven

## Linters:

Door gebruik te maken van eslint kan ik fouten opsporen en oplossen. Het voordeel van een linter is dat je code een standaard look and feel krijgt, dat je code beter leesbaar is en dat je het sneller ziet wanneer iets niet staat zoals het hoort. 

Ik maak gebruik van ESlint. Dit is een tool die Javascript code kan analyseren en fouten detecteren. De fouten worden germarkeerd met een rood lijntje onder de code. Het voordeel van ESlint is dat je de regels volledig kan aanpassen. Ook kunnen er regels geimporteerd en toegevoegd worden, aan de hand van jouw coderingsstijl en voorkeuren. 

## Deployment:

Ik ga mijn applicatie laten draaien op Heroku. Heroku is een hosting platform waarbij je een stukje van een server krijgt waarmee je alles kan doen wat je wilt. Er zijn meerdere hosting platforms, maar mijn voorkeur gaat uit naar Heroku omdat het erg snel en gebruiksvriendelijk is om je site live te zetten. 

# Server side:

## Templating engine
Als templating engine gebruik ik Pug. Met pug kan je makkelijk HTML tags genereren, blokken code herhalen en overzicht in je code krijgen. Je schrijft code in de Pug syntax, waarna deze syntax wordt overgezet in HTML tags. Met pug hoef je niet volledige blokken html te schrijven, je hoeft alleen de 1e tags zonder haakjes te schrijven. `<H3> Hier wat tekst </h3> ` kan je bijvoorbeeld schrijven met `h3 Hier wat tekst`. Dit zorgt voor overzicht tijdens het schrijven van code.

## Database:

Voor de database maak ik gebruik van Mongodb Compass. Dit is een lokale database die je aan je applicatie kunt hangen. Met een database kan je synamische content genereren die je niet hard in je code hoeft te zetten. Het voordeel hiervan is dat je makkelijk en snel veel data kunt ophalen, opslaan en aanpassen. Je kan deze data opvragen door query's te schrijven die data uit de database lezen en op het scherm zetten. 

# Client side:

## Javascript concepts:

Aan de client side gebeuren alle database operations. Data wordt opgevraagd, aangepast en toegevoegd d.m.v. database query's. Ook wordt hier de database verbinding gemaakt. 

# Meta:

## Progress:

Het project verliep voor mijn gevoel erg goed. Ik heb in week 1 t/m 4 veel kunnen doen. Dit kwam vooral doordat ik in het verleden al met git heb gewerkt, dus het was geen onbekend terrein. 

Maar tegen het einde van Assesment 1 ben ik aan het vastlopen. Voor mijn gevoel heb ik op het moment van schrijven (14-2-2022) wel een heleboel gedaan, maar ik ben nog niet helemaal waar ik wil zijn. Ik heb bijvoorbeeld wel de HTML/JS elementen, een database, een CRUD systeem, maar het werkt nog niet in de browser. Database operaties kunnen alleen worden uitgevoerd met statische data die in de code staat, en nog niet met het POST request door de browser. Het is enorm frustrerend, want ik weet dat ik wel veel heb, maar ik zou het a1 assesment op dit moment niet halen. Waar ik mij nog op moet focussen is het tonen van data in de browser, en het updaten van de listings binnen de browser. Hopelijk kan extra hulp krijgen van een student-assistent, docent of andere bron. Ik ga hier actief naar op zoek op teams en online. 