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

Nakon dolaska na radnu površinu, potrebno je otvoriti komandnu liniju (terminal).
To se može napraviti tako da se pritisne desni klik miša bilo gdje na radnoj površini i odabere se opcija "Open Terminal Here".
Potrebno je testirati ako radi veza s internetom na način da se upiše komanda `ping 1.1.1.1`.
Ako ping radi, tada preskočite slijedeće korake za popravljanje NAT mreže i nastavite na dijelu za postavljanje unutarnje mreže.

Ako ping ne radi tada se pojavi poruka `ping: connect: Network is unreachable`.
Najvjerojatnije je problem da u novijim verzijama VritualBox-a i Windowsa, VirtualBox DHCP server ponekad pokvari.

Prvo je potrebno u komandnoj liniji upisati slijedeće komande ovim redoslijedom:
 - `sudo ip addr add 10.0.2.15/24 dev eth0`
 - `sudo ip route add default via 10.0.2.2`
 - `echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf`

Sada bi bing trebao raditi jer smo ručno dodijelili IP adresu mrežnom sučelju za NAT. Ipak je potrebno da se ručno može dobiti IP adresa iz DHCP servera za NAT pa je još potrebno napraviti nekoliko koraka:

Unijeti u komandnoj liniji slijedeće komande ovim redoslijedom
 - `sudo apt update`
 - `sudo apt install isc-dhcp-client`
 - `sudo ip addr del 10.0.2.15/24 dev eth0`

Zatim ugasite i ponovo pokrenite virtualni stroj Kali Linux.
Nakon ponovog pokretanja, unesite komandu koja šalje DHCP zahtjev za dobivanje IP adrese:
 - `sudo dhclient -v eth0`

Sada bi naredba `ping 1.1.1.1` trebala ispravno raditi.

Sada je još potrebno postaviti unutarnju mrežu kako bi virtualni strojevi mogli međusobno komunicirati.
Virtualnim strojevima će se ručno dodijeliti IP adrese za unutarnju mrežu.

U postavkama Kali Linux-a, potrebno je ručno postaviti statičnu IP adresu s slijedećim parametrima:

<p align="center">
 <a href="https://github.com/user-attachments/assets/914a7ccf-473b-4fb6-a30e-d7876c4004e5?raw=true" target="_blank">
  <img src="https://github.com/user-attachments/assets/914a7ccf-473b-4fb6-a30e-d7876c4004e5" width="600"/>
  <a/>
<p/>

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


Zatim je potrebno spremiti promijene i pokrenuti virtualni stroj.
Za pristup virtualnom stroju, potrebno je unijeti vrijednosti korisničkog imena i lozinke koje su bile postavljene ranije kod stvaranja virtualnog stroja.

Nakon dolaska na radnu površinu, potrebno je otvoriti komandnu liniju (terminal).
To se može napraviti tako da se pritisne desni klik miša bilo gdje na radnoj površini i odabere se opcija "Open in Terminal".
Potrebno je testirati ako radi veza s internetom na način da se upiše komanda `ping 1.1.1.1`.
Ako ping radi, tada preskočite slijedeće korake za popravljanje NAT mreže i nastavite na dijelu za postavljanje unutarnje mreže.

Ako ping ne radi tada se pojavi poruka `ping: connect: Network is unreachable`.
Najvjerojatnije je problem da u novijim verzijama VritualBox-a i Windowsa, VirtualBox DHCP server ponekad pokvari.

Prvo je potrebno u komandnoj liniji upisati slijedeće komande ovim redoslijedom:
- `sudo ip addr add 10.0.2.16/24 dev enp0s3`
- `sudo ip route add default via 10.0.2.2`
- `echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf`

Sada bi bing trebao raditi jer smo ručno dodijelili IP adresu mrežnom sučelju za NAT. Ipak je potrebno da se ručno može dobiti IP adresa iz DHCP servera za NAT pa je još potrebno napraviti nekoliko koraka:

Unijeti u komandnoj liniji slijedeće komande ovim redoslijedom
 - `sudo apt update`
 - `sudo apt install isc-dhcp-client`
 - `sudo ip addr del 10.0.2.16/24 dev enp0s3`

Zatim ugasite i ponovo pokrenite virtualni stroj.
Nakon ponovog pokretanja, unesite komandu koja šalje DHCP zahtjev za dobivanje IP adrese:
 - `sudo systemctl restart NetworkManager`
 - `sudo dhclient -v enp0s3`


Sada bi naredba `ping 1.1.1.1` trebala ispravno raditi.

Sada je još potrebno postaviti unutarnju mrežu kako bi virtualni strojevi mogli međusobno komunicirati.
Virtualnim strojevima će se ručno dodijeliti IP adrese za unutarnju mrežu.
Za to je potrebno unijeti ove komande istim redoslijedom:
- `sudo nmcli con add type ethernet con-name internal ifname enp0s8 ip4 192.168.100.50/24`
- `sudo nmcli con up internal`

**Testiranje povezanosti putem unutarnje mreže**

Na Kali Linux je potrebno testirati ako ispravno radi naredba ping (trebala bi taditi ispravno):
 - `ping 192.168.100.50`



### 2. Postavljanje Mail servera na Ubuntu

#### 2.1 Instalacija Postfixa (SMTP server)
Postavite hostname:
- `sudo hostnamectl set-hostname mail-server.lab`

Urdite hostnames (statičku lokalnu DNS tablicu):
- `sudo nano /etc/hosts`
- Potrebno je dodati zapis: `192.168.100.50 mail-server.lab mail-server` i  `192.168.100.10 kali-mail.lab`

Postavljanjem hostname-a i lokalnog mapiranja u /etc/hosts osigurava se ispravan identitet mail servera unutar SMTP komunikacije. 
Ovo je preduvjet za pravilno funkcioniranje i analizu SPF, DKIM i DMARC mehanizama.

- `sudo apt update`
- `sudo apt install postfix -y`

Odabrati:
- Opcija: `Internet Site`
- System mail name: `mail-server.lab`

Provjera ako radi:
- `systemctl status postfix`

sudo apt install mailutils -y

echo "Postfix radi" | mail -s "Test" root
sudo su -
mail
Unijeti broj: 1
Trebao bi se vidjeti mail

quit()
Vratite se na korisnika: su [korisnik]

#### 2.2 Instalacija Dovecot

sudo apt install dovecot-core dovecot-imapd -y
systemctl status dovecot

sudo adduser bob
sudo adduser alice

su - alice

echo "Pozdrav Bob!" | mail -s "Test mail" bob

su - bob
mail
1

Mail server je funkcionalan u lokalnoj mreži. Testni korisnici Alice i Bob mogu međusobno razmjenjivati mailove.

### 3. Kreiranje SPF

Instalacija BIND9 (to je lokalni DNS)
- `sudo apt install bind9 -y`

Ovo omogućuje simulaciju DNS-a za lokalnu domenu.
Kasnije će se tu dodavati SPF, DKIM i DMARC TXT zapisi.

Konfiguraciju BIND9 zona:
sudo nano /etc/bind/named.conf.local

```
zone "mail-server.lab" {
    type master;
    file "/etc/bind/db.mail-server.lab";
};
```

sudo cp /etc/bind/db.local /etc/bind/db.mail-server.lab
sudo nano /etc/bind/db.mail-server.lab

```
;
; BIND data file for local loopback interface
;
$TTL	604800
@	IN	SOA	mail-server.lab. root.mail-server.lab. (
			      2		; Serial
			 604800		; Refresh
			  86400		; Retry
			2419200		; Expire
			 604800 )	; Negative Cache TTL
;
@	IN	NS	mail-server.lab.
@	IN	A	192.168.100.50
@	IN	TXT	"v=spf1 ip4:192.168.100.50 ~all"
```


sudo systemctl restart bind9

dig txt mail-server.lab @127.0.0.1

```
;; ANSWER SECTION: mail-server.lab. 604800 IN TXT "v=spf1 ip4:192.168.100.50 ~all"
```




sudo apt install postfix-policyd-spf-python

sudo nano /etc/postfix/master.cf
```
policyd-spf unix - n n - 0 spawn user=policyd-spf argv=/usr/bin/policyd-spf
```

sudo nano /etc/postfix/main.cf

```
policyd-spf_time_limit = 3600
smtpd_recipient_restrictions =
   permit_mynetworks,
   permit_sasl_authenticated,
   reject_unauth_destination,
   check_policy_service unix:private/policyd-spf
```

sudo apt install swaks

### 4. Instalacija i konfiguracija DKIM

sudo apt install opendkim opendkim-tools -y

sudo gpasswd -a postfix opendkim

sudo nano /etc/opendkim.conf
Odkomentirati Logwhy, i staviti na yes
```
Logwhy yes
```
```
Canonicalization        relaxed/simple
Mode                    sv
SubDomains              no
```

Ispod SubDomains no
```
AutoRestart         yes
AutoRestartRate     10/1M
Background          yes
DNSTimeout          5
SignatureAlgorithm  rsa-sha256
```

na kraj još
```
# Map domains in From addresses to keys used to sign messages
KeyTable           refile:/etc/opendkim/key.table
SigningTable       refile:/etc/opendkim/signing.table

# Hosts to ignore when verifying signatures
ExternalIgnoreList  /etc/opendkim/trusted.hosts

# A set of internal hosts whose mail should be signed
InternalHosts       /etc/opendkim/trusted.hosts
```

sudo mkdir /etc/opendkim
sudo mkdir /etc/opendkim/keys
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod go-rw /etc/opendkim/keys

sudo nano /etc/opendkim/signing.table
```
*@mail-server.lab default._domainkey.mail-server.lab
*@*.mail-server.lab default._domainkey.mail-server.lab
```

sudo nano /etc/opendkim/key.table
```
default._domainkey.mail-server.lab mail-server.lab:default:/etc/opendkim/keys/mail-server.lab/default.private
```

sudo nano /etc/opendkim/trusted.hosts
```
127.0.0.1
::1
localhost
.mail-server.lab
```


Kreiranje javnog i privatnog ključa

sudo mkdir /etc/opendkim/keys/mail-server.lab

sudo opendkim-genkey -b 2048 -d mail-server.lab -D /etc/opendkim/keys/mail-server.lab -s default -v

sudo chown opendkim:opendkim /etc/opendkim/keys/mail-server.lab/default.private
sudo chmod 600 /etc/opendkim/keys/mail-server.lab/default.private

Objavljivanje privatnog ključa:
sudo cat /etc/opendkim/keys/mail-server.lab/default.txt

Iskopirati ovaj dio:
```
default._domainkey	IN	TXT	( 
 "v=DKIM1; h=sha256; k=rsa; "
 "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApx4K4yOYuMdpeYv3YQf2MoocCADgXCpHyIyzsGzNFdH5ZmnV+zPywvR8UjLZ6TzW6bjth8WIMHVVTB2akbrypfez7q+QGjxh6UNiJWMFUXf5Jl113gl06IM68IWgd//LG6PWQH9b0Nv5zqVeEakiRaYVQei4MvpAXp0cJw5qbRiCFk7DmJha0L39alFYUdM5GG4amephGVcXEE"
 "cxd9/URJM0hEcTNX+HOk/p0F8uDoCZcThul5PJFKvFXk28ishvBbrRDAJWRmgCnryq5Vbo/8U7+HbbUSgGBmekywBIGY76F3Je+KybBGAvF2eI+Zh/SLbN7TaEVfXf9Py6KPLDhwIDAQAB"
)
```


sudo nano /etc/bind/db.mail-server.lab

treba ovako izgledati (Serial na 3 + novi zapis):
```
;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     mail-server.lab. root.mail-server.lab. (
                              3         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      mail-server.lab.
@       IN      A       192.168.100.50
@       IN      TXT     "v=spf1 ip4:192.168.100.50 ~all"

default._domainkey      IN      TXT     (
 "v=DKIM1; h=sha256; k=rsa; "
 "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApx4K4yOYuMdpeYv3YQf2MoocCADgXCpHyIyzsGzNFdH5ZmnV+zPywvR8UjLZ6TzW6bjth8WIMHVVTB2akbrypfez7q+QGjxh6UNiJWMFUXf5Jl113gl06IM>
 "cxd9/URJM0hEcTNX+HOk/p0F8uDoCZcThul5PJFKvFXk28ishvBbrRDAJWRmgCnryq5Vbo/8U7+HbbUSgGBmekywBIGY76F3Je+KybBGAvF2eI+Zh/SLbN7TaEVfXf9Py6KPLDhwIDAQAB"
)

```

sudo systemctl restart bind9


Još treba:
sudo nano /etc/opendkim.conf

Odkomentirati `Nameservers` i Zakomentirati `TrustAnchorFile`:
```
#TrustAnchorFile	/usr/share/dns/root.key
Nameservers             127.0.0.1
```


sudo systemctl restart opendkim

sudo opendkim-testkey -d mail-server.lab -s default -vvv




Spajanje Postfix sa OpenDKIM

sudo mkdir /var/spool/postfix/opendkim
sudo chown opendkim:postfix /var/spool/postfix/opendkim

sudo nano /etc/opendkim.conf

Dio sa socketima mora se promijniti u ovo:
```
#Socket			local:/run/opendkim/opendkim.sock
#Socket			inet:8891@localhost
#Socket			inet:8891
Socket			local:/var/spool/postfix/opendkim/opendkim.sock
```

sudo nano /etc/default/opendkim

Zakomentirati stari SOCKER i staviti novi:
```
#SOCKET=local:$RUNDIR/opendkim.sock
SOCKET="local:/var/spool/postfix/opendkim/opendkim.sock" 
```

sudo nano /etc/postfix/main.cf

Na kraj dodati:
```
# Milter configuration
milter_default_action = accept
milter_protocol = 6
smtpd_milters = local:opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```

sudo systemctl restart opendkim postfix

### 7. Postavljanje Mail servera na Kali - za testiranje ispravnog rada Ubuntu Mail servera

#### 7.1 Instalacija Postfixa (SMTP server)
Postavite hostname:
- `sudo hostnamectl set-hostname kali-mail.lab`

Urdite hostnames (statičku lokalnu DNS tablicu):
- `sudo nano /etc/hosts`
- Potrebno je dodati zapis: `192.168.100.10 kali-mail.lab` i `192.168.100.50   mail-server.lab`


- `sudo apt update`
- `sudo apt install postfix -y`

Odabrati:
- Opcija: `Internet Site`
- System mail name: `kali-mail.lab`

Provjera ako radi:
- `systemctl status postfix`
sudo systemctl start postfix
sudo systemctl restart postfix

sudo apt install mailutils -y

echo "Postfix radi" | mail -s "Test" kali
sudo su -
mail
Unijeti broj: 1
Trebao bi se vidjeti mail

quit()

#### 7.2 Instalacija Dovecot

sudo apt install dovecot-core dovecot-imapd -y
sudo systemctl status dovecot
sudo systemctl start dovecot
sudo systemctl restart dovecot

### 7.3 Kreiranje SPF provjere na Kali Linux Mail serveru

sudo apt install postfix-policyd-spf-python

sudo nano /etc/postfix/master.cf
```
policyd-spf unix - n n - 0 spawn user=policyd-spf argv=/usr/bin/policyd-spf
```

sudo nano /etc/postfix/main.cf

```
policyd-spf_time_limit = 3600
smtpd_recipient_restrictions =
   permit_mynetworks,
   permit_sasl_authenticated,
   reject_unauth_destination,
   check_policy_service unix:private/policyd-spf
```

sudo systemctl restart postfix



Potrebno je na Kali Linux postaviti da može koristiti DNS od Ubuntu virtualnog stroja.
Za to je potrebno otići u Kali Linux na postavke:
 - Ikonica Kali Linux gore lijevo -> Ikona za postavke -> Advanced Network Configuration -> Wired Conection 1 -> IPv4 Settings
 - - Method na: `Automatic (DHCP) addresses only
 - - DNS servers na: `192.168.100.50, 10.0.0.1`


sudo systemctl restart NetworkManager


Sada ovo treba na ubuntu pisati:
echo "Test SPF" | mail -s "SPF test" kali@kali-mail.lab

Dobiveni mail na kali (samo se unese komanda `mail` da se vide mailovi):
```
Received-SPF: Pass (mailfrom) identity=mailfrom; client-ip=192.168.100.50; helo=mail-server.lab; envelope-from=filip@mail-server.lab; receiver=kali-mail.lab
```

Time se potvrdilo da radi SPF na Ubuntu.

Sada idemo potvrditi da radi DKIM.



sudo apt install opendkim opendkim-tools -y
sudo gpasswd -a postfix opendkim

sudo nano /etc/opendkim.conf
```
Mode                    v
Socket                  local:/var/spool/postfix/opendkim/opendkim.sock
```

sudo mkdir -p /var/spool/postfix/opendkim
sudo chown opendkim:postfix /var/spool/postfix/opendkim


sudo nano /etc/postfix/main.cf
```
# Milter configuration
milter_default_action = accept
milter_protocol = 6
smtpd_milters = local:opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```

sudo nano /etc/default/opendkim

Zakomentirati stari SOCKER i staviti novi:
```
#SOCKET=local:$RUNDIR/opendkim.sock
SOCKET="local:/var/spool/postfix/opendkim/opendkim.sock" 
```


treba dodati NAMESERVERS u postavke od opendkim conf.. treba sve to opisati TODO

sudo systemctl restart opendkim
sudo systemctl restart postfix


IZVOR:
https://www.linkedin.com/pulse/how-build-your-own-email-server-ubuntu-part-4-liviu-gelca-gda0e
