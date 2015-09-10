
1. Instruktioner f?r att bygga

# Bygginstruktioner 
Checka ut k?llkoden

I projektet KeywordService-svc, skapa filen keywordservice-svc.properties i src/main/resources
Den ska inneh?lla fem properties f?r metadatatj?nsten:

    1.  Apelon connection details
    taxonomyservice.host=
    taxonomyservice.port=
    taxonomyservice.username=
    taxonomyservice.password=
    1.  A comma separated list of namespaces we wish to expose to the routine getNamespaceXML(..). 
    taxonomyservice.allowedNamespaces=
    
Fyll den med dina login-uppgifter till Apelon.
Skapa en likadan fil i VocabularyService-svc men d?p den till vocabularyservice-svc.properties.

Skapa en databas f?r UserProfileService. I det h?r exemplet har vi anv?nt en Derby-databas som vi d?pt till metaservice. Den k?r p? port 1527. S?tt upp den som en dataSource i Tomcat, genom att ?ppna conf/context.xml och l?gg till f?ljande:

    <Resource name#"jdbc/MetaServiceDB" auth"Container" type="javax.sql.DataSource"
                   maxActive#"100" maxIdle"30" maxWait="10000"
                   username#"username" password"password" driverClassName="org.apache.derby.jdbc.ClientDriver"
                   url="jdbc:derby://localhost:1527/metaservice"/>
    
?ndra username,password,driverClassName och url f?r att passa din installation.
L?gg till jdbc-drivrutinen f?r databasen i tomcats lib-katalog. F?r Derby anv?nds derbyclient.jar


## S?kprofiler 
Om s?kprofiler anv?nds ska dessa definieras i b?de keywordservice och vocabularyservice i respective svc projekt. Exempelfiler enligt nedan: 

searchprofiles-config.xml

    <bean id#"searchProfile.vgr" class"se.vgregion.metaservice.keywordservice.domain.SearchProfile">
            <!-- profileId defined in searchprofiles.properties -->
            <property name#"profileId" value"${vgr.profileid}" />
            <property name="searchableNamespaces">
                <set>
                    <value>VGR</value>
                </set>
            </property>
            <property name="writeableNamespaces">
                <set>
                    <value>VGR</value>
                </set>
            </property>
            <property name="blackList">
                <bean class="se.vgregion.metaservice.keywordservice.domain.NodePath">
                    <property name#"path" value"VGR/Blacklist" />
                </bean>
            </property>
            <property name="whiteList">
                <bean class="se.vgregion.metaservice.keywordservice.domain.NodePath">
                    <property name#"path" value"VGR/Whitelist" />
                </bean>
            </property>
            <property name="reviewList">
                <bean class="se.vgregion.metaservice.keywordservice.domain.NodePath">
                    <property name#"path" value"VGR/Reviewlist" />
                </bean>
            </property>
        </bean>
    

searchprofiles.config

    vgr.profileid=hard_to_guess_profileId
    


# Lemmatisering 
VocabularyService anv?nder sig av en tj?nst f?r att lemmatisera ord. Denna kr?ver en att en propertes-fil finns tillg?nglig i resources-mappen f?r svc-projektet; lemmatisation.properties:


    
    1.  The URL to where the lemmatisation service is located.
    1. 
    lemmatisation.baseurl=http://localhost:8080/MetaService-LemmatisationService-module-intsvc
    
    

N?r lemmatiseringstj?nsten k?rs p? en linux server s? m?ste text-filen "saldo.txt" manuellt kopieras till "classes"-mappen. Filen finns tillg?nglig som default som en dependency till svc-projektet. 


# Instruktioner f?r SitemapGenerator 
SitemapGenerator ?r en standalone applikation i metaservice projektet. Applikationen genererar en sitemap f?r varje angiven namnrymd. Rekomenderad k?rning ?r att applikationen startas via en enkel .bat fil, schemalagd enligt operativsystemet inbyggda schemal?ggninigresurser. 


N?r projektet byggs ska _sitemapgenerator.properties_ fr?n resource mappen uppdateras:


    1.  Directory to store the sitemaps in, e.g., C:\\sitemaps\ for windows or /var/sitemaps/ for linux
    1.  Must be slash ('/') terminated
    sitemapgenerator.sitemapLocation=C:\\my_sitemaps\
    
    1.  The static requestId to use when sitemapgenerator invokes metaservice.vocabularyservice.getVocabulary.
    sitemapgenerator.requestId=sitemapGenerator
    
    1.  The base location used as prefix to each node when generating the url property of the sitemap. 
    1.  Must be slash ('/') terminated
    sitemapgenerator.sitePrefix=http://localhost:8081/dtstreebrowser/
    

D?refter beh?r _pom.xml_-filen i applications mappen uppdateras: 

       [ ... ]  ( ... ) 
    
      <wsdlUrl>
       <!-- Update the location host to where the VocabularyService is actually deployed -->
       ![](http://localhost:8080/MetaService-VocabularyService-module-intsvc-1.0-SNAPSHOT/VocabularyService?wsdl)
      </wsdlUrl>
    
       [ ... ]  ( ... ) 
    

N?r projektet byggs skapas en zip-fil. Packa upp zipfilen d?r den ska k?ras och anropa batscriptet som f?ljer med f?r att skapa en sitemap. F?r att v?lja vilka namnrymder som ska exponeras s? g?rs detta via att redigera bat-skriptet i en texteditor. 