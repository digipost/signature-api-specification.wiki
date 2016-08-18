Tjenesten tilgjengeliggjør et signeringsoppdrags signatur(er) i to formater når et dokument har blitt signert – [PAdES](https://github.com/digipost/signature-api-specification/wiki/Ordliste#pades) og [XAdES](https://github.com/digipost/signature-api-specification/wiki/Ordliste#xades). Det vil maksimalt finnes én PAdES for et signeringsoppdrag, mens det vil finnes én XAdES _pr. signatar som har signert_.

PAdESen er tilgjengelig når minst én signatar har signert og vil alltid inneholde alle signaturene som er knyttet til et signeringsoppdrag i nedlastningsøyeblikket. XAdESene er tilgjengelig fra det øyeblikket signataren har signert dokumentet.

Alle dokumenter kan lastes ned i en periode etter at signeringsoppdraget er fullført. Levetiden er avhengig av om dokumentarkivet er aktivert for avsenderen.
<!-- TODO: legg inn lenke til Arkiv-siden. Må bare skrives først :) -->