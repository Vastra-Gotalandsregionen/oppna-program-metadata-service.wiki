


# Anv?ndardefinerade etiketter 

##Beskrivning
Bes?kare p? en sida kan f?resl? nyckelord (etiketter) f?r att f?rb?ttra s?kbarheten. Varje ord som f?resl?s lagras centralt i metadatatj?nsten och godk?nns av en administrat?r. Administrat?ren ?r administrat?r i k?llsystemet d?r sidan ligger (ex EpiServer). N?r ordet godk?nts kan det l?ggas till p? sidan i k?llsystemet.

## Del 1: Anv?ndaren f?resl?r etikett  

### F?ruts?ttning 
En anv?ndare har bes?kt en sida och vill l?gga till en etikett. I det grafiska gr?nssnittet finns en textruta d?r anv?ndaren  kan skriva in sitt ord, samt en knapp f?r att skicka ordet.

### Tekniskt fl?de 
  1.  Systemet anropar metoden LookupWord() i Metadatatj?nsten
    1.  Options-objektet som parameter kan inneh?lla en url till aktuella sidan f?r att para ihop ordet med en url
  1.  Metadatatj?nsten svarar vilken ordlista ordet finns i (whitelist,blacklist,none)
    1.  Svaret whitelist inneb?r att ordet redan ?r godk?nt och kan l?ggas till sidan direkt
    1.  Svaret blacklist inneb?r att ordet ?r f?rbjudet och anv?ndaren ska f? ett felmeddelande som informerar om detta
    1.  Svaret none inneb?r att ordet ?r nytt och m?ste granskas. Det har d?rf?r placerats i reviewlist i Metadatatj?nsten

## Del 2: Administrat?ren granskar f?reslagna etiketter 

### F?ruts?ttning 
Administrat?ren har loggat in i systemet och navigerat till sidan f?r administration av etiketter

### Tekniskt fl?de 
  1.  Systemet anropar metoden GetVocabulary() med s?kv?gen till reviewlistan (ex "/VGR/reviewlist"). TODO filtrera p? profilId
  1.  Metadatatj?nsten svarar med en lista av alla ord som ?r redo f?r granskning. Systemet presenterar dessa.
  1.  Administrat?ren v?ljer att r?ttstava ett felstavat ord
    1.  Systemet anropar updateVocabularyNode med den nya informationen
  1.  Administrat?ren markerar vilka ord som ska godk?nnas och vilka som f?rbjuds
  1.  F?r varje ord, kan systemet kontrollera att ordet ligger kvar i reviewlistan. Denna kontroll g?rs med metoden getVocabularyNodesByName(). Genom att kontrollera vilken f?r?lder den returnerade noden har, kan systemet f?rs?kra sig om att ingen annan hunnit godk?nna/f?rbjuda den.
  1.  F?r varje ord som ska l?ggas till anropar systemet MoveVocabularyNode med noden och nodens nya f?r?lder (whitelist/blacklist) som parameter.
  1.  Metadatatj?nsten returnerar en status p? om det gick bra eller inte. Systemet visar meddelande beroende p? status