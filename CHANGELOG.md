# Changelog

Arbetssätt: Elliot utvecklar i artefakten (sandbox). Jakob hostar: artefaktens HTML sparas som
artifact/vN.html, byggs med `node tools/build.mjs artifact/vN.html`, datan exporteras ur artefakten
och importeras med `node tools/import-dokument.js`, och main går live på plm.atemporubato.com.

Versionsnumrering: små ändringar ger punktversion (v9.1, v9.2 …). Nytt heltal (v10) bara vid stora ändringar.

## v10.48 (2026-12-17)

Tasks: en anslagstavla för det som ska göras utanför produktflödet (Carl), t.ex. "Beställ tyger från Dugdale asap". Ny collection `uppgifter`; inga befintliga fält ändras.
- Ett task har text, en eller flera taggade personer (Conor också) och valfri deadline. Inget fält för koppling – enkelt med flit (Elliot).
- Skapas med "+ Nytt task" i menyn (alla flikar), "+ Nytt task" i Tasks-rutan på Min sida (på någon annans sida är den personen förvald) eller "+ Task" i en sak (bredvid ⚑ Flagga, och på leverantörer och tyger). Ett task från en sak kopplas dit automatiskt ("Gå till" på raden), och "Tillbaka" leder dit igen.
- Min sida: Tasks är en tredje rad under Flaggor och Kommentarer, med Till dig / Från dig / Klara och Alla (för den som får se andras sidor). Försenade först, sedan närmast deadline. Varje rad har en tydlig ruta att kryssa i när tasket är gjort (kryssa ur för att öppna igen), plus Gå till (om tasket är kopplat) och Öppna. Rutorna överst får "Tasks till dig", namnknapparna visar antal tasks, och siffran på Min sida räknar även öppna tasks till dig.
- Alla ser alla tasks. Vem som helst kan bocka av eller öppna igen; historiken visar vem och när. Tasks har egna kommentarer med @-taggning, som syns under Kommentarer på Min sida.
- Inga mejl (MEJL_PA av). api/omnamn tar emot collection `uppgifter` om mejlen slås på igen. Länk #U… öppnar ett task.

## v10.47 (2026-12-15)

Nya poster kan inte längre skriva över varandra, och PDF går att ladda upp där bilder laddas upp. Inga fält tas bort.
- Fel som rättas: två personer kunde få samma nya nummer (till exempel T-117 för ett tyg) om den enes flik hade gammal data. Den som sparade sist skrev då över den andres post, och allt som pekade på numret visade fel tyg. Hände 14 och 15 december med T-112 och T-117.
- Hostade appen frågar nu alltid servern om ett nummer är ledigt, och en ny post skapas med insert i stället för upsert. Finns numret redan nekas skrivningen med meddelandet "Någon annan hann skapa en post med samma nummer. Spara igen så får den ett nytt."
- Datan hämtas om när fliken blir synlig eller får fokus, när nätet kommer tillbaka, när realtidskanalen återansluter och var 90:e sekund i en synlig flik. Tidigare kunde en flik som sovit ligga kvar med gammal data tills någon ändrade något.
- PDF: bildrutorna på idéer och styles, designfiler, tyger, drops och referensplagg tar nu även PDF. Knappen heter "+ Lägg till bilder eller PDF" och PDF:er går också att dra dit. De sparas i postens bilagor (nytt fält på dessa poster, samma form som på PO) och visas som en lista under bilderna med länk och "Ta bort". En PDF som läggs till på en ny, osparad post sparas när posten skapas.
- Design-arket visar idéns PDF:er under "Bilder och referenser".

## v10.46 (2026-12-09)

Tilltänkt säsong på samples bara framåt, och en sample som är redo för sampling visas inte som Levererad. Ingen data ändras.
- Tilltänkt säsong på en sample går bara att välja från nuvarande säsong och framåt (januari–juni = SS, juli–december = AW; i december 2026 alltså AW26, SS27, AW27 …). Har en sample redan en äldre säsong visas den kvar i listan, så att inget skrivs över när man sparar. Säsong på style, PO och händelse är oförändrad.
- Samples: kolumnen Utfall visade stylens produktionsstatus (PO lagd, I produktion, Levererad) även för samples som ännu inte är klara, t.ex. S107 Fireman's Jacket (Redo för sampling) som fick "Levererad" eftersom stylen levererades AW26. Produktionsstatusen visas nu bara på samples som inte längre är aktiva (inte Redo för sampling, Beställd, Skickad eller Problem). "Style pausad" och "Style kastad" visas som förut.

## v10.45 (2026-12-07)

Kommentarer går att ta bort, en i taget eller alla på en gång. Inga fält läggs till; bara de kommentarer man själv tar bort försvinner.
- Varje kommentar under Kommentarer har en länk "Ta bort". Med två eller fler kommentarer finns "Töm kommentarer" uppe till höger i sektionen. Båda frågar först.
- Gäller i alla ark med Kommentarer (sample, style, PO, lager, ref-plagg, händelse, drop, tyg, leverantör), och på Min sida finns knappen "Ta bort" på kommentarsraden.
- Alla som kan redigera kan ta bort. Kommentaren försvinner helt: ur Kommentarer, historiken, Min sida och notismejlet. Historiken får en rad "Kommentar borttagen" (eller "N kommentarer borttagna"), utan texten.
- Posten läses färskt innan loggen skrivs om, så övrig historik och andras nya kommentarer ligger kvar. Flaggor påverkas inte.

## v10.44 (2026-12-02)

Automatisk EAN-tilldelning är pausad. Ingen data ändras, och redan tilldelade EAN ligger kvar.
- Att spara en PO drar inte längre nummer ur GS1-serien, oavsett status. Tidigare fick varje ny färg × storlek på en aktiv PO ett EAN när PO:n sparades, även på levererade POs där man bara fyllde i antal per storlek i efterhand.
- EAN tilldelas tills vidare bara med knappen under "Varianter och EAN" på stylen.
- Automatiken slås på igen med konstanten EAN_AUTO_PAUSAD i koden.

## v10.43 (2026-12-02)

Kollektion visar idéer från första steget, och en PO visar när storlekar saknas. Ingen data ändras.
- Steg-filtret i Kollektion har en ny ruta, "Idé", för idéer som inte är redo för design. Tidigare började Kollektion vid Design, så en ny idé syntes inte i sin säsong och drop.
- Rutan är ibockad som standard, även för den som har ett sparat urval sedan tidigare. Idéerna visas med samma streckade ram som plagg under design och sampling.
- PO: saknar en rad antal per storlek står det överst i PO:n ("Storlekar saknas"), med vilka rader det gäller. Bekräftade POs får också markeringen "storlekar saknas" på kortet i Produktion, och den som sparar får veta det. Preliminära POs får bara en neutral påminnelse. Plagg utan storlekar räknas inte.

## v10.42 (2026-12-02)

Samples: filtret "Aktiva" är borta. Ingen data ändras.
- "Aktiva" visade rutan "Sample kan beställas" med idéer som inte fanns under "Redo för sampling". Nu ligger de idéerna överst under "Redo för sampling", följt av de samples som är klara att beställas.
- "Redo för sampling" är första läget och det man landar i. En sparad inställning på "Aktiva" flyttas dit.
- Leverantörs- och säsongsfiltret gäller även idéerna i rutan. Sifferrutorna överst fungerar som förut.

## v10.41 (2026-11-30)

Grundstyle är en ren referens, och fotosamples står per färg. Inga fält tas bort. Nya styles kan skapas med grund: true; inget i befintlig data ändras av sig självt.
- En grundstyle är referens för mönster och mått. Den är ingen idé och ingen produkt och beställs aldrig själv: den ligger inte i Idéer, Design, Samples, Kollektion, Produktion, Foto eller E-com, går inte att välja på en PO-rad eller en sample och har ingen status, säsong, drop eller typ. I arket finns bara namn, kategori, leverantör, storlekar, mått och bilder.
- Idéer › Grundstyles (referens) listar grundstylarna med idéerna som utgår från dem. Knappen heter "+ Ny idé från …", och "+ Ny grundstyle" skapar en ny referens.
- "+ Ny variant" på en produkt gör inte längre produkten till grundstyle. Saknas en ren grundstyle skapas den som referens (namn, kategori, leverantör, storlekar och mått kopieras), produkten kopplas dit och ligger kvar i flödet som förut.
- Äldre data: en produkt som andra styles pekar på som grund visas under "Att dela upp" med knappen "Dela upp – skapa ren grundstyle". Ingenting delas upp automatiskt.
- Foto: fotosamplen står per färg, en rad per färg med storlek och läge (finns inte, Beställd, På väg, Framme) och när den väntas eller kom. Färgerna kommer från PO-raderna, annars stylens färger. Väljer man läge på en färg utan fotosample skapas den för just den färgen. Hängare väljs fortfarande per produkt.

## v10.40 (2026-11-30)

Försenade POs går att acceptera, och PO-filen ligger överst i PO:n. Nytt fält på PO: senAccepterad (inget tas bort).
- Den automatiska flaggan för en försenad PO har en ny knapp, "Acceptera förseningen". Flaggan försvinner från Produktion och Min sida, och PO:n får en neutral markering "försenad N d · accepterad" i stället för den röda "Problem · försenad".
- Acceptansen gäller det ETA som accepterades. Blir leveransen ännu senare kommer flaggan tillbaka. I PO:n står vem som accepterade och när, med en Ångra-knapp. Händelsen loggas på PO:n.
- "Skapa PO-fil (Excel)" ligger överst när man öppnar en PO, inte längst ner. Filen följer Rubatos PO-mall som förut.
- PO-filen: POs som levereras från 1 januari 2027 får Söder Mälarstrand 21, 118 20 Stockholm som leverans- och fakturaadress. Äldre POs behåller Täby och Strindbergsgatan. Utskriften är liggande och anpassad till en sidas bredd.

## v10.39 (2026-11-30)

Foto: storleken som eget val, och alla produkter visas – inte bara nyheter. Inga fält ändras.
- Bredvid fotosample-valet finns nu storleken som en egen rullista (stylens storlekar). Den fylls i med standardstorleken när fotosamplen skapas (L, 50 eller 33) och går att ändra; saknas storlek är rutan rödmarkerad.
- Foto visar alla produkter som är godkända eller har en PO, även restock och NOOS, eftersom fotosamplen kan saknas för dem också (slutsåld m.m.). Växeln Nyheter / Alla typer är borta. Typen står under produktnamnet när det inte är en nyhet.
- Valet är detsamma för alla: finns inte, Beställd, På väg, Framme. En nyhet utan fotosample är rödmarkerad; en befintlig produkt utan är neutral. Rutan överst heter "Nyhet utan fotosample".

## v10.38 (2026-11-30)

Foto nedskalad: PO:n är inte det viktiga där, fotosamplen kommer oftast långt före. Inga fält ändras.
- Kolumnen Leverans är borta. I stället står en markering "PO lagd" under produktnamnet när produkten har en lagd PO – annars ingenting.
- Foto visar nyheter så fort de är godkända, inte först när de har en PO.
- Mindre text per rad: under produktnamnet står bara färgerna (typ visas bara i läget Alla typer), och under fotosample-valet en enda rad med sample-ID, storlek och datum. Droppens rubrik visar lansering och antal, inte "i lager senast".
- Beställs en fotosample för en produkt utan PO-rader skapas en per färg på stylen.

## v10.37 (2026-11-30)

Foto följer drops, fotosamplen får tre lägen och e-com-bilder följs inte längre upp. Inga fält tas bort ur databasen – sparade värden för e-com-bilder ligger kvar men visas inte.
- Foto är uppställd som resten av flödet: säsong, sedan drop (med "i lager senast" och lansering), sedan produkterna. Inom droppen ligger de som har fotosample framme först, ordnade efter hängare, sedan på väg, beställda och ej beställda.
- Fotosample är ett val per produkt: Beställd, På väg eller Framme. Valet styr stylens fotosamples (en per färg), så Samples och Foto visar samma sak. Finns ingen fotosample skapas den när man väljer – färgerna tas från PO:ns rader, även en preliminär PO.
- Rail / hängare är ett eget val per produkt: Hängare 1–5 eller fotohänget. Går att välja när fotosamplen är framme. Droppens rubrik visar hur många som hänger på varje hängare.
- Leverans visar bara när plaggen kommer (datum och dagar kvar, eller "I lagret"). PO-nummer och PO-status är borta ur kolumnen.
- Kampanjfoto med status och datum är kvar som förut.
- Foto visar nu nyheter som har en PO, även en preliminär. Tidigare krävdes en lagd PO.
- Rutorna överst: Fotosample ej beställd, Beställd, På väg, Framme, Framme utan hängare. Siffran vid Foto räknar nyheter med PO utan beställd fotosample.
- De två listorna längst ner i Foto (Fotohänget och Kollektionshängare) är borta – hängaren står nu på varje produkt. Kollektionshängare finns kvar under Samples.
- E-com-bilder är borttaget: kolumnerna E-com-plåtning och E-com-bilder i Foto, fälten på stylen, kolumnen E-com-foto och rutan "Saknar e-com-bilder" i E-com, e-com-plåtningen i planeringskalendern och foto-markeringen på lanseringskorten. En produkt räknas som klar för lansering när checklistan är avbockad.

## v10.36 (2026-11-27)

Livscykeln: en produkt ligger i ett steg i taget. Inga nya fält och inget ändras i befintliga poster – det som ändras är var produkten visas.
- Idéer visar bara idéer som inte är skickade vidare (status "Idé ej redo för design"). När Carl skickar en idé till design, direkt till sampling eller markerar den klar för PO lämnar den Idéer och ligger i nästa steg. Siffran vid Idéer räknar på samma sätt.
- Idéer var tidigare även ett bibliotek över alla styles (Allt, Sampling & godkända, I produktion, rutorna överst). De valen är borta. Kvar finns Idéer, Pausade & kastade idéer (idéer som aldrig gick vidare) och läget Grundstyles, som är plaggen man utgår från när en ny idé är en variant. Alla styles finns som förut i Kollektion och i sökningen överst.
- En rad under filtren, "Längre fram i flödet", visar hur många som ligger hos Conor, väntar på sample och är redo för PO – som länkar till respektive flik, inte som produkter i Idéer.
- Ny tredje väg från en idé: knappen "Klar för PO" bredvid "Skicka till design" och "Direkt till sampling". Stylen blir Godkänd och ligger under Produktion som redo att beställa. För restock, NOOS och annat som varken behöver design eller sample.
- Samples: en produkt som står på en PO – även en preliminär – har lämnat samplingen. Dess samples ligger under "Gått till produktion" och räknas inte längre i Mottagen, Omärkta, Ej mätta eller Saknar plats. Tidigare krävdes en lagd PO. En avbruten PO räknas inte.
- Undantag: en sample som fortfarande är på väg, eller är mottagen men inte utvärderad, ligger kvar under Samples tills den är hanterad. Raden märks med att produkten ligger i Produktion och vilken PO det gäller.
- "Idéer att sampla" hos Alex visar inte längre en idé som redan står på en PO.
- "+ Ny style" finns inte längre i fliken Idéer (den skapade en style som hoppade över idéstadiet); knappen finns kvar under Samples.

## v10.35 (2026-11-27)

"Ny variant" finns på alla styles och idéer, och på samplen. Ett nytt fält på stylen (franSample) som bara sätts på varianter skapade från en sample; inget ändras i befintliga poster.
- Stylen: knappen "+ Ny variant av …" visas nu även på styles som själva är varianter, inte bara på grundstyles och fristående styles. Den nya varianten hamnar under samma grundstyle (varianter har inte egna varianter) men utgår från den style man står på: namn, kategori, leverantör och storlekar. Måtten tas från stylens egna, annars från dem den pekar på, annars från grundstylen.
- Samplen: ny snabbknapp "+ Ny variant" bredvid "Ny runda". Den öppnar en ny idé som variant av samplens style, med samplens leverantör och en rad under Referenser om vilken sample den utgår från (ID, version, färg, tyg). Samples utan kopplad style har inte knappen.
- Spårning åt båda håll: varianten får en loggrad och visar "Skapad från sample S…" med länk till samplen; samplen får en loggrad med den nya stylens ID.
- Alla tre ställen (grundstylens kort under Idéer, stylen, samplen) använder samma förifyllning. Säsongen fylls i från filtret bara när man står i fliken Idéer.
- Den som bara ser Design-fliken har inte knapparna.

## v10.34 (2026-11-27)

Byt namn på en drop – direkt i rullistan eller i droppens egen ruta. Inget nytt fält; namnet byts i de poster som pekar på droppen.
- Rullistan Drop (på stylen, PO:n och lanseringen) har en sista rad "Byt namn på en drop …". Den öppnar en liten ruta under listan: välj drop, skriv det nya namnet, Byt namn. Formuläret man står i ligger kvar orört.
- Namnbytet gäller i hela säsongen: droppen, alla styles och POs som pekar på den, och raden under Lanseringar. Varje style och PO får en loggrad. Samples följer sin style.
- Ett namn som redan finns i säsongen stoppas, så att två drops inte slås ihop av misstag.
- Droppens egen ruta (Redigera drop): fältet Namn är inte längre låst, och ett nytt namn slår igenom på samma sätt.
- Den som bara ser Design-fliken, och producenter, har inte raden.
- Rättning från v10.29: produktionstabellen i stylen hade fått nio kolumner och blev bredare än rutan, så att högerkanten på hela style-formuläret klipptes för styles med PO-rader. Tabellen visar nu Unit cost med uppdelningen Make + tyg under, och inget i rutan kan längre tränga ut formuläret.

## v10.33 (2026-11-27)

Bekräfta inleverans i ett steg, och en PO i lager står kvar i sin säsong. Ett nytt fält på PO:n (inlevDatum); inget ändras i befintliga poster.
- Ny knapp "Bekräfta inleverans": på PO-kortet i Produktion när leveransen är nära (skickad, eller ETA inom en vecka eller passerad), i PO:n, och på raden Försenad. Den öppnar en ruta med ankomstdatum (förifyllt med idag), hur datumet står mot droppens "I lager senast", och vad PO:n innehåller. Antalen antas stämma – avvikelser flaggas på PO:n, även när den är i lager.
- Efter bekräftelsen: PO:n får status I lager och ankomstdatumet sparas, plaggen går till Levererad, och frågan om avdrag av trims kommer bara om det finns partier som passar PO:n.
- Produktion: en PO i lager ligger kvar bland de beställda i sin säsong, sist i gruppen, med märkningen "I lager", ankomstdatum och "kom N d sent" om den kom efter droppens datum. Gruppen Inlevererade finns inte längre som egen rubrik. Filtret Aktiva visar även de som är i lager; filtret för bara dem finns kvar.
- Summan Beställda räknar med det som kommit in och krymper inte längre vid leverans. Raden under visar hur många som är i lager.
- Statusen Inlevererad heter "In warehouse" på engelska i stället för "Delivered". Värdet i datan är oförändrat.
- PO-formuläret: fältet "Ankom lagret" visas när status är Inlevererad, för att kunna rätta datumet. Väljs statusen för hand fylls dagens datum i.
- Min sida: den som äger Lager får raden "Väntas" för varje PO vars ETA har passerat utan bekräftad inleverans, med knapparna Öppna PO och Bekräfta inleverans. Raderna räknas i siffran vid Min sida.

## v10.32 (2026-11-27)

Rättningar av liknande-bilderna från v10.31, och ett kryss per plagg för att slippa dem. Ingen befintlig data tas bort utöver automatiskt satta liknande-bilder som inte ska finnas.
- En liknande bild på en grundstyle följde med till varianterna som om den vore deras egen bild (t.ex. French pkt Corduroy via grundstylen French pkt). Den följer inte längre med alls.
- Namn på ett enda ord fick ändå en liknande bild (FATigues fick Fatigue Shirt), tvärtemot regeln. Nu avgör bara serverns svar, och en automatiskt satt liknande bild tas bort när butiken inte har någon liknande produkt.
- Nytt kryss på stylen under Bild från Shopify: "Ingen bild från liknande produkt" (fältet utanLiknande). Ikryssat visas ingen liknande bild i Kollektion, den som fanns tas bort, och den hämtas inte igen. En säker träff eller en egen bild fungerar som vanligt.
- Varje style provas om en gång efter uppdateringen.

## v10.31 (2026-11-26)

Bilder i Kollektion: tåligare koppling mot Shopify, bild från liknande produkt och omvandling av gamla HEIC-bilder. Ingen befintlig data tas bort.
- Kopplingen mot Shopify (api/bild) tål nu plural och stavning: Trouser/Trousers, Selvage/Selvedge, pkt/Pocket. Butiken söks på de första bokstäverna i varje ord, och den exakta jämförelsen görs efteråt.
- Liknande produkt: hittas ingen säker träff visas bilden från samma modell i butiken – t.ex. Pilot Chino Westpoint får bilden från Pilot Chino in Peak Moleskin. Kortet i Kollektion märks "Liknande produkt" och bilden visas tonad. Den kopieras aldrig in som stylens egen bild, räknas inte som bild i "utan bild", och ersätts så fort stylen får en egen bild eller en säker träff. Namn på ett enda ord får ingen liknande bild.
- Varje style provas om en gång efter uppdateringen (veckospärren nollställs), och styles med liknande bild provas igen varje vecka.
- HEIC: en sparad bild som webbläsaren inte kan visa (iPhone-format, uppladdad innan omvandlingen fanns) görs om till JPG första gången någon ser den. Den visas direkt och sparas om, så att den syns i alla webbläsare. Originalet ligger kvar i lagringen; stylen får en loggrad.
- Rättning: ett kort vars egna bild inte gick att ladda visade texten om Shopify-bilder. Den texten visas nu bara för bilder som faktiskt kommer från Shopify.

## v10.30 (2026-11-26)

Rättning: Make, valuta och tyg per plagg på stylen sparades inte om inget annat ändrades samtidigt.
- Fälten ligger med flit utanför ändringsloggen (beloppen ska inte stå i loggen som alla ser), och sparningen hoppades därför över när bara de hade ändrats. Felet fanns sedan inköpspriset kom till på stylen och gällde även det nya tygfältet i v10.29.
- Nu sparas ändringen, med loggraden "Make och tyg per plagg ändrat" utan belopp. Inget ändras i befintliga poster.

## v10.29 (2026-11-26)

Unit cost = Make + tyg, för plagg där vi köper tyget själva (som i Masterplaner: Styckpris (CMT) + Tygkostnad per enhet). Ett nytt fält på stylen (tygkostnad); inget ändras i befintliga poster.
- Stylen, under Inköp: "Inköpspris per plagg" heter nu Make per plagg (leverantörens pris, i leverantörens valuta). Nytt fält Tyg per plagg (SEK) – bara när vi köper tyget själva, tomt = tyget ingår i Make. Unit cost visas direkt: Make omräknat till SEK + tyg.
- PO-raden: Styckpris heter Make (SEK), och Tyg per plagg (SEK) går nu att fylla i och ändra (fanns tidigare bara på rader importerade från Masterplaner). Unit cost visas på raden. Tomma fält följer stylen, och det syns i rutan vad som hämtas därifrån.
- Produktion: kolumnen Styckpris heter Unit cost och visar Make + tyg när det finns tyg. PO:n visar "Varav tyg" bredvid Totalt. Stylens produktionstabell har kolumnerna Make, Tyg/enhet, Unit cost och Kostnad.
- Betalningar: betalningsplanen mot leverantören räknas på Make. Tyget betalas till tygleverantören och ligger inte längre i beloppet till den som syr. Inköpsvärde och budget räknas som förut på unit cost.
- Marginal (GM1): kostnaden är Make × kurs + tyg när priset kommer från stylen. Valutastressen läggs bara på Make, tyget är i SEK.
- CSV-exporten från Produktion har kolumnerna Tygkostnad/enhet, Make, Unit cost och Kostnad.

## v10.28 (2026-11-26)

Min sida: en sida per person med flaggor och kommentarer. Förnamnen är borta ur produktflödet. Inget nytt sparas utom en ruta per roll under Användare (fältet andras).
- Nytt område "Min sida" först i raden. Öppnas på en själv; en rad med namn överst visar hur många flaggor och trådar var och en har, och ett klick öppnar den personens sida.
- Flaggor: Till dig, Från dig och Lösta. Försenade POs visas hos den som äger Produktion och Lanseringar, Redo att beställa hos den som äger Produktion. Flaggan löses direkt på sidan, som i Flaggat-rutan.
- Kommentarer: Taggar dig, Dina trådar (där man skrivit eller taggats) och Alla. Varje rad har Öppna och Svara; svaret sparas som en vanlig kommentar på saken.
- Flaggat-rutan överst i flikarna ligger kvar som förut.
- Förnamnen under flikarna i produktflödet (Idéer, Design, Samples, Kollektion, Produktion, Foto, E-com) är borttagna. Flikarna under Planering och Register har kvar sina namn.
- Användare: ny ruta per roll, "Ser andras sidor". Admin, Team, Designer och Junior ser allas; Extern designer, Extern partner och Producent ser bara sin egen. Den som inte ser andras har ingen namnrad och inget "Alla" bland kommentarerna. Som övriga roller är det dolt i gränssnittet, inte spärrat i databasen.
- Allt läses ur flaggorna och ur loggen på varje sak – ingen ny data, och inget ändras i befintliga poster.

## v10.27 (2026-11-25)

Visualiseringen i Kollektion filtreras med rutor för säsong, drop, steg, kategori och typ. Ingen data ändras; urvalet sparas bara i den egna webbläsaren.
- Rutan "I visualiseringen" har en rad per sak att välja på: Säsong, Drop, Steg, Kategori och Typ (New, Re-stock, NOOS). Varje ruta visar hur många plagg den ger med övriga val. Drop och Kategori har "Markera alla" och "Avmarkera alla".
- Flera säsonger kan visas samtidigt. Varje drop får då rubriken "Visualisering – AW26 Drop 1", "Visualisering – SS27 Drop 1" osv.
- Rullistorna för säsong och kategori och knappraden för typ överst är borttagna; allt väljs i rutorna. Lägena Per drop, Per kategori, Helhet och Board är kvar.
- En bortbockad drop visas inte. Tomma drops visas bara när inget är bortvalt i steg, kategori, typ eller plagg.
- "Återställ" tar tillbaka standardvalet, inklusive aktuell säsong.

## v10.26 (2026-11-25)

Kollektion blir en visualisering med rutor att bocka i. Ingen data ändras; urvalet sparas bara i den egna webbläsaren.
- Kollektion visar allt från "Idé redo att designa" och framåt. Råa idéer ("Idé ej redo för design") ligger bara kvar under Idéer. Kastade visas inte, pausade bara om man bockar i dem.
- Ny ruta "I visualiseringen": en kryssruta per steg med antal – Design, Sampling, Godkänd, Beställd (PO lagd, i produktion, levererad) och Pausad. Under "Välj plagg" finns en kryssruta per plagg med miniatyr, drop och färger, plus "Markera alla" och "Avmarkera alla" per steg. "Återställ" tar tillbaka standardvalet.
- Varje drop heter "Visualisering – SS27 Drop 1" och har en rad som summerar stegen, t.ex. "1 sampling · 4 beställda".
- Plagg som ännu inte är bestämda (Design och Sampling) har streckad ram och dämpad bild.
- Nytt läge "Board": per drop med stora bilder och bara namn och färger.
- Urvalet (steg och bortbockade plagg) sparas per webbläsare, som övriga filter. Det skrivs inte till databasen och påverkar ingen annan.

## v10.25 (2026-11-25)

Texträttning i den hostade appen. Ingen data ändras, ingen ändring i artifact-källan (byggs från v10.24).
- Användare: när sökningen "Lägg till person" inte hittar någon stod det att personen måste finnas i Rubatos Claude-organisation. Det gäller bara sandlådan. På live står nu att personen syns efter första inloggningen med sitt Rubato-konto, och att standardrollen gäller tills dess.

## v10.24 (2026-11-25)

Emballage i Lager, avräknat mot ordrarna i Shopify. Nya fält på lagerparti: typ "packaging", packRegel, packFran. Inget befintligt fält ändras.
- Lager har en tredje typ utöver tyg och trims: Emballage (antal). Egen filterknapp; "Tyg + trims" heter nu "Alla".
- Ett emballageparti har fältet "Dras av": 1 per order utom Tailoring och Outerwear (e-com-påsar), 1 per plagg i Tailoring och Outerwear (kartonger), eller inget automatiskt avdrag. Regeln och hur långt ordrarna är räknade visas i fetstil i listan.
- Avräkningen går mot Shopify-ordrar skapade efter att partiet lades upp (packFran). En order med både en tröja och en jacka drar en påse och en kartong. Avbrutna ordrar, testordrar och rader som inte skickas räknas inte. Produkttypen i Shopify avgör vad som är Tailoring/Outerwear.
- Körs automatiskt när lagret har laddats (högst var 30:e minut per webbläsare) och med knappen "Uppdatera emballage" i Lager. Varje avdrag loggas på partiet med antal och ordernummer; vid 0 blir partiet Förbrukad.
- Justerar man antalet för hand börjar räkningen om från den tidpunkten.
- Ny endpoint /api/pack (läser bara från Shopify, skriver ingenting). Appen räknar och uppdaterar partierna själv; resultatet beror bara på partiets antal och packFran, så två webbläsare som räknar samtidigt kommer till samma svar.
- Rutan "Trims kvar" räknar bara trims, inte emballage.

## v10.23 (2026-11-25)

Rättning i Produktion. Ingen data ändras.
- "Alla säsonger" visar nu POs i alla säsonger. Tidigare valdes senaste säsongen tyst när inget var valt, så t.ex. JPN-AW26-5 (Roper Shirt, AW26) syntes inte förrän man valde AW26. Listan, summorna överst (Beställt/Preliminärt) och räknaren gäller alla säsonger när ingen är vald.
- Budgeten längst ner gäller alltid en säsong: den valda, annars den senaste. Rubriken säger vilken.

## v10.22 (2026-11-24)

Sample-steg, hängare, fotosample-storlek, befintlig produkt, lageravdrag och ref-plagg från Shopify. Nya fält: atgang (lagerparti), lagerAvdrag (PO), shopifyOrder/shopifyRad (ref-plagg). Inget befintligt fält ändras.
- Sample-status "Redo för sampling" som steg före Beställd, med egen filterknapp och snabbknappen "Beställd idag". En sample i det läget har inget beställningsdatum och ingen förväntad leverans.
- Hängare är en rullista: Hängare 1–5. Fotohänget har inget nummer. Ett äldre nummer utanför 1–5 står kvar som val på just den samplen.
- Fotosample visar storlek: i Foto-fliken, på fotohänget och i sample-listan. Nya fotosamples får 50 (siffer-storlekar), L (XS–XXL) eller 33 (midjemått) ifyllt. För fotosamples från SS27 och framåt utan ifylld storlek visas samma standard; storleken ändras på samplen.
- Bara nyheter behöver fotosample. Restock och NOOS visas som "Befintlig produkt" i Foto-fliken, utan beställ-knapp och utan "fotosample senast" i tidsplanen.
- Lageravdrag: trims-partier har fältet "Åtgång per plagg". När en PO sätts som inlevererad (i PO:n eller med "PO i lager") visas en lista över partier där PO:ns produkter står under Passar, med föreslaget avdrag (antal plagg × åtgång). Antalen går att ändra, och inget dras förrän man bekräftar. Avdraget loggas på partiet och på PO:n, och frågan ställs bara en gång per PO. Partier utan åtgång dras aldrig av. Gäller bara trims.
- Ref-plagg från Shopify: knappen "Hämta från Shopify" i Referensplagg läser ordrar taggade reference eller #reference (ny endpoint /api/ref, läser bara). Varje orderrad blir ett ref-plagg med produkt och variant, mottagare från leveransadressen, skickat-datum, fraktbolag, spårningsnummer och länk, värde, ordernummer och orderns anteckning. Redan inlästa rader hoppas över; saknad spårning fylls i när ordern fått den.

## v10.21 (2026-11-24)

Måtten redigerbara för alla, med automatisk kommentar. Inget nytt fält; måtten sparas som förut i mattlista.
- Stylens ark visar måtten som samma tabell som i Conors design-ark, redigerbar för alla som får redigera: ändra värden, lägg till mått. Ändrade värden markeras gult tills man sparar.
- Textrutan finns kvar bakom knappen "Klistra in eller skriv som text" – klistrar man in från Excel uppdateras tabellen direkt. Butikens måttabeller ("Mått från butiken") fyller också tabellen.
- När måtten ändras skrivs en automatisk kommentar: "Mått ändrade av <namn>: Bröstvidd: 126,5 → 127; …". Den syns under Kommentarer på stylen och i historiken. Gäller både stylens ark och Conors design-ark (där får Carl och Alex dessutom en flagga, som i v10.20).
- Ändrar man i en lista som bara hänvisar till "samma mått som" en annan style blir måtten stylens egna och hänvisningen tas bort, så att originalet inte påverkas.
- Den tidigare loggraden "Måttlista: <hela texten>" ersätts av kommentaren.

## v10.20 (2026-11-24)

Conors design-ark: måtten som tabell, och kommentarer och måttändringar blir flaggor hos Carl och Alex. Inget nytt fält; måtten sparas som förut i mattlista.
- Måtten har en egen sektion under briefen, som tabell: nummer, mått och värde, en kolumn per storlek när måtten finns per storlek. Excel-inklistrade rader, butikens format ("S: Chest 54 · Length 70") och "Bröstvidd (M) 56" läses alla. Rader som inte är mått visas som noteringar ovanför. VERSALER från Excel visas som vanlig text (förkortningar som CB står kvar).
- Har stylen "samma mått som" en annan style och inga egna mått visas den stylens tabell.
- Conor kan ändra värden direkt i tabellen och lägga till mått. Ändrade värden markeras gult. När han sparar skrivs måtten tillbaka till stylens måttlista (vid "samma mått som" blir de stylens egna) och Carl och Alex får en flagga med ändringarna.
- En ny kommentar i "Kommentar till Carl och Alex" blir en flagga hos Carl och Alex.
- Flaggor från design-arket syns i både Idéer (Carl) och Samples (Alex) – nytt fält tabs på flaggan; äldre flaggor med bara tab fungerar som förut.
- Den allmänna kommentarssektionen är borttagen ur design-arket, så det finns bara en kommentarsruta.
- Måttraden i briefen är borttagen (ersatt av tabellen).

## v10.19 (2026-11-24)

Lager: nytt fält "Passar" på varje parti (nytt fält passar; inget befintligt fält ändras).
- Partiet får fältet "Passar" (vilka produkter det kan användas till, t.ex. "Walking Coat, Big Coat").
- I lagerlistan visas det i fetstil som ingress överst i kommentarskolumnen: "Passar: …".
- Sökbart i lagerfliken och med som egen kolumn i CSV-exporten.

## v10.18 (2026-11-24)

Mejl avstängt tills vidare (Elliot 24 nov). Flaggning är kvar, i appen.
- Inga mejl skickas: varken 10-mejlet, flagg-mejl, tagg-mejl eller Ready to order-mejl. Servern skickar bara om MEJL_PA=1 är satt i Vercel; utan den gör alla mejl-endpoints ingenting.
- Flaggor fungerar som förut i appen: kommentar krävs, ligger i Flaggat-rutan överst i fliken tills de är lösta.
- Kommentarer och @-taggar sparas och visas som förut, men utan mejl.
- Texterna i appen lovar inte längre mejl ("Flagga" i stället för "Flagga och mejla", osv.).
- Slås på igen: MEJL_PA = true i appen (artifact) och MEJL_PA=1 i Vercel. Ingen kod är borttagen.

## v10.17 (2026-11-24)

- Ready to order: raden under stylens namn visar stylens kommentar när den finns, annars som förut tidsplanen ("Produktionstid saknas …" osv.).

## Måttabeller ur produktbeskrivningarna (2026-11-23)

Bara servern, artefakten oförändrad (v10.15).
- api/matt.js läser nu även måttabellen i produktbeskrivningen (HTML-tabell) för produkter som saknar size_chart-objekt, t.ex. Tennis Jacket och äldre Nonpareil-plagg. Båda uppläggen tolkas (storlekar som rader eller som kolumner). En post per produktnamn; färgerna delar tabell.
- vercel.json: api/matt.js får köra upp till 30 s (går igenom hela produktkatalogen, svaret sparas i 10 min).

## Butikens måttabeller som måttreferens, historiska bilder (2026-11-23)

Bara hostade delar, artefakten oförändrad (v10.15). Ingen data skrivs om i bulk.
- Måttlistan på en style: nytt fält "Mått från butiken" med alla måttabeller i Shopify (metaobjekt size_chart, även för arkiverade produkter och utkast, t.ex. Mercer Jacket). Väljer man en fylls måttlistan i med tabellen. Ny serverfunktion api/matt.js.
- Shopify-bilder: gäller nu alla styles som saknar bild, inte bara NOOS/restock, så historiska (arkiverade) produkter som Tennis Jacket får sin bild. För nyheter krävs att produktnamnet stämmer exakt.
- En färg som heter något annat i butiken (Lot 1: Indigo här, Dark Blue Rinse där) paras ihop när exakt en färg och exakt en aktiv produkt i samma style_group återstår. Styles som bara fick en del av färgerna provas om. Första färgen på stylen blir huvudbild.

## v10.16 (2026-11-23)

Kommentarer är en egen sektion i alla ark, inte en rad i historiken. Inga befintliga fält ändras.
- Sektionen "Kommentarer" finns nu på sample, style, PO, lagerparti, drop, händelse (Lanseringar), tyg, referensplagg, leverantör och i Conors design-ark. Den ligger ovanför historiken, med fältet överst och kommentarerna under.
- Taggning fungerar likadant överallt: skriv @ och förnamn (t.ex. @Carl) så föreslås teamet, och personen får kommentaren som mejl direkt.
- Kommentarer sparas som förut i logg, nu märkta kom: true, och står därför också kvar i historiken. Äldre anteckningar utan märkning syns bara i historiken.
- api/omnamn.js tar emot kommentarer från de nya ställena (refplagg, handelser, drops, tyger, leverantorer), och 10-mejlet fångar taggar på händelser, drops och leverantörer om direktmejlet inte gick.

## v10.15 (2026-11-23)

Miniatyrerna visar en bild per färg, och @-mejl som inte går iväg säger varför. Ingen data skrivs om i bulk.
- Style-kortet: har stylen bilder per färg (fargBilder) är miniatyrerna just de andra färgerna. Annars övriga bilder, men inte Shopify-originalet när det redan finns som kopia (samma bild visades två gånger).
- Automatiska Shopify-bilder: NOOS/restock med flera färger vars enda bild är automatisk (Shopify-kopia eller färgöversikt) får nu en bild per färg, t.ex. Lot 2 → huvudbild + två miniatyrer. Egna uppladdade bilder rörs inte.
- @-taggning: api/omnamn.js svarar med orsaken när inget mejl skickas (ingen PLM-användare för namnet, mejlfel, testläge med NOTISER_TEST_TILL) och appen visar den i meddelandet efter kommentaren.
- Vem är vem (api/_lib/notiser.js): ger namnet ingen träff används förnamnet i e-postadressen; "Kalle" räknas som Carl.

## v10.14 (2026-11-23)

Flera bilder på style-korten och Shopify-bilder per färg. Ingen data skrivs om i bulk.
- Style-kortet (Kollektion, Bibliotek m.fl.): huvudbilden fyller kortet och övriga bilder ligger som små överlappande miniatyrer i nedre högra hörnet (högst tre, sedan "+N"). Ersätter räknaren "N bilder".
- Automatiska Shopify-bilder för NOOS/restock letar nu en produkt per färg på stylen (t.ex. Lot 2 → Lot Nr 2 Denim Indigo/Black/Ecru). Alla hämtas in som stylens bilder, första färgen blir huvudbild (bildAuto, så en manuellt vald bild eller ett sample-foto går före) och kopplingen färg → bild sparas i fargBilder. Flertydiga träffar hoppas över per färg.
- Styles som provades med den gamla sökningen provas om (nytt minne i webbläsaren).

## v10.13 (2026-11-23)

Rollrutorna behåller det som sparas, och filterraden har en höjd. Ingen data ändras.
- Fel rättat i web/platform.js: lyssnare på ett enskilt dokument (behorighet/roller) fick aldrig tillbaka det sparade. Rollmatrisen (t.ex. Extern designer) ritades därför om med de gamla värdena direkt efter "Spara roller", och ändrade rättigheter slog inte igenom förrän sidan laddades om.
- Filterraden: rullistor, sökfält och knappgrupper har samma höjd.

## v10.12 (2026-11-23)

ETA-regel, automatiska Shopify-bilder för NOOS/restock och layoutfixar. Ingen data skrivs om i bulk.
- Regel: ETA lager = ex-factory (bekräftad, annars önskad) + 5 dagar, överallt (PO-kort, tidslinjer, betalningsplan, CSV). ETA-fältet i PO:n är uträknat och går inte att skriva in. Ett äldre sparat ETA-datum används bara när PO:n saknar ex-factory. Leverantörens fraktdagar används inte längre för ETA.
- Regel (bara hostad): NOOS- och restock-styles utan bild får produktbilden från Shopify automatiskt när appen laddas. api/bild.js söker på stylens namn och svarar bara vid säker träff (samma produktnamn före " in <färg>"); annars lämnas stylen orörd. Varje style provas högst en gång i veckan per webbläsare. Kräver SHOPIFY_STORE/SHOPIFY_CLIENT_ID/SHOPIFY_CLIENT_SECRET (samma som api/shopify.js).
- En PO utan leverantör får den ur prefixet i PO-numret (EMI-… = Eminento) när den visas, och sparas så nästa gång PO:n sparas.
- Style-korten: statusetiketten radbryts i stället för att krocka med Nyhet/Restock/NOOS-taggen.
- Sökfältet i sidhuvudet är vänsterställt i linje med första knappen.
- Ingressen överst i Produktion är borta.

## Shopify-bilder via servern (2026-11-23)

"Hämta Shopify-bilder" fungerar även när webbläsaren inte får läsa bilden. Artefakten oförändrad (v10.11), ingen data ändras.
- Ny serverfunktion api/bild.js: hämtar bilden åt den inloggade. Bara Rubatos Shopify-adresser (cdn.shopify.com, atemporubato.com, *.myshopify.com). Är adressen en produktsida används sidans huvudbild.
- tools/hosted/bild.js + tools/build.mjs: appen provar först direkt, annars via /api/bild. Felmeddelandet säger nu vad som gick fel per style i stället för att skylla på säkerhetsregler (det gällde bara i Claude-artefakten).

## v10.11 (2026-11-23)

Färre PO-lägen och renare PO-kort. Ingen data skrivs om: äldre statusar läses om när de visas.
- Lägena Inskickad och I produktion är borta. Kvar: Placeholder, PO bekräftad, Skickad, Inlevererad, Problem, Avbruten. POs som har Inskickad eller I produktion sparat visas och räknas som PO bekräftad (och sparas så nästa gång PO:n sparas).
- Följden: gruppen "Inskickade" och rutan "Inskickat" överst i Produktion är borta, liksom filterknapparna. En PO som tidigare var Inskickad räknas nu som beställd (bundna pengar). Problem ligger under Beställda.
- Stegmarkeringen (de fyllda rutorna) på PO-kortet är borta.
- Förskott som förfallit antas betalda för bekräftade POs (tidigare först vid I produktion); går att bocka ur som förut.
- Notismejlet om "PO submitted" (api/_lib/notiser.js) skickas inte längre eftersom läget inte kan väljas.

## v10.10 (2026-11-23)

Enklare PO-formulär. Ingen data ändras, sparade fält på befintliga POs ligger kvar.
- PO-nr sätts automatiskt: leverantörens prefix, säsong och nästa löpnummer. Följer med när leverantör eller säsong byts, tills någon skriver ett eget.
- Tidplan på en ny PO har bara Orderdatum och Önskad ex-factory (tidigare Planerad ex-factory). Produktionstid räknas ut ur de två och går inte att skriva in. Bekräftad ex-factory, ETA lager och Önskad leverans visas först när PO:n är sparad.
- Valuta är en rullista: SEK, JPY, EUR, GBP, USD. På en ny PO föreslås leverantörens valuta.
- Tygstatus: "Hos fabrik" (engelska: Fabric already at producer) ligger först och är förvalt på en ny PO.
- Produkter på PO:n: en ruta per storlek (skala XS–XXL eller 44–58, annars stylens egna storlekar) och antalet summeras automatiskt. En hel rad kan klistras in ("1 3 12 10 4"). Beskrivning, Tyg/enhet, Fotosample och Kostnad per rad är borta ur formuläret; totalen står kvar under raderna. Tyg och Styckpris är kvar.
- Raden sparar bara storlekar med antal, så EAN delas inte ut till storlekar som inte beställs. PO-filen sorterar storlekskolumnerna i skalans ordning.

## Ikon (2026-11-23)

Rubato-loggan som ikon i stället för den tomma globen. Ingen data ändras, artefakten oförändrad.
- favicon.png/.ico, apple-touch-icon.png (vit bakgrund) och icon-512.png i web/, gjorda ur web/mail/logo.png.
- tools/build.mjs (och web/index.html) länkar ikonerna och sätter og:title/og:image så länkförhandsvisningar visar loggan.

## v10.9 (2026-11-23)

Renare PO-kort, prioritet bort, bilddiagnos-rutan bort. Ingen data ändras.
- PO-kortet i Produktion visar inte längre kommentaren. Kvar är det väsentliga: Nyhet/Restock/NOOS (ur raderna), säsong och drop, ETA lager, ex-factory, tygstatus och total. Kommentaren står kvar i PO:n och syns om man håller muspekaren över kortets rubrik.
- Prioritet är borttagen ur gränssnittet: fältet i PO:n, etiketten på kortet och kolumnen i CSV-exporten. Värdet ligger kvar orört i datan.
- Rutan "Bilddiagnos" (bilder direkt från Shopify) visas inte längre. Knappen "Hämta Shopify-bilder" uppe till höger finns kvar.
- "Restock" visas som "Re-stock" överallt i den engelska versionen.

## v10.8 (2026-11-23)

Drop på en PO går att ändra av alla som får redigera – behövs för att lösa "Försenad" när PO:n hör till en annan drop (t.ex. en restock). Nytt fält dropEgen på PO; inget befintligt fält ändras och PO:er utan eget val fungerar som förut.
- Drop-fältet på PO:n var låst så fort stylarna hade en drop. Nu är det en rullista: "Följer stylarna: <drop>" (som förut), säsongens drops och "Ingen drop".
- Väljer man en annan drop gäller den för PO:n och går före stylarnas drop (dropEgen). Rutan "Flytta även stylarna till <drop>" flyttar stylarna på PO:n också – då ändras droppen överallt (Kollektion, tidsplan, Lanseringar). Rutan är förvald när alla rader är nyheter och urbockad när PO:n har restock-rader.
- "Ingen drop" som eget val betyder att PO:n inte räknas mot någon drop.
- Försenad-raden i Flaggat har knappen "Byt drop", som öppnar PO:n med drop-fältet i fokus.
- Mejlen (10-mejlet, försenad PO, flyttad lansering) följer samma regel.

## v10.7 (2026-11-23)

- Försenad PO i Flaggat-rutan har fått knappen "PO i lager". Den frågar "Är leveransen inne i lagret?" och sätter sedan PO:n som Inlevererad, med rad i historiken. Stylarna på PO:ns rader blir Levererad, på samma sätt som när statusen ändras i PO-arket. Därmed försvinner den automatiska flaggan.
- Texten på raden säger hur flaggan löses: med "PO i lager", eller av sig själv när ETA flyttas.

## v10.6 (2026-11-23)

Tydligare knappar, så att radera inte förväxlas med att ta bort en flagga. Bara texter – inget i data eller beteende ändras.
- Knappen längst ner till vänster i arket hette "Ta bort" och raderar hela posten. Den heter nu vad den gör: "Radera sample", "Radera style", "Radera PO", "Radera drop" osv., och frågan lyder "… för alla? Går inte att ångra." med svaren "Ja, radera" och "Behåll".
- Flaggan löses med "Lös flaggan" i Flaggat-rutan och "Markera flaggan som löst" på själva saken (hette "Löst" och "Markera löst").

## v10.5 (2026-11-23)

Tagga folk i kommentarer, med direktmejl. Ingen dataimport och ingen schemaändring: inga fält tas bort eller skrivs om.
- Kommentarsfältet under Historik finns på sample, style, lager och nu även PO. Skriver man @ föreslås teamet (Elliot, Jakob, Carl, Alex, Oliver, Conor); välj med pilarna och Enter/Tab eller klicka. Alexander/Calle/Karl fungerar också.
- Den som taggas får ett direktmejl via `api/omnamn.js` (samma Microsoft-nycklar som övriga mejl). Servern läser loggraden själv, räknar ut vilka som taggats ur texten, skickar bara om den som skrev kommentaren anropar, och aldrig till den som skrev. Markeringen sparas i dokument (collection "_notiser", id "omn-<coll>-<id>-<tid>") – själva dokumentet skrivs aldrig från servern.
- Går mejlet inte att skicka kommer taggningen med i mejlet kl. 10 (ny regel för loggrader med @namn sedan förra körningen; redan mejlade hoppas över). 10-mejlet läser nu även tyglager.
- Loggraden får fältet till (de taggade) och Historik visar "taggade Jakob, Alex".
- `NOTISER_TEST_TILL` gäller även de här mejlen.

## v10.4 (2026-11-23)

Färger på samples, Redo att beställa som Flaggat, luftigare rullistor. Ingen dataimport; inga fält tas bort eller skrivs om.
- Färg på en sample väljs i en rullista med de 15 vanligaste färgerna i Shopify (räknat på produkttitlar i hela katalogen: Navy, Black, Brown, Cream, White, Natural, Ecru, Khaki, Dark Brown, Indigo, Charcoal, Beige, Tobacco, Pink, Olive). "Annan färg …" ger fritext, så leverantörens egna färgnamn går fortfarande att skriva.
- En sample kan ha flera färger: "+ Lägg till färg" ger en rullista till. Det är en och samma sample (ett ID, en ruta), precis som en PO med flera rader. Färgerna sparas i nya fältet farger; farg finns kvar och innehåller färgerna med komma emellan, så äldre samples, sök, etiketter och export fungerar som förut. Äldre samples läses som en färg och skrivs inte om förrän de sparas.
- Ersätter v10.3:s "en sample per färg" (kommaseparerat) och knappen "Samma i fler färger".
- Färgkort på samples: listan och de grupperade raderna visar färgprickar i plaggets färg (samma som på PO-korten). I grupperade rader betyder streckad ram att samplen inte är mottagen än och röd ram problem.
- Färg på PO-rader föreslår samma 15 färger (fritext som förut).
- "Redo att beställa" ligger nu som en ruta i samma form som Flaggat överst i Produktion och räknas in i flaggsiffran på fliken. Den ligger kvar tills PO:n är inskickad.
- Direktmejl till Elliot när en style blir godkänd (ny endpoint /api/redo). Högst ett mejl per style, inget mejl om Elliot själv godkände, och 10-mejlet upprepar inte samma sak. Markeringen sparas i dokument (collection "_notiser", id "redo-<style>") – stylen skrivs aldrig från servern. Kräver samma Microsoft-nycklar i Vercel som övriga mejl.
- Rullistor har egen pil med luft till kanten och mer marginal till vänster.

## v10.3 (2026-11-23)

Från Alex: samples i flera färger, och godkända styles ska synas i Produktion. Ingen dataimport, inga fält ändras.
- Ny sample i flera färger: skriv färgerna med komma emellan ("Navy, Khaki, Ecru") så skapas en sample per färg med eget ID och i övrigt samma uppgifter.
- "Samma i fler färger" på en befintlig sample: öppnar en ny sample med style, version, leverantör, tyg, storlek, säsong, pris, datum och tracking ifyllda – bara färgen är tom.
- Produktion har en ruta "Redo att beställa" överst: godkända styles som inte har någon lagd PO (placeholder räknas inte som lagd). Per style: säsong/drop, leverantör, "PO senast" ur tidsplanen, "Skapa PO" (leverantör, säsong och en rad per färg ifyllda) och "Öppna <placeholder>" om stylen redan ligger på en preliminär PO. Stylen försvinner ur rutan när PO:n är inskickad.
- När en sample godkänns säger systemet nu att stylen ligger under Produktion som redo att beställa.

## v10.2 (2026-11-23)

Produktion: tydligare skillnad mellan beställt och preliminärt. Bara utseende – status och data är desamma.
- PO:erna delas upp under rubriker med antal och summa: Beställda (PO bekräftad, I produktion, Skickad), Inskickade (Inskickad, Problem), Preliminära (Placeholder), och under "Alla" även Inlevererade och Avbrutna.
- Korten ser olika ut per grupp: svart vänsterkant (beställd), grå vänsterkant (inskickad), streckad ram och grå text (preliminär).
- Etiketten säger vad läget betyder ("Inskickad · väntar på bekräftelse") och varje PO har en stegmätare Placeholder → Inskickad → Bekräftad → I produktion → Skickad → Inlevererad.
- Rutorna överst visar summorna för de tre grupperna i stället för Öppna POs / Väntar på bekräftelse / Försenade / Lagt. Försenade ligger i Flaggat-rutan sedan v10.

## v10.1 (2026-11-23)

- Området Produkt har undertexten "From idea to drop".
- "RYC" finns som förslag på drop-namn (Kollektion och matrisen i Lanseringar). Själva droppen läggs upp i appen: säsong SS27, namn RYC.
- En flagga kan lösas direkt på saken den gäller ("Markera löst" i den röda raden överst i arket), inte bara i rutan överst i fliken.

## v10 (2026-11-23)

Ny navigering, nytt idéflöde med Design-flik, flaggor och hela systemet på engelska. Ingen dataimport och ingen schemaändring: inga fält tas bort eller skrivs om.
- Tre områden: Produkt (PLM-flödet, numrerat: Idéer → Design → Samples → Kollektion → Produktion → Foto → E-com), Planering (Lanseringar, Leverantörer) och Register (Lager, Ref-plagg, Shopify, Användare). Bibliotek heter Idéer och COO heter Lanseringar; länkarna (#coo, #bibliotek …) är oförändrade.
- Idéflödet: status "Idé ej redo för design" → "Idé redo att designa" (Conor) → "Sample kan beställas" (Alex) → Sampling. Carl väljer på idén: "Skicka till design" eller "Direkt till sampling". Äldre status läses som de nya ("Produktidé" = ej redo, "Idé under utveckling" = sample kan beställas) och skrivs om först när stylen sparas nästa gång.
- Design-flik för Conor: lista "Att designa" och "Designade", och ett nedskalat ark med brief från Carl (beskrivning, kategori, säsong, tyg, storlekar, mått, referenser, bilder), uppladdning av design, länk och kommentar, samt "Design klar – skicka till sampling". Designen sparas på stylen (fältet design) och visas för Carl och Alex.
- Ny roll "Extern designer" (formgivare): ser bara Design-fliken; sök, övriga flikar och ark är dolda i appen. OBS: det är en spärr i gränssnittet, inte i databasen (Elliots val 23 nov).
- Flaggor (collection "flaggor"): knappen "⚑ Flagga" på sample, style, PO, drop och händelse. Kommentar krävs, den som flaggar väljer mottagare (flikens ägare förvald). Flaggan ligger i en ruta överst i fliken tills någon markerar den som löst. "Flagga problem" på en sample använder samma dialog och sätter status Problem.
- Direktmejl för flaggor: `api/flagga.js` skickar via Microsoft Graph direkt när flaggan skapas (samma miljövariabler som notismejlet). Går det inte att skicka kommer flaggan med i mejlet kl. 10.
- Försenad leverans: en PO vars ETA lager ligger efter droppens "I lager senast" får etiketten "Problem · försenad", syns i Flaggat-rutan i Produktion och ger notis till alla i mejlet kl. 10. Räknas fram, sparas inte, och försvinner när ETA ändras eller PO:n är inlevererad.
- Notismejlet: nya rader för idé till Conor, sample kan beställas (Alex), design klar (Carl), flaggor och lösta flaggor. Conor får notiser men räknas inte in i "alla". Mejlen är på engelska.
- Engelska: källan (artifact/vN.html, tools/hosted) är fortfarande på svenska. `tools/i18n.mjs` byter text till engelska enligt `tools/en.json` som sista steg i `tools/build.mjs` (hoppa över med --sv; bygget stoppas om en text saknar översättning). Värden som sparas i databasen (status, kategori, plats …) byts aldrig, de visas bara på engelska. Sandlådan byggs med `node tools/i18n.mjs artifact artifact/vN.html ut.html`.
- Roller sparas med flikVersion 3 så att Design-fliken läggs till för roller som sparats tidigare.

## v9.3 (2026-11-19)

Drop och säsong sätts på ett ställe och gäller överallt. Ingen dataimport och ingen schemaändring: inga fält tas bort eller skrivs om, allt nedan räknas fram vid visning.
- Drop-register: dokumenten i "drops" plus Jakobs drop-rader i COO (händelser med matris "drop", samma säsong + drop). En COO-rad utan drop-dokument syns ändå som drop överallt; dokumentet skapas först när någon som får redigera öppnar droppen.
- Lanseringen ägs av COO-raden. I Kollektion visas datumet låst med länken "Ändra där". Finns ingen COO-rad gäller droppens eget lanseringsdatum som förut.
- "I lager senast" = lansering minus 5 dagar (installningar app.lagerMarginal, standard 5) om droppen inte har ett eget datum. Befintliga egna datum ligger kvar och gäller före; drop-rutan säger till om ett eget datum ligger efter lanseringen.
- Säsong och drop väljs i rullistor ur registret på style, PO, sample och COO-händelse. Drop är frivilligt (bara säsong går bra). Ett värde som inte finns i registret visas kvar som eget alternativ tills någon väljer om.
- PO:ns drop följer stylarna på raderna (samma säsong som PO:n), flera drops visas som "Drop 1 + Drop 2". Har ingen style en drop gäller PO:ns eget fält, som ligger kvar orört i datan.
- Flyttas lanseringen i COO visas direkt vad det gör med leveranserna (nytt "i lager senast", vilka PO som inte hinner), och notis 14 i mejlet kl. 10 säger samma sak. Hinner någon PO inte går den även till Elliot och Alex.
- Bibliotek (Carls flik): stylen visar bara produkt, grundstyle, tyg, säsong/drop, mått, referenser, kommentar, bilder och samples. Planering/Tidsplan, Foto och e-com, Varianter och EAN, Shopify, Produktion och Inköp visas när stylen öppnas från övriga flikar, eller via "Visa hela stylen".
- Matrisen i COO: PO-panelen matchar på härledd drop, drop-raden visar "i lager senast", och "Ny drop" väljer säsong ur lista.
- `api/notiser.js` läser även händelser; ögonblicksbilden av drops nycklas på säsong + namn.

## v9.2 (2026-11-19)

Dagligt mejl kl. 10 med notiser (spec: claude/notiser-spec-v9.2.md i projektet RUBATO PLM) samt två buggfixar i appen (bilder, grundstyle). Ingen dataimport, ingen schemaändring.
- `api/notiser.js` körs av Vercel cron (08:00 och 09:00 UTC – skickar första körningen efter 10:00 svensk tid, en gång per dag). Mejl bara till den som har minst en notis, med "Att göra" och "Att känna till" och länkar rakt in i PLM.
- Reglerna ligger i `api/_lib/notiser.js` (A–D och 1–25 utom 21, som kräver ett fält för fotosample-storlek på PO). Ingen får notis om sin egen ändring (sista loggraden).
- Tillståndet (förra körningens ögonblicksbild och skickade påminnelser) sparas i dokument, collection "_notiser", id "state". Första körningen sparar bara en baslinje.
- Logga och typsnitt för mejlet ligger i web/mail/.
- Miljövariabler: MS_TENANT_ID, MS_CLIENT_ID, MS_CLIENT_SECRET, MAIL_FROM (Microsoft Graph, Mail.Send), CRON_SECRET. Valfri NOTISER_TEST_TILL skickar alla mejl till en adress med ämnet "[TEST → namn]". Saknas Microsoft-nycklarna skickas inget och tillståndet står still.
- Bilder: drag and drop fungerar var som helst i bildsektionen/rutan (en fil som släpps bredvid öppnas inte längre av webbläsaren), och även på tomma bildrutor i Bibliotek. HEIC/HEIF från iPhone läses (heic-to 1.6.7 laddas vid behov) och görs om till JPG; alla bildformat webbläsaren kan läsa tas emot, skalas till högst 1600 px på längsta sidan utan beskärning, och genomskinliga skärmdumpar får vit bakgrund. Filer som inte är bilder ger ett tydligt meddelande.
- Grundstyle: fältet "Grundstyle" på en style listar alla styles (samma urval som "Använd mått från"). Den style som väljs blir grundstyle – bocken "Detta är en grundstyle" och knappen "+ Ny grundstyle" är borttagna. Befintliga grundstyles (fältet grund) och kopplingar (grundId) ligger kvar orörda; ingen datamigrering.

## v9.1 (2026-11-12)

Endast kodändring, ingen dataimport.
- Färgkort i Produktion justerade enligt Elliot: Shale mörkgrå, Brown mörkbrun (Dark Brown ännu mörkare), Birch driftwood (brunare beige), Earth kaffefärgad.

## v9 (2026-11-12)

Elliots artefakt per 12 november 2026 (v8 + färg i färgchips). Endast kodändring, ingen dataimport och ingen schemaändring.
- Produktion: pricken i varje färgchip på PO-korten visar färgen i namnet (Navy mörkblå, Indigo/Denim blå, Light Blue Chambray ljusblå, Ecru/Cream benvit, Khaki/Olive oliv, Brown/Clay/Camel brun, Beige/Birch/Marble sand, Black svart, Signal Red/Persimmon röd m.fl., även svenska och italienska namn). Okända färger behåller den grå pricken.

## v8 (2026-11-12)

Elliots artefakt per 12 november 2026 (v6 + Lager-ändringen). Endast kodändring, ingen dataimport och ingen schemaändring: partierna ligger kvar i collection "tyglager".
- Fliken Tyglager heter Lager och rymmer både tyg och trims (knappar, dragkedjor, etiketter …). Nytt filter Tyg / Trims / Tyg + trims.
- Tyg räknas i meter som förut, trims i antal (st). Nya fält på trimspartier: typ ("trims"), storlek, inkoptAntal, antal, prisPerSt. Artikelnamnet ligger i tygNamn (tygId tomt). Partier utan typ räknas som tyg.
- "+ Nytt parti" börjar med Typ (Tyg/Trims); trims är förvalt när filtret står på Trims. "Justera antal", "Förbrukat" och historiken räknar i rätt enhet.
- Strippen visar meter tyg och antal trims separat; "Saknar mängd" räknar båda.
- CSV-exporten heter Rubato_Lager med kolumnerna Typ, Storlek och Enhet.

## v7 (2026-11-10)

Matrisvy i COO-fliken enligt scope 10 nov 2026. Hostad modul (tools/hosted/coo-matris.js) ovanpå Elliots artefakt v6. Ingen datamigrering: matrisen läser fälten hor_till, fas, offset_dagar, ansvarig, bana och matris på händelserna och mallarna i installningar "planeringsmallar".

- COO har två lägen: Matris (standard) och Lista (Elliots vy, oförändrad).
- Fem matriser: Drops, PR-träffar, In Residence, Mässor och Lokaler. Rader är föräldrar (matris satt, hor_till tom), sorterade på datum. Kolumner är mallens faser i mallens ordning, med namn och ledtid ("4 v före"). Föräldern själv ligger i sin kolumn (Lansering respektive Event), markerad.
- Cell: datum, statusprick (Planerad grå, Pågår gul, Klar grön, Försenad röd; försenad räknas vid visning), ansvarig. Tom cell har "+" som skapar fasen från mallen. Klick öppnar samma redigeringspanel som listan.
- Röd kant när två eller fler händelser i matriserna ligger samma dag. Rader vars titel börjar med "TBD " visas dämpade.
- Rullgardin per rad: för drops alla PO:er med samma säsong och drop (PO-nr, leverantör, status, önskad leverans, planerad ex, ETA lager, fotosample) och produkterna per PO med antal. Klick på PO-nr öppnar PO:n i Produktion. Därunder kommentar och historik. Utfällda rader sparas i webbläsaren per användare.
- Flytta lansering: ändras datumet på en förälder frågar appen "Flytta alla faser med?". Ja ger varje fas datum = nytt datum + fasens offset_dagar och loggraden "Flyttad med lanseringen från X till Y". Slutdatum följer med när startdatum ändras.
- "Ny drop" och "Nytt event" skapar föräldern och en händelse per rad i mallen (titel "TBD " + fasnamn + etikett), med nästa lediga H-nummer.
- Filter: säsong, ansvarig (övriga celler tonas ner) och Visa TBD. "Min vecka" visar ansvarigs (eller din egen) öppna händelser de kommande 7 dagarna.
- Redigeringspanelen har fått fältet "Ansvarig för fasen".
- Mobil: matriserna scrollar sidledes i egen ruta, sidan blir inte bredare.
- Plattform: namnuppslag i historiken hoppar över loggrader som inte har ett användar-id (t.ex. av "claude"), vilket gav 400-fel i konsolen.

Acceptans testad mot riktig data (teständringarna återställda efteråt): 43 av 44 händelser i rätt matris och cell (H005 Tillträde Söder Mälarstrand 21 har ingen matris i datan och visas därför bara i listan), H002 visar 6 PO:er, flytt av H002 till 4 mar flyttade H037, H015, H016, H038, H017 och H018 med samma avstånd och loggrad, Ny drop 2027-05-20 skapade 8 händelser med rätt datum, krocken 25 feb (H002 och H019) markeras.

## v6.1 (2026-11-09)

Rättning i den hostade appen, ingen ny artefaktversion och ingen dataimport.
- Färgchipsen i Samples (och Produktion) visades trasiga hostat: texten låg ovanpå varandra i små runda prickar. Orsaken var att den hostade Shopify-CSS:en hade en egen regel för klassen .swatch som skrev över Elliots färgchips från v5. Den hostade klassen heter nu .sh-swatch, och chipsen ser ut som i artefakten.

## v6 (2026-11-05)

Elliots artefakt per 5 november 2026, sen eftermiddag. Endast stiländring, ingen dataimport.
- Produktion: PO-korten har fasta kolumnbredder så att rubriker och kolumner ligger i linje kort för kort; färgchips får plats på bredden.

## v5 (2026-11-05)

Elliots artefakt per 5 november 2026, eftermiddag. Endast kodändring, ingen dataimport.
- Samples: status "Problem" i listan är klickbar och visar vad problemet är (kommentar, ändringar, leverantör, datum) utan att öppna hela samplen, med knapparna "Öppna sample" och "Problemet löst → Beställd". Färgchips med problem markeras röda.
- Produktion: PO-radernas färger visas som chips med antal i stället för text.

## v4 (2026-11-05)

Elliots artefakt per 5 november 2026. Stor uppdatering, endast kodändring, ingen dataimport.

Nytt i appen (från artefakten):
- Bibliotek: alla styles och produktidéer på ett ställe, även innan en sample är beställd. Idé med beskrivning, tyg, mått och bilder som skickas till Alex. Grundstyle (t.ex. Roper Shirt) återanvänds i flera kollektioner.
- COO: vad som lanseras när, månad för månad, per drop med produkter och läge (levererat, foto, i Shopify). Mässor och andra händelser (ny samling "handelser") i samma flöde, tidslinje och lista.
- Användare: roller (Admin, Team, Designer, Junior, Extern partner, Producent, Ingen åtkomst) som styr vilka flikar man ser och om man får redigera. Rollerna kan ändras per flik. Nya personer dyker upp i listan efter sitt första besök.
- Style: varianter (färg x storlek), egna bilder på stylen, bilder från Shopify för aktiva produkter.
- E-com: pris hämtas från Shopify (samling "shopifypriser") och prismarginaler per aktiv produkt med valutarisk, bara för roller som ser kostnader.
- EAN-fliken är dold; EAN hanteras från stylen och COO.

Hostat:
- Inloggning med Microsoft som tidigare. Admin (kan hantera användare) styrs av rollen i databastabellen anvandare: Jakob och Elliot är admin. Alla andra Rubato-konton får rollen Team tills Elliot ändrar den under Användare.
- Rollen Producent (leverantörsinloggning som bara ser sina PO) går inte att använda ännu, eftersom bara @atemporubato.com-konton kan logga in.
- Shopify-fliken ligger kvar efter E-com och ingår i rollsystemet (visas för Admin och Team).
- Bygget: boot-blocket tas nu från artefakten och bara plattformsraderna byts, så kommande versioner kräver färre anpassningar.

## v3 (2026-10-22)

Elliots artefakt per 22 oktober 2026. Endast kodändring, ingen dataimport.
- E-com: bruttomarginal (GM1) visas under priset, räknad på pris exkl. moms mot vägd styckkostnad (styckpris + tygkostnad) från PO-raderna. Grönt vid 75 % eller mer, gult 70 till 75 %, rött under 70 %. Saknas kostnad på PO visas "GM1: kostnad saknas på PO".
- E-com: leveransdatum tas i första hand från PO:ns önskade leveransdatum, annars leverantörens ETA, med källan utskriven ("enligt PO" eller "ETA lager"). Utkast-PO räknas inte.
- E-com: kolumnen E-com-foto visar fotodatum med dagar kvar; lägestile heter "Levereras inom 30 d (PO)".
- Prisfältet markerar att priset anges inkl. moms.

## v2 (2026-10-21)

Elliots artefakt per 21 oktober 2026, eftermiddag. Endast kodändring, ingen dataimport.
- E-com: checklistpunkten "Collection/SEO" heter nu "Taggar/Collections" (fältet ecomSeo oförändrat, inga data påverkas).

## v1 (2026-10-21)

Elliots artefakt per 21 oktober 2026, hostad. Ersätter version 0 (den första porten från 14 oktober).

Nytt i appen (från artefakten):
- Flikar med ansvarig: Samples (Alex), Ref-plagg (Alex), Kollektion (Carl), Produktion (Elliot), Foto (Oliver), E-com (Jakob), Tyglager (Alex), Leverantörer och EAN (Jakob/Elliot).
- Kollektion: drops per säsong med lansering och "i lager senast", budgetram per kategori (SS27: 4,2 MSEK), styles med kategori.
- Produktion: PO med rader (produkt, färg, antal, styckpris, tygkostnad), betalningsplan, PO-fil enligt Rubatos mall med bilagor, koppling PO till style.
- Samples: fysiskt märkt, mått godkända, bilder på samples, fler lägesbildstiles (omärkta, ej mätta).
- Foto: fotosample-status och e-com-bilder per style.
- E-com: lanseringschecklista per style (i Shopify, beskrivning, pris, storleksguide, newsletter).
- Ref-plagg: referensplagg som skickas till leverantörer, med tracking och retur.
- Bilder och bilagor på samples, styles och PO.

Nytt i hostingen:
- Generisk dokumentlagring i Supabase (tabellen dokument), så att nya artefaktversioner kan hostas utan schemaändringar.
- Bygg- och importscript (tools/build.mjs, tools/import-dokument.js) som gör om en artefaktversion till den hostade appen.
- Bilder och bilagor i Supabase Storage (bucket bilder).
- Hosted-only: Shopify-sektion på stylen (produktdata, färger, förhandsgranskning, push som utkast) och Shopify-fliken med urval och batch-push. Pushen sätter e-com-checken "I Shopify" på stylen.

Data:
- All data importerad från artefakten 21 okt 2026: 79 styles, 64 samples, 41 PO, 5 drops, 1 budget, 34 tyger, 2 tygpartier, 8 leverantörer.
- EAN-poolen är hostad (prefix 7340241, nästa löpnummer 92501, 1 493 Shopify-nummer spärrade).
- Känt: de sju PO-PDF:erna som bifogats i artefakten (EMI-SS27-2 till -6 med flera) kunde inte hämtas ut ur Claudes fillagring och behöver laddas upp igen i den hostade appen.

## v0 (2026-10-14)

Första porten av Samples-artefakten till Supabase och Vercel, med Microsoft-inloggning, produktionsflik från Rubato_Masterplaner och Shopify-push.
