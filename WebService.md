

# Web Service Nyckelordtj?nst 
WSDL-url: http://metadataservice.vgregion.se/keywordservice/KeywordService?wsdl
<hr>
## getKeywords 

getKeywords ?r huvudoperationen, d?r man skickar in en artikel och f?r tillbaka en lista av nyckelord som passar in p? artikeln. 

*Inparametrar*

|| *Namn*     || *Typ*          || *F?rklaring* ||
|| id         || Identification || Anv?ndaridentifikation ||
|| requestId  || String	        || Unik anropsidentifierare (loggsyfte) ||
|| document   || Document       || Text- eller fildokument (TextDocument eller FileDocument) ||
|| options    || Options        || Valfria extra-parametrar ||


*F?rv?ntade options-v?rden*
 * inputWords - Max antal ord ur texten som skall anv?ndas f?r att generera nyckelord
 * wordsToReturn - Max antal ord som skall returneras
 * includeSourceId - De k?llor som ska anv?ndas  


*Returv?rde*
_NodeListResponseObject med requestId, statuskod, felmeddelande och en lista av Node objekt_

<br><br>
## getNodeByInternalId 

getNodeByInternalId anv?nds f?r att returnera en nod via dess interna id nummer.

*Inparametrar*

|| *Namn*	|| *Typ*	|| *F?rklaring* ||
|| id           || Identification || Anv?ndaridentifikation ||
|| requestId    || String	        || Unik anropsidentifierare (loggsyfte) ||
|| internalId	|| String	|| Det interna id numret p? en nod|| 


*Returv?rde*
_NodeListResponseObject med statuskod, felmeddelande och en lista av Node objekt_


<br><br>
## bookmarkKeywords 

bookmarkKeywords anv?nds f?r att bokm?rka nyckelord f?r en anv?ndare.

*Inparametrar*

|| *Namn*	|| *Typ*	|| *F?rklaring* ||
|| id           || Identification || Anv?ndaridentifikation ||
|| requestId  || String	        || Unik anropsidentifierare (loggsyfte) ||
||keywordIds	||List<String>	||En lista av ids f?r varje nyckelord som ska l?ggas till som bokm?rke.||

*Returv?rde*
_ResponseObject med statuskod och ev. felmeddelande_


<br><br>
## tagKeywords 

tagKeywords anv?nds f?r att markera ett nyckelord som taggat. Det inneb?r att nyckelordet har anv?nds f?r att beskriva ett dokument. B?r kallas automatiskt av klienten n?r anv?ndaren valt nyckelord f?r en artikel.

*Inparametrar*

|| *Namn* || *Typ*	|| *F?rklaring* ||
|| id           || Identification || Anv?ndaridentifikation ||
|| requestId  || String	        || Unik anropsidentifierare (loggsyfte) ||
|| keywordIds	|| List<String>	|| En lista av ids f?r varje nyckelord som ska markeras som taggat.||

*Returv?rde*
_ResponseObject med statuskod och ev. felmeddelande_


<br><br>

# Web Service Vokabul?rtj?nst 
WSDL-url: http://metadataservice.vgregion.se/vocabularyservice/VocabularyService?wsdl
<hr>
Vokabul?rtj?nsten exponeras i dagsl?get som en Web Service. Nedan beskrivs den operation som ?r exponerad. De egenutvecklade typerna som anv?nds ?r definierade i avsnittet Typer.


<br>
## GetVocabulary 

getVocabulary returnerar alla direkt underliggande noder till en nod. 

*Inparametrar*

|| *Namn* || *Typ* || *F?rklaring* ||
|| requestId || String || Unik anrops-identifierare ||
|| path	|| String || S?kv?gen till noden ||
|| options || Options || Alternativa parametrar att skicka med requesten. 

*F?rv?ntade options-v?rden*
 * filterByProperties - Endast returnera noder som har de properties som specificeras. 

*Returv?rde*
_NodeListResponseObject med statuskod, felmeddelande och en lista av Node objekt_


<br><br>
## lookupWord 

lookupWord anv?nds f?r att se om ett ord existerar i n?gon av de f?rdefinierade listorna `whitelist` eller `blacklist`. Om det inte existerar s? l?ggs ordet till i en review lista. Ett options-objekt kan skickas med f?r att associera vissa egenskaper till ordet.

*Inparametrar*

|| *Namn* || *Typ*	|| *F?rklaring* ||
|| id           || Identification || Anv?ndaridentifikation ||
|| requestId  || String	        || Unik anropsidentifierare (loggsyfte) ||
|| word  || String	        || Ordet att leta efter i listorna ||
|| options || Options	        || Alternativa parametrar att skicka med requesten ||

*F?rv?ntade options-v?rden*
 * url - Om ordet l?ggs till i taxonomin, sparas url:en som en egenskap f?r ordet.

*Returv?rde*
_ListType vilken ?r en enumerationstyp som kan inneh?lla v?rdena `whitelist`, `blacklist`, eller `none`. _


<br><br>

<br><br>
## addVocabularyNode 

L?gger till en ny vokabul?rnod som undernod till en existerande nod. 

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| id || Identification || Objekt som identifierar anv?ndare och profil ||
|| requestId || String || Unik anrops-identifierare ||
|| node || Node || Ett nytt nod-objekt som inneh?ller en f?r?lder relation ||
|| options || Options || Om v?rdet synonymize ?r satt till true kommer lemmatiseringstj?nsten anropas f?r att f?rs?ka berika den lagrade noden med synonymer. ||

*Returv?rde*
_ResponseObject statuskod och ev. felmeddelande_


<br><br>
## moveVocabularyNode 

Flyttar en vokabul?rnod fr?n en nod till en annan. 

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| id || Identification || Objekt som identifierar anv?ndare och profil ||
|| requestId || String || Unik anrops-identifierare ||
|| nodeId || String || Id f?r den nod som ska flyttas ||
|| destParentNodeId || String || Id till den nod som ska bli ny f?r?ldernod, prefixat av namnutrymmet (namespace) ||
|| options || Options || Om v?rdet synonymize ?r satt till true kommer lemmatiseringstj?nsten anropas f?r att f?rs?ka berika den lagrade noden med synonymer. ||

*Returv?rde*
_ResponseObject statuskod och ev. felmeddelande_


<br><br>
## updateVocabularyNode 

Uppdaterar inneh?llet i en vokabul?rnod. 

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| id || Identification || Objekt som identifierar anv?ndare och profil ||
|| requestId || String || Unik anrops-identifierare ||
|| node || Node || Den uppdaterade noden (med of?r?ndrat nodeId) ||
|| options || Options || Om v?rdet synonymize ?r satt till true kommer lemmatiseringstj?nsten anropas f?r att f?rs?ka berika den lagrade noden med synonymer. ||

*Returv?rde*
_ResponseObject statuskod och ev. felmeddelande_


<br><br>
## getNamespaceXML 

H?mtar den fulla strukturen f?r en namnrymd och presenterar detta som XML. <br>
Godk?nda namnrymder konfigureras i en properties-fil. Se  [ Bygginstruktioner ]  ( Bygginstruktioner )  f?r vidare konfiguration. 


*Inparametrar*

|| *Namn* || *Typ* || *F?rklaring* ||
|| id || Identification || Objekt som identifierar anv?ndare och profil ||
|| requestId || String || Unik anrops-identifierare ||
|| namespace || String || Identifierare f?r vilken namnrymd sitemap:en ska genereras f?r ||


*Returv?rde*
_XMLResponseObject inneh?llande svars-XML, statuskod och ev. felmeddelande _

<br><br>
## getLastChange 

Returnerar n?r n?got senast ?ndrades i apelon 


*Inparametrar*

|| *Namn* || *Typ* || *F?rklaring* ||
|| id || Identification || Objekt som identifierar anv?ndare och profil ||
|| requestId || String || Unik anrops-identifierare ||
|| namespace || String || Anger vilken namnrymd som tids?ndringen g?ller ||


*Returv?rde*
_LastChangeResponseObject inneh?llande tid, statuskod och ev. felmeddelande _