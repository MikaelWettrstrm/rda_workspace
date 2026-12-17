# Person: Issue categories

Kategorier för att gruppera frågor och förslag som identifierats under arbetet:

>| Kategori | Förklaring |
>|:-----|:------------|
>| `propertyConsolidation` | Generellt minska onödig överlappning i egenskapsuppsättningen. Se över om egenskaper kan förenas, ersättas eller tas bort, så att datamodellen blir mer sammanhängande och undviker onödig överlappning. |
>| `nameModellingAndEncoding` | Egenskaper och strängkonstruktion (SES) som krävs specifikt för namn och särskiljande information: Hur ska namn och beteckningar modelleras och namnsträngar konstrueras? Vilka egenskaper behövs för namn, namnformer, titlar, numeration och andra beteckningar? Vilka egenskaper behövs för särskiljande information? Hur ska dessa uppgifter kombineras i en namnsträng? Ska uppgifterna representeras som separata egenskaper, som delar av en sammanhängande namnsträng eller både och? |
>| `mappingAndAlignment` | Förhållandet mellan KBV och RDA, vilka relationer som ska finnas och vad de betyder; Hur ska KBV och RDA harmoniseras och mappas? Generiska och specifika relationer; Relationernas semantik; Relationernas omfattning: Behövs båda i KBV? Mappning: När ska exactMatch, broadMatch eller narrowMatch användas; RDA-kompatibilitet: Hur hanteras relationer som saknas eller är deprecierade i RDA? |
>| `labelsAndValues` | Hur egenskaper ska benämnas och vilka värden de ska ha; Byta benämning; Lägga till altLabel; Hur egenskapernas värden ska representeras: literal, IRI, länk till sao eller annan VES. |

## Anmärkning
>- Kategorierna är specifika för Person
>- En egenskap kan tilldelas flera kategorier
>- Kategorierna överlappar varandra, särskilt propertyConsolidation och nameModellingAndEncoding
>- Kategorierna kan behövas ändras i takt med arbetet