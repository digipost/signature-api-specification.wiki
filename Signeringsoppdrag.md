## Opprette signeringsoppdrag

Ved opprettelse av signeringsoppdrag kan følgende felter oppgis:

|                         | synkrone oppdrag | asynkrone oppdrag |   |
|-------------------------|:----------------:|:-----------------:|---|
| Dokument                | __Obligatorisk__ | __Obligatorisk__  |   |
| Tittel                  | __Obligatorisk__ | __Obligatorisk__  |   |
| Melding til mottaker(e) | Valgfritt        | Valgfritt         |   |
| Mottaker(e)             | __Obligatorisk__ | __Obligatorisk__  |   |
| E-postadresse           | _Ikke relevant_  | __Obligatorisk__  | se [[varsling|Varsling]] |
| Mobil-nummer            | _Ikke relevant_  | Valgfritt         | se [[varsling|Varsling]] |
| Aktiveringstidspunkt    | _Ikke relevant_  | Valgfritt         |   |
| Levetid                 | _Ikke relevant_  | Valgfritt         |   |
| Rekkefølge              | _Ikke relevant_  | Valgfritt         | se [[kjedet signatur|Multisignatar#kjedet-signatur]] |

### Begrensninger

**Antall signatarer**

Tjenesten tillater maksimalt 10 signatarer pr. oppdrag.

**Dokumentformater**

Tjenesten støtter dokumenter av ren tekst (`.txt`) og PDF. Filen kan maksimalt være 3 MB (`3 145 728 bytes`) stor.

__Aktiveringstidspunkt__

Angir tidspunkt for når signeringsoppdraget skal tilgjengeliggjøres for signataren(e). Dersom aktiveringstidspunktet er i fortiden, blir oppdraget tilgjengelig øyeblikkelig etter opprettelse.

For [[kjedete signeringsoppdrag|Multisignatar#kjedet-signatur]] gjelder aktiveringstidspunktet for _første gruppe_.

_Standardverdi:_ øyeblikkelig etter opprettelse

__Oppdragets levetid__

Angir hvor lenge _etter aktivering_ et signeringsoppdrag er tilgjengelig for signatar før det utløper. Kan maksimalt være 90 dager etter aktivering.

For [[kjedete signeringsoppdrag|Multisignatar#kjedet-signatur]] gjelder levetiden for _hver gruppe_, slik at alle signatarer får like mye tid på seg til å signere. 

_Standardverdi:_ 30 dager etter aktivering

## Kansellere signeringsoppdrag

_Kansellering av signeringsoppdrag er bare relevant for signeringsoppdrag som signeres i signeringsportalen, dvs. asynkrone oppdrag._

Et signeringsoppdrag kan på et hvilket som helst tidspunkt kanselleres av avsender, så lenge ikke oppdraget allerede er fullført. Kansellerte oppdrag blir utilgjengeliggjort for signatarer som enda ikke har signert.

Hvis minst én signatar har signert på et oppdrag som senere blir kansellert kan avsender laste ned [[signaturene|Signerte-dokumenter]] som finnes på kanselleringstidspunktet.