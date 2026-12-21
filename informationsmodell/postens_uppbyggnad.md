# Postens uppbyggnad i K-samsök

## Innehåll

- [1. Serialiseringsformat](#1-serialiseringsformat)
    - [JSON-LD context](#json-ld-context)
    - [Profiler vid skördning och konsumtion](#profiler-vid-skördning-och-konsumtion)
- [2. Identitet](#2-identitet)
    - [Introduktion till identiteter i K-samsök](#introduktion-till-identiteter-i-k-samsök)
    - [Identitet för Kulturarvsdata-objekt](#identitet-för-kulturarvsdata-objekt)
    - [Identitet för andra persistenta objekt](#identitet-för-andra-persistenta-objekt)
    - [Identitet för icke-persistenta objekt](#identitet-för-icke-persistenta-objekt)
- [3. Referenser till andra objekt](#3-referenser-till-andra-objekt)
- [4. Länk till källan](#4-länk-till-källan)
    - [Postens URL](#postens-url)
    - [Postens övriga identifierare](#postens-övriga-identifierare)
    - [Objektets övriga identifierare](#objektets-övriga-identifierare)

## 1. Serialiseringsformat

Detta kapitel beskriver hur information uttrycks tekniskt vid utbyte med K-samsök. För att förstå övriga kapitel behöver man känna till att JSON-LD är det primära formatet och att informationsmodellen bygger på Linked Art.

Huvudserialiseringsformatet för poster in och ut hos K-samsök är **[JSON-LD](https://json-ld.org/)**. Ett [OpenAPI-schema](../api/index.md#maskinläsbara-specifikationer) och ett JSON Schema-paket definierar dokumentstrukturen för kompatibilitet med generiska JSON-ramverk.

Vid konsumtion av data från K-samsök kan i framtiden även andra anpassade svarsformat förekomma hos utdata, beroende på vilket API man anropar. __Nuvarande dokumentation beskriver främst leverans, inte konsumtion av data.__ 

### JSON-LD context

Rot-JSON-LD objekten ska innehålla både [Linked Arts `@context`](https://linked.art/ns/v1/linked-art.json) och [K-samsöks `@context`](https://kulturarvsdata.se/resurser/linkedart/v1/raa.json). Det betyder att det första fältet i varje rotobjekt alltid ser ut så här: 

```json
{
    "@context": [
      "https://linked.art/ns/v1/linked-art.json",
      "https://kulturarvsdata.se/resurser/linkedart/v1/raa.json"
    ]
    ✂️ …
}
```

Nestade objekt (icke-rotobjekt) behöver inte innehålla `@context`-fältet under förutsättningen att objektet inte introducerar termdefinitioner bortom de som ingår i de två ovanstående kontexterna.

Obs att medan JSON-LD tillåter att `@context` kan förekomma som en http-header ("out of band"), kräver K-samsök för både in- och utdata att `@context` explicit anges i dokumentinnehållet.


### Profiler vid skördning och konsumtion

Vid skördning begär K-samsök poster enligt K-samsöks egen profil, [`https://kulturarvsdata.se/resurser/linkedart/v1/profile`](https://k2.kulturarvsdata.se/resurser/linkedart/v1/profile). Profilen omfattar den här informationsmodellen, inklusive RAÄ:s tillägg och [kortformer](mappning.md#4-kortformer). Data som hämtas ut från K-samsök följer i stället den generiska Linked Art-profilen och innehåller inga kortformer.

Hur profilerna anges och förhandlas i HTTP-anropen beskrivs i [skördningsspecifikationen](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#representation_profiles).


## 2. Identitet

### Introduktion till identiteter i K-samsök

I K-samsök skiljer vi när det gäller objekts natur och livscykel mellan två huvudsakliga objektstyper: 

- **Persistent objekt**: ett objekt vars id är en upplösningsbar URI. Utfärdaren av den givna URI:n ansvarar för att URI:n är stabil, permanent och beständig över tid, samt att en upplösning av URI:n ger ett meningsfullt svar.

__Exempel:__ fysiska eller digitala objekt/föremål, händelser och aktiviteter, motiv och texter, platser, samlingar, abstrakta företeelser, personer och grupper, begrepp

- **Icke-persistent** (eller 'anonymt') **objekt**: ett objekt som saknar id, eller inte har en URI som id. Inga krav eller förväntningar finns på sådana objekt gällande beständighet.

__Exempel:__ en företeelse som endast har relevans för ETT objekt och som ingen annan behöver hänvisa till. Det kan vara tidpunkten för när ett objekt skapades. 

#### Undertyper till persistenta objekt

De persistenta objekten i sin tur indelas inom K-samsök i två undertyper:

- **Kulturarvsdata-objekt**: Objekt med persistenta URI:er vars domän är `kulturarvsdata.se`. Se [Identitet för Kulturarvsdata-objekt](#identitet-för-kulturarvsdata-objekt) nedan. 
- **Andra persistenta objekt**: Objekt med persistenta URI:er som ligger utanför kulturarvsdata-domänen. Se [Identitet för andra persistenta objekt](#identitet-för-andra-persistenta-objekt) nedan. 

### Identitet för Kulturarvsdata-objekt

Varje kulturarvsresurs som tillhandahålls av en datapartner för skördning till K-samsök tilldelas en persistent kulturarvsdata-URI. 

Kulturarvsdata-URI:er för skördade resurser har följande struktur:
- URI:ns `scheme` är alltid `https`
- URI:ns `domain` är alltid `kulturarvsdata.se`
- URI:n innehåller tre path-segment: 
   1) datapartnerns id i gemener
   2) datasetets id i gemener
   3) resursens id

Givet en datapartner med id `exem` och ett dataset med id `pel` och en resurs med id `abc` blir kulturarvsdata-URI:n således `https://kulturarvsdata.se/exem/pel/abc`

Datapartnern skapar kulturarvsdata-URI:erna enligt ovanstående mönster när ett dataset förbereds för skördning. URI:erna finns alltså med i datasetet när det skördas. Datapartnern använder konsekvent det datapartner-id och dataset-id som tilldelats av RAÄ (dessa finns att tillgå i K-samsök 2:s administrativa gränssnitt). 

Notera: vi rekommenderar starkt att använda endast så kallade "URI-safe" bokstäver (`^[a-zA-Z0-9_-]*$`) i resursens id-segment, det vill säga att id:t är begränsat till a–z, A–Z, siffror, understreck och bindestreck.   

### Identitet för andra persistenta objekt

K-samsök 2 tolkar alla objekt vars id:n är `http`- eller `https`-URI:er som persistenta. Vid sidan av de kulturarvsdata-URI:er som tilldelas de skördade resurserna förekommer naturligt även referenser till andra persistenta URI:er som ligger utanför kulturarvsdatadomänen. I de flesta fall är dessa URI:er referenser till andra LOD (Linked Open Data) resurser som tillgängliggörs av andra aktörer, till exempel Kungliga Biblioteket, Getty och Wikidata. 

### Identitet för icke-persistenta objekt

Eftersom K-samsök 2 tolkar alla objekt vars id:n är `http`- eller `https`-URI:er som persistenta, indikeras ett objekt som icke-persistent genom att helt utelämna id-fältet på objektet, eller genom att ange en godtycklig sträng som inte börjar med `http`- eller `https` som dess värde. Rekommendationen är att utelämna `id` helt. Om ett id ändå behövs (t.ex. för att kunna referera till samma nod flera gånger inom en post) bör det anges som en blank node-identifierare med prefixet `_:`, eftersom en godtycklig sträng annars riskerar att tolkas som en relativ URI av JSON-LD-processorer.


## 3. Referenser till andra objekt

En *referens* är den av Linked Art [definierade](https://linked.art/api/1.0/shared/reference/), och av RAÄ föreskrivna, metoden för att referera ("länka") till andra objekt utan att behöva ange det refererade objektets innehåll i sin helhet. Ett objekt tolkas som en referens om det endast innehåller attributen `id` och `type`, samt valfritt även `_label`, `equivalent` och `notation`.

Nedan exempel visar hur en referens används för att ange att ett objekt ingår i en samling. 

```json
{
    "id" : "https://kulturarvsdata.se/exem/pel/abc",
    "type" : "HumanMadeObject",    
    ✂️ …
    "member_of" : {
        "id" : "https://kulturarvsdata.se/exem/pel/samlingen",
        "type" : "Set",
        "_label": "Referens till samlingen som abc ingår i"
    }
    ✂️ …
}
```


## 4. Länk till källan

### Postens URL

URL:n för posten hos källan är obligatoriskt, och anges som en del av proveniensdatat, som värde på egenskapen `url` i fältet `sourceRecord`.

Se även [Proveniens](leveranskrav.md#2-proveniens).

Det är i normalfallet även bra att ange URL:n för källposten i relation till objektet, som Linked Art. Detta anges i så fall som en `LinguisticObject` som objektet är `subject_of`:

```json
{
    ✂️ …
    "id" : "https://kulturarvsdata.se/exem/pel/abc",
    "type" : "HumanMadeObject",
    ✂️ …
    "subject_of": [
        {
            "type": "LinguisticObject",
            "digitally_carried_by": [
                {
                    "type": "DigitalObject",
                    "classified_as": [
                        {
                            "id": "http://vocab.getty.edu/aat/300264578",
                            "type": "Type",
                            "_label": "Webbsida"
                        }
                    ],
                    "format": "text/html",
                    "access_point": [
                        {
                            "id": "https://exempel.org/objekt/abc/about",
                            "type": "DigitalObject"
                        }
                    ]
                }
            ]
        }
  ]
    ✂️ …
}

```

### Postens övriga identifierare

Själva posten kanske har ytterligare persistenta identifierare i form av URI:er utanför K-samsök och kulturarvsdata.se-domänen.

#### URI:er

Har posten redan en aktuell persistent URI, kan detta anges inom `sourceRecord` som `sameAs`. Värdet kan vara samma som för `url`, om denna URL även är postens persistenta identifieraren. I normalfallet blir detta en http:- eller https:- URI, men övriga URI-schemor såsom urn: eller doi: är också tillåtna här.

#### Utgånga URI:er

Har posten haft en eller fler identifierare som av någon anledning blivit ersatt av den aktuella URI:n, kan dessa anges inom `sourceRecord` som `replaces`. Obs att detta är tvingade om posten ersätter en äldre K-samsök-post på kulturarvsdata.se.

### Objektets övriga identifierare

#### URI:er

Har objektet redan en aktuell persistent URI, kan detta anges som `equivalent`:

```json
{
    ✂️ …
    "id" : "https://kulturarvsdata.se/exem/pel/abc",
    "type" : "HumanMadeObject",
    ✂️ …
    "equivalent": [
        {
            "id": "https://exempel.org/objekt/abc",
            "type": "HumanMadeObject"
        }
    ]
    ✂️ …
}

```

I normalfallet blir detta en http:- eller https:- URI, men övriga URI-schemor såsom urn: eller doi: är också tillåtna här.

#### Utgånga URI:er

Har objektet haft en eller fler identifierare som av någon anledning blivit ersatt av den aktuella URI:n, kan dessa anges som `replaces`. Obs att detta är tvingade om posten ersätter en äldre K-samsök-post på kulturarvsdata.se.

