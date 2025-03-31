Welcome to the Linnafooride-juhtimine wiki!

Projekti ülevaade
Projekti eesmärk: Arendada tarkvara, mis aitab optimeerida linnafooride tööd, vähendades ummikuid ja parandades liikluse sujuvust.

Probleemi kirjeldus: Linnaliiklus on sageli ummistunud, kuna valgusfooride ajastamine ei ole dünaamiline ning ei arvesta reaalajas liikluskoormust.

Lahenduse kirjeldus: Tarkvara kogub liiklusandmeid ja reguleerib valgusfooride tööaegu vastavalt sellele, et vähendada ummikuid ja sujuvamalt suunata liiklust.

Arhitektuur:
Frontend: React, kasutajaliides, mis kuvab iga linnafoori oleku ja võimaldab manuaalset kontrolli.

Backend: Flask, API, mis ühendab frontendiga, andmebaasi ja riistvaraga, et hallata liiklusandmeid ja fooride ajastust.

Andmebaas: PostgreSQL, kus salvestatakse liiklusandmed, signaalide vahetamise ajad ja ummikute info.

Riistvaraline integratsioon: Kaamerad ja andurid, mis koguvad andmeid ning edastavad neid süsteemile, et muuta signaalide tööaegu.