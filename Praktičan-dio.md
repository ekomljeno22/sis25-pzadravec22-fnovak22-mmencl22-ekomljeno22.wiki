# Praktičan dio
## 1. Postavljanje virtualne okoline

### 1.1 Preuzimanje programa i datoteka

Prvo je potrebno preuzeti i instalirati program Oracle Virtual Box na poveznici: https://www.virtualbox.org/wiki/Downloads .
Za ovaj projekt, koristila se verzija Windows hosts (v 7.2.4).

Zatim je potrebno preuzeti datoteke za virtualne strojeve. Koristit će se dva virtualna strja: jedan Kali Linux, a drugi običan Ubuntu.


Kali Linux virtualni stroj se preuzima na slijedećoj poveznici: https://www.kali.org/get-kali/#kali-virtual-machines . Potrebno je odabrati vrstu virtualnog stroja koja je prikladna za Oracle VirtualBox (vidi sliku ispod).

<p align="center">
 <a href="https://github.com/user-attachments/assets/ef2e2c4b-264d-4cfd-bd50-b9c067b72dff?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/ef2e2c4b-264d-4cfd-bd50-b9c067b72dff" width="700"/>
  <a/>
<p/>

U trenutnu izrade projekta, koristila se slijedeća verzija Kali Linux vritualnog stroja: `kali-linux-2025.3-virtualbox-amd64` .


Ubuntu virtualni stroj se preuzima na slijedećoj poveznici (vidi sliku ispod): https://ubuntu.com/download/desktop.

<p align="center">
 <a href="https://github.com/user-attachments/assets/b911d4a7-cea1-4333-a96c-ce1484ce06b2?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/b911d4a7-cea1-4333-a96c-ce1484ce06b2" width="700"/>
  <a/>
<p/>

U trenutnu izrade projekta, koristila se slijedeća verzija Ubuntu vritualnog stroja: `ubuntu-24.04.3-desktop-amd64.iso` .

Virtualni stroj Ubuntu će biti Mail server, a virtual stroj Kali Linux će biti napadač na Mail server.


### 1.2 Postavljanje virtualnih strojeva unutar VirtualBox-a

**Kali Linux**

Prvo je potrebno raspakirati preuzetu zip arhivu.
Nakon raspakiravanja bi se trebale pojaviti dvije datoteke: `.vbox` i `.vdi`.
Ako je moguće, preporuča se pohraniti datoteke na SDD disk radi boljih performansa.
Kako bi se virtualni stroj ubacila u VirtualBox, potrebno je napraviti dvostruki klik na `.vbox` datoteku.
Ako je sve dobro, virtualni stroj bi se trebao pojaviti u listi virtualnih strojeva (vidi sliku ispod):

<p align="center">
 <a href="https://github.com/user-attachments/assets/51fbb6ea-671f-4d8e-89ea-7632fde565f8?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/51fbb6ea-671f-4d8e-89ea-7632fde565f8" width="300"/>
  <a/>
<p/>

**Ubuntu**

Prvo je potrebno pokrenuti program VirtualBox. Zatim u glavnom izborniku treba odabrati "Machines" i nakon toga pritisnuti gumb "New".
Otvara se čarobnjak za postavljanje novog virtualnog stroja. 

1. Grupa opcija: "Virtual machine name and operating system".

Potrebno dodijeliti ime virtualnom stroju, odabrati mjesto gdje će se pohraniti njegove datoteke, i najvažnije, potrebno je odabrati ispravnu datoteku instalacije virtualnog stroja Ubnutnu (vidi sliku ispod).

<p align="center">
 <a href="https://github.com/user-attachments/assets/830f036a-1a9b-44c6-9f5e-13521a6b8901?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/830f036a-1a9b-44c6-9f5e-13521a6b8901" width="700"/>
  <a/>
<p/>


2. Grupa opcija: "Set up unattended guest OS installation"

Ovdje je potrebno dodijeliti vlastito proizvoljno korisničko ime i lozinku (lozinku je potrebno zapamtiti jer će biti potrebna za pristup).
Host name i domain name za sada nije toliko bitan jer se oni mogu kasnije mijenjati po potrebi.
OBAVEZNO odabrati opciju "Install Guest Additions" kako bi virtualni stroj mogao imati bolje performanse.

<p align="center">
 <a href="https://github.com/user-attachments/assets/efc960bc-e4af-4e14-a8de-3d84a3909cdd?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/efc960bc-e4af-4e14-a8de-3d84a3909cdd" width="700"/>
  <a/>
<p/>

3. Grupa opcija: "Specify virtual hardware"

Preporuča se dodijeliti najmanje 4GB rama i barem dva procesora. Također se preporuča ostati u zelenom području kod oba klizača.


<p align="center">
 <a href="https://github.com/user-attachments/assets/3ac5df0b-b67c-4ba0-9da2-c05c41296383?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/3ac5df0b-b67c-4ba0-9da2-c05c41296383" width="700"/>
  <a/>
<p/>

4. Grupa opcija: "Specify virtual hard disk"

Potrebno je stvoriti novi virtualni hard disk. Preporuča se uzeti batem 30GB prostora.

<p align="center">
 <a href="https://github.com/user-attachments/assets/88bf1540-0696-43e5-a738-3cd364c7c6bd?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/88bf1540-0696-43e5-a738-3cd364c7c6bd" width="700"/>
  <a/>
<p/>


Konačno, potrebno je pritisnuti gumb "Finish".
Nakon toga se automatski pokreće virtualni stroj i na njemu se pokreću dodatne instalacije.
Potrebno je ostaviti virtualni stroj da se do kraja instalira.
Ovo može potrajati i sat vremena, ovisno o brzini host računala.
Kada se u virtualnom stroju pojavi prozor za prijavu, tada je instalacija uspiješma.
(Napomena: Ukoliko piše da je nakon instalacije došlo do neke pogreške, samo je potrebno isključiti virtualni stroj i ponovo ga pokrenuti. Tada će instalacija biti dovršena. Ako se je moguće prijaviti u virtualnom stroju, tada je sve uredu.).

### 1.3 Konfiguriranje virtualnih strojeva unutar VirtualBox-a

Potrebno je izraditi novi NAT Network kako bi virtualni strojevi mogli imati pristup internetu.
Za to se mora otići na Network karticu u glavnom izborniku VirtualBox-a (ili File -> Tools -> Network).
Pod karticom "NAT Networks" je potrebno dodati novu NAT mrežu sa slijedećim postavkama (vidi sliku ispod):


<p align="center">
 <a href="https://github.com/user-attachments/assets/a3f89713-f868-460a-afd7-2d71163306ff?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/a3f89713-f868-460a-afd7-2d71163306ff" width="900"/>
  <a/>
<p/>


**Kali Linux**

U kartici za pregled dostupnih virtualnih strojeva je potrebno odabrati virtualni stroj Kali Linux i zatim pritisnuti gumb "Settings".
Preporuča se odmah pod karticom General, u Features odabrati "Bidirectional" za opcije "Shared clipboard" i "Drag-and-drop".
Zatim je potrebno otići na karticu Network.
Potrebno je postaviti dva mrežna adaptera.
Za Adapter 1 je potrebno postaviti:
 - ✅ Enable Network Adapter
 - Attached to: `NAT Network`
 - Name: `NatNetwork`

I za Adapter 2:
 - ✅ Enable Network Adapter
 - Attached to: `Internal Newtork`
 - Name: `intnet`


Zatim je potrebno spremiti promijene i pokrenuti virtualni stroj Kali Linux.
Zadane vrijednosti korisničkog imena i lozinke za Kali Iinux su:
 - Korisničko ime: `kali`
 - Lozinka: `kali`



**Ubuntu**

U kartici za pregled dostupnih virtualnih strojeva je potrebno odabrati virtualni stroj Ubuntu i zatim pritisnuti gumb "Settings".
Preporuča se odmah pod karticom General, u Features odabrati "Bidirectional" za opcije "Shared clipboard" i "Drag-and-drop".
Zatim je potrebno otići na karticu Network.
Potrebno je postaviti dva mrežna adaptera.
Za Adapter 1 je potrebno postaviti:
 - ✅ Enable Network Adapter
 - Attached to: `NAT Network`
 - Name: `NatNetwork`

I za Adapter 2:
 - ✅ Enable Network Adapter
 - Attached to: `Internal Newtork`
 - Name: `intnet`



