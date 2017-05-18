# Typografi
Förutom Bittravel loggan, så ska typsnittet och STANDARD stilen vara svart, sans-serif och antialiased (smooth yta, lena kanter), detta gäller samtliga texter.
* Baseline storleken på en text är 16px. Fyllnads text och beskrivningar ska allså 16px, vilket är standarden. 

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-15_10-03-40.png?raw=true) _(standard text)_
* För den aktuella sidans rubik, dvs header för sidan, ska storleken vara storleken header 2 (h2, 24px). Sidans rubrik ska vara skriven med stora bokstäver hela vägen.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-15_10-14-23.png?raw=true) _(sidans rubrik)_
* Meny texten ska vara 20px i stora bokstäver.
* Text rubriker ska vara tjock stil (bold), och ha storleken h3 (21px).
* Footern, och all text i den ska ha en storlek på 13px, då denna text inte är relevant för vardagliga användare.
* All text som är klickbar, det vill säga är länkar, ska ha reglerna som gäller för alla andra texter, förutom att om man har musen över länken så ska den "highlightas", dvs bli vitare och visa att den är klickbar, eftersom det alltid är vit bakgrund mot svart yta (kolla rubriken "färger") så ska texten helt enkelt gå mot 70% synlighet i en intervall av 0s.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-15_10-24-45.png?raw=true) _(sidans meny)_
* Knappar ska ha font storleken 14px då detta är enklast, dem ska även ha tjock text (bold) för att indikera att dem är viktiga. 
* Formulär ska ha standard text storlekar (16px), detta gäller även för tooltips.
***
# Färger
Färgtemat är klassisk svart och vit. Färgen svart fungerar som kontrast medans vit ska vara bakgrundsfärgen. Sidan ligger på en svart bakgrund, detta är för att lyfta fram sidan, annars ska vit ofta agera som bakgrund. Man kan även se att svart fungerar som kontrast då knapparna är svarta samt texten på sidan (förutom texten i knappar som är vita då bakgrunden där är svart).
* Om bakgrunden är vit, ska texten (eller annat innehåll (exklusive bilder och andra naturligt färgade element)) vara färgade svart, och vice versa.
***
# Formatering
Alla väsentliga boxar ska vara placerade och formaterade med flexbox. Sidans innehåll ska gå från toppen till botten och vara placerade bredvid varan från vänster till höger om dem ska vara på samma rad. Objekt som inte är direkt relaterade ska inte vara bredvid varandra (detta medför att nästan allt ska komma efter varandra uppradade i en kolumn).
***
# Knappar
Knappar följer färg och typografi designen. EN knapps bakgrundsbild ska vara svart och ha en innehållstext vit. Kanterna ska vara spetsiga och knappen ska i helhet vara stilren.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/2017-05-17_14-52-39.png?raw=true) _(vanlig knapp)_

När man har musen över knappen ska den fungera som en länk och alltså bli vitare, eftersom det alltid ska vara en vit bakgrund mot svarta element, så ska knappen helt enkelt tappa sin synlighet. För att göra detta ska ska knappen gå mot 70% synlighet i en intervall på 0 sekunder och samma med motsatsen, för att då visa att det är en klickbar länk.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/2017-05-17_15-06-42.png?raw=true) _(fokuserad knapp)_

Alla knappar ska se likadana ut på sidan och ska ha måtten 36x208 px. Med en svart ram på 1 pixel för att göra den stilren och marginal på samtliga sidor med 10px. Text storleken ska vara 14px.
***
# Etiketter
Etiketter eller så kallade "tooltips" ska ha en svart bakgrund med vit text inuti som då följer färg kraven. Storleken på tooltipserna beror helt på längden på självaste tipset, dock som regel så ska texten aldrig bilda mer än en rad (texten du skriver ska få plats på endast en rad). Detta krav ställs då det inte ska vara för mycket text som hjälp, tooltipsen ska bara fungera som litet stöd/förenkling. Som standard storlek ska ett tooltip ha längden 350px, med en padding av 5px på toppen och botten. Höjden beror på textens storlek som är standard 16px inklusive padding.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-17_15-16-35.png?raw=true) _(standard tooltip)_

Tooltipsen ska även ha en pil som pekar mot objektet du har musen över (som är ansvarig att tooltippet blir synligt över huvudtaget). För att ge tooltip karaktär och göra att man inte blandar ihop dem med knappar lika lätt så ska dess kanter vara rundade med 6px.

Tooltip ska tillämpas vid formulär där en punkt kan vara svår att förstå, det är helt upp till utvecklaren om en punkt är svår att förstå, detta uppnås genom bland annat självbedömning och tester på användare. 
***
# Alerter
Den enda sortens signaleringarna som sidan utnyttjar är när man väntar på att informationen man fyllt i ett formulär ska skickas och processeras så att man kan föras vidare i "testet". När man väntar på att informationen skicka information och få information tillbaks ska en "loading" .gif visas upp för att signalera att informationen bearbetas; detta kommer få användaren att koppla .gifen till att informationen bearbetas (och inte att sidan har hakat upp sig efter de skickat in informationen).

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/original_files/loading.gif?raw=true) _(loading gif)_

Laddings .gifen ska också följa sidans stilguide när det gäller färger och stilrenhet, .gifen ska vara svart om det är en vit bakgrund, och tvärtom vit om det är en svart bakgrund.
***
# Formulär
Formulär ska ha text storleken 16px och på sidan bestå av "radio input" formulär, alltså inte formulär där användaren får fylla in text för att svara på frågor, utan formulär som användaren får bocka av alternativ hen relaterar till. Eftersom Bittravel endast ska ta den information användaren skickat så används denna sorts formulär metod, Bittravel ska sedan presentera alternativen från andra resebyråer som användaren möjligt kan vara intresserad i.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-18_11-34-04.png?raw=true) _(standard formlär)_

Formulär som utvecklaren känner är otydliga eller kan misstolkas ska utrustas med tooltips är till användarens fördel.
***
# Navigering
Att navigera på sidan ska vara relativt enkelt, för att indikera att användaren är på en specifik sida ska det meny alternativet vara understruket (underlined). Startsidan på Bittravel kan nås genom att trycka på Bittravel headern eller på "Back to start" knappen som kommer att finnas längst upp på en sida om man exempelvis är på "About us" eller dylikt.


Om man är mitt i ett formulär och vill gå till en annan sida som avbryter formuläret ska sidan fråga om man vill avbryta formuläret eller inte (detta gäller inte för för testet som frågar vilken slags miljö du vill befinna dig i).

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-15_10-24-45.png?raw=true) _(standard meny)_

* Såhär ska menyer se ut, dem ska vara enkla att se och följa stilguiden för typografi när det gäller menyer.
***
# Header
Headern ska i regel vara bittravel loggan vid alla tillfällen. Denna ska ha storleken 990x200px. Bredden på headern (990px) ska även tillämpas på sidans bredd. Headern ska även leda till start sidan eller "main" sidan som man kommer till först då testet börjar därifrån.
***
# Social media
Social media ska följa stilguiden när det gäller knappar FÖRUTOM att dessa ska inneha grundfärgen som de olika sociala medierna representerar. Detta görs så att användaren, utifrån den sociala medians logga, ska relatera till just den sociala median.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-18_11-49-50.png?raw=true) _(sociala medier)_

De sociala medier som används ska i regel vara de top tre mest använda sociala medierna för att fler användare ska relatera och använda tycka att sidan är i fas. Varje social media box ska ha måtten 20x20px, de ska även ha en padding på samtliga sidor med 10px. Den sociala medians logga ska vara en font, och vara skriven med storleken 30px, det är upp till utvecklaren att hitta vilken slags font som ska användas så att loggan känns igen, men rekommenderas att använda sidan _cdnjs.cloudflare.com_ som resurs. Det ska även förekomma ett mellanrum mellan boxarna med ca 5px på toppen & botten och 2px höger & vänster.
***
# Footer
En footer ska ej vara så märkvärdig och agerar endast som en presenterare vem som utvecklar och äger sidan.

![](https://github.com/Mohammad-Raad/slutprojekt2/blob/master/misc/chrome_2017-05-18_12-01-09.png?raw=true) _(standard footer, som befinner sig på startsidan)_

* Footern ska ej ta så mycket plats, dock som standard ska den ha en storlek på ca. 10px padding på samtliga sidor exklusive utrymmet som texten tar.
* Texten ska följa stilguiden för typografi i footer och ska alltså vara 13px.
* Footern måste innehålla företagets namn
* Footern ska inte ha mer än en rad text.

En footer kan även innehålla kontakt information, dock på Bittravel ska detta finnas en "about us" sida där kontakt information kommer att närvara. Det kan även finnas länkar men det är inte nödvändigt.
***