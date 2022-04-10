# Weekverslag

## Week 1
In deze week ben ik mij gaan oriënteren op het project. Ik heb dit project gekozen omdat het mij goed lijkt om te weten hoe de volledige infastructuur van websites werken. Dus niet alleen hoe je een site maakt maar ook live zet, onderhoud en kan updaten.

Idee: Marktplaats voor auto's in tinder-jasje. Kopers swipen auto's om op een speelse manier hun perfecte occasion te vinden.

Doelgroep: mensen die online een occasion willen kopen.

Concurrentie: De doelgroep voor (jonge occasions) ligt tussen de 18- en 25 jaar oud (https://www.autoblog.nl/nieuws/bizar-zo-oud-is-de-gemiddelde-autokoper-92312). Deze doelgroep is al bekend met dating apps zoals Tinder, dus kaarten swipen komt ze bekend voor. Als mensen een occasion willen kopen kijken ze vaak op plekken zoals autotrader of marktplaats. DIt zijn pagina's waar je honderden advertenties kan zien. Dit is wel efficient, maar het wordt snel saai en vermoeiend om langs al die advertenties te scrollen. Door een speels element zoals een swipe/likesysteem toe te voegen waar mensen een bod kunnen doen en een advertentie per keer zien wordt het zoeken naar auto's leuker gemaakt.

Wireframes:

https://photos.app.goo.gl/pVns1TBVfYp2NrZr7

## week 2
Project tech les 2 Voor mijn project kan ik de volgende onderdelen gebruiken:

LICENSE
README.md
.gitignore
package/package-lock.json
Backend les 2:

Benodigde URL's voor mijn site: myapp/index.html myapp/tags.html myapp/account.html myapp/chat.html (wordt waarschijnlijk een dummypagina)

Frontend les 2: In deze les kregen we de introductie over API's. Een api bied een deur voor andere software in jouw applicatie om verschillende functies uit te voeren. Hierdoor kan jouw applicatie communiceren met andere systemen. Met een Google Maps API kan je bijvoorbeeld een kaart op jouw website zetten. Ook kunnen API's gebruikt worden in de gebruikservaring van de sitebezoekers verbeteren.

Progressie app bouwen -
Ik ben goed op weg met het bouwen van mijn feature. Voor de template engine heb ik PUG geinstalleerd. Ik heb PUG gekozen, omdat het het voor de developer makkelijk om tags te schrijven, blokken code te herhalen en om in het algemeen mooie en nette code te schrijven. PUG zorgt er ook voor dat je makkelijk en snel data uit API's en databases kan ophalen. Ook heb ik bootstrap als standaard styling gebruikt. Ik ga het natuurlijk niet als enige styling gebruiken, maar het geeft de site een standaard uitelijk dat er beter uitziet dan HTML zonder styling.

## week 3
Project tech les 3:

Tijdens deze les hebben we een aantal zaken besproken en geinstalleerd die het leven voor developers een stuk makkelijker maken:

Text Editor thema's - Het is handig om een ander thema dan het standaardthema te gebruiken. Zelf gebruik ik voor Visual Studio Code het donker thema. Dit vind ik fijner dan het lichte thema, omdat je langer naar een donker thema kan kijken dan naar een licht thema, omdat je dan minder fel licht ziet. Ook vind ik het simpelweg gewoon mooier.

settings.json - Binnen dit bestand kan je heel spesifiek voorkeuren aanzetten. Je kan bijvoorbeeld symbolen remappen, code consistenter maken, autosave aanzetten, ect. Als je weet wat je doet, kan je je code editor echt helemaal eigen maken.

Extentions - Veel code editors hebben support voor extentions. Dit zijn kleine plugins die extra functies aan je text editor kunnen toevoegen. Je hebt extenties voor het automatisch voltooien van codeblokken, het weghalen van willekeurige spaties, het opzetten van ssh servers, ect. Als er een software functie bestaat, bestaat er ook een downloadbare extentie voor.

Broswerify: Dit is een bundeler die modules kan requieren in de browser. Al je dependencies worden bij elkaar gebundeld en doorgegeven naar de browser, zodat die weet wat jouw applicatie nodig heeft.

Frontend les 3: In deze les hebben we API's besproken. Een API is een voorgeschreven programma of applicatie die extra functionaliteit toevoegt aan je webapp. Je hebt bijvoorbeeld API's voor Google maps, locatie, drag & drop, enzovoort.

Ook heb ik mijn feature vastgesteld en hoe progressive enhancement bij komt kijken: Feature: Like systeem Progressive enhancement: Tinder-achtige swipe animatie.

Backend les 3: Voor backend heb ik nu de routes aangemaakt. Ook heb ik de css bestanden geinclude met mijn server, zodat de pagina's een styling krijgen. Ook heb ik Lint geinstalleerd.

Progressie app bouwen -
HTML pagina's aangemaakt met bijbehorende routes, settings.json aangemaakt, body-pharser (middleware) en dotenv (zorgt ervoor dat je .env bestanden kan gebruiken) geinstalleerd.

## week 4
Backend les 4: Voor backend heb ik deze week een database aangemaakt. Ik maak gebruik van MongoDB en Compass om de data in de database te visualiseren. Ook heb ik een CRUD systeem gemaakt. Ik ga voor mijn feature niet alle functies van het CRUD systeem gebruiken, maar ik vind het wel goed om te weten hoe ik dit moet doen en hoe het werkt.

Frontend les 4: In les 4 hebben we de api's verder besproken. Er was niet veel nieuwe stof, we werken in de les verder aan onze applicatie.

Project tech les 4: In deze les hebben we het gehad over licenses. Licenses zijn een soort contracten waarin staat wie je code mag gebruiken en onder welke voorwaarden. We hebben besproken en onderzocht welke licenses bij welk project horen, en waarom je licenses zou moeten gebruiken.

## week 5
In deze week ben ik van plan alles af te ronden. Ik heb een to-do lijst die ik nog wil afwerken:

## herkansing
Tijdens de herkansing was mijn doel om alle losstaande systemen aan elkaar te verbinden. Dingen zoals post request en update werkten op zichzelf wel, maar nog niet in combinatie met elkaar. Het post request haalde wel data op maar gaf het nog niet door aan de server. De update functie werkte wel, maar alleen met data die hard in de code stond. Door het id op te halen van de database tabellen, en deze dan vervolgens te combineren met de data uit het post request heb ik dit kunnen oplossen.

Ik heb veel verschillende dingen geprobeerd voor mijn applicatie. Hiervoor heb ik een apart bestand aangemaakt, zodat ik kan aantonen wat ik geprobeerd heb en wat wel en niet heeft gewerkt.

Er zijn een aantal dingen die ik door tijdnood en door het teamgedeelte helaas niet heb kunnen oplossen. Ik heb hier wel naar gekeken, maar ik ben niet aan de volgende dingen toegekomen:

* Afbeeldingen opslaan in mongodb. Ik heb wel ontdekt dat dit kan met behulp van GridFS. Hiermee kan je delen van bestanden (chuncks) opslaan met een groote van 255kb. Met deze functie zou je afbeeldingen en gifs moeten kunnen opslaan.

* Individuele tabellen updaten. Ik heb dit wel eerst bereikt met de updateOne fucntie, maar dit werkte niet meer goed nadat ik de tabellen heb geloopt voor elke database tabel. Ik heb dit nog niet kunnen oplossen.

* API's. Een api kan je zien als een backdoor die andere software toegang geeft tot jouw code. Je kan api's gebruiken om extra functionaliteit aan je website toe te voegen. Ik ben hier nog niet aan toegekomen.  

Progressive enhancement
Read en Update via de browser laten werken