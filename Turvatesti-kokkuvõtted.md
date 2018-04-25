_Karl Erik Tass_

● Üldised funktsionaalsused, mis on mõeldud piiratud ligipääsuga, on nähtavad kõigile - pole hetkel eriõigustega kasutajaid. 
  Turvatud.

● Kasutame kolmanda osapoole JS, kuid testides ei olnud XSS võimaldatud. Turvatud.

● SQL injection on välistatud, kuna kasutame Java Persistance Access (JPA). Turvatud.

Kokkuvõtteks võib öelda, et turvatestid on edukalt läbitud ning kohti, kus turvalisus oleks haavatav, ei ole.
Siiski on meil paar REST teenust, kus on tegemist kasutaja auto kustutamisega. Seda saab ka hetkel teha teine kasutaja (mitte UI-st), teades URLi. Kõrvaldame selle vea selles iteratsioonis nii, et enne kasutaja auto kustutamist teeme kontrolli kas see auto kuulub kasutajale ning kas päringut tegev kasutaja on autenditud.