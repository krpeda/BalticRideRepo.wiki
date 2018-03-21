# Retrospektiiv eelmise (1#) sprindi kohta 

### Kokkuvõte 
Esimene sprint on olnud enamasti edukas. Suurimad kaotused ajas on läinud töökeskkonna ülesseadmisele ning arusaamiseks Java "võludest". Me ei oskanud planeerida aega, et kogu tiimi tööle saamine (ka tehnilise poole pealt) võib nii palju aega võtta. Kuna see protsess on ühekordne: tehnilise stacki ülesseadmine ning harjumine tiimi koostööga.

### Mida õppida esimesest sprindist?
Koosolekuid oli piisavalt, kuid need ei olnud võib olla nii efektiivsed, kui soovisime. Lisaks toimusid koosolekud hilistel õhtu tundidel ;) 
Objektorienteeritud programmeerimine oli algselt raske kõigile, sest viimane kokkupuude sellega oli aasta tagasi, kuid sellegi poolest oleme tänaseks suutnud täita oma sprindi eesmärgi. Tulevikus peaksime rohkem enda oskusi arendama OOP osas ning jagama teadmisi ka teiste tiimiliikmetega.

### Probleemid esimesest sprindist

Meie meeskonnas tegeles 2 inimest Back-Endiga ning 1 inimene front-endiga kuid me ei suutnud päris hästi hoida oma töövoogu sünkroonis. See tähendas seda, et meil ei olnud täielikku aru saama, kui kaugel mingid protsessid on. Hoolimata sellest aitasid meil sünkrooni saada koosolekud, kus vaatasime asjad üle ning panime paika detailse plaani, kuidas keegi peaks tegutsema, et sprindi lõpuks oleksid eesmärgid täidetud.

Probleem oli ka Aureliaga, sest see käivitus ainult ühe tiimiliikme arvutis, teiste liikmete arvutis andis CMD tundmatu errori, mida ei oskanud ka Google kuidagi kommenteerida. Surnud ring. NPM install uuesti, ning natuke aega see Aurelia jälle töötas meie arvutites. Lõpuks saime aru, et meie repositorys on mingi sõltuvus ära kustunud ning sestap tekib ka meile aeg-ajalt selline error. Lõppude-lõpuks - problem solved!:)

Probleeme jätkus ka JPA-ga sest ei olnud arusaama kuidas saata rest teenusega back-endi custom SQL lauseid (ehk selliseid meetodeid, mis erineksid tavalisest  CRUDist). Saime Google abiga tehtud, kuigi aega võttis. See teadmine, kuidas teha custom SQL lauseid ning neid reaalselt ka tööle panna backis ning edastada ka vastus fronti, on meile hea, sest enamik järgmistes sprintides tehtavatest meetoditest just seda kasutama hakkavadki :)