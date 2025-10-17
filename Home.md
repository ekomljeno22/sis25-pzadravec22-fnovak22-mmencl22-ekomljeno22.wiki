Dobrodošli u wiki dokumentaciju projekta o implementaciji i analizi DMARC-a, SPF-a i DKIM-a.  
Ova stranica služi kao centralni vodič kroz sve teorijske i praktične aspekte projekta.

1. [Uvod u problem](Uvod-u-problem)  
   Objašnjenje uloge e-maila u komunikaciji, sigurnosnih nedostataka protokola i razloga zašto su spoofing i phishing kritični problemi.

2. [Povijesni razvoj zaštite e-pošte](Povijesni-razvoj)  
   Pregled evolucije sigurnosnih mehanizama: od ranih pokušaja filtriranja do pojave SPF-a, DKIM-a i DMARC-a kao standarda.

3. [SPF (Sender Policy Framework)](SPF)  
   Način rada SPF-a (DNS provjera IP adrese), prednosti, te ograničenja poput problema s prosljeđivanjem (forwarding).

4. [DKIM (DomainKeys Identified Mail)](DKIM)  
   Digitalno potpisivanje poruka kriptografijom, uloga javnog i privatnog ključa te nedostaci (npr. ne provjerava vidljivo “From” polje).

5. [DMARC](DMARC)  
   Povezivanje SPF-a i DKIM-a kroz alignment, definiranje politika (none, quarantine, reject) i analiza izvještaja (aggregate, forensic).

6. [Zašto je DMARC važan](Zasto-je-DMARC-vazan)  
   Zaštita domene, smanjenje phishinga i spoofinga, jačanje reputacije te široko usvajanje od strane velikih pružatelja usluga (Google, Microsoft, itd.).

7. [Tehnički izazovi i ograničenja](Tehnicki-izazovi)  
   Najčešći problemi: forwarding i mailing liste, kompleksni DNS zapisi, lažno pozitivni slučajevi i potreba za stalnim nadzorom.

8. [Usporedba s drugim sigurnosnim mjerama](Usporedba-s-mjerama)  
   Zašto kombinacija SPF + DKIM + DMARC pruža bolju zaštitu od pojedinačnih protokola ili samih antispam filtera.

9. [Studije slučaja](Studije-slucaja)  
   Primjeri spoofing napada bez DMARC-a i slučajevi gdje je implementacija DMARC-a smanjila broj phishing pokušaja.

10. [Budućnost i nadogradnje](Buducnost)  
    Novi trendovi i tehnologije: BIMI (logotip brenda u inboxu), ARC (Authenticated Received Chain), AI detekcija i automatizirana konfiguracija.

11. [Zaključak](Zakljucak)  
    Sažetak ključnih spoznaja te naglasak na važnosti DMARC-a u modernoj e-mail sigurnosti.
