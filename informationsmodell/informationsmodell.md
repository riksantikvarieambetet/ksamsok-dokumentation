# Informationsmodell för K-samsök

Denna sektion beskriver informationsmodellen för K-samsök och de principer som styr hur information struktureras, identifieras, klassificeras och utbyts inom tjänsten. Dokumenten riktar sig främst till utvecklare och informationsförvaltare inom kulturarvsområdet. 

Dokumentationen sammanfattar de krav, mönster och rekommendationer som gäller för datamodellen, inklusive identitet, proveniens, rättighetsmärkning, klassificering och användning av vokabulärer.

Syftet är att ge en sammanhållen beskrivning av hur information uttrycks i K-samsök samt vilka minimikrav som gäller för interoperabilitet och vidareleverans.

## Introduktion

K-samsöks informationmodell är baserad på [LinkedArt](https://linked.art/), en länkad öppen data-modell för att beskriva kulturarv. LinkedArt är en anpassning av CIDOC-CRM, vilket gör den interoperabel med många andra resurser. Som namnet antyder är LinkedArt främst utvecklad för att beskriva konst men också arkiv- och bibliografiskt material. Då K-samsök även innehåller annat material, ex. fornlämningar, bygger vi även ut modellen på relevanta områden. K-samsök, iom att det är en aggregator, kräver även information om själva posten och dess proveniens, som anges separat och utanför Linked Art modellen.

## Innehåll

Dokumentationen för informationsmodellen är uppbyggd i tre avsnitt.

### Postens uppbyggnad

Grundläggande information om hur en post i K-samsök formateras, bland annat avseende serialiseringsformat, identitet, referenser med mera. 
Starta här för att förstå grunderna i tjänsten. 

#### Avsnittet innehåller

Läs avsnittet: [Postens uppbyggnad i K-samsök](postens_uppbyggnad.md)

- [1. Serialiseringsformat](postens_uppbyggnad.md#1-serialiseringsformat)
    - [JSON-LD context](postens_uppbyggnad.md#json-ld-context)
    - [Profiler vid skördning och konsumtion](postens_uppbyggnad.md#profiler-vid-skördning-och-konsumtion)
- [2. Identitet](postens_uppbyggnad.md#2-identitet)
    - [Introduktion till identiteter i K-samsök](postens_uppbyggnad.md#introduktion-till-identiteter-i-k-samsök)
    - [Identitet för Kulturarvsdata-objekt](postens_uppbyggnad.md#identitet-för-kulturarvsdata-objekt)
    - [Identitet för andra persistenta objekt](postens_uppbyggnad.md#identitet-för-andra-persistenta-objekt)
    - [Identitet för icke-persistenta objekt](postens_uppbyggnad.md#identitet-för-icke-persistenta-objekt)
- [3. Referenser till andra objekt](postens_uppbyggnad.md#3-referenser-till-andra-objekt)
- [4. Länk till källan](postens_uppbyggnad.md#4-länk-till-källan)
    - [Postens URL](postens_uppbyggnad.md#postens-url)
    - [Postens övriga identifierare](postens_uppbyggnad.md#postens-övriga-identifierare)
    - [Objektets övriga identifierare](postens_uppbyggnad.md#objektets-övriga-identifierare)

### Leveranskrav

Här beskrivs kraven för att kunna leverera data till K-samsök samt för vidareleverans till Europeana. 

#### Avsnittet innehåller

Läs avsnittet: [Leveranskrav till K-samsök](leveranskrav.md)

- [1. Minimum Viable Object - obligatoriska attribut för leverans](leveranskrav.md#1-minimum-viable-object---obligatoriska-attribut-för-leverans)
    - [Persistenta objekt](leveranskrav.md#persistenta-objekt)
    - [Icke-persistenta objekt](leveranskrav.md#icke-persistenta-objekt)
    - [Referenser och länkar.](leveranskrav.md#referenser-och-länkar)
- [2. Proveniens](leveranskrav.md#2-proveniens)
    - [Introduktion](leveranskrav.md#introduktion)
    - [Krav på proveniens](leveranskrav.md#krav-på-proveniens)
    - [Fält i proveniensobjektet](leveranskrav.md#fält-i-proveniensobjektet)
    - [Proveniensobjektets id](leveranskrav.md#proveniensobjektets-id)
    - [Exempel: proveniens vid leverans](leveranskrav.md#exempel-proveniens-vid-leverans)
    - [Exempel: proveniens efter skördning](leveranskrav.md#exempel-proveniens-efter-skördning)
- [3. Rättighetsmärkning](leveranskrav.md#3-rättighetsmärkning)
    - [Introduktion](leveranskrav.md#introduktion-1)
    - [Metadata](leveranskrav.md#metadata)
    - [Media](leveranskrav.md#media)
    - [K-samsöks rättighetsmodell](leveranskrav.md#k-samsöks-rättighetsmodell)
- [4. Krav för vidareleverans till Europeana](leveranskrav.md#4-krav-för-vidareleverans-till-europeana)
- [5. Beskrivning av dataset](leveranskrav.md#5-beskrivning-av-dataset)

### Mappning och klassificering

Det här avsnittet hjälper dig att uttrycka hur befintlig data kan uttryckas enligt K-samsöks datamodell, samt hur du utvecklar innehållet. 
Det här avsnittet lämpar sig att återvända till för referens.

#### Avsnittet innehåller

Läs avsnittet: [Mappning och klassificering](mappning.md)

- [1. Vanligt förekommande mönster i mappningen](mappning.md#1-vanligt-förekommande-mönster-i-mappningen)
    - [Namn](mappning.md#namn)
    - [Identifierare](mappning.md#identifierare)
    - [Beskrivningar](mappning.md#beskrivningar)
    - [Exempel](mappning.md#exempel)
- [2. Klassificering](mappning.md#2-klassificering)
    - [Mappnings- och leveranskrav](mappning.md#mappnings--och-leveranskrav)
- [3. Rekommenderade vokabulärer](mappning.md#3-rekommenderade-vokabulärer)
    - [Introduktion](mappning.md#introduktion)
    - [K-samsöks krav på vokabulärer](mappning.md#k-samsöks-krav-på-vokabulärer)
    - [Rekommenderade vokabulärer i K-samsök](mappning.md#rekommenderade-vokabulärer-i-k-samsök)
- [4. Kortformer](mappning.md#4-kortformer)
