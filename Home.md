### 2019-03-29

## Vad gick bra?
Jag blev färdig med hela projektet. 

## Vad gick sämre?
Jag hade velat göra coolare funktioner som att t.ex förstora bilderna om man trycker på dom mindre bilderna i desktop versionens produkt sidor. Blev också fett onöjd med produkternas egna sidor då det fanns massor av white-space på sidorna. Detta var dock det bästa jag kunde göra med den tiden vi hade.

### 2019-03-28
## Vad gick bra?
Desktopversionen blev näst intill färdig. Det enda som saknas är layout för produkternas sidor. Jag kom på ett smart sätt för att lösa problemet som uppstod när element som endast skulle finnas på desktopversionen/mobilversionen skulle gömmas. Alla element som vid nåt tillfälle behövde försvinna, ex på mobilversionen fick ett id, antingen mobile eller desktop. Sedan satte jag display:none på desktopsidan/mobilesidan.

## Vad gick sämre?
Att få produkternas egna sidor att fungera. De krånglar extremt mycket.

## Vad ska du göra nästa gång?
Produktsidorna till desktopen.

### 2019-03-28
## Vad gick bra?
Jag kom igång rejält med desktopversionen och fick en bra början på den. Jag kom på att bytta grundfärgen från den rosa färgen till den ljusblå som fanns i samma triad. 

## Vad gick sämre?
Allting tog ganska lång tid eftersom jag behövde hitta alla klasser som var till alla element. Det tog en stor del av tiden.

## Vad ska jag göra nästa gång?
Fortsätta utveckla alla sidor för desktop versionen och få layouten att funka på den mycket större ytan.


### 2019-03-27

## Vad gick bra?
Mobil versionen blev helt färdig. Alla produkter har nu deras enskilda sidor där man kan få lite information om produkten. Dessutom finns nu About sidan där man kan hitta länkar till alla fotografer som jag använt bilder ifrån. Jag skrev även en kort text på About sidan där jag förtydligade att sidan inte var påriktig samt att jag inte ägde några rättigheter personligen för de artiklar som finns på sidan.

## Vad gick sämre?
Just idag hade jag faktiskt inga problem som tog mycket tid. Allting flöt på ganska bra. Dock är hemsidan strax under 4 MB vilket är ganska bra men jag hade nog kunnat göra den mindre då jag valde att använda den bästa kvaliteten på bilderna. Förtydligande: själva hemsidan är 4 MB. Allt som allt är projektet runt 60 MB pga att Pexels bara har extremt höga upplösningar på sina bilder. Alltså är de andra 56 MB bestående av original bilderna men eftersom dessa inte existerar på hemsidan, ligger de inte ens i site mappen och laddas därför inte in när man går in i hemsidan. 

## Vad ska du göra nästa gång?
Utveckla datorversionen och kanske städa upp koden lite, förtydliga klassnamn, ta bort onödig kod och liknande.

### 2019-03-26

## Vad gick bra?
Jag började lägga in massa bilder och produkter. Alla bilderna kommer från Pexels och kan användas hur som helst. Det finns inget behov av att ge fotograferna shoutouts men det uppskattas vilket gör att jag antagligen kommer ge dom hänvisningar i about-sidan.

## Vad gick sämre?
Det största problemet jag hade vart följande: bilderna i mina product-windows ska leda användaren in till produkternas enskilda sidor. Dock ska detta inte ske om användaren direkt lägger produkten i sin kundvagn från product-windowsen. Detta hände eftersom parent-elementet som kundvagnssymbolen ligger i är det element som tar användaren till produktens html-sida. Jag löste detta genom att dela upp product-windowsen i olika delar där den del av bilden som är synlig, agerar som länk. Man ser lösningen tydligast i buy_box grid-layout.

## Vad ska du göra nästa gång?

Nästa gång ska jag fixa min meny och ta bort produkt-sidan eftersom alla produkter ligger på framsidan. Jag ska även vidare utveckla alla produkt sidor med ett snyggt layout som jag tänkt ut, där hela sidan består av bilder som ligger på en scrollbar x-axel med all produkts-text liggandes ovanpå bilderna. Den största utmaningen med detta system är att visa för användaren att bilderna går att scrolla genom och jag bara inte suttit en img länk på bodyns css.

### 2019-03-21
## Vad gick bra?
Mycket av layouten blev färdig, dessutom fick jag hjälp med att göra en js funktion som visar om kundvagnen är itryckt vid product_windsowsen.
## Vad gick sämre?
Att kunna lägga till produkterna i köp fältet kommer inte gå då det blir svårt.

## Vad ska du göra nästa gång?

Forsätta bygga layout.

### 2019-03-18

## Vad gick bra?

Jag fick jättemycket gjort och för tillfället finns det inga problem som behöver lösas, förutom JS funktionen. Först lyckades jag ändra menyn som jag planerade att göra, vilket betyder att nu finns det inte ett osynligt element mitt på skärmen konstant som försvårar att trycka på grejer. Jag löste det på ungefär det sättet som jag planerade att göra, genom att dela upp menyn och meny knappen till två delar och sedan sätta dom brevid varandra med ett avstånd på 0. När man sedan trycker på menyknappen så åker de båda ut på skärmen. Dock stötte jag på ett problem med detta sättet när jag skulle sätta en border runt alltihopa men detta löste jag genom att sätta ett grid inuti menyn och sedan en låda som bara agerar som border. Kanske inte det snyggaste sättet att lösa det på, men det funkade utan problem och det finns inga komplikationer med det. Jag placerade sedan länkarna till de andra html sidorna inuti det elementet. 
Jag hittade även en snygg bild som jag photoshoppade lite eftersom den var runt 6000 pixlar i höjd. Här stötte jag på mitt största problem. Min kundvagn som sitter i subheadern hade nästan exakt samma färg som just den lilla delen av bilden den satt i. Detta var ett stort problem då den blev näst intill osynlig när den satt där. Jag kom på att en border skulle hjälpa men det var otroligt svårt att få till en border på ikonen då webbläsaren istället satte borden runt den osynliga fyrkanten kring ikonen. Efter lång tid hittade jag border generators till text vilket löste problemet. Den största förändringen jag gjorde var att sätta mina product-windows i en rad på en x-axel. Det blev sjukt snyggt och gör det tusen gånger lättare för användaren då man kan få plats med oändligt många product-windows på en mycket liten yta. Dessutom tyckte jag att detta projektet började bli lite för likt mitt gamla så det var också ett plus. Det tog runt 30 min att få det att funka men det var bara runt 4-10 rader kod som behövdes och det var en mycket bra funktion att lära sig. Därefter gjorde jag några småjusteringar och tog fram några nya html sidor samt länkade varukorgsknappen till en egen html sida. Dessutom la jag på snygga skuggor lite här och där.

## Vad gick sämre?

Inget gick riktigt jättedåligt då jag fick färdigt alla problem. Dock borde jag tagit lite mer hänsyn till att strukturera upp koden i html. Jag följer fortfarande CSS strukturen så det är positivt.

## Vad ska jag göra nästa gång?

Fortsätta utveckla sidorna, börja dela upp produkter i olika kategorier, samt komma på en snygg variation mellan x-axel indelning och y-axel indelning till produkterna, då båda är snygga men funkar bäst tillsammans.

### 2019-03-17

## Vad gick bra?

Jag lyckades skapa en js funktion som skapade nya product windows men den funkade inte så bra eftersom den tilldelade massa element till redan gjorda element. Jag vet varför det händer men jag vet inte exakt hur jag ska kringå det. Jag skulle kunna göra spearata funktioner i den främsta funktion, new_products, där elementen läggs in samtidigt. Detta kommer antagligen funka en enda gång och sedan förstöra altl om man kör funktionen igen eftersom den slänger in massa element i klara product-windows. Detta kan man "lösa" på ett sätt vad jag vet just nu och det är att ge funktionen en variabel som berättar hur många product-windows den ska göra. Som sagt funkar det en enda gång, men då skulle man typ iallafall kunna göra 50 stycken. Vet inte om jag kommer fortsätta utveckla funktionen, iallafall inte tills jag får en snilleblix och kan lösa det :///. 

Jag fick dock färdigt min meny och den funkar bra, inga problem där inte iallafall. Jag tyckte den blev snygg, med att meny knappen sitter fast i menyn, dock önskar jag att jag kunde fått till koden på ett snyggare sätt för att få till den formen. Kanske kan jag sätta position: sticky; på menyknappen och definera att den ska hänga ihop med menyn när man trycker på den? Det hade sätt likadant ut som det gör nu men då att man inte haft det osynliga tomrummet som egentligen är menyn, under knappen. Detta vill jag ändra så att man kan trycka på grejer under meny knappen. Juts nu är det rätt så skum lösning.

## Vad gick sämre?

Min js funktion och min nutida lösning på menyn. Båda måste ändras.

## Vad ska jag göra nästa gång?

Lösa menyknappen, utveckla de andra sidorna samt sätta ett gap så det blir lite mer space mellan mina product-windows. Känns lite tight på y-axeln just nu.

### 2019-03-14

## Vad gick bra?

Jag fick helt färdigt layouten på första sidan. Personligen tycker jag färgerna, vilket är en triad, är hur snygga som helst. Jag har nu valt att sälja tröjor på webbshoppen, även fast jag hade det som samma vara förra gången. Detta gör jag för att enkelt kunna titta tillbaka på det förra projektet och se vad jag kunde förbättrat och ta med dessa förbättringar i detta projektet.
Jag hade först problem med mina product windows (vilket är de fönster som just nu innehåller priser, typ av produkt, kundvagnen som används för att lägga till produkten i varukorgen, och i framtiden en bild) grid då det krånglade extremt mycket. Jag insåg att det var en massa div:ar som var missplacerade. Jag hade även problem med att få pris texten och samt produktstyps texten att fungera bra tillsammans. Detta var på grund av att jag hade tilldelat elementet h1 en massa information vilket krockade med dessa. Detta fick jag lösa genom att tillkalla det h1 elementet som krånglade en klass (vilket nu kallas "Name"). Dessutom såg det konstigt ut när texterna var identiska vilket var varför jag satte en lättare vikt på den texten under. Detta inspirerades jag av Zalandos webbshop som har liknande stil.
På förra projektet insåg jag vikten av att strukturera upp CSS:en, då det projektets CSS var runt 550 rader, vilket jag då gjorde nu. Detta underlättar extremt mycket.

## Vad gick sämre?

Detta enda jag har att grubbla på nu är hur produkternas priser visar en liten kant. Detta är sjukt störande, dock vet jag inte om det är webbläsaren som jobbar sig igen eller om det är kod i product windows:en som behöver ändras.

## Vad ska jag göra nästa gång?

Nästa gång ska jag börja utveckla min meny och lite fler sidor. Dessa sidor ska vara en REA sida, en About Us sida samt en varukorgs sida.

## Några grejer att fundera på:
-Just nu är subheadern sticky vilket är bra för användarvänligheten, dock blir det lite konstigt med kundvagnen. Sätta border runt kundvagnen?

-Är rätt så skit på javascript och vill bli bättre där samtidigt som det tar lång tid att göra nya product windows. Kanske kan jag göra en funktion som styrs från konsolen i webbläsaren som tar en exakt kopia av koderna för product windows:en och sätter in dom i DOM-trädet? Hade varit liiiit, behöver isåfall ändra gridet i main-elementet där de ligger till ett flex istället. 

### 2019-03-14

## Vad gick bra?

Skisserna blev färdiga och jag började utveckla hemsidan för telefonen. Jag kom en någorlunda bit framåt men hade oerhört många problem. 

## Vad gick sämre?

För det första hade jag stora problem med att flytta och placera grejer rätt. Jag ville också att mina ikoner skulle vara outlined, en funktion som material-icons hemsida säger ska funka men det tog bara 30 min av min tid istället. Jag fick det aldrig att funka :(. Efter detta såg jag att en tunn vit rand fanns på vänstra sidan och detta försökta jag fixa. Det visade sig vara ett element som hade bredden 100 vw som spökade. Dock skapades en ny, fetare vit linje på andra sidan. Detta fixades genom att först stänga av höjden på headern och sedan sätta på den igen. Varför detta funkade kommer jag aldrig få veta antagligen.

## Vad ska jag göra nästa gång?

Bara sitta och fortsätta koda. 

### 2019-03-07

## Vad gick bra?

Jag blev nästan klar med alla skisser, både på mobilversionen och datorversionen. Jag blev faktiskt riktigt nöjd med färgvalet vilket jag kom på genom att ta fram en triad i adobe cc's color wheel. Färgerna består av rosa, blått samt en guldaktig gul färg vilket jag inte tror att jag kommer använda men ifall jag väljer att ta fram fler färger kommer jag antagligen köra på den.

## Vad gick sämre?

Jag vet fortfarande inte vad jag ska sälja vilket jag måste lista ut. Jag är lite sugen på att sälja skor eller liknade men detta kan bli problem ifall jag inte hittar bilder som saknar copyright. 

## Vad ska du göra nästa gång?

Lista ut vad jag ska ha för produkter, tänka ut och göra lite mer material i skisserna så att det finns lite mer i dom.

## Lärar kommentar på förra projektet:
Väldigt bra jobbat Alex!

Från din utvecklingsdagbok: " Detta löste jag genom att "stänga av" vissa html element i css med "display: none;" och startade dom sedan med "display: block;"
Precis sånt där vill jag läsa, vilka problem och hur du löste det. Mer sånt!

Till nästa projekt vill jag att du:
* Tänker på allt du lärt dig om designprinciper i Gränssnittsdesignen och applicera det.
* Följer filstrukturen
* Testar responsive mode i inspektorn och drar i sidan så att bredden ändras. Vad ser konstigt ut när du gör det? Hur fixar du det?
* Har större skillnad mellan desktop och mobil
* Har en mer komplex layout