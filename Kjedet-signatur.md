## Kjedet signatur

_Kjedet signatur er bare relevant for signeringsoppdrag som signeres i signeringsportalen, dvs. asynkrone oppdrag._

Avsender kan spesifisere rekkefølgen et signeringsoppdrag skal bli tilgjengeliggjort for signatarene. Når alle signatarene i en gruppe<sup>[1](#fotnote-gruppe)</sup> har gjennomført signeringen vil oppdraget bli tilgjengelig for neste gruppe signatarer.

**Terminerende handlinger**

En [terminerende handling](https://github.com/digipost/signature-api-specification/wiki/Multisignatar#terminerende-handlinger) på et kjedet signeringsoppdrag vil føre til at oppdraget avsluttes for alle signatarer som enda ikke har signert, inkludert de signatarer som ikke har fått oppdraget tilgjengeliggjort enda.

Hvis en signatar i første gruppe avviser oppdraget eller signeringsfristen går ut, vil oppdraget aldri tilgjengeliggjøres for signatarene i de senere gruppene og avsender blir varslet om at oppdraget er fullført med en feilende status. 

<a name="fotnote-gruppe"><sup>1</sup></a> En gruppe signatarer er alle signatarer som har samme [`order` i APIet](https://github.com/digipost/signature-api-specification/blob/master/schema/xsd/portal.xsd#L70) og kan bestå av én eller flere signatarer.
