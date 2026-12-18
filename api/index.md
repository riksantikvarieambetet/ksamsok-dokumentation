# Skördnings-API:t

K-samsök hämtar (skördar) data från datapartnernas egna tjänster. Datapartnern publicerar ett dataset via ett REST-API som följer K-samsöks skördningsprotokoll, och K-samsök läser in posterna därifrån. Den här sidan sammanfattar protokollet på svenska. Det är den engelska [skördningsspecifikationen](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/) som är normativ; vid skillnader gäller den.

Hur posterna i sig ska vara uppbyggda beskrivs i [informationsmodellen](../informationsmodell/informationsmodell.md).

## Innehåll

1. [Batch eller ändring](#1-batch-eller-ändring)
2. [Profil och innehållsförhandling](#2-profil-och-innehållsförhandling)
3. [Batch-endpointen (krav)](#3-batch-endpointen-krav)
4. [Ändringsflöde och hämtning per post (rekommenderat)](#4-ändringsflöde-och-hämtning-per-post-rekommenderat)
5. [Sökning (valfritt)](#5-sökning-valfritt)
6. [Registrering och säkerhet](#6-registrering-och-säkerhet)
7. [Publicerade resurser](#7-publicerade-resurser)

## 1. Batch eller ändring

| Nivå | Vad som skördas | Krav | Endpoint |
|---|---|---|---|
| 1. Batch-skördning | Hela datasetet, sidindelat | **Måste** | `/batch` |
| 2. Ändringsflöde | Lista över skapade, ändrade, borttagna och flyttade poster, plus hämtning av enskilda poster | **Bör** | `/changes` och en URI per post |

Alla endpoints ska ligga under en bassökväg som slutar med `/v{major}`, i dag `/v1`. Sökvägar före versionssegmentet är fria, till exempel `https://example.org/linkedart/v1/batch`.

Erbjuder tjänsten bara nivå 1 skördar K-samsök hela datasetet varje gång. Erbjuder den även nivå 2 sker den första skördningen via `/batch`, och därefter hämtas bara ändringar via `/changes`.

## 2. Profil och innehållsförhandling

K-samsök begär poster med en egen profil:

```http
Accept: application/ld+json;profile="https://kulturarvsdata.se/resurser/linkedart/v1/profile"
```

Profilen omfattar K-samsöks informationsmodell, inklusive RAÄ:s tillägg och [kortformerna](../informationsmodell/informationsmodell.md#2-kortformer) `_primaryName`, `_description` och `_classifications`.

För `/batch`, varje sida i batchen och varje post-URI gäller:

| Skördningen begär | Tjänsten ska |
|---|---|
| K-samsöks profil | returnera K-samsök-representationen (krav) |
| Generisk Linked Art-profil (`https://linked.art/ns/v1/linked-art.json`) | antingen stödja den, utan kortformer, eller svara `406 Not Acceptable` |
| Annan, okänd profil | svara `406` |
| `application/ld+json` utan profil, jokertecken eller ingen `Accept` alls | returnera K-samsök-representationen |
| Felaktig `Accept`-syntax | svara `400 Bad Request` |

Lyckade svar ska ange vald profil i `Content-Type` och skicka med `Vary: Accept`:

```http
Content-Type: application/ld+json;profile="https://kulturarvsdata.se/resurser/linkedart/v1/profile"
Vary: Accept
```

Profil-URI:n är inte samma sak som JSON-LD-kontexten och får inte ersätta den i `@context`. Posterna ska fortfarande innehålla både Linked Arts och K-samsöks kontext, se [JSON-LD context](../informationsmodell/informationsmodell.md#json-ld-context). Batchsidorna behöver dessutom ActivityStreams-kontexten `https://www.w3.org/ns/activitystreams`.

Får K-samsök `406` försöker skördaren en gång till med den generiska profilen, så äldre tjänster fungerar. Det är dock en reservlösning och ändrar inte kraven ovan.

## 3. Batch-endpointen (krav)

`/batch` returnerar **hela** datasetet som ActivityStreams-sidor (`OrderedCollectionPage`) med poster i `orderedItems`.

```http
GET https://example.org/linkedart/v1/batch?pageSize=2000
Accept: application/ld+json;profile="https://kulturarvsdata.se/resurser/linkedart/v1/profile"
```

```json
{
    "@context": [
        "https://www.w3.org/ns/activitystreams",
        "https://linked.art/ns/v1/linked-art.json",
        "https://kulturarvsdata.se/resurser/linkedart/v1/raa.json"
    ],
    "id": "https://example.org/linkedart/v1/batch",
    "type": "OrderedCollectionPage",
    "partOf": {
        "id": "https://example.org/linkedart/v1/batch",
        "type": "OrderedCollection"
    },
    "next": {
        "id": "https://example.org/linkedart/v1/batch?page=eyJjdXJzb3IiOiIuLi4ifQ",
        "type": "OrderedCollectionPage"
    },
    "orderedItems": [ ]
}
```

- **Sidindelning:** `pageSize` är valfri, standard 400 och högst 2000. Klienten följer `next.id` tills `next` saknas eller är `null`. `page` är en ogenomskinlig markör som klienten aldrig själv ska konstruera.
- **Fullständiga poster:** varje post i `orderedItems` ska vara komplett. K-samsök ska inte behöva slå upp postens URI för att kunna läsa in den.
- **Komprimering:** tjänsten bör stödja `gzip`, `deflate` eller `br` när klienten ber om det via `Accept-Encoding`.
- **Felkoder:** `400` för ogiltiga parametrar, `406` för profil som inte stöds och `500` för serverfel, med JSON-felmeddelande.

### Batchen är en ögonblicksbild – det som saknas tas bort

Varje lyckad batchskördning räknas som den **fullständiga** aktuella mängden poster. Poster som skördats tidigare men inte finns med i den nya batchen tas bort ur K-samsök. `/batch` får därför aldrig returnera ett filtrerat urval eller en ofullständig mängd.

### Byte av URI (omdirigering)

**Observera att det är mycket viktigt att säkerställa att posternas URI går att följa över tid. En av nyckelförutsättningarna med länkad data är att kunna lita på att innehåll finns kvar över tid på samma adress.**

Har en post fått ny URI anges den nya posten under sitt nya `id`, och de gamla URI:erna listas i `replaces`. K-samsök skapar då en omdirigering från de gamla URI:erna. Behåll `replaces` i kommande batchar, annars tolkas de gamla URI:erna som borttagna.

```json
{
    "id": "https://kulturarvsdata.se/exem/pel/ny-987",
    "type": "HumanMadeObject",
    "replaces": ["https://kulturarvsdata.se/exem/pel/gammal-123"]
}
```

## 4. Ändringsflöde och hämtning per post (rekommenderat)

`/changes` följer [IIIF Change Discovery 1.0](https://iiif.io/api/discovery/1.0/) och listar händelser av typen `Create`, `Update`, `Delete` och `Move`.

```http
GET https://example.org/linkedart/v1/changes
Accept: application/ld+json;profile="http://iiif.io/api/discovery/1/context.json"
```

- Endpointen returnerar en `OrderedCollection` med länk till senaste sidan (`last`, krav) och gärna första sidan (`first`). Sidorna och händelserna ordnas från äldst till nyast, och varje händelse bör ha en tidsstämpel i `endTime`.
- Varje händelse har ett `object` med `id` (URI där posten kan hämtas), `canonical` (postens beständiga URI i K-samsök) och `type`. `Move` har dessutom `target` med den nya postens `id` och `canonical`.
- Vid `Create`, `Update` och `Move` hämtar K-samsök posten från `object.id` respektive `target.id`, med samma profil som för `/batch`. Svaret ska vara hela den aktuella posten, och dess `id` ska vara lika med `canonical`.

Så tolkar K-samsök svaret från `/changes`:

| Svar | Tolkning |
|---|---|
| `200` med giltigt innehåll | Ändringsflöde stöds |
| `501 Not Implemented` eller `404` | Stöds inte, bara batchskördning |
| `409 Conflict` (`application/problem+json`) | Gör en fullständig batchskördning den här gången |
| `200` med tomt eller felaktigt innehåll | Fel |

Även med ändringsflöde är `/batch` den auktoritativa källan, och K-samsök kan när som helst göra en fullständig skördning.

## 6. Registrering och säkerhet

Endpointens adress registreras manuellt hos RAÄ. Vid registreringen anges vilken nivå tjänsten stödjer, hur ofta den ska skördas och eventuella säkerhetsmekanismer som krävs för åtkomst.

För frågor och dialog om detta kontaktar du <mailto:ksamsok@raa.se>. 

## 7. Publicerade resurser

Resurserna hämtas med vanliga GET-anrop. Ange `Accept` för att välja format.

| Resurs | `Accept` | Adress |
|---|---|---|
| Skördningsspecifikationen (normativ, engelska) | `text/html` (standard) eller `text/markdown` | [api/doc](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/), även via [profil-URI:n](https://k2.kulturarvsdata.se/resurser/linkedart/v1/profile) |
| OpenAPI, bara skördnings-API:t | `application/yaml` (standard) eller `application/json` | [openapi](https://k2.kulturarvsdata.se/resurser/linkedart/v1/openapi) |
| OpenAPI, API:t och hela informationsmodellen | `application/yaml` (standard) eller `application/json` | [openapi?full=true](https://k2.kulturarvsdata.se/resurser/linkedart/v1/openapi?full=true) – stor, kan ladda långsamt |
| K-samsöks JSON-LD-kontext | `application/json` | [raa.json](https://k2.kulturarvsdata.se/resurser/linkedart/v1/raa.json) |
| JSON Schema-paket | `application/zip` | [jsonschema](https://k2.kulturarvsdata.se/resurser/linkedart/v1/jsonschema/) |
| RDF-ontologi, standard | `text/turtle` | [vocab/20](https://k2.kulturarvsdata.se/resurser/vocab/20/) |
| RDF-ontologi, fullständig | `text/turtle` | [ontology-full.ttl](https://k2.kulturarvsdata.se/resurser/vocab/20/ontology-full.ttl) |
| RAÄ:s tillägg till ontologin | `text/turtle` | [ontology.ttl](https://k2.kulturarvsdata.se/resurser/vocab/20/ontology.ttl) |
| Äldre K-samsök-ontologi | `application/rdf+xml` | [ksamsok](https://k2.kulturarvsdata.se/ksamsok) |

I posterna ska kontexten anges med sin kanoniska adress `https://kulturarvsdata.se/resurser/linkedart/v1/raa.json`. Den har samma innehåll som `k2`-adressen ovan.
