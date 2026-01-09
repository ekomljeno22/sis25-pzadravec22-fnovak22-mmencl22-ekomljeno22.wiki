## Dovecot server - filteri za dmarc=fail

Ovaj dio se odnosi na opis kako da se u aplikaciji Thunderbird složi mail filter da automatski označi dolazne mailove kao Junk kada u sebi sadrže zapis `dmarc=fail`.

Podsjetnik:
- Istiniti mail (u Kali CLI): `echo "Pozdrav LP" | mail -s "Thunderbird Test" filip@mail-server.lab`
- Spoofani mail (u Kali CLI): `echo "Pozdrav LP" | mail -s "Thunderbird Test" -r alice@mail-server.lab filip@mail-server.lab`

Može se pritisnuti tipka ALT da se pojavi izbornik (gore). Tada se ode na Tools -> Message Filters. Kada se otvori prozor, odabire se opcija `New...`. Potrebno je postaviti slijedeće opcije kao što je to prikazano na slici ispod:

<p align="center">
 <a href="https://github.com/user-attachments/assets/964373be-5459-4a4d-8acb-7cf1feea986c?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/964373be-5459-4a4d-8acb-7cf1feea986c"/>
  <a/>
<p/>

Zatim se pritisne tipka OK, i trebao bi se pojaviti stvoreni filter:

<p align="center">
 <a href="https://github.com/user-attachments/assets/f9d93ab7-d649-4f11-aaa6-bebab9c76f68?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/f9d93ab7-d649-4f11-aaa6-bebab9c76f68"/>
  <a/>
<p/>


Zatim se može odabrati stvoreni filter i pritisnuti gumb Run Now.

Sada bi Thunderbird trebao označiti spoofani mail sa oznakom Junk (mala ikona vatrice) kao što se vidi na slici:

<p align="center">
 <a href="https://github.com/user-attachments/assets/269cb912-4370-4ea4-86de-2f8fc61c85e4?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/269cb912-4370-4ea4-86de-2f8fc61c85e4"/>
  <a/>
<p/>