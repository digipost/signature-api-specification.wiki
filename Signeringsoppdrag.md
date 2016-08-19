## Opprette signeringsoppdrag

Ved opprettelse av signeringsoppdrag må følgende obligatoriske felter oppgis:

1. Dokumentet som skal signeres
1. Tittel
1. Mottaker(e)
1. E-postadresse (gjelder bare _asynkrone signeringsoppdrag_, se [[varsling|Varsling]])

I tillegg kan følgende spesifiseres om ønskelig:

1. Melding til mottaker(e)
1. Aktiveringstidspunkt
1. Utløpstidspunkt
1. Rekkefølge (gjelder bare _asynkrone signeringsoppdrag_, se [[kjedet signatur|Multisignatar#kjedet-signatur]])
1. Mobilnummer (gjelder bare _asynkrone signeringsoppdrag_, se [[varsling|Varsling]])

### Begrensninger

**Antall signatarer**

Tjenesten tillater maksimalt 10 signatarer pr. oppdrag.

**Dokumentformater**

Tjenesten støtter dokumenter av ren tekst (`.txt`) og PDF. Filen kan maksimalt være 3 MB (3 145 728 bytes) stor.

__Aktiveringstidspunkt__

Angir tidspunkt for når signeringsoppdraget skal tilgjengeliggjøres for signataren(e). Dersom aktiveringstidspunktet er i fortiden, blir oppdraget tilgjengelig øyeblikkelig etter opprettelse.

For [[kjedete signeringsoppdrag|Multisignatar#kjedet-signatur]] gjelder aktiveringstidspunktet for _første gruppe_.

_Standardverdi:_ øyeblikkelig etter opprettelse


__Oppdragets levetid__

Angir hvor lenge _etter aktivering_ et signeringsoppdrag er tilgjengelig for signatar før det utløper. Kan maksimalt være 90 dager etter aktivering.

For [[kjedete signeringsoppdrag|Multisignatar#kjedet-signatur]] gjelder levetiden for _hver gruppe_, slik at alle grupper får like lang levetid. For et kjedet oppdrag med to grupper og 5 dagers levetid, vil det kunne ta opp til 10 dager før oppdraget utløper hvis siste signatar i gruppe 1 signerer etter 4 dager og 23 timer, og én signatar i gruppe 2 ikke signerer i det hele tatt slik at oppdraget løper ut på tid. 

_Standardverdi:_ 30 dager etter aktivering

## Kansellere signeringsoppdrag

_Kansellering av signeringsoppdrag er bare relevant for signeringsoppdrag som signeres i signeringsportalen, dvs. asynkrone oppdrag._

Et signeringsoppdrag kan på et hvilket som helst tidspunkt kanselleres av avsender, så lenge ikke oppdraget allerede er fullført. Kansellerte oppdrag blir utilgjengeliggjort for signatarer som enda ikke har signert.

Hvis minst én signatar har signert på et oppdrag som senere blir kansellert kan avsender laste ned [[signaturene|Signerte-dokumenter]] som finnes på kanselleringstidspunktet.