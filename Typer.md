


# Typer  

Under detta avsnitt presenteras de typer som tj?nsten anv?nder sig av.

<br><br>
## Node 

Node typen inneh?ller information om ett nyckelord. Denna typ har f?lt enligt nedanst?ende.

|| *Namn* || *Typ* || *F?rklaring* ||
|| name	|| String || Namnet p? noden. Presenteras i GUI:t ||
|| namespaceId || String || Den unika identifieraren f?r namnrymden som noden tillh?r i taxonomihanteraren ||
|| internalId || String	|| Den unika identifieraren i taxonomihanteraren f?r noden.||
|| sourceId || String || Den unika identifieraren i ursprungstaxonomin som noden representerar ||
|| parents	|| List<Node> || En lista av denna nods f?r?ldrar ett steg upp i hierarkin ||
|| properties	|| List<NodeProperties> || En lista av denna nods egenskaper ||
|| userStatus	|| List<UserStatus> ||	En lista av statusinformation. L?s mer om statusinformation nedan ||
|| synonyms ||	List<String> ||	En lista med synonymer f?r denna nod ||
|| hasChildren	|| Bool || Flagga som indikerar om noden har barn eller inte. Obs, alltid false i Nyckelordstj?nsten ||


<br><br>
## NodeProperty 

En egenskap p? en nod, anv?nds fr?mst i reviewListan f?r lookupWord f?r att spara vem som lagt in noden och vilken url noden skall associeras med.

|| *Namn* || *Typ* || *F?rklaring* ||
|| name	|| String || Namnet p? egenskapen, tex profileId ||
|| value || String || V?rdet p? egenskapen ||

<br><br>
## UserStatus 

UserStatus typen ?r en enumeration och anv?nds f?r att markera hur anv?ndaren har anv?nt ett nyckelord. I dagsl?get kan en anv?ndare v?lja att bokm?rka ett nyckelord, och systemet kan m?rka ett nyckelord som taggat. Ett taggat nyckelord inneb?r att det har anv?nts f?r att beskriva ett dokument av den aktuella anv?ndaren tidigare.

Till?tna v?rden p? UserStatus ?r: bookmarked, taggged.


<br><br>
## Identification 

Identification ?r ett object som identifierar anv?ndaren och en profil. 

|| *Namn* || *Typ* || *F?rklaring* ||
|| userId || String || Identiferar anv?ndaren ||
|| profileId || String || Identifierar en profil ||



<br><br>
## Document  

Document ?r ett interface som anv?nds av tre klasser:
 * DocumentImpl
 * FileDocument
 * TextDocument

`DocumentImpl` inneh?ller fullst?ndig information om ett document och ?r inte t?nkt att anv?ndas f?r sig. Ist?llet ?r det t?nkt att `FileDocument` och `TextDocument` ska anv?ndas, vilka implementerar valda delar ur `DocumentImpl` klassen. 


<br><br>
### TextDocument 

TextDocument representerar ett dokument inneh?llande text eller HTML text. 

|| *Namn* || *Typ* || *F?rklaring* ||
|| title|| String || Titel p? dokumentet ||
|| textContent || String || Dokumentets textinneh?ll (utf-8 kodat) ||


<br><br>
### FileDocument 

FileDocument representerar en fil som t.ex. file.html, file.pdf, file.odt etc. 

|| *Namn* || *Typ* || *F?rklaring* ||
|| filename || String || Fullst?ndigt filnamn  ||
|| inputStream || InputStream || En str?m till filinneh?llet  ||
|| encoding|| String || Kodning av inneh?llet i str?mmen, t.ex. utf-8 ||


<br><br>

## Options 

Options ?r ett object som anger valbara parametrar f?r en request. 

|| *Namn* || *Typ* || *F?rklaring* ||
|| inputWords || int || Antal ord som getKeywords baserar sin nyckelordsgenerering p?. Default v?rde ?r 10 ||
|| wordsToReturn || int || Antal ord som ska returneras fr?n getKeywords. Default v?rde ?r 10 ||
|| includeSourceIds || Map<Integer,List<String>> || Anv?nds f?r att begr?nsa s?kresultatet till en delm?ngd av ett namespace.  En map med namespaceId som nyckel och en lista av sourceIds som s?kningen ska begr?nsas till f?r det angivna namespaceId:t ||
|| url || String || Url som requesten kommer ifr?n. Kan anv?ndas med VocabularyService.LookupWord; om ordet l?ggs till i taxonomin, sparas url:en som en egenskap f?r ordet ||
|| filterByProperties || Map<String, List<String>> || En map med en lista av filter. Kan anv?ndas med VocabularyService.getVocabulary f?r att endast returnera de noder som har en property som matchar en av str?ngarna i listan.  ||
|| matchSynonyms || boolean || Om synonymer ska matcha n?r s?kning g?rs i Apelon. Anv?nds i VocabularyService.lookupWord. ||
|| synomize || boolean || Satt till true kommer lemmatiseringstj?nsten anv?ndas f?r att berika ett ord med synonymer. Anv?nds i VocabularyService.addVocabularyNode , VocabularyService.moveVocabularyNode, och VocabularyService.updateVocabularyNode. ||

<br><br>

### ResponseObject

ResponseObject anv?nds som standard svar till funktioner som vanligtvis inte har n?got resultat att ge. Objektet har en status kod, ett eventuellt felmeddelande och requestId f?r den inkommande fr?gan om n?got s?dant angavs.

|| *Namn* || *Typ* || *F?rklaring* ||
|| requestId || String || Identifieraren p? den inkommande requesten som det h?r svaret tillh?r ||
|| statusCode || Enum || Enumerationstyp som markerar om anropet lyckades eller ej ||
|| errorMessage || String || Ett eventuellt felmeddelande om anropet misslyckades ||


<br><br>
### NodeListResponseObject

NodeListResponseObject ?r en ut?kning av ResponseObject. Ut?ver den information som ResponseObject ger s? returneras ?ven en lista av Noder

|| *Namn* || *Typ* || *F?rklaring* ||
|| requestId || String || Identifieraren p? den inkommande requesten som det h?r svaret tillh?r ||
|| statusCode || Enum || Enumerationstyp som markerar om anropet lyckades eller ej ||
|| errorMessage || String || Ett eventuellt felmeddelande om anropet misslyckades ||
|| nodeList || List<Node> || En list av Node objekt ||

<br><br>
###StatusCode
En enumerationstyp f?r statuskoder. 
|| *Felkod* || *Felmeddelande* || *F?rklaring* ||
|| 1001 || Unsupported text format || Textformatet som angetts i format-parametern st?ds inte av metadatatj?nsten ||
|| 1002 || Error formatting content || Ett fel uppstod n?r inkommande texten konverterades ||
|| 2001 || Error processing content || Ett fel uppstod n?r indatan processerades ||
|| 3001 || Error getting keywords from taxonomy || Ett fel uppstod n?r nyckelorden skulle h?mtas fr?n taxonomihanteraren ||
|| 3002 || Error editing taxonomy: <detailed message> || Ett fel uppstod n?r anv?ndaren f?rs?kte ?ndra i taxonomin. Det specialiserade meddelandet ger mer info. Ex. Flytta nod, skapa nod. ||
|| 3003 || insufficient_namespace_privileges || Markerar att anv?ndaren inte har l?s eller skrivr?ttigheter till namnrymden, alternativet att namnrymden inte ?r konfigurerad f?r export vid funktionsanropet getNamespaceXML. ||
|| 3004 || invalid_parameter || En felaktig inparameter har angivits, t.ex. en ogiltig namnrymd eller s?kv?g. ||
|| 3005 || error_locating_namespace || Ett fel uppstod n?r namnrymden f?r ett namn eller id skulle h?mtas. Uppst?r om t.ex. fel namnrymd angivits. ||
|| 3006 || error_resolving_property || Ett fel uppstod n?r en property skulle h?mtas. Kan uppst? t.ex. d? en property inte finns. ||
|| 3007 || invalid_node_property || Ett f?ltv?rde i en nod ?r felaktigt ||
|| 3008 || error_storing_property || Ett fel uppstod n?r en property skulle lagras ||
|| 3009 || error_locating_node || Det gick inte att hitta beg?rd nod ||
|| 3010 || error_locating_profile || Ett fel uppstod n?r profilen motsvarande ett visst profilId skulle h?mtas. ||
|| 6001 || Unknown error occured  || Ett ov?ntat fel uppstod, kolla loggen f?r detaljer ||


<br><br>

### XMLResponseObject

XMLResponseObject anv?nds f?r att returnera XML information. Typen f?ljer samma principer som ResponseObject med den skillnaden att ett f?lt f?r XML information ?r tillagt. 

|| *Namn* || *Typ* || *F?rklaring* ||
|| xml || String || XML information som genererats som svar p? anropet ||
|| requestId || String || Identifieraren p? den inkommande requesten som det h?r svaret tillh?r ||
|| time || Long || Tiden d? detta anropet gjordes ||
|| statusCode || Enum || Enumerationstyp som markerar om anropet lyckades eller ej ||
|| errorMessage || String || Ett eventuellt felmeddelande om anropet misslyckades ||


<br><br>

### LastChangeResponseObject

LastChangeResponseObject anv?nds f?r att returnera tiden f?r senaste ?ndringen i apelon

|| *Namn* || *Typ* || *F?rklaring* ||
|| requestId || String || Identifieraren p? den inkommande requesten som det h?r svaret tillh?r ||
|| time || Long || Tiden d? n?got senast ?ndrades ||
|| statusCode || Enum || Enumerationstyp som markerar om anropet lyckades eller ej ||
|| errorMessage || String || Ett eventuellt felmeddelande om anropet misslyckades ||