

# Post Mortem   
## Pandemaniac   
Pernilla Göth 
1DV430   
Kursansvarig: Tobias Ohlsson  
Handledaren: Martin Östlund  
Datum: 20-06-03

## Abstrakt

Denna rapport avhandlar utvecklingen av webbapplikationen Pandemaniac som är ett projekt som arbetats med i 10 veckor för kursen 1dv430, Individuellt mjukvaruutvecklingsprojekt, på Linnéuniversitetet.  
Rapporten är en kortare sammanfattning av projektet i sig, dess syfte, hur arbetssättet sett ut och olika lärdomar som kommit upp under dessa veckor. Därtill hör en negativ erfarenhet av att göra användartester för sent i processen och positiva erfarenheter av tydlig planering i början av projektet.


## Inledning och bakgrund
Pandemaniac är ett spel för webbläsaren där spelaren försöker rädda världen från en pandemi snabbare än någon annan spelare tidigare gjort.
 
### Syfte och mål
Syftet med projektet var att skapa en förenklad variant av brädspelet Pandemia för endast en spelare. Målet med projectet var att skapa något som spelsugna tävlingsmänniskor kunde sitta vid och försöka slå varandras resultat. Ur en mer akademisk synpunkt var syftet att lära mig grunderna i ramverket React och även att förstå mer hur komplicerat det är att programmera spel, även ett enklare spel som detta projekt innefattar.

### Arbetssätt
Projektet har gjorts på distans på halvfart under 10 veckor med regelbunda handledningar i grupp om 4, plus handledare, varje vecka. Arbetsmetoden som använts har gått efter Unified Process och SCRUM där varje iteration, arbetspass, har varat i en vecka. Inför varje handledning har utvecklaren själv utvärderat förra veckans arbete, estimerat tid och arbete inför kommande vecka och sedan presenterat det inför gruppen. All dokumentation och källkod har versionhanterats på Gitlab.

### Genomförande/teknik
Följande tekniker har använts i projeket:

* JavaScipt
* React
* HTML5
* CSS
* NPM package manager
* Adobe illustrator
* Firebase, för hosting.
* Firestore för att spara highscore.

För testning har följande tekniker använts:


* React-testing-library
* Jest
* Enzyme

## Positiva erfarenheter
Den största positiva erfarenheten är insikten av hur långt man kan komma på kort tid. Från att aldrig tidigare rört en dator mer än att kolla mailen till att skapa ett eget spel på ett år är något jag är väldigt glad över att kunna se tillbaka på.  
En annan positiv erfarenhet är vikten av planering i tid. Jag är mycket nöjd med att jag i början av projektet satte mig ner och tydligt skrev ner allt som jag ville att spelet skulle kunna göra och ritade en skiss över hur jag ville att spelet skulle se ut. Jag har även varit noga med att mina fall i sprint backlog är korta, tydliga och många så att det enklare går att se när fallet är klart.  
Under användartesterna upptäckte jag även hur viktigt det är med användarvänlighet. Även om det finns tydliga  regler för ett spel är det få som kommer att läsa dem, därför är det viktigt med ständig feedback till användaren. Jag har också lärt mig hur viktigt det är med gemenskap. Hur snyggt och välgjort ett spel än är kommer det inte dra tills sig användare utan någon sorts integration mellan dem. Ett enkelt highscore samlar de mest tävlingslystna spelarna. Gemenskap är också viktigt under själva utvecklandet av produkten. Jag är glad över att ha haft någon från handledningen att ha utbyte med under dessa tio veckor. Utan någon runt sig kan det ofta vara svårt att hålla motivationen uppe.  
Jag valde att sätta projektet i produktion redan under andra iterationen. Då det tog lång tid att förstå hur man skulle göra och sedan få det att fungera är jag väldigt glad att jag valde att göra det så pass tidigt.

## Negativa erfarenheter
Den största negativa erfarenheten har varit testningen i projektet och mer specifikt användartesterna. Användartesterna påbörjades för sent in i processen och visade på problem som jag då inte hade tiden att lösa innan inlämning. Bland annat upptäcktes det inte förrän då att positionerna för spelare, virus och forskningsstation hamnade på helt fel ställe vid användandet av Safari som webbläsare. Detta pga att jag inte läst på tillräckligt om användning av vissa CSS attribut i förhållande till de olika webbläsarna. Detta är såklart en bugg som man skulle vilja lösa så att alla användare ska kunna spela spelet och en bugg som jag antagligen kommer att lösa efter kursens slut.  
Användartesterna visade även på att spelet inte var responsivt för mindre datorskärmar. Detta försöktes hinnas med i sista construction fasen i projektet då jag ansåg det vara en viktig bugg att lösa men tyvärr hanns det inte med att lösa helt. Jag har en del responsiv design i programmet men inte i en tillräckligt stor utsträckning för att jag ska känna mig nöjd. En ambition med projektet var att göra webbapplikationen mer responsiv. Det var en låg prioritet då jag visste att de andra kraven skulle ta mycket tid men att det inte hanns med är ändå en besvikelse för mig.  
Ganska tidigt i processen upptäckte jag att jag ville använda Reacts nyare metoder med Stateless Components istället för de tidigare Class Components. Detta för att kunna använda mig av Reacts Context Hook för att kunna skicka innehåll mellan syskon-komponenter. Jag har aldrig tidigare använt React och då även aldrig testat React. Att detta skulle vara svårt att testa även med tillfredsställande dokumentation var jag väl medveten om. Men på grund av att jag använt Reacts nyare Stateless Components kändes det ofta nästan omöjligt att förstå sig på då dokumentationen inte var lika utbredd. Jag har lärt mig mycket av detta. Som att det är viktigt att redan när första funktionen är skriven, direkt skriva ett test för den. Jag känner mig forfarande inte alls säker på testning och måste ta ett tillfälle snarast att lära mig mer och förstå dess positiva effekter.


## Sammanfattning
Förutom att jag inte hann få till den responsiva designen så är jag nöjd med mitt projekt. Den viktiga funktionaliteten finns där och på användartesterna har jag fått positiv feedback över spelets upplägg och design.
Men det jag är mest nöjd med är utvecklingen under projektets gång. Regelbunden refaktorering av koden har varit nyckeln till att lyckas få koden till en kvalitet som jag är nöjd med. Tidigt i projektet lade jag mycket fokus på att få funktionaliteten klar så snabbt som möjligt, men kodkvaliten blev då lidande. Så att lägga tid på att refaktorera regelbundet är en lärdom jag tar med mig från detta projekt.  
Jag valde att använda React under projektet då det är ett populärt ramverk som används flitigt på arbetsmarknaden. Även om jag är nöjd med min kodkavlite är jag mycket medveten om att den går att förbättra med mer kunskap om hur React fungerar.  
Det finns absolut utvecklingpotential för produkten. Under ett tidigt skede tänkte jag göra spelet svårare och sedan skapa tre olika roller spelaren kunde välja mellan som hjälper spelaren att nå sitt mål på olika sätt. Detta för att spelarna inte skulle tröttna lika fort på spelet och på så sätt vilja komma tillbaka. En annan tanke var att endast lägga till olika svårighetsgrader och ha en highscorelista för varje svårighetsgrad.  
Min egen utvecklingspotential är såklart stor. Då jag i detta projekt fokuserat mest på att lära mig React och förjupa mig i objektorientering på klient sidan så skulle jag vilja att i kommande projekt fokusera på en fördjupning av något jag redan kan grunderna i. Mina kunskaper om programmering på server sidan är grundläggande och ringa. Därför skulle jag i kommande projekt gärna vilja fokusera på att lära mig mer inom det.

