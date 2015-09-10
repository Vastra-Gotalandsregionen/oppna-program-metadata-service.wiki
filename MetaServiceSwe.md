

# Introduction 

Metadatatj?nsten ?r en samling av tj?nster som hanterar metadata baserade p? en taxonomi. I dagsl?get tillhandah?ller Metadatatj?nsten tv? tj?nster: Nyckelordstj?nsten och Vokabul?rtj?nsten.

Nyckelordstj?nsten anv?nds f?r att f?resl? nyckelord till medicinska artiklar. Publiceringssystem kan anropa tj?nsten f?r att f? nyckelordsf?rslag till artiklar baserat p? deras inneh?ll. Nyckelorden kommer fr?n en medicinsk taxonomi (MeSH), samt en svensk version av denna med namn SweMeSH.

Vokabul?rtj?nsten anv?nds f?r att h?mta information om noder i en existerande namnrymd. Den ?r fr?mst t?nkt att anv?ndas f?r taxonomier som ?r skapade av VGR sj?lva.

# Nyckelordstj?nst 

Nyckelordstj?nsten (Keyword Service) ?r uppbyggd av tre moduler, vilka kan ses i figur 1. En artikel som skickas till tj?nsten behandlas f?rst av Format Stripper som tar bort formateringsinformation fr?n artikeln. St?dda format ?r text, html, pdf och office. 

#### Figure 1 
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-metadata-service/wiki/images/overview.jpg)

Den rena texten skickas sedan vidare i en kedja; Keyword Matcher extraherar ord fr?n texten som matcher en given ordlista (just nu SweMeSH) med hj?lp av ett antal inre moduler. Keyword Matcher beskrivs i ett eget avsnitt nedan. Resultatet blir en lista av medicinska termer som ?r kopplade till den inmatade texten. User Profile Service j?mf?r de funna medicinska termerna mot anv?ndarens tidigare aktivitet. 

Om en medicinsk term anv?nts som bokm?rke, m?rks termen som ?bokm?rkt". Om anv?ndaren tidigare har anv?nt termen f?r att beskriva en artikel m?rks termen som ?taggad". Slutresultatet, en lista med m?rkta medicinska termer skickas tillbaka till anv?ndargr?nssnittet.


## Keyword Matcher 

#### Figure 2 
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-metadata-service/wiki/images/KeywordMatcher.png)

*Tokenize* : Splittrar upp dokumentet i ord genom att dela vid speciella tecken s? som mellanslag, parenteser etc.

*Build N-grams* : Skapar termer genom att kombinera flera ord till st?rre begrepp.

*Dictionary Intersection* : Tar fram snittet mellan m?ngden med termer i dokumentet och m?ngden med termer i ordlistan (SweMeSH) och resultatet ?r alla termer i dokumentet som ?ven finns i ordlistan.

*Normalize and Count* : Normaliserar s? att man i forts?ttningen anv?nder den f?redragna termen fr?n ordlistan, r?knar ?ven f?rekomsten av varje term.

*Filter* : Filtrerar bort resultat fr?n vissa givna kategorier i ordlistan

*Sort by frequency* : Sorterar s? att termer som f?rekommer oftast ligger h?gst upp

*Sort by category* : Sorterar p? en best?md prioritering av kategorier i ordlistan.

Resultatet ?r en lista med nyckelord som finns i dokumentet sorterad efter en relevans som bygger p? frekvens och kategori.

## Analysis Service 

#### Figure 2 
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-metadata-service/wiki/images/modules.jpg)

### Normalize 

Normaliserar texten genom att ta bort accenter, apostrofer, punkter, kommatecken osv.

### Remove stop words 

Tar bort stoppord, dvs sm? ord som inte betyder n?gonting. Denna modul baseras p? en lista. Alla ord som finns med i listan tas bort fr?n texten. Kan konfigureras f?r engelska och svenska stoppord.

### Stemming 

Reducerar orden i texten till dess grundform. St?d f?r stemming av engelska och svenska ord finns.

### Remove short words 

Korta ord ?r s?llan beskrivande. Detta steg tar bort korta ord som inte ?r definierade som stoppord. Gr?nsen f?r l?ngden p? ett kort ord kan st?llas in.

### Count word frequency 

R?knar vikten p? varje ordstam i texten. Vikten baseras p? antalet f?rekomster av ordstammen i texten och antalet dokument som inneh?ller denna ordstam, d.sk. tfidf (term frequency, inverse document frequency). Vikten ligger som grund till vilka ord som ska returneras.

### Remove blacklisted words 

N?r indata ord resulterar i noll tr?ffar i den medicinska taxonomin, sparar Taxonomy Service detta ord som ?blacklisted". Detta steg h?mtar de svartlistade orden och tar bort dem fr?n texten.

### Remove low frequency words 

Ord som f?rekommer f? g?nger i texten tas bort. Gr?nsen f?r antalet f?rekomster kan st?llas in.

### Sort words by frequency 

Orden sorteras i fallande ordning baserat p? dess frekvens i dokumentet.


# Vokabul?rtj?nst 

Vokabul?rtj?nsten (Vocabulary Service) anv?nds f?r att h?mta information om en namnrymd lagrad i den underliggande taxonominhanteraren. Tj?nsten tar in en s?kv?g till en nod i taxonomin och returnerar alla direkt underliggande noder. Anv?ndningsomr?det ?r att t.ex kunna lista alla dokumenttyper i VGR:s vokabul?r. Varje dokumenttyp ?r d? en egen nod med den gemensamma f?r?ldranoden "Dokumenttyper".