# Teknisk dokumentation av K-samsök

K-samsök är Riksantikvarieämbetets (RAÄ) tjänst för att samla, länka och tillgängliggöra information om kulturarv från många olika organisationer. I K-samsök beskrivs all information med en gemensam informationsmodell som bygger på Linked Art, och informationen utbyts som JSON-LD.

Den tekniska dokumentationen beskriver hur du som datapartner strukturerar, märker upp och levererar data till K-samsök.

På [Riksantikvarieämbetets hemsida](https://www.raa.se/museer/digital-omstallning-pa-museiomradet/k-samsok-en-digital-dataformedlingstjanst-for-kulturarv/) hittar du mer information om K-samsök och hur du går med eller använder data från tjänsten. 

### Dokumentationen är under utveckling

Den tekniska dokumentationen är under utveckling och bör betraktas som en tidig alpha-release för att underlätta överblick över tjänsten. Du som användare behöver vara medveten om att felaktigheter kan förekomma och att delar av dokumentationen ännu inte är färdigställd. 

## Vem vänder sig dokumentationen till?

| Du är … | … och vill | Börja här |
|---|---|---|
| **Informationsförvaltare** eller samlingsansvarig | förstå vad som krävs av er data och hur den ska klassificeras | [Introduktion till informationsmodellen](informationsmodell/introduktion.md) |
| **Utvecklare** som bygger en export eller mappning | veta exakt hur en post ska se ut i JSON-LD | [Informationsmodell](informationsmodell/informationsmodell.md) |
| **Utvecklare** som bygger tjänsten K-samsök skördar från | hitta skördningsspecifikationen och tillhörande resurser | [Skördnings-API:t](api/index.md) |
| Redan insatt och vill **slå upp** en detalj | hitta krav, attribut eller en term | [Krav på attribut](informationsmodell/leveranskrav.md#1-minimum-viable-object---obligatoriska-attribut-för-leverans), [Komplett informationsmodell](https://k2.kulturarvsdata.se/resurser/linkedart/v1/model/) |



