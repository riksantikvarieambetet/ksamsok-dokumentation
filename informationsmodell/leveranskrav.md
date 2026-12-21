# Leveranskrav till K-samsök


## Innehåll

- [1. Minimum Viable Object - obligatoriska attribut för leverans](#1-minimum-viable-object---obligatoriska-attribut-för-leverans)
    - [Persistenta objekt](#persistenta-objekt)
    - [Icke-persistenta objekt](#icke-persistenta-objekt)
    - [Referenser och länkar.](#referenser-och-länkar)
- [2. Proveniens](#2-proveniens)
    - [Introduktion](#introduktion)
    - [Krav på proveniens](#krav-på-proveniens)
    - [Fält i proveniensobjektet](#fält-i-proveniensobjektet)
    - [Proveniensobjektets id](#proveniensobjektets-id)
    - [Exempel: proveniens vid leverans](#exempel-proveniens-vid-leverans)
    - [Exempel: proveniens efter skördning](#exempel-proveniens-efter-skördning)
- [3. Rättighetsmärkning](#3-rättighetsmärkning)
    - [Introduktion](#introduktion-1)
    - [Metadata](#metadata)
    - [Media](#media)
    - [K-samsöks rättighetsmodell](#k-samsöks-rättighetsmodell)
- [4. Krav för vidareleverans till Europeana](#4-krav-för-vidareleverans-till-europeana)
- [5. Beskrivning av dataset](#5-beskrivning-av-dataset)

## 1. Minimum Viable Object - obligatoriska attribut för leverans

K-samsök har ett antal obligatoriska attribut för objekt för enhetlig hantering av data och för att möjliggöra aggregering till Europeana/det gemensamma europeiska dataområdet för kulturarv och andra dataportaler.

Där K-samsöks krav skilje sig från de kraven som Linked Art ställer, anges de i *kursiv*.

### Persistenta objekt

För följande typer som förekommer som **persistenta objekt**:

- Abstrakta objekt (`PropositionalObject`)
- Aktörer (`Group` eller `Person`)
- Begrepp (`Type`, `Material`, `Language`, `Currency`, eller `MeasurementUnit`)
- Digitala objekt (`DigitalObject`)
- Fysiska objekt (`HumanMadeObject`)
- Händelser (`Period`, `Event`, eller `Activity`)\*
- Motiv (`VisualItem`)
- Platser (`Place`)
- Samlingar och mängder (`Set`)
- Texter (`LinguisticObject`)

…gäller följande minimumattribut:

#### Tvingande
- `@context`
- `id` (URI)
- `type`
- *(Proveniens metadata: länk till källan, CC0, osv)*
- *`identified_by`* (ett namn/titel, eller id-nr)
- *För `LinguisticObject`: `language`*†
- *För `VisualItem` och `LinguisticObject`: `subject_to`* (rättighetsmärkning)
	- *(om rättighetmärkningen är InC, InC-Edu, eller CC BY \*) `possessed_by`*


#### Rekomenderade

- `_label`
- `classified_as`\*
- *`is_subject_of`* (description)

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad, och begränsar värdet med at leverera posten om den saknas. Den är dessutom tvingande, med minst en länk till en godkänd vokabulärpost, om man vill leverera vidare till Europeana. Om en händelse är av klassen `Event`, eller `Activity` och beskriver ett härkomst (till exempel att ett objekt skapas) eller byte av ägarskap, blir `classified_as` tvingande även då, inte bara rekommenderad. 

† Obs att när språket är okänd/oltalkt, attributet är ändå tvingande, men ska ta värdet [aat:300389645](https://vocab.getty.edu/aat/300389645).

### Icke-persistenta objekt

För följande typer som förekommer som **icke-persistenta objekt**:

- Händelser (`Activity`, `Dissolution`, `Death`, `Destruction`, `Encounter`, `Modification`, eller `Activity`)
- Rättighetsmärkning (`Right`)

…gäller följande minimumattribut:

#### Tvingande
- `type`

#### Rekomenderade

- `_label`
- `classified_as`\*
- `identified_by`

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad.

---

För följande typer som förekommer som **icke-persistenta objekt**:

- Mått (`Dimension`)
- Belopp (`MonetaryAmount`)

…gäller följande minimumattribut:

#### Tvingande

- `type`
- `value`
- `unit` (för `Dimension`)
- `currency`  (för `MonetaryAmount`)

#### Rekomenderade

- `_label`
- `classified_as`\*
- `identified_by`

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad.

---

För följande typer som förekommer som **icke-persistenta objekt**:

- Identifierare (`Identifier`)
- Namn (`Name`)
- Texter (`LinguisticObject`)

…gäller följande minimumattribut:

#### Tvingande

- `type`
- `content`
- *För `Name` och `LinguisticObject`: `language`*†

#### Rekomenderade

- `_label`
- `classified_as`\*
- `identified_by`

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad.

† Obs att när språket är okänd/oltalkt, attributet är ändå tvingande, men ska ta värdet [aat:300389645](https://vocab.getty.edu/aat/300389645).

---

För följande typer som förekommer som **icke-persistenta objekt**:

- Tidspann (`TimeSpan`)

…gäller följande minimumattribut:

#### Tvingande

- `type`

#### Rekomenderade

- `_label`
- `classified_as`\*
- `identified_by`
- `begin_of_the_begin` (ISO8601 date-time)
- `end_of_the_begin` (ISO8601 date-time)
- `end_of_the_end` (ISO8601 date-time)
- `begin_of_the_end` (ISO8601 date-time)

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad.

### Referenser och länkar.

För följande typer som förekommer som **länkar**:

- Digitala länkar (`VisualItem`, `LinguisticObject`)

…gäller följande minimumattribut:

#### Tvingande

- `type`
- För `VisualItem`: `digitally_shown_by`
- För `LinguisticObject`: `digitally_carried_by`
- *`subject_to`* (rättighetsmärkning)
	- *(om rättighetmärkningen är InC, InC-Edu, eller CC BY \*) `possessed_by`*

#### Rekomenderade

- För `LinguisticObject`: `language`

---

För följande typer som förekommer som **länkar**:

- Relationer (`AttributeAssignment`)

…gäller följande minimumattribut:

#### Tvingande
- `type`
- `assigned`

#### Rekomenderade

- `_label`
- `classified_as`\*
- `identified_by`

\* Obs att även om `classified_as` inte är tvingande hos Linked Art, den är *starkt* rekomenderad.

---

 För följande typer som förekommer som **referenser**:

- Referenser till begrepp  (`Type`, `Material`, `Language`, `Currency`, eller `MeasurementUnit`)
- Övriga Referenser

…gäller följande minimumattribut:

#### Tvingande

- `id` (URI)
- `type`

#### Rekomenderade

- `_label`


## 2. Proveniens

### Introduktion

Detta kapitel beskriver hur information om postens ursprung, licensiering och källsystem uttrycks i K-samsök. Proveniensinformationen gör det möjligt att spåra var en post kommer från, när källposten skapades eller ändrades och under vilka villkor metadatan får återanvändas.

Proveniensen anges i attributet `record_provenance`, som har ett `RecordProvenance`-objekt som värde. Termerna definieras i [K-samsöks `@context`](https://kulturarvsdata.se/resurser/linkedart/v1/raa.json), som därför måste finnas med i postens `@context` (se [JSON-LD context](postens_uppbyggnad.md#json-ld-context)).

👉 Komplett informationsmodell: [RecordProvenance](https://k2.kulturarvsdata.se/resurser/linkedart/v1/model/#class-record-provenance) och [SourceRecord](https://k2.kulturarvsdata.se/resurser/linkedart/v1/model/#class-source-record).

### Krav på proveniens

- **Alla persistenta objekt måste ha proveniens.** Varje objekt vars `id` är en [persistent URI](postens_uppbyggnad.md#introduktion-till-identiteter-i-k-samsök) ska ha ett `record_provenance`.
- **Icke-persistenta objekt och referenser ska inte ha proveniens.** Proveniens anges inte på [objekt utan persistent id](postens_uppbyggnad.md#identitet-för-icke-persistenta-objekt) och inte heller på [referenser](postens_uppbyggnad.md#3-referenser-till-andra-objekt) till andra objekt.

### Fält i proveniensobjektet

| Fält | Krav | Beskrivning |
|---|---|---|
| `id` | Obligatoriskt | Det beskrivna objektets `id` med path-segmentet `/prov` tillagt, se [nedan](#proveniensobjektets-id). |
| `type` | Obligatoriskt | Alltid `RecordProvenance`. |
| `license` | Obligatoriskt | Licensen för postens metadata. Värdet är alltid `http://creativecommons.org/publicdomain/zero/1.0/` (CC0), se [Rättighetsmärkning](#3-rättighetsmärkning). |
| `sourceRecord` | Obligatoriskt | Information om källposten i datapartnerns system, se nedan. |
| `provider` | Utelämnas vid leverans | Datapartnern som levererat posten. Läggs till av RAÄ vid skördning. |
| `ingestedAt` | Utelämnas vid leverans | Tidpunkten då posten lästes in i K-samsök. Läggs till av RAÄ vid skördning. |

`sourceRecord` är ett objekt av typen `SourceRecord` med följande fält:

| Fält | Krav | Beskrivning |
|---|---|---|
| `type` | Obligatoriskt | Alltid `SourceRecord`. |
| `url` | Obligatoriskt | Länk till källposten hos datapartnern. |
| `dateCreated` | Starkt rekommenderat | När *källposten* skapades i datapartnerns system. |
| `dateModified` | Starkt rekommenderat | När *källposten* senast ändrades i datapartnerns system. |

Observera att `dateCreated` och `dateModified` beskriver källposten, inte K-samsök-postens metadata och inte heller kulturarvsresursen som posten beskriver.

### Proveniensobjektets id

`RecordProvenance`-objektet har en förutsägbar identitet: det beskrivna objektets `id` med path-segmentet `/prov` tillagt. Om objektets `id` är `https://kulturarvsdata.se/exem/pel/abc` blir proveniensobjektets `id` således `https://kulturarvsdata.se/exem/pel/abc/prov`.

### Exempel: proveniens vid leverans

Följande exempel visar proveniensen så som datapartnern levererar den, med de obligatoriska fälten och de rekommenderade datumen.

```json
{
    ✂️ …
    "id" : "https://kulturarvsdata.se/exem/pel/abc",
    "type" : "HumanMadeObject",    
    ✂️ …
    "record_provenance" : {
        "id" : "https://kulturarvsdata.se/exem/pel/abc/prov",
        "type" : "RecordProvenance",
        "license" : "http://creativecommons.org/publicdomain/zero/1.0/",
        "sourceRecord" : {
            "type" : "SourceRecord",
            "url" :  "https://exempel.org/objekt#abc",
            "dateCreated" : "2021-02-03T00:00:00",
            "dateModified" : "2022-03-04T00:00:00"
        }
    }
    ✂️ …
}
```

Notera att attributnamnen följer [K-samsöks `@context`](https://kulturarvsdata.se/resurser/linkedart/v1/raa.json): `record_provenance` skrivs med understreck medan `sourceRecord`, `dateCreated`, `dateModified` och `ingestedAt` skrivs i camelCase.

### Exempel: proveniens efter skördning

Efter skördning har RAÄ lagt till `provider`, uttryckt som en [referens](postens_uppbyggnad.md#3-referenser-till-andra-objekt), och `ingestedAt`. Så här kan samma proveniens se ut i K-samsök. Dessa två fält ska alltså *inte* finnas med i leveransen.

```json
{
    ✂️ …
    "id" : "https://kulturarvsdata.se/exem/pel/abc",
    "type" : "HumanMadeObject",
    ✂️ …
    "record_provenance" : {
        "id" : "https://kulturarvsdata.se/exem/pel/abc/prov",
        "type" : "RecordProvenance",
        "license" : "http://creativecommons.org/publicdomain/zero/1.0/",
        "provider" : {
            "id" : "https://kulturarvsdata.se/exem",
            "type" : "Group",
            "_label" : "Referens till datapartnern som levererat posten"
        },
        "ingestedAt" : "2026-12-18T03:15:00",
        "sourceRecord" : {
            "type" : "SourceRecord",
            "url" :  "https://exempel.org/objekt#abc",
            "dateCreated" : "2021-02-03T00:00:00",
            "dateModified" : "2022-03-04T00:00:00"
        }
    }
    ✂️ …
}
```


## 3. Rättighetsmärkning

### Introduktion

All information som levereras till K-samsök ska vara försedd med tydlig information om rättigheter och användningsvillkor. Kapitlet beskriver hur licenser uttrycks för både metadata och informationsobjekt samt vilka rättighetsmärkningar som stöds inom K-samsöks rättighetsmodell. 

### Metadata

All metadata ska licensieras enligt [CC0 1.0 Universal](http://creativecommons.org/publicdomain/zero/1.0/).

I och med att sådana rättighetsmärkningar handlar om postens innehåll snarare än den kulturarvsresurs den beskriver, ligger den i [proveniensstycket](#2-proveniens), som beskriver just posten. Licensen anges som en URI-sträng i attributet `license` (som i K-samsöks `@context` motsvarar `schema:license`):

```
✂️…️
"record_provenance": {
   	"id": "https://kulturarvsdata.se/exem/pel/lic/prov",
   	"type": "RecordProvenance",
   	"license": "http://creativecommons.org/publicdomain/zero/1.0/",
   	✂️…️
}
✂️…️
```

### Media

All media ska ha en licensmärkning. K-samsök använder [Creative Commons](https://creativecommons.org/) och [Rights Statements](https://rightsstatements.org/) som godkända licenser enligt [K-samsöks rättighetsmodell](#k-samsöks-rättighetsmodell).

Detta förekommer inte på bäraren – den fysiska boken/bilden eller den digitala filen – utan på den abstrakta nivån för själva informationsobjektet, dvs `LinguisticObject` för text, `VisualItem` (motivet) för bilder, osv. Om man t.ex. har en digital bild med licensen CC BY beskrivs den som bärare för ett motiv, som i sin tur är föremål för (`subject_to`) en rättighet av typen CC BY:

```json
{
	✂️…️
	"id": "https://kulturarvsdata.se/exem/pel/motlic",
	"type": "DigitalObject",
	"_label": "Digitalt foto",
	"classified_as": [
		{
			"id": "http://vocab.getty.edu/aat/300215302",
			"type": "Type",
			"_label": "Digital Image"
		}
	],
	"format": "image/jpeg",
	"digitally_shows": [
		{
			"id": "https://kulturarvsdata.se/exem/pel/motlic/vi001",
			"type": "VisualItem",
			"_label": "Fotomotivet",
			"subject_to": [
				{
					"type": "Right",
					"identified_by": [
						{
							"type": "Name",
							"content": "CC BY"
						}
					],
					"classified_as": [
						{
							"id": "http://creativecommons.org/licenses/by/4.0/",
							"type": "Type",
							"_label": "CC BY 4.0"
						}
					]
				}
			],
			✂️…️
		}
	],
	✂️…️
}
```

### K-samsöks rättighetsmodell

#### De licenser/rättighetsmärkningar som finns i K-samsöks rättighetsmodell är:

##### Public Domain Mark

Public Domain Mark (PDM) är en icke juridiskt bindande märkning av material där upphovsrätten har gått ut eller där materialet inte skyddas av upphovsrätten. Märkningen är framtagen av Creative Commons.

URI: [http://creativecommons.org/publicdomain/mark/1.0/](http://creativecommons.org/publicdomain/mark/1.0/)


##### Creative Commons Zero (CC0)

Används om informationsförvaltaren vill avsäga sig alla rättigheter till objektet så att det får återanvändas utan restriktioner.

URI: [http://creativecommons.org/publicdomain/zero/1.0/](http://creativecommons.org/publicdomain/zero/1.0/) 

##### Creative Commons

En informationsförvaltare kan märka upp informationen med de sex Creative Commons licenserna där ”Creative Commons Attribution 4.0 International (CC BY 4.0)” är satt som standard. Läs mer om Creative Commons på [creativecommons.se](http://www.creativecommons.se). 

Licenserna är:

__Creative Commons Attribution 4.0 International (CC BY 4.0)__

Upphovsperson ska anges vid användning.

URI: [http://creativecommons.org/licenses/by/4.0/](http://creativecommons.org/licenses/by/4.0/) 

__Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)__

Upphovsperson ska anges vid användning, bearbetningar delas med samma villkor.

URI: [http://creativecommons.org/licenses/by-sa/4.0/](http://creativecommons.org/licenses/by-sa/4.0/)

__Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)__

Upphovsperson ska anges vid användning, objektet får inte bearbetas.

URI: [http://creativecommons.org/licenses/by-nd/4.0/](http://creativecommons.org/licenses/by-nd/4.0/)

__Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)__

Upphovsperson ska anges vid användning, ej kommersiell användning.

URI: [http://creativecommons.org/licenses/by-nc/4.0/](http://creativecommons.org/licenses/by-nc/4.0/)

__Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)__

Upphovsperson ska anges vid användning, ej kommersiell användning, bearbetningar delas med samma villkor.

URI: [http://creativecommons.org/licenses/by-nc-sa/4.0/](http://creativecommons.org/licenses/by-nc-sa/4.0/)

__Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)__

Upphovsperson ska anges vid användning, ej kommersiell användning, objektet får inte bearbetas.

URI: [http://creativecommons.org/licenses/by-nc-nd/4.0/](http://creativecommons.org/licenses/by-nc-nd/4.0/)

Vill du använda en äldre version än 4.0 går det bra att ange URI:n till den versionen på samma sätt, t.ex. `http://creativecommons.org/licenses/by/3.0/`.

##### Förbehållna rättigheter
Det finns även en möjlighet att leverera metadata om objekt som är helt skyddade av upphovsrätten, med hjälp av RightsStatements.org-licenser. Dessa märks på följande sätt:

__In Copyright (InC)__

Objektet är upphovsrättsskyddat.

URI: [http://rightsstatements.org/vocab/InC/1.0/](http://rightsstatements.org/vocab/InC/1.0/)

__In Copyright – EU Orphan Work (InC-OW-EU)__

Herrelöst verk: objektet är upphovsrättsskyddat, men upphovspersonen är okänd. Obs att för att tillämpa den här licensen ska objektet ha registrerats hos EUIPOs Orphan Works Database genom Patent- och registreringsverket; besök PRVs hemsida för mer information.

URI: [http://rightsstatements.org/vocab/InC-OW-EU/1.0/](http://rightsstatements.org/vocab/InC-OW-EU/1.0/)

__In Copyright – Educational Use Permitted (InC-EDU)__

Objektet är upphovsrättsskyddat, men licensen tillåter bruk inom utbildningssammanhang.

URI: [http://rightsstatements.org/vocab/InC-EDU/1.0/](http://rightsstatements.org/vocab/InC-EDU/1.0/)


## 4. Krav för vidareleverans till Europeana

- `id` (URI)
- `identified_by`
- `type`
- `classified_as` *(obs rekommenderad men ej tvingande hos Linked Art/K-samsök i dagsläget; dock tvingande för Europeana)*
- proveniensmetadata: länk till källan, CC0 osv
- Publisher/Dataprovider – fylls i automatiskt vid skördning
- Description *(obs rekommenderad men ej tvingande hos Linked Art/K-samsök i dagsläget)*
- Updated *(hos källan – ur proveniensmetadata)*
- Harvested date *(autogenereras vid skördning – ur proveniensmetadata)*
- subject_to *(för visual/linguistic items)*
- isShownAt *(länk till källan – ur proveniensmetadata)*
- isShownBy *(visualised_by för visual/linguistic items)*
- edm:provider (K-samsök) (autogenereras i EDM-mappningen)
- language (för texter)

#### Rekommenderade

- Creator **(hos Linked Art en creation event där en person har varit delaktig)**
- Owner **(hos Linked Art en current owner eller transfer of custody)**
- Keywords **(helst länkar)**
- Inventory number **(identified_by number med classified as)**
- Alternative title **(identified_by name med classified as)**
- isPartOf 
- isNextInSequence *(???)*

## 5. Beskrivning av dataset

K-samsök levererar metadata till bl a det gemensamma europeiska dataområdet för kulturarv (Europeana), [Sveriges dataportal](https://www.dataportal.se/) och [European data](https://data.europa.eu/). För att datamängderna som levereras ska vara hittbara för användare krävs information om deras innehåll och proveniens. Beskrivningen är baserad på DCAT-AP SE.

Dataset beskrivs i administratörsportalen. Dokumentation för den är under uppbyggnad. 
