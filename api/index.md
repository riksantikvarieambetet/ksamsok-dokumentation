# Skördnings-API:t

K-samsök hämtar (skördar) data från datapartnernas egna tjänster. Hur en sådan tjänst ska fungera beskrivs i K-samsöks skördningsspecifikation, som publiceras på kulturarvsdata.se. Specifikationen och de resurser som hör till den förvaltas där. Den här sidan återger inte innehållet utan pekar bara ut var det finns.

Hur posterna i sig ska vara uppbyggda beskrivs i [informationsmodellen](../informationsmodell/informationsmodell.md).

## Skördningsspecifikationen

[KSamsök 2 Linked Art/JSON-LD/REST Harvesting Protocol](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/) (på engelska) är den normativa beskrivningen av skördnings-API:t. Där finns bland annat:

- [vilka endpoints en tjänst måste, bör och får erbjuda](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#tiers)
- [profil och innehållsförhandling](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#representation_profiles)
- [batchskördning](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#batch_endpoint), [ändringsflöde](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#change_discovery_endpoint) och [hämtning per post](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#upsert_endpoint)
- [förteckningen över publicerade resurser](https://k2.kulturarvsdata.se/resurser/linkedart/v1/api/doc/#published-resource-urls), med de format som kan begäras för varje resurs

Specifikationen nås även via K-samsöks [profil-URI](https://k2.kulturarvsdata.se/resurser/linkedart/v1/profile).

## Maskinläsbara specifikationer

- [OpenAPI för skördnings-API:t](https://k2.kulturarvsdata.se/resurser/linkedart/v1/openapi)
- [OpenAPI för skördnings-API:t och hela informationsmodellen](https://k2.kulturarvsdata.se/resurser/linkedart/v1/openapi?full=true) (stor fil)
- [JSON Schema-paket](https://k2.kulturarvsdata.se/resurser/linkedart/v1/jsonschema/)

## Kontext och ontologier

- [K-samsöks JSON-LD-kontext (raa.json)](https://k2.kulturarvsdata.se/resurser/linkedart/v1/raa.json)
- [RDF-ontologi](https://k2.kulturarvsdata.se/resurser/vocab/20/)
- [Fullständig RDF-ontologi](https://k2.kulturarvsdata.se/resurser/vocab/20/ontology-full.ttl)
- [RAÄ:s tillägg till ontologin](https://k2.kulturarvsdata.se/resurser/vocab/20/ontology.ttl)
- [Äldre K-samsök-ontologi](https://k2.kulturarvsdata.se/ksamsok)
