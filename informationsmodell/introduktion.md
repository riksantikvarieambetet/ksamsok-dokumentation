# Introduktion

K-samsök är den nationella samsökstjänsten för kulturarvsdata. Tjänsten aggregerar och exponerar endast metadata. 

## Innehåll

- [Scope och dataflöde](#scope-och-dataflöde)
- [Begrepp](#begrepp)
- [Grundläggande principer](#grundläggande-principer)
- [Fortsatt läsning](#fortsatt-läsning)

## Scope och dataflöde

All data som ingår i K-samsök förvaltas i egna samlingsförvaltningssystem av kulturarvsinstitutioner runtom i landet.

Dataflödet i K-samsök ser ut så här: 

Källsystem (exempelvis en museidatabas) → Konvertering till K-samsöks datamodell → Exponering via API → Skördning av K-samsök → Bearbetning av K-samsök → Importering i K-samsöks kunskapsgraf → Exponering via flera API

K-samsök uppdaterades till en helt ny tjänst, inklusive ny datamodell, under 2026. 
Denna dokumentation beskriver den nya versionen av K-samsök, den äldre tjänsten kommer att avvecklas över tid. 

## Begrepp

- **Post**: beskrivningen av en företeelse i JSON-LD enligt datamodellen. 
- **Objekt**: varje avgränsad del av en post som definieras med en **type**. Exempelvis namn, tidsspann, mått etc. Kan vara persistent (ha en URI som **id**) eller icke-persistent (saknar sådan). Motsvaras av en nod i grafen.  
- **Resurs**: den företeelse i verkligheten som i K-samsök pekas ut med en URI. Kan vara ett föremål, en lämning, ett begrepp, en plats eller en person.  
- **Klass**: en typ i datamodellen, exempelvis **HumanMadeObject** eller **Person**. 
- **Entitet**: en instans av en klass i datamodellen. 
- **Nod**: en punkt i kunskapsgrafen som kopplas samman med andra noder och beskrivs med attribut. 
- **Attribut**: en egenskap hos ett objekt. Värdet kan vara antingen ett annat objekt (en relation, exempelvis **member_of**) eller ett enkelt värde som en text eller ett tal (exempelvis **content**).
- **Rotobjekt**: det yttersta objektet i en post, det som beskriver resursen. Rotobjektet har ett persistent **id** och inleds med **@context**. Övriga objekt i posten ligger nästlade under det.  



## Grundläggande principer

#### All metadata måste ha licens CC0

För att medverka i K-samsök behöver all metadata vara licenssatt med CC0. Hänvisade mediafiler kan ha andra licenser. 

#### K-samsök bygger på Linked Art

Linked Art är en tillämpningsprofil (application profile) av den sektorsövergripande ontologin CIDOC CRM. K-samsök har valt att tillämpa Linked Art som grundmodell för att underlätta internationell interoperabilitet. 

#### Objekt identifieras med URI:er

Varje persistent objekt i K-samsök (se [Identitet](postens_uppbyggnad.md#introduktion-till-identiteter-i-k-samsök)) har en beständig URI som unik identifierare. Objektet ska alltid vara nåbart via internet. 

#### Objekt kan bestå av endast metadata

Ett objekt behöver inte vara bärare av en mediafil utan kan bestå av endast metadata. Ett objekt kan vara en abstrakt företeelse. 

#### K-samsök är en kunskapsgraf

K-samsök samlar objekt och relationer mellan dem i en kunskapsgraf. Relationer kan peka på objekt både inom och utanför grafen. 

#### Persistenta objekt kan återanvändas över organisationsgränser

Inom K-samsök ska data inte betraktas som lokal, utan satt i relation med annan data. Det innebär att hänvisningar till andra objekt även utanför den egna organisationen är möjlig och uppmuntrad. 

#### Lokala termer ska ersättas med gemensamma vokabulärer i största möjliga mån

Den viktigaste faktorn för att utveckla data inom K-samsök är att använda gemensamma termer. Det stärker kontext, gör datan rikare och ökar precisionen. 

## Fortsatt läsning

- [Informationsmodellen](informationsmodell.md) – översikt över avsnitten
- [Postens uppbyggnad](postens_uppbyggnad.md)
- [Leveranskrav](leveranskrav.md)
- [Mappning och klassificering](mappning.md)


