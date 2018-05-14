
## Bakrund

Den första februari 2017 fick 50 av Sveriges största kommuner och 5 landsting en förfrågan om att öppna data via ett JSON API ("öppen data" för mobil-appar) till kommande motioner, beslutsunderlag samt röstresultatet för kommun/landstings-fullmäktige. Begäran stöds av PSI-lagen tillsammans med offentlighetsprincipen och faktumet att medborgarna förväntar sig detta av kommuner och landsting.

Dom flesta kommuner är positiva och har gått med på att ta med detta i kravspecifkationen till kommande upphandlingar. Bara under 2017 kommer kommuner med minst 800,000 invånare därför ha med detta som krav. Två kommuner med tillsammans 200,000 invånare har kommit längre och kommer vara klara med sitt JSON API i vår/sommar 2017.

### Problem

Den uppenbara risken nu är att data öppnas upp i olika format och att arbete görs parallellt i kommuner med samma bakomliggande diarie-system. Jag tog därför kontakt med leverantörerna till diariesystemen för att förvarna om kommande krav och försöka enas om en enhetlig data formatering i JSON.


### Tidigare försök

Ett Vinnova-stött projektet kallat ”Protokollet” har försökt att hämta denna data från kommuner, genom att "skrapa data" från kommunernas webbsidor. Efter kontakt med Leonard Wallentin, en av journalisterna bakom projektet, las projektet ner då blev för kostsamt med skrapning (då webbsidor ändras och resulterar i att koden hela tiden måste justeras). Han är väldigt positiv till mitt lösningsförslag då det med en enhetlig data formatering i JSON löser dessa problem och deras behov av datahämtningen kan tillgodoses.


### Förslag till lösning


1. Att ta fram en tydlig implementerings-guide för leverantörer av diarie-system (kravspec.) i samarbete med t.e.x. Stockholm’s Läns Landsting (intresserade), Stockholm Stad, Göteborg Stad (mycket intresserade), Linköping (mycket intresserade), Lund (akut intresserade, API klart i vår), Kungsbacka (akut intresserade, API klart i vår/sommar).
  
2. Ta fram ”best practice” för kommuners hantering av överbelastnings-attacker (dDOS), dålig prestanda (p.g.a. flaskhalsar i bakomliggande system), optimering, övervakning av API m.m. (Jag har jobbat med dessa frågor åt b.l.a. riksdag/regering (via APICA) och dagens system är så komplexa att dålig API-prestanda känns som en risk, vilket skulle påverka apparna mycket negativt). Ev. last/stress av större API:er t.e.x. riksdagen, Stockholm Läns Landsting, m.m.
  
### Status

Jag har börjat ta kontakt med leverantörer som t.e.x. Visma för att förvarna om kommande krav från kommuner, t.e.x. produktansvarig Adam Holmkvist som lät positiv, men behövde prata med sina chefer först. Jag har svårt att estimera tidsåtgången, men jag kan ordna med rätt kompetens till projektet och är mycket angelägen om det påbörjas så snart som möjligt med tanke på problemet (och att projektet jag jobbar med är avhängigt av det blir löst).

Aktion: ska skickas ut till lista nedan


### County APIs
Sweden

**1 February 2017**
The 5 largest counties (of the 20) receives a request to open-data in accordance with the act 2010:566 on the re-use of the following public administration documents:


1. Coming motions
  
2. Decision support documents
  
3. Results of votes

As the data is required in the JSON format (the de facto standard for mobile apps) and a common output is needed, please find the the suggested format below.

JSON Files
The file type for JSON files is ".json"
The MIME type for JSON text is "application/json"


    {
      "CountyMotions": {
        "motion": [
          {
            "id": "1",
            "title": "Utformningen av Skurubron",
            "author": "Christina Ståldal, Mikael Carlsson och Johan Kjellman (NL)",
            "proposalText": "Miljö- och stadsbyggnadsnämnden föreslår att kommunfullmäktige avslår att utreda förutsättningarna för att bygga förskolan eftersom det.....",
            "dateOfVoting": "2013/04/15",
            "supportDocuments": "url, url"
    
          },
          {
            "id": "2",
            "title": "",
            "author": ""
          },
          {
            "id": "3",
            "title": "",
            "author": ""
          }
        ]
      }
    }

Best practice building a JSON API


1. Support gzip compression
  
2. Provide a useful error message

Read more here

SKL
The head of open-data Anders Nordh (08-452 74 35, anders.nordh@skl.se) at SKL (the Swedish Association of municipalities and counties) was contacted to help.
Logos in SVG.

There are 20 counties in Sweden. Each county "landsting" has a "landstingsfullmäktige" (a board of politicians voting on proposals).

Stockholms läns landsting (Stockholm County)

Contact person: Dennis Larsson, Head of Digital, Elisabeth Levander, Kanslichef
Landstingsfullmäktige som app
Note: The app Politik SLL is for councilors but is open to all. Includes agendas and documents for the county council meetings. ECM: Formpipe Platina

Västra Götalands län
1 February 2017: Request for API sent to post@vgregion.se

Region Uppsala
1 February 2017: Request for API sent to region.uppsala@regionuppsala.se

Södermanlands län
1 February 2017: Request for API sent to landstinget.sormland@dll.se

Region Östergötland
1 February 2017: Request for API sent to region@regionostergotland.se


Municipality API


1 February 2017

The 50 largest municipalities (of the 290) receives a request to open-data in accordance with the act 2010:566 on the re-use of the following public administration documents:


1. Coming motions
  
2. Decision support documents
  
3. Results of votes

As the data is required in the JSON format (the de facto standard for mobile apps) and a common output is needed, please find the the suggested format below.

JSON Files
The file type for JSON files is ".json"
The MIME type for JSON text is "application/json"


    {
      "CityCouncilMotions": {
        "motion": [
          {
            "id": "1",
            "title": "Utformningen av Skurubron",
            "author": "Christina Ståldal, Mikael Carlsson och Johan Kjellman (NL)",
            "proposalText": "Miljö- och stadsbyggnadsnämnden föreslår att kommunfullmäktige avslår att utreda förutsättningarna för att bygga förskolan eftersom det.....",
            "dateOfVoting": "2013/04/15",
            "supportDocuments": "url, url"
    
          },
          {
            "id": "2",
            "title": "",
            "author": ""
          },
          {
            "id": "3",
            "title": "",
            "author": ""
          }
        ]
      }
    }

Best practice building a JSON API

1. Support gzip compression
2. Provide a useful error message

Read more here

SKL
The head of open-data Anders Nordh (08-452 74 35, anders.nordh@skl.se) at SKL (the Swedish Association of municipalities and counties) was contacted to help.
Logos in SVG.

50 Largest Municipalities
![](https://raw.githubusercontent.com/igovdirect/Requirements-Specification/master/stockholm-stad.png)


Stockholm (932 917 inhabitants)
In progress: Looking for a solution (ECM: Ciceron)
Contact persons: Christer Forsberg Philip, Head of the Open Data
Göteborgs (554 540 inhabitants)
Complied: Procurement process 2017 includes JSON API in requirement specification.
Contact persons: Kim Lantto, Development Leader for the City of Gothenburg
Malmö (326 645 inhabitants)
Request for API sent to malmostad@malmo.se
Uppsala (213 333 inhabitants)
Request for API sent to uppsala.kommun@uppsala.se
Linköpings (155 219 inhabitants)
Uses W3D3 från Formpipe. Started a project to standardize data output, but abandon it due to not enough time. Very interested in acting as a pilot for a upgrade.
Contact persons
Susanne Aman, Permanent Secretary
Lars-Åke Ekström, Administrative Business Developer
Västerås (146 705 inhabitants)
Request for API sent through webpage
Örebro (145 920 inhabitants)
Request for API sent to servicecenter@orebro.se
Helsingborg (139 659 inhabitants)
Request for API sent to kontaktcenter@helsingborg.se
Norrköping (138 625 inhabitants)
Request for API sent to norrkoping.kommun@norrkoping.se
Jönköping (134 785 inhabitants)
Complied: Procurement process 2017 includes JSON API in requirement specification.
Umeå (122 336 inhabitants)
Request for API sent to umea.kommun@umea.se
Lund (118 150 inhabitants)
Complied: Working on JSON API targeting release spring 2017. (ECM: Formpipe w3d3)
Borås (109 591 inhabitants)
Request for API sent to boras.stad@boras.se
Will change to Ciceron 2017
Huddinge (106 940 inhabitants)
Uses W3D3 från Formpipe.
Eskilstuna (103 169 inhabitants)
Request for API sent to info@eskilstuna.se
Gävle (99 576 inhabitants)
Request for API sent to gavle.kommun@gavle.se
Nacka (98 949 inhabitants)
Contact person: Mihaela Eklund (IT-Project Leader)
Uses Platina from Formpipe. Looking for a solution.
Sundsvall (98 214 inhabitants)
Request for API sent to sundsvalls.kommun@sundsvall.se
Halmstad (98 095 inhabitants)
In progress: Looking for a solution (implementing Visma Ciceron)
Website built on SiteVision implemented by Pulsen.
Contact persons:
Södertälje (94 308 inhabitants)
Request for API sent to kontaktcenter@sodertalje.se
Botkyrka (90 274 inhabitants)
Request for API sent to kontaktcenter@botkyrka.se
Karlstad (89 945 inhabitants)
Request for API sent to karlstadskommun@karlstad.se
Växsjö (89 120 inhabitants)
Request for API sent to info@vaxjo.se
Uses Ciceron

Haninge (85 245 inhabitants)
Contact person: Jenny Lagebjörk, Administrative Director, 08-606 48 90

Status: Uses Formpipe W3DC and Meetings, but is considering Meetings Plus App. Was asked to include in the requirement specifications that the API the iPad app uses is also made public, hence open-data (JSON API).

Kristianstad (82 905 inhabitants)
Request for API sent to kommun@kristianstad.se

Kungsbacka (80 159 inhabitants)
Complied: JSON API will be released summer 2017 (using Lex talk)

Solna (77 807 inhabitants)
Request for API sent through website
Luleå (76 722 inhabitants)
Request for API sent to lulea.kommun@lulea.se
Järfälla (74 004 inhabitants)
Request for API sent through website
Skellefteå (72 185 inhabitants)
Request for API sent through website
Sollentuna (70 899 inhabitants)
Request for API sent to kontaktcenter@sollentuna.se
Täby (69 121 inhabitants)
Request for API sent to tabykommun@taby.se
Kalmar (66 180 inhabitants)
Request for API sent to kommun@kalmar.se
Karlskrona (66 102 inhabitants)
Request for API sent to karlskrona.kommun@karlskrona.se
Mölndal (64 056 inhabitants)
Complied: Procurement process 2017 includes JSON API in requirement specification.
Contact persons: Josefin Ludvigsson
Varberg (61 571 inhabitants)
Contact person: Markus Andersson
Uses Public 360°
Östersund (61 556 inhabitants)
Request for API sent to kundcenter@ostersund.se
Norrtälje (59 268 inhabitants)
Request for API sent to kontaktcenter@norrtalje.se
Gotland (57 800 inhabitants)
Request for API sent to regiongotland@gotland.se
Trollhättan (57 616 inhabitants)
Request for API sent to trollhattans.stad@trollhattan.se
Falu (57 532 inhabitants)
Request for API sent to kontaktcenter@falun.se
Örnsköldsvik (55 903 inhabitants)
Request for API sent to kommunen@ornskoldsvik.se
Uddevalla (54 964 inhabitants)
Request for API sent to kommunen@uddevalla.se
Nyköping (54 837 inhabitants)
Request for API sent to kommun@nykoping.se
Skövde (53 958 inhabitants)
Request for API sent to skovdekommun@skovde.se
Borlänge (51 421 inhabitants)
Request for API sent to kommun@borlange.se
Hässleholm (51 243 inhabitants)
Request for API sent through webpage
Sundbyberg (47 316 inhabitants)
Looking for a solution (ECM: Public 360°).
Tyresö (46 992 inhabitants)
Uses W3D3 from Formpipe. Looking for a solution.
Contact person: Anna Sundling
