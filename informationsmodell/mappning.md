# Mappning och klassificering

## Innehåll

- [1. Vanligt förekommande mönster i mappningen](#1-vanligt-förekommande-mönster-i-mappningen)
    - [Namn](#namn)
    - [Identifierare](#identifierare)
    - [Beskrivningar](#beskrivningar)
    - [Exempel](#exempel)
- [2. Klassificering](#2-klassificering)
    - [Mappnings- och leveranskrav](#mappnings--och-leveranskrav)
- [3. Rekommenderade vokabulärer](#3-rekommenderade-vokabulärer)
    - [Introduktion](#introduktion)
    - [K-samsöks krav på vokabulärer](#k-samsöks-krav-på-vokabulärer)
    - [Rekommenderade vokabulärer i K-samsök](#rekommenderade-vokabulärer-i-k-samsök)
- [4. Kortformer](#4-kortformer)

## 1. Vanligt förekommande mönster i mappningen

Några vanligt förekommande mönster är att kulturarvsresurser har namn eller id-nummer de refereras till med, att verk har titlar, och beskrivande texter. Namn, titlar och identifierare förekommer som värden på attributet `identified_by`; beskrivande texter uttrycks som egna textobjekt (se [Beskrivningar](#beskrivningar) nedan). Det är i många fall ett krav att något värde för `identified_by` ska förekomma – antingen ett namn eller en identifierare.

### Namn

Kulturarvsresurser – och andra företeelser! – kan identifieras av namn eller titlar. De har `"type": "Name"`, och något passande `classified_as`, oftast `aat:300404670` för det primära namnet eller titeln på ett verk. Övriga vanliga klassifikationer är:

- `aat:300404670` – primära namn
- `aat:300404669` – visningsnamn
- `aat:300451544` – sorteringsnamn
- `aat:300264273` – alternativa namn
- `aat:300404651` – förnamn på en person
- `aat:300404654` – mellannamn på en person
- `aat:300404652` – efternamn på en person
- `aat:300435719` – f.d. namn
- `aat:300417194` – översatt titel
- `aat:300312006` – underrubrik
- `aat:300404664` – alias
- `aat:300404657` – pseudonym

Namn ska ha ett tillhörande `language`-attribut som anger språket.

K-samsök ställer krav på, att antingen ett primärt namn eller identifierare *måste* anges med `identified_by` för persistenta objekt. I regel ska bara *ett* primärt namn förekomma per språk.

Se även [kortformer](#4-kortformer): det primära namnet kan anges förenklat med `_primaryName`.

### Identifierare

Identifierare funkar på samma sätt som namn, fast primärt icke-lexikala sådana, som t.ex. ett accessionsnummer eller lämningsnummer. De har `"type": "Identifier"`, och något passande `classified_as`. Vanliga klassifikationer är:

- `aat:300312355` – accessionsnummer
- `aat:300435704` – systemnummer; ett autogenererat nummer från t.ex. ett samlingsförvaltningssystem
- `aat:300404621` – lokalt nummer; ett nummer tilldelat av institutionen som är varken accessionsnummer eller systemnummer
- `aat:300311706` – hyllsignum (call number); en identifierare för var ett objekt är fysiskt placerat i samlingen

K-samsök ställer krav på, att antingen ett primärt namn eller identifierare *måste* anges med `identified_by` för persistenta objekt.

### Beskrivningar

#### `_label`

`_label` (`rdfs:label`) är i flera fall ett krav och annars ett starkt rekommenderat attribut på många noder. Syftet med `_label` är att ge en utvecklare som jobbar med datat ett tecken på vad den aktuella noden handlar om, ofta i fall där något annat namnliknande attribut saknas. Värdet på `_label` ska dock *inte* visas eller synas för slutanvändare på en applikation, webbsida, eller dylikt – den är enbart till för de som granskar datat, som vägledning, inte som innehåll att presenteras.

#### Fritext beskrivning



### Exempel

I följande exempel beskrivs ett föremål som har både ett namn och en identifierare – bägge två som värde för attributet `identified_by` – och en kort beskrivande text på `referred_to_by`. Beskrivningen motsvarar den expanderade formen av kortformen `_description`:

```json
{
	"@context": [
		"https://linked.art/ns/v1/linked-art.json",
		"https://kulturarvsdata.se/resurser/linkedart/v1/raa.json"
	],
	"id": "https://kulturarvsdata.se/exem/pel/figur",
	"type": "HumanMadeObject",
	"_label": "Arumbayafetisch",
	"classified_as": [
		{
			"id": "http://vocab.getty.edu/aat/300047498",
			"type": "Type",
			"_label": "Fetischfigurer"
		}
	],
	"referred_to_by": [
		{
			"type": "LinguisticObject",
			"_label": "beskrivande anteckning",
			"content": "Fetischfigur av Arumbayafolket från Sydamerika. Ena örat är sönderslaget.",
			"classified_as": [
				{
					"id": "http://vocab.getty.edu/aat/300435416",
					"type": "Type",
					"_label": "descriptive note"
				}
			],
			"language": [
				{
					"id": "http://vocab.getty.edu/aat/300389336",
					"type": "Language",
					"_label": "Svenska"
				}
			]
		}
	],
	"identified_by": [
		{
			"type": "Name",
			"_label": "Namn",
			"content": "Arumbayafetisch",
			"classified_as": [
				{
					"id": "http://vocab.getty.edu/aat/300404670",
					"type": "Type",
					"_label": "preferred terms"
				}
			],
			"language": [
				{
					"id": "http://vocab.getty.edu/aat/300389336",
					"type": "Language",
					"_label": "Svenska"
				}
			]	
		},
		{
			"type": "Identifier",
			"content": "1903.12.0045",
			"_label": "Museets accessionsnummer",
			"classified_as": [
				{
					"id": "http://vocab.getty.edu/aat/300312355",
					"type": "Type",
					"_label": "Accessionsnummer"
				}
			]
		}
	]
}
```

## 2. Klassificering

Att klassificera objekt med hjälp av hänvisningar till URI:er är ett huvudsyfte med all mappning av data för export till K-samsök. Det görs för att underlätta interoperabilitet, ökad tydlighet samt identifiera relationer mellan olika objekt. 

Fördelarna med att arbeta med klassificering via URI:er är flera inom både forskning, intern användning av samlingarna samt underlättar för den som är intresserad av samlingarna. 

I [Nationell strategi för digitalt kulturarv](https://urn.kb.se/resolve?urn=urn:nbn:se:raa:diva-8498) beskrivs detta inom utvecklingsområdet Användbarhet. 

### Mappnings- och leveranskrav

Varje klassificeringsreferens ska minst innehålla:

- `id`, med begreppets fullständiga URI
- `type`, normalt med värdet `Type`

`_label` bör anges för att göra informationen läsbar för utvecklare, men är inte en ersättning för URI:n.

En term från en kontrollerad vokabulär ska anges i `classified_as`, inte i `type`. Omvänt ska informationsmodellens klasser inte användas som värden i `classified_as`.

#### Skillnaden mellan 'type' och 'classified_as'

`type` och `classified_as` fyller olika funktioner. `type` anger objektets grundläggande klass i informationsmodellen, till exempel `HumanMadeObject`, `Person` eller `VisualItem`. `classified_as` används för att precisera vad objektet är med hjälp av ett eller flera begrepp från kontrollerade vokabulärer.

#### Klassificera objekt med hjälp av kontrollerade vokabulär

Att ange `classified_as` som pekar till ett begrepp eller en term mha dess URI är i normalfallet inte ett krav hos K-samsök. Men det är starkt, *starkt* rekommenderat! Datamängder som saknar klassificeringar begränsar datats värde, och kommer att få väldigt låga kvalitetsbetyg av just denna anledning. Att ange `language` för textfält är dock ett krav.

`classified_as` och `language` med värden som är URI:er ska alltid formuleras som [referenser](postens_uppbyggnad.md#3-referenser-till-andra-objekt).

T.ex. om man vill beskriva ett kamfodral med hjälp av termen hos Getty AAT – [aat:300423476](http://vocab.getty.edu/aat/300423476) "comb cases" (kamfodral):

```json
{
✂️…️
"id": "https://kulturarvsdata.se/exem/pel/kfd",
"_label": "Vikingatida kamfodral av ben",
"type": "HumanMadeObject",
"classified_as": [
	{
   		"id": "http://vocab.getty.edu/aat/300423476",
   		"type": "Type",
   		"_label": "kamfodral"
   	}
],
✂️…️
}
```

Vi rekommenderar i första hand att man använder begrepp som finns med i de rekommenderade vokabulärerna hos Network of Terms. Ifall det specifika begreppet man vill använda saknas, ange istället det närmaste *överordnade* begreppet inom en lämplig hierarki, tillsammans med en "in-line" singleton-instans av begreppet.

T.ex. om man skulle vilja ange att ett föremål i landskapet är av typen "gärdsgård", begreppet "gärdsgård" finns inte hos Getty AAT eller Network of Terms övriga vokabulärer. Då skulle man istället ange det närmaste överordnade begreppet hos AAT – [aat:300005044](http://vocab.getty.edu/aat/300005044) "fences" (staket) – tillsammans med ett engångsbegrepp för "gärdsgård":


```json
{
✂️…️
"id": "https://kulturarvsdata.se/exem/pel/ggd",
"_label": "Gärdsgård längs östra sidan åkern",
"type": "HumanMadeObject",
"classified_as": [
	{
		"id": "http://vocab.getty.edu/aat/300005044",
		"type": "Type",
		"_label": "Staket"
	},
	{
		"type": "Type",
		"_label": "Gärdsgård",
		"identified_by": [
			{
				"type": "Name",
				"content": "Gärdsgård",
				"classified_as": [
					{
						"id": "http://vocab.getty.edu/aat/300404670",
						"type": "Type",
						"_label": "Primära termer"
					}
				],
				"language": [
					{
						"id": "http://vocab.getty.edu/aat/300389336",
						"type": "Language",
						"_label": "Svenska"
					}
				]
			}
		],
		"classified_as": [
			{
				"id": "http://vocab.getty.edu/aat/300435443",
				"type": "Type",
				"_label": "Objekt- eller verkstyp"
			}
		]
	}
],
✂️…️
}
```

Har man även en länk till en vokabulärterm som inte förekommer inom Network of Terms är man välkommen att även leverera den tillsammans med – men aldrig istället för – den matchande eller överordnade termen.

Om man t.ex. publicerar ett eget begrepp för "gärdsgård" skulle man kunna göra som i exemplet ovanför, fast även inkludera URI:n till detta begrepp:

```json
{
✂️…️
"id": "https://kulturarvsdata.se/exem/pel/ggd",
"_label": "Gärdsgård längs östra sidan åkern",
"type": "HumanMadeObject",
"classified_as": [
	{
		"id": "http://vocab.getty.edu/aat/300005044",
		"type": "Type",
		"_label": "Staket"
	},
	{
		"id": "https://vocab.exempel.se/ggd123",
		"type": "Type",
		"_label": "Gärdsgård",
		"identified_by": [
			{
				"type": "Name",
				"content": "Gärdsgård",
				"classified_as": [
					{
						"id": "http://vocab.getty.edu/aat/300404670",
						"type": "Type",
						"_label": "Primära termer"
					}
				],
				"language": [
					{
						"id": "http://vocab.getty.edu/aat/300389336",
						"type": "Language",
						"_label": "Svenska"
					}
				]
			}
		],
		"classified_as": [
			{
				"id": "http://vocab.getty.edu/aat/300435443",
				"type": "Type",
				"_label": "Objekt- eller verkstyp"
			}
		]
	}
],
✂️…️
}
```

I vissa fall kommer det inte att finnas någon lämplig term att mappa mot. I sådana fall kan man leverera ett singleton-begrepp, in-line och utan någon koppling till ett begrepp med URI, som tillfällig nödlösning. Detta bör dock anses vara ett undantag snarare än regel.

#### Klassificering av visuellt innehåll

K-samsök och Linked Art skiljer på __avbildningen__ och __själva objektet__ som avbildas. 

Visuellt innehåll är ett objekt av typen `VisualItem`. När motivet föreställer en person eller en bestämd företeelse (exempelvis ett specifikt objekt) används `represents` med en referens till det objektet.

När motivet visar något som kan klassificeras men inte identifieras som en bestämd individ används `represents_instance_of_type`. Egenskapen pekar direkt på den typ av företeelse som bilden visar.

I följande exempel visar motivet ett parasoll, men parasollet har ingen egen identitet och modelleras därför inte som ett separat `HumanMadeObject`.

```json
{
  "id": "https://kulturarvsdata.se/exem/pel/motiv-1",
  "type": "VisualItem",
  "_label": "Bildmotiv med ett parasoll",
  "represents_instance_of_type": [
    {
      "id": "http://vocab.getty.edu/aat/300046218",
      "type": "Type",
      "_label": "Parasoll"
    }
  ]
}
```

Använd:

- `represents` när bilden föreställer en identifierad resurs, till exempel en namngiven person eller en bestämd byggnad
- `represents_instance_of_type` när bilden föreställer en oidentifierad instans av en typ, till exempel ett barn, en cykel eller ett träd
- `about` när ett begrepp är bildens ämne eller innebörd snarare än något som faktiskt avbildas

`represents_instance_of_type` ska uttryckas på ett `VisualItem`, inte direkt på den fysiska eller digitala bärare som visar motivet.

## 3. Rekommenderade vokabulärer

### Introduktion

I avsnittet klassificeringar beskrivs de mönster som gäller för att klassificera information. Det ger en viktig grund för att förstå informationsmodellen, men genom att tillämpa klassificeringsmönstren med gemensamma termer / vokabulär möjliggörs en mycket hög grad av interoperabilitet mellan olika datamängder. 

K-samsöks datamodell är uppbyggd kring användning av gemensamma vokabulär. I den bästa av världar ska varje term definieras med hjälp av en URI för termen. Det är ett av de grundläggande kännetecknen för Linked Art och det som gör modellen användbar för aggregering så att kulturarvsdatan i K-samsök blir interoperabel och jämförbar med kulturarvsdata från andra datapartners samt från andra kulturarvsinstitutioner.

Användning av vokabulärer är för tillfället inte ett krav, men att mappa sin data mot vokabulär är den enskilt högst prioriterade insatsen för att höja datakvaliteten i K-samsök. 

### K-samsöks krav på vokabulärer

Hos både K-samsök och Linked Art är det som sagt sällan ett krav att ange `classified_as`, men dess frånvaro sänker datans kvalité rejält. Det finns dock vissa krav på *vilka* typer man ska använda för särskilda vanligt förekommande begrepp. T.ex. att det primära namnet för ett objekt skall alltid vara `classified_as` [aat:300404670](http://vocab.getty.edu/aat/300404670). Dessa krav dokumenteras hos Linked Art på [Required Terms](https://linked.art/model/vocab/required/).

Linked Art definierar även motsvarande [Recommended Terms](https://linked.art/model/vocab/recommended/) och [Optional Terms](https://linked.art/model/vocab/optional/) som på samma vis anger vilka termer man borde använda till `classified_as` för olika informationstyper.

Se även: [Namn](#namn)

### Rekommenderade vokabulärer i K-samsök

En punkt där K-samsök skiljer sig från Linked Art är plattformens krav på vilka vokabulärer som ska användas. Linked Art använder i första hand [Getty AAT](https://www.getty.edu/research/tools/vocabularies/aat/). Hos K-samsök föredrar vi även primärt Getty AAT för att så mycket som möjligt behålla kompatibilitet med övriga Linked Art-tillämpningar; men scope:et för K-samsök sträcker sig mycket bredare än Linked Arts fokus på konst, och många viktiga begrepp för kulturarvet i stort och specifika ämnen såsom arkeologi m.fl. saknas. Därför tillåter K-samsök begrepp från övriga rekommenderade vokabulärer, där Getty AAT inte är lämplig. Dessa rekommenderade vokabulärer och begrepp kureras och sammanställs i tjänsten Network of Terms. Den innehåller för närvarande:

- Rättighetsmärkningar ur [K-samsöks rättighetsmodell](leveranskrav.md#k-samsöks-rättighetsmodell):
	- [PD Mark](http://creativecommons.org/publicdomain/mark/1.0/)
	- [CC0](http://creativecommons.org/publicdomain/zero/1.0/)
	- [CC BY](http://creativecommons.org/licenses/by/4.0/)
	- [CC BY-SA](http://creativecommons.org/licenses/by-sa/4.0/)
	- [CC BY-ND](http://creativecommons.org/licenses/by-nd/4.0/)
	- [CC BY-NC](http://creativecommons.org/licenses/by-nc/4.0/)
	- [CC BY-NC-SA](http://creativecommons.org/licenses/by-nc-sa/4.0/)
	- [CC BY-NC-ND](http://creativecommons.org/licenses/by-nc-nd/4.0/)
	- [In Copyright](http://rightsstatements.org/vocab/InC/1.0/)
	- [In Copyright Orphan Work (EU)](http://rightsstatements.org/vocab/InC-OW-EU/1.0/)
	- [In Copyright Educational Use Permitted](http://rightsstatements.org/vocab/InC-EDU/1.0/)
- [Getty AAT](https://www.getty.edu/research/tools/vocabularies/aat/)
- [PeriodO](https://perio.do/) för periodisering
- [GeoNames](http://www.geonames.org/) för platser och geografiska indelningar
- Runologiska begrepp:
	- [Profilstilar efter Gräslund, Ljung](http://kulturarvsdata.se/resurser/aukt/srdb/profilestyle)
	- [Korsformer efter Lager](http://kulturarvsdata.se/resurser/aukt/srdb/crossform)
	- [Brakteattyper](http://kulturarvsdata.se/resurser/aukt/srdb/bracteatetype)
	- [Runologiska perioder för att informera transliterationsschemat](http://kulturarvsdata.se/resurser/aukt/srdb/period)

#### Kommande arbete med vokabulärer till K-samsök

Under 2027-2028 kommer det att göras ett arbete med att identifiera och utveckla ytterligare rekommenderade vokabulärer för användning i K-samsök. 
Den som är intresserad av att ingå i ett sådant arbete får gärna kontakta ksamsok@raa.se med intresseanmälan. 



## 4. Kortformer

För att göra det lättare för datapartners stödjer vi användandet av _kortformer_ (shortforms): ett förenklat uttryck som expanderas till den fullständiga kanoniska Linked Art-formen när en post skördas. 

Kortformsattribut har prefixet `_` för att markera dem som RAÄ:s transporthjälpmedel, inte kanoniska Linked Art-attribut (undantaget `_label`, som är ett kanoniskt Linked Art-attribut trots prefixet).

Partners kan använda de här attributen i inskickade poster, men poster som publiceras av RAÄ kommer alltid att använda den expanderade kanoniska formen. Notera också att om du skapar en endpoint som kommer eller kan användas av andra konsumenter än RAÄ:s K-samsök 2-skördare bör du inte använda kortformer, eftersom andra inte kommer att kunna expandera dem. 

Kortformer bör inte användas tillsammans med sin expanderade motsvarighet i samma objekt (nod). Om det expanderade värdet redan är tillgängligt kommer kortformsvärdet att ignoreras för det objektet. Om en kortform inte kan tolkas på ett otvetydigt sätt kommer posten fortfarande att accepteras, men kortformen kommer inte att expanderas och utelämnas ur den expanderade formen. 

Följande kortformer stöds. De kan anges på alla entiteter (`CRMEntity`), se även [informationsmodellen](https://k2.kulturarvsdata.se/resurser/linkedart/v1/model/#prop-crmentity-_primary-name).

| Kortform | Värde | Expanderas till |
|---|---|---|
| `_primaryName` | sträng, högst en per entitet | ett `Name` i `identified_by`, klassificerat som [aat:300404670](http://vocab.getty.edu/aat/300404670) (primärt namn) |
| `_description` | sträng, högst en per entitet | ett `LinguisticObject` i `referred_to_by`, klassificerat som [aat:300435416](http://vocab.getty.edu/aat/300435416) (beskrivning) |
| `_classifications` | lista av strängar | en `Type`-referens i `classified_as` per värde. Värdena ska vara fullständiga URI:er eller CURIE:er med prefixet `aat:`; ogiltiga värden ignoreras |

Exempel: `"_primaryName": "Arumbayafetisch @sv"` och `"_classifications": ["aat:300047498"]`.

Kortformer i strängar som stödjer angivande av språk (`_primaryName` och `_description`) använder suffixformen `text @code`. Tolkningen av `@` som en språktagg sker bara om det föregås av ett eller flera blanktecken och avslutar strängen. Till exempel betyder `"Ben Hur @en"` att texten `Ben Hur` är på engelska; `"Ben Hur@en"` betraktas som enbart text. 

Okända språkkoder ignoreras.


