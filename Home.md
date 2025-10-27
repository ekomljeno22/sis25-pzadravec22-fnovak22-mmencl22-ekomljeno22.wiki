Dobrodošli u wiki dokumentaciju projekta o implementaciji i analizi DMARC-a, SPF-a i DKIM-a.  
Ova stranica služi kao centralni vodič kroz sve teorijske i praktične aspekte projekta.

## TEORIJSKI DIO

1. [Uvod u problem](Uvod-u-problem)  
   Objašnjenje uloge e-maila u komunikaciji, sigurnosnih nedostataka protokola i razloga zašto su spoofing i phishing kritični problemi.

2. [Povijesni razvoj zaštite e-pošte](Povijesni-razvoj)  
   Pregled evolucije sigurnosnih mehanizama: od ranih pokušaja filtriranja do pojave SPF-a, DKIM-a i DMARC-a kao standarda.

3. [SPF (Sender Policy Framework)](SPF)  
   Način rada SPF-a (DNS provjera IP adrese), prednosti i ograničenja poput problema s forwardingom.

4. [DomainKeys Identified Mail (DKIM)](https://github.com/ekomljeno22/sis25-pzadravec22-fnovak22-mmencl22-ekomljeno22/wiki/DomainKeys-Identified-Mail-(DKIM))  
   Digitalno potpisivanje poruka kriptografijom, uloga javnog i privatnog ključa te nedostaci (npr. ne provjerava vidljivo “From” polje).

5. [DMARC](DMARC)  
   Povezivanje SPF-a i DKIM-a kroz alignment, definiranje politika (none, quarantine, reject) i analiza izvještaja (aggregate, forensic).

6. [Zašto je DMARC važan](Zasto-je-DMARC-vazan)  
   Zaštita domene, smanjenje phishinga i spoofinga, jačanje reputacije te široko usvajanje od strane velikih pružatelja usluga.

7. [Tehnički izazovi i ograničenja](Tehnicki-izazovi)  
   Najčešći problemi: forwarding, mailing liste, kompleksni DNS zapisi, lažno pozitivni slučajevi i potreba za stalnim nadzorom.

8. [Usporedba s drugim sigurnosnim mjerama](Usporedba-s-mjerama)  
   Zašto kombinacija SPF + DKIM + DMARC pruža bolju zaštitu od pojedinačnih protokola ili samih antispam filtera.

9. [Raspodjela rada](https://github.com/ekomljeno22/sis25-pzadravec22-fnovak22-mmencl22-ekomljeno22/wiki/Planirani-alati#planirani-alati)  
   Potencijalna raspodjela rada praktičnog dijela projekta.

10. [Planirani alati](https://github.com/ekomljeno22/sis25-pzadravec22-fnovak22-mmencl22-ekomljeno22/wiki/Raspodjela-rada#raspodjela-rada)  
    Istraženi osnovni alati za izradu praktičnog dijela projekta.

## PRAKTIČNI DIO

11. [Postavljanje e-mail okruženja](Postavljanje-okruzenja)  
    Konfiguracija mail servera (Postfix/Dovecot), DNS zapisa i virtualiziranog okruženja (VM).

12. [Implementacija SPF-a, DKIM-a i DMARC-a](Implementacija)  
    Detaljni koraci kreiranja DNS zapisa, generiranje ključeva, konfiguracija servisa i testiranje funkcionalnosti.

13. [Simulacija stvarnog prometa](Simulacija-prometa)  
    Slanje legitimne i testne e-pošte, praćenje ponašanja sustava i valjanosti autentikacije.

14. [Simulacija napada (spoofing/phishing)](Simulacija-napada)  
    Kreiranje i izvođenje napada, testiranje različitih vektora prijetnji i bilježenje rezultata.

15. [Analiza DMARC izvještaja](Analiza-izvjestaja)  
    Prikupljanje i tumačenje aggregate/forensic izvještaja, korištenje alata poput dmarcian.

16. [Optimizacija i kalibracija](Optimizacija)  
    Prilagodba politika (none → quarantine → reject), usklađivanje SPF/DKIM-a i ponovno testiranje.

17. [Dokumentacija i izvještavanje](Dokumentacija)  
    Bilježenje procesa, rezultata, problema i rješenja; izrada finalnog tehničkog i analitičkog izvještaja.

18. [Prezentacija i dijeljenje znanja](Prezentacija)  
    Izrada prezentacije, demonstracija rezultata, rasprava o izazovima i prijedlozi za budući razvoj.
