Dobrodošli u wiki dokumentaciju projekta o implementaciji i analizi DMARC-a, SPF-a i DKIM-a.  
Ova stranica služi kao vodič kroz sve teorijske i praktične aspekte projekta.

## [1. Uvod u problem](Uvod-u-problem)
Kratko objašnjenje uloge e-maila u komunikaciji, njegova sigurnosna ograničenja i zašto su spoofing i phishing ozbiljan problem.

## [2. Povijesni razvoj zaštite e-pošte](Povijesni-razvoj)
Pregled evolucije sigurnosnih mehanizama za e-mail: od ranih metoda do pojave SPF-a, DKIM-a i DMARC-a.

## [3. SPF (Sender Policy Framework)](SPF)
Objašnjenje načina rada SPF-a, provjere IP adrese putem DNS zapisa, te prednosti i ograničenja (npr. problem s forwardingom).

## [4. DKIM (DomainKeys Identified Mail)](DKIM)
Opis digitalnog potpisivanja mailova pomoću kriptografije, uloga javnog i privatnog ključa, te ograničenja (npr. ne provjerava “From” polje).

## [5. DMARC](DMARC)
Detaljan prikaz kako DMARC povezuje SPF i DKIM preko "alignmenta", vrste politika (none, quarantine, reject) i uloga izvještaja (aggregate, forensic).

## [6. Zašto je DMARC važan](Zasto-je-DMARC-vazan)
Razlozi za primjenu DMARC-a: zaštita domene, smanjenje phishinga, reputacija pošiljatelja i industrijska usvajanja (Google, Microsoft, itd.)

## [7. Tehnički izazovi i ograničenja](Tehnicki-izazovi)
Opis najčešćih problema u implementaciji: forwarding, mailing liste, kompleksnost DNS zapisa, lažno pozitivni slučajevi i potreba za stalnim nadzorom.

## [8. Usporedba s drugim sigurnosnim mjerama](Usporedba-s-mjerama)
Analiza zašto kombinacija SPF + DKIM + DMARC donosi bolju zaštitu u odnosu na pojedinačne protokole ili samo antispam filtre.

## [10. Studije slučaja](Studije-slucaja)
Primjeri spoofing napada bez DMARC-a, te slučajevi gdje je implementacija DMARC-a smanjila broj phishing pokušaja.

## [11. Budućnost i nadogradnje](Buducnost)
Nove tehnologije i trendovi: BIMI (logotip brenda u inboxu), ARC (Authenticated Received Chain), AI detekcija i automatizirana konfiguracija.

## [12. Zaključak](Zakljucak)
Sažetak ključnih spoznaja nakon istraživanja. Naglasak na važnosti DMARC-a u modernoj e-mail sigurnosti.
