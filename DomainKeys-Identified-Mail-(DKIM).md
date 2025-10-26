# Uvod
Prije uvođenja DKIM metode za verificiranje pošiljatelja, koristile su se razne metode kao crne liste gdje su poznati spam pošiljatelji bili zabranjeni slati poruke prema našim poslužiteljima i klijentima. Problem kod toga je bio da email protokoli nisu pregledavali je li email adresa lažirana (eng. spoofed), odnosno nismo mogli biti sigurni je li osoba koja je poslala tu poruku stvarno ta osoba.  

Jedna od mogućih metoda za provjeru pošiljatelja je DomainKeys Identified Mail, skraćeno DKIM. Metoda radi na jednostavnom principu digitalnog potpisa, gdje se u svaku poslanu poruku doda još jedno DKIM zaglavlje.  

# DKIM potpis
Za stvaranje validnog DKIM potpisa, pošiljatelj mora prvo odlučiti koji će metapodaci biti spremljeni u zaglavlju. Od raznih metapodataka, sljedeći su obavezni:  
* v - verzija
* a - algoritam potpisivanja
* d - identifikator domene potpisivanja (eng. Signing domain identifier)
* s - selektor
* h - polja zaglavlja, polja koja su potpisana u poruci
* bh - hash tijela (eng. body hash)
* b - potpis zaglavlja i tijela
* t - vrijeme stvaranja (opcionalno, ali preporučeno)
* x - vrijeme isteka (opcionalno, ali preporučeno)
* c - algoritam kanonizacije, pretvaranje poruke u standardni oblik (opcionalno)
* q - metoda za traženje zapisa

Primjer zaglavlja:

```
DKIM-Signature: a=rsa-sha1; q=dns/txt; c=simple/simple;
d=example.com; s=appliances; i=@store.example.com;
t=1117574938; x=1118006938; h=from:to:subject:date;
bh=alIzndU2Nzg5jsEypzQ1njc4OTAxejr0NTY3ODkwdTI=;
b=dzdVyOfAKCdLXdJOc9G2q8LoXSlEniSbav+yuU4zGeeruD00lszZVoG4ZHRNiYzR
```

# Stvaranje i provjera hash vrijednosti
Prije stvaranja cijelog potpisa, mora se stvoriti par kriptografskih ključeva, jedan privatni, jedan javni. Privatni ključ ostaje kod pošiljatelja, a javni ključ se tipično sprema kao DNS zapis kod poslužitelja domene.  

Kako bi se mogla provjeriti autentičnost poruke, moraju se prvo stvoriti hash vrijednosti za h i bh metapodatke. Za bh (body hash) se jednostavno uzme sadržaj tijela poruke i napravi se hash vrijednost pomoću algoritma određenog pomoću metapodatka a. Metapodatak b se stvara tek kada su sva ostala zaglavlja i tijelo gotovi te se tada sve to stavlja u hash algoritam i hash vrijednost se zatim stavi kao vrijednost metapodatka b. Kada je zaglavlje gotovo, poruka se može poslati.  

Zatim se na razini domene (ili izravno kod primatelja) provjerava validnost poruke. U zaglavlju DKIM potpisa se uzme selektor koji govori kako se zove identifikator javnog ključa, taj se ključ uzme iz mjesta gdje je pohranjen (tipično DNS server) pomoću tog selektora te se zatim dekriptiraju podaci. Ako se podaci podudaraju, poruka se pošalje primatelju kao normalno, a ako se ne podudaraju (npr. dogodila se neka greška ili je pošiljatelj lažiran), posebni sustav onda odlučuje što će napraviti s porukom.

# Prednosti i nedostaci
DKIM kao metoda je odlična za implementaciju raznih sustava za sprječavanje spam i phishing poruka budući da osigurava integritet poruke (ako se bilo koji dio poruke promijeni, validacija odmah pada).  
Nažalost, problem kod DKIM metode je da ne može provjeriti što poruka sadrži, samo provjerava potpise. Ako je neka zloćudna osoba ukrala email adresu nekome, DKIM ne može provjeriti takav slučaj te ta osoba može slati bilo kakav sadržaj u porukama, gotovo uvijek maliciozan.  

Zato se uz DKIM još implementiraju i DMARC i SPF metode za potpunu osiguranost od napadača.