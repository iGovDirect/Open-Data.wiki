
# Förfrågan till kommuner och landsting

I början av 2017 skickade den ideella svenska stiftelsen iGov.Direct® ut en förfrågan till Sveriges största kommuner och landsting. Stiftelsen bad om tillgång till viss offentlig data elektroniskt via s.k. "öppen data" (via JSON-API). Det som efterfrågades var kommande motioner, beslutsunderlag samt röstresultat för kommun/landstings-fullmäktige till att användas i stiftelsens uppdrag med att ta fram ett system för [digital demokrati](https://igov.direct/se). Som stöd till begäran nämndes PSI-lagen och offentlighetsprincipen. 

_Att enbart erbjuda vanliga webbsidor med informationen är otillräckligt. Det blev tydligt när det Vinnova stödda projektet "[Protokollen](http://www.protokollen.net)" som "skrapat" kommunernas webbsidor lades ned. Efter kontakt med Leonard Wallentin, en av journalisterna bakom projektet, blir det för kostsamt med skrapning då webbsidor ändras och resulterar i att koden hela tiden måste justeras._


## Behov av standard

Efter det att flera kommuner lovat att ta med öppen-data (JSON-API) i krav-specifikation för kommande upphandlingar bör en enhetlig data formatering tas fram. Stiftelsen har därför varit i kontakt med Anders Nordh (08-452 74 35, anders.nordh@skl.se) som är ansvarig för "[öppna-data](https://skl.se/naringslivarbetedigitalisering/digitalisering/digitaldelaktighetoppenhet/oppnadata.oppnadata.html)" hos SKL (Sveriges Kommuner och Landsting) och leverantörer av diariesystemen (t.e.x. Visma's produktansvarig Adam Holmkvist) för att inleda en dialog.

### Förslag till lösning

1. Att ta fram en tydlig implementerings-guide för leverantörer av diarie-system (kravspec.) i samarbete med intresserade som t.e.x. Stockholm’s Läns Landsting, Stockholm Stad, Göteborg Stad, Linköping, Lund, och Kungsbacka. Se ett enkelt ex. [här](https://github.com/iGovDirect/Standardized-Open-Data/wiki).
  
2. Ta fram ”best practice” för övervakning av API:er, skydd mot överbelastnings-attacker (dDOS), åtgärder mot dålig prestanda (p.g.a. flaskhalsar i bakomliggande system), last/stress-test av API m.m.


## Svar från kontaktade landsting (5/20)

### Stockholms läns landsting (SLL)

Ansvarig: Dennis Larsson, Head of Digital, Elisabeth Levander, Kanslichef

Ledamöterna i landstingsfullmäktige använder en [iOS-app](https://itunes.apple.com/se/app/politik-sll/id829013865?mt=8) dom innehåller agenda och dokument, men den är öppen för alla. ECM: Formpipe Platina

### Västra Götalands län
1 February 2017: Request for API sent to post@vgregion.se

### Region Uppsala
1 February 2017: Request for API sent to region.uppsala@regionuppsala.se

### Södermanlands län
1 February 2017: Request for API sent to landstinget.sormland@dll.se

### Region Östergötland
1 February 2017: Request for API sent to region@regionostergotland.se



## Svar från kontaktade kommuner (49/290)

1. **Stockholm:** (932 917 inv.), Ansvarig: Christer Forsberg Philip, Leverantör: [Visma Ciceron](https://www.visma.se/it-konsulttjanster/ciceron/), Status: Försöker hitta en lösning.

2. **Göteborg** (554 540 inv.), Ansvarig: Kim Lantto, Leverantör: IBM Lotus Notes/Domino. Status: Har lovat ta med JSON API i kravspecifikation i kommande inköpsprocess. 

3. **Malmö** (326 645 inv.), Ansvarig: Request for API sent to malmostad@malmo.se

4. **Uppsala** (213 333 inv.), Ansvarig: Olle Bergdahl, Leverantör:, Status: 

5. **Linköping** (155 219 inv.) - Uses [W3D3](http://www.formpipe.com/sv/Produkter/W3D3/) från Formpipe. Started a project to standardize data output, but abandon it due to not enough time. Very interested in acting as a pilot for a upgrade. Contact persons: Susanne Aman, Permanent Secretary. Lars-Åke Ekström, Administrative Business Developer

6. **Västerås** (146 705 inv.), Ansvarig: Bo Dahllöf, Leverantör:, Status: Kommunen har en [sida](http://www.vasteras.se/mall-sidor/psi-data.html) för öppen data, men där saknas de efterfrågade handlingarna. Hänvisar till stadens chefsjurist Oscar Arnell oscar.arnell@vasteras.se alternativt via 021-391713.

7. **Örebro** (145 920 inv.), Ansvarig: Inga-Greta Carneland Hörnström, Kanslichef, Leverantör:, Status: Kommunen har en [sida](http://www.orebro.se/fordjupning/fordjupning/fakta-statistik-priser--utmarkelser/information-tillganglig-for-ateranvandning.html) för öppen data, men där saknas de efterfrågade handlingarna.

8. **Helsingborg** (139 659 inv.) - Request for API sent to kontaktcenter@helsingborg.se

9. **Norrköping** (138 625 inv.)
Request for API sent to norrkoping.kommun@norrkoping.se

10. **Jönköping** (134 785 inv.) - Complied: Procurement process 2017 includes JSON API in requirement specification.

11. **Umeå** (122 336 inv.) - Request for API sent to umea.kommun@umea.se

12. **Lund** (118 150 inv.) - Complied: Working on JSON API targeting release spring 2017. (ECM: Formpipe w3d3)

13. **Borås** (109 591 inv.) - Request for API sent to boras.stad@boras.se. Will change to [Visma Ciceron](https://www.visma.se/it-konsulttjanster/ciceron/) 2017

14. **Huddinge** (106 940 inv.). Uses W3D3 från Formpipe.

15. **Eskilstuna** (103 169 inv.) - Request for API sent to info@eskilstuna.se

16. **Gävle** (99 576 inv.) - Request for API sent to gavle.kommun@gavle.se

17. **Nacka** (98 949 inv.) - Contact person: Mihaela Eklund (IT-Project Leader). Uses [Platina](http://www.formpipe.com/sv/Produkter/Platina/) from Formpipe. Looking for a solution.

18. **Sundsvall** (98 214 inv.) - Request for API sent to sundsvalls.kommun@sundsvall.se

19. **Halmstad** (98 095 inv.) - In progress: Looking for a solution (implementing [Visma Ciceron](https://www.visma.se/it-konsulttjanster/ciceron/)). Website built on [SiteVision](http://www.sitevision.se) implemented by [Pulsen](http://www.pulsen.se). Contact persons:

20. **Södertälje** (94 308 inv.) - Request for API sent to kontaktcenter@sodertalje.se

21. **Botkyrka** (90 274 inv.) - Request for API sent to kontaktcenter@botkyrka.se

22. **Karlstad** (89 945 inv.) - Request for API sent to karlstadskommun@karlstad.se

23. **Växsjö** (89 120 inv.) - Request for API sent to info@vaxjo.se. Uses [Visma Ciceron](https://www.visma.se/it-konsulttjanster/ciceron/)

24. **Haninge** (85 245 inv.) - Contact person: Jenny Lagebjörk, Administrative Director, 08-606 48 90 Status: Uses Formpipe W3DC and Meetings, but is considering Meetings Plus App. Was asked to include in the requirement specifications that the API the iPad app uses is also made public, hence open-data (JSON API).

25. **Kristianstad** (82 905 inv.) - Request for API sent to kommun@kristianstad.se

26. **Kungsbacka** (80 159 inv.) - Complied: JSON API will be released summer 2017 (using [Lex](https://www.solarplexusit.se/vara-produkter/lex-–-dokument-och-arendehantering-for-offentlig-forvaltning/) talk)

27. **Solna** (77 807 inv.) - Request for API sent through website

28. **Luleå** (76 722 inv.) - Request for API sent to lulea.kommun@lulea.se

29. **Järfälla** (74 004 inv.) - Request for API sent through website

30. **Skellefteå** (72 185 inv.) - Request for API sent through website

31. **Sollentuna** (70 899 inv.) - Request for API sent to kontaktcenter@sollentuna.se

32. **Täby** (69 121 inv.) - Request for API sent to tabykommun@taby.se

33. **Kalmar** (66 180 inv.) - Request for API sent to kommun@kalmar.se

34. **Karlskrona** (66 102 inv.) - Request for API sent to karlskrona.kommun@karlskrona.se

09. **Mölndal** (64 056 inv.) - Complied: Procurement process 2017 includes JSON API in requirement specification. Contact persons: Josefin Ludvigsson

10. **Varberg** (61 571 inv.) - Contact person: Markus Andersson, Uses [Public 360°](https://www.software-innovation.com/products/public-360/what-is-public-360)

11. **Östersund** (61 556 inv.) - Request for API sent to kundcenter@ostersund.se

12. **Norrtälje** (59 268 inv.) - Request for API sent to kontaktcenter@norrtalje.se

13. **Gotland** (57 800 inv.) - Request for API sent to regiongotland@gotland.se

14. **Trollhättan** (57 616 inv.) - Request for API sent to trollhattans.stad@trollhattan.se

15. **Falu** (57 532 inv.) - Request for API sent to kontaktcenter@falun.se

16. **Örnsköldsvik** (55 903 inv.) - Request for API sent to kommunen@ornskoldsvik.se

17. **Uddevalla** (54 964 inv.) - Request for API sent to kommunen@uddevalla.se

18. **Nyköping** (54 837 inv.) - Request for API sent to kommun@nykoping.se

19. **Skövde** (53 958 inv.) - Request for API sent to skovdekommun@skovde.se

20. **Borlänge** (51 421 inhabitants) - Request for API sent to kommun@borlange.se

21. **Hässleholm** (51 243 inhabitants) - Request for API sent through webpage

22. **Sundbyberg** (47 316 inhabitants) - Looking for a solution (ECM: Public 360°).

23. **Tyresö** (46 992 inhabitants) - Uses W3D3 from Formpipe. Looking for a solution. Contact person: Anna Sundling