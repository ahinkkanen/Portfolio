# H7 Analyysi


## x) Luntti.


# Luntti: Network Attacks and Reconnaissance (H1–H7)

> Koottu kurssin omista harjoituksista (H1–H6) ja niiden tuottamista havainnoista.
> Tarkoitus: toimia käytännönläheisenä "cheat sheet" -muistilistana verkkoliikenteen
> analyysiin, manipulointiin ja purkamiseen ilman teknisiä testejä tietokoneella.

---

## 1. Sähkömagneettinen spektri ja radiotekniikan perusteet (H1)

- Spektri jakautuu karkeasti: radioaallot (matala taajuus, FM/AM) → mikroaallot
  (Bluetooth, WiFi, 4G/5G) → infrapuna → korkeimmat taajuudet (röntgen, sädehoito).
- **Käänteinen suhde:** aallonpituus kasvaa ↔ taajuus laskee ↔ läpäisevyys kasvaa
  mutta nopeus (tiedonsiirto) laskee. Lyhyempi aallonpituus = parempi nopeus,
  huonompi läpäisy, pienempi antenni.
- **WebSDR** (websdr.org) mahdollistaa minkä tahansa nettiin kytketyn SDR-vastaanottimen
  kuuntelun selaimella — hyödyllinen passiiviseen radioliikenteen tiedusteluun ilman
  omaa laitteistoa.
- Modulaatiotyypit vaikuttavat kuuluvuuteen: **LSB** (kaukaiset/heikot signaalit),
  **AM** (lähempänä olevat, selkeä puhe).
- **ADS-B** (lentokoneiden paikannusjärjestelmä): lentokone lähettää oman sijaintinsa,
  tunnisteensa, korkeutensa ja suuntansa radioaaltoina → julkisesti seurattavissa
  esim. globe.adsbexchange.com. Sotilaskoneissa data usein naamioitu (n/a-kentät).
- **Muistisääntö:** mitä alempi taajuus, sitä kauemmas ja läpi esteiden kantaa, mutta
  hitaammin ja vähemmän dataa.

### Oma lisäys
- Aallonpituuden ja taajuuden yhteys: `λ = c / f` (c = valonnopeus ≈ 3×10⁸ m/s).
  Tätä kannattaa osata laskea ulkoa ilman laskuria H3-tyylisiin pohdintoihin.
- SDR-vastaanottimia (esim. RTL-SDR -tikut) käytetään laajasti myös lentoliikenteen,
  sääbaluunien ja IoT-laitteiden (433/868/915 MHz) passiiviseen tiedusteluun — tämä
  linkittyy suoraan H3:n rtl_433-harjoitukseen.

---

## 2. Wireshark ja TCP/IP-liikenteen sieppaus (H2)

- Wireshark = johtava verkkoliikenteen sniffaustyökalu. Sininen evä = aloita kaappaus,
  punainen neliö = lopeta.
- Linux-verkkoliittymien nimeämiskäytäntö (systemd): `en*` = kiinteä Ethernet,
  `wl*` = WLAN, `lo` = loopback.
- Peruskomennot liittymien tarkasteluun: `ip a`, `ip route`.
- **TCP/IP-kerrokset yhdessä paketissa:**
  - Sovelluskerros: esim. TLS 1.3
  - Kuljetuskerros: TCP, lähde-/kohdeportti (esim. 443 = HTTPS)
  - Internetkerros: IPv4/IPv6, lähde- ja kohdeosoite
  - Linkkikerros: Ethernet II, MAC-osoitteet
- Nykyliikenne on valtaosin salattua: **TLS** ja **QUIC** ovat yleisimmät — "selkeää"
  HTTP-liikennettä on nykyään harvinaista löytää.
- Vaikka liikenne on salattua, **DNS-kyselyt** paljastavat usein mitä sivustoja
  käyttäjä selaa, vaikka itse sisältö on salattu.
- Hyödyllisiä Wireshark-suodattimia:
  - `dns.flags.response == 0` → lähtevät DNS-kyselyt
  - `tls.handshake.type == 1` → TLS Client Hello -viestit (paljastaa mihin
    palvelimiin yritetään yhteyttä)
  - `http` → selkeä HTTP-liikenne
  - `icmp` → ping-liikenne
- **MAC-osoitteen valmistajan selvitys** (esim. maclookup.app) ei aina toimi —
  satunnaistetut/yksityiset MAC-osoitteet (privacy MAC, yleistä mobiililaitteissa
  ja virtuaalikoneissa) eivät paljasta valmistajaa.

### Oma lisäys
- Satunnaistettu MAC-osoite tunnistaa toisesta bitistä: jos osoitteen toinen
  heksadesimaalimerkki on **2, 6, A tai E** (esim. `02:xx:xx...`), kyseessä on
  todennäköisesti lokaalisti hallittu/satunnaistettu osoite, ei valmistajan
  antama — tämä selittää H2g:n tuloksen.
- QUIC kulkee UDP:n päällä (portti 443), kun taas perinteinen TLS/HTTPS kulkee
  TCP:n päällä — jos Wireshark-suodattimessa näkyy paljon UDP/443-liikennettä
  Googlen/YouTuben palvelimille, kyse on todennäköisesti QUIC:sta.
- Hyödyllinen lisäsuodatin tiedustelussa: `tls.handshake.extensions_server_name`
  paljastaa SNI-kentästä kohdepalvelimen nimen, vaikka muu liikenne on salattu —
  tehokkaampi kuin pelkkä DNS-kysely, koska toimii myös silloin kun DNS on
  salattu (DoH/DoT).

---

## 3. Radiosignaalien demodulointi ja analysointi (H3)

- **rtl_433**: avoimen lähdekoodin ohjelma 433/868/915 MHz ISM-taajuuksilla
  toimivien IoT-laitteiden (sääasemat, kaukosäätimet, hälyttimet) signaalien
  dekoodaukseen.
  - Asennus: `sudo apt install rtl-433`
  - Ajo tiedostosta: `rtl_433 -r tiedosto.cs8`
  - Jos tiedosto on eri näytteenottotaajuudella/keskitaajuudella kuin oletus,
    pitää antaa parametrit: `rtl_433 tiedosto.cs8 -s 2M -f 433.92M`
    (`-s` = sample rate, `-f` = keskitaajuus)
- **URH (Universal Radio Hacker)**: graafinen työkalu radiosignaalien kaappaukseen,
  demodulointiin ja bittitason analyysiin.
  - Asennus: `pipx install urh`
  - Signal View → Demodulated näyttää raa'at bitit ja niiden kestot (µs-tasolla).
- Tiedostomuodot eroavat työkalujen välillä: URH tallentaa `.complex16s`,
  rtl_433 odottaa `.cs8`/`.cu8` — muunnos onnistuu pelkällä tiedostopäätteen
  vaihdolla (`cp tiedosto.complex16s tiedosto.cs8`), koska kyse on samasta
  raakadatan formaatista, vain eri nimellä.Network-Attacks-And-Reconnaissance
- Samaa komentoa toistetaan usein 2–4 kertaa (esim. KlikAanKlikUit, Proove,
  Nexa) — tämä on tarkoituksellinen **redundanssi**, jolla varmistetaan, että
  viesti menee perille, vaikka yksi lähetys häviäisi.
- **House Code / ID** erottaa fyysisen laitteen, vaikka protokolla/"merkki"
  näyttäisi eri työkaluissa erilaiselta.

### Oma lisäys
- rtl_433 ja URH ovat usein ketjutettavissa: URH:lla kaapataan ja tarkastellaan
  raakasignaali, rtl_433:lla tehdään nopea automaattinen protokollatunnistus.
  Käytännön työnkulku: kaappaa → tarkista tiedostomuoto/taajuus → aja rtl_433
  automaattiseen tunnistukseen → jos ei tunnistu, siirry URH:iin manuaaliseen
  bittianalyysiin.
- Monilla halvoilla 433 MHz -laitteilla (esim. autotallien ovenavaajat, vanhat
  kodin hälyttimet) ei ole minkäänlaista salausta tai rolling code -suojausta,
  jolloin signaalin voi teoriassa nauhoittaa ja toistaa suoraan (replay attack)
  — tämä on käytännön esimerkki siitä, miksi näiden laitteiden tiedustelu on
  turvallisuusmielessä merkityksellistä.

---

## 4. NFC ja RFID (H4)

- **RFID/NFC-teknologioita** on useita eri taajuuksilla ja suojaustasoilla —
  kaikki kortit eivät ole luettavissa samalla lukijalla/sovelluksella
  (esim. puhelimen NFC Tools -sovellus ei lue kaikkia korttityyppejä).
- **APDU (Application Protocol Data Unit)** — ISO/IEC 7816-4 -standardin mukainen
  viestiformaatti älykortin ja lukijan välillä:
  - Komento-APDU: `CLA` (luokka) + `INS` (käsky) + `P1, P2` (parametrit) +
    valinnainen `Lc` (datan pituus) + `Data` + `Le` (odotetun vastauksen pituus)
  - Vastaus-APDU: data + statustavut `SW1 SW2`, joista `90 00` = onnistui
- **Relay-hyökkäys**: hyökkääjä ei murra salausta, vaan välittää APDU-viestit
  reaaliaikaisesti kortin ja lukijan välillä pidemmän matkan yli (esim. varas
  lukee kortin uhrin taskusta ja välittää tiedot etäällä olevalle lukijalle).
- RFID-lompakot/korttikotelot suojaavat passiivista etälukua vastaan.
- Tunnettu tapaus: **Vision by VingCard -lukkojärjestelmän** suunnitteluvirhe
  (F-Secure, 2018) mahdollisti "Master Keyn" rakentamisen, joka avasi minkä
  tahansa saman järjestelmän hotellihuoneen yhden vierasavaimen datan pohjalta.

### Oma lisäys
- RFID/NFC-taajuudet kannattaa muistaa karkeasti kolmeen luokkaan:
  - **LF (125 kHz):** vanhat kulkukortit, eläinsirut — helposti kloonattavissa,
    ei juuri salausta.
  - **HF (13,56 MHz):** NFC, Mifare-kortit (bussikortit, kulkutunnisteet,
    kirjastokortit) — osa käyttää salausta (esim. Mifare DESFire), osa ei
    (Mifare Classic, joka on tunnetusti murrettavissa).
  - **UHF (860–960 MHz):** pitkän kantaman tunnisteet, logistiikka/varastot.
- Käytännön puolustuskeino relay-hyökkäystä vastaan: RFID-suojattu lompakko/kotelo
  tai kortin pitäminen offline-tilassa (osa puhelimista/korteista tukee tätä),
  koska relay-hyökkäys vaatii fyysisen kantaman sisällä olevan lukijan.

---

## 5. ARP-myrkytys, ICMP Spoofing ja TCP Session Hijacking (H5)

- **ARP-myrkytys (ARP poisoning / MITM):** hyökkääjä lähettää vääriä ARP-vastauksia,
  jotka saavat kaksi konetta luulemaan, että toisen IP-osoite kuuluu hyökkääjän
  MAC-osoitteeseen. Tämän jälkeen liikenne kulkee hyökkääjän kautta, vaikka
  osapuolet luulevat kommunikoivansa suoraan keskenään → mahdollistaa mm.
  salasanojen sieppaamisen (esim. `sshesame` väärän SSH-palvelimen simulointiin).
- **ICMP Spoofing:** ICMP (ping) -liikenne ei sisällä mitään todennusta — kuka
  tahansa verkossa voi väärentää ICMP-viestin näyttämään siltä, että se tulee
  toiselta koneelta, eikä vastaanottaja pysty tätä havaitsemaan.
- **TCP Session Hijacking:** kun hyökkääjä kuuntelee kahden koneen välistä TCP-
  istuntoa, se näkee istunnon tunnistetiedot (mm. sekvenssinumerot) ja voi niiden
  avulla lähettää oman paketin niin, että se näyttää tulevan toiselta laillisilta
  osapuolelta.
- **TCP SYN Flood:** palvelunestohyökkäys (DoS/DDoS), jossa lähetetään suuri
  määrä SYN-paketteja avaamatta yhteyttä loppuun → kohde varaa resursseja jokaista
  puolivalmista yhteyttä varten ja ruuhkautuu.
- Ympäristönä käytetään usein **Mininet**-verkkoemulaattoria + **Ryu**-SDN-
  kontrolleria harjoitusten turvalliseen ajamiseen ilman oikeaa verkkoa.

### Oma lisäys
- Kaikki kolme hyökkäystä (ARP-myrkytys, ICMP spoofing, TCP hijacking) perustuvat
  samaan perusongelmaan: **vanhat verkkoprotokollat (ARP, ICMP, TCP) eivät
  sisällä kryptografista todennusta** siitä, kuka viestin oikeasti lähetti —
  ne luottavat siihen, että osoitetiedot ovat totta.
- Käytännön suojautumiskeinoja, jotka kannattaa osata mainita analyysissä:
  - ARP-myrkytystä vastaan: **Dynamic ARP Inspection (DAI)** kytkimillä,
    staattiset ARP-taulukot kriittisissä järjestelmissä, 802.1X-todennus.
  - Session hijackingia vastaan: **TLS/SSH-salaus** (istunto ei ole enää
    kaapattavissa pelkällä sekvenssinumeroiden arvauksella, koska sisältö
    on salattu eikä pelkkä paketin uudelleenlähetys riitä ilman avaimia).
  - SYN Floodia vastaan: **SYN cookies**, rate limiting, palomuurin/kuormantasaajan
    tason suodatus.

---

## 6. WiFi-tiedustelu (H6)

- **airmon-ng**: asettaa WiFi-sovittimen monitorointitilaan (`sudo airmon-ng
  start wlan0`) — mahdollistaa kaiken ympäröivän liikenteen passiivisen kuuntelun,
  ei vain omaan verkkoon liittyvän.
- **airodump-ng**: kerää tiedot näkyvistä tukiasemista ja asiakaslaitteista.
  - `sudo airodump-ng wlan0mon -w tallennus --manufacturer --wps --band abg`
  - Rajaus yhteen kanavaan (`-c <kanava>`) voi paljastaa laitteita, jotka eivät
    näy yleisessä (kaikki kanavat kattavassa) skannauksessa.
- Keskeiset tiedot, jotka passiivisesta kuuntelusta selviävät **ilman kirjautumista
  verkkoon**:
  - Access Pointin kanava ja BSSID (MAC)
  - Asiakaslaitteiden MAC-osoitteet (huom: **AP ≠ client**, näitä ei pidä sekoittaa)
  - **Probe-pyynnöt**: laitteen aiemmin käyttämät/muistamat verkkonimet näkyvät,
    vaikka laite ei ole parhaillaan yhteydessä mihinkään — tietovuoto laitteen
    historiasta.
  - Piilotetun SSID:n paljastaminen on mahdollista deauth-hyökkäyksellä
    (`mdk4 wlan0mon p -t <BSSID> -f sanalista.txt`), joka pakottaa laitteen
    lähettämään uudelleen yhdistymispyynnön paljastaen verkon nimen.
- **Keskeinen oivallus:** WLAN-turvallisuutta ei voi koskaan perustaa tietojen
  piilottamiseen (security through obscurity), koska radioaallot leviävät
  vapaasti ja ovat aina jonkun kuunneltavissa.

### Oma lisäys
- Deauth-hyökkäyksen perusidea (hyödyllinen H7-analyysiin): 802.11-standardin
  **management-kehykset (mm. deauth/disassociate) eivät olleet alun perin
  salattuja/todennettuja** (ennen 802.11w/PMF:ää), joten kuka tahansa kantaman
  sisällä voi lähettää väärennetyn deauth-kehyksen minkä tahansa laitteen
  nimissä ja katkaista sen yhteyden.
- **PMF (Protected Management Frames, 802.11w)** on nykyaikainen suojaus juuri
  tätä vastaan — jos verkko tukee ja pakottaa PMF:n, deauth-hyökkäykset
  perinteisellä tavalla eivät enää toimi.
- Hyödyllinen yhteenveto passiivisen vs. aktiivisen tiedustelun erosta:
  - **Passiivinen** (vain kuuntelu, `airodump-ng` ilman injektiota): ei jätä jälkeä,
    mutta rajallinen (ei näe piilotettuja SSID:tä ilman, että joku liittyy).
  - **Aktiivinen** (esim. deauth piilotetun SSID:n paljastamiseksi): tehokkaampi,
    mutta huomattavissa/lokiutuvissa ja usein laitonta ilman lupaa.

---

## 7. Beacon-kehykset ja hallintaliikenne (H7 oma analyysi -pohja)

- **Beacon-kehykset**: Access Pointin jatkuvasti lähettämät "mainokset", jotka
  paljastavat ilman mitään kirjautumista:
  - SSID (verkon nimi)
  - BSSID (laitteen MAC, josta voi päätellä valmistajan ja usein myös
    reititinmallin)
  - Käytetty kanava
- Nämä ovat **management-kehyksiä (802.11 Management frames)**, jotka ovat
  lähtökohtaisesti suojaamattomia — tiedon saa täysin passiivisesti.
- **Toimintakelpoisuus (actionability):** kanava + BSSID riittää kohdistamaan
  jatkotoimet (deauth, kättelyn kaappaus) juuri oikealle laitteelle/taajuudelle;
  valmistajatieto taas auttaa löytämään laitekohtaisia tunnettuja haavoittuvuuksia.

---

## Yhteenveto: Punainen lanka koko kurssin yli

1. **Fyysinen kerros vuotaa aina tietoa** (H1, H3, H6): radioaallot, signaalit ja
   kehykset ovat lähtökohtaisesti kaikkien kuunneltavissa — ei voida estää,
   vain hidastaa tai salata sisältö.
2. **Vanhat protokollat (ARP, ICMP, 802.11 management, osin TCP) eivät sisällä
   todennusta** (H5, H6) → spoofing- ja hijacking-hyökkäykset perustuvat
   luottamukseen, ei tekniseen murtamiseen.
3. **Salaus ratkaisee sisällön, ei metadataa** (H2, H7): vaikka TLS/QUIC
   suojaa itse datan, DNS-kyselyt, SNI, beacon-kehykset ja probe-pyynnöt
   paljastavat silti paljon käyttäytymisestä.
4. **Työkaluketju tiedusteluun:**
   - Radiotaajuudet: WebSDR → rtl_433 → URH
   - IP-liikenne: Wireshark (suodattimet: dns, tls.handshake, icmp)
   - WiFi: airmon-ng → airodump-ng → (mdk4 deauth tarvittaessa)
   - NFC/RFID: NFC-lukijasovellukset / APDU-analyysi
5. **Puolustus ei koskaan perustu piilotteluun** — vaan vahvaan salaukseen,
   todennukseen (esim. PMF, DAI, SYN cookies) ja fyysiseen suojaukseen
   (RFID-lompakot).


## a) Analysoi signaali.

Minulla ei ollut tehtävän teko hetkellä saatavilla pahemmin mitään signaaleja nopeasti, joten suuntasin ````wiki.wireshark.org```` -sivustolle ja sieltä etsin harjoitus käyttöön olevan WiFi-signaalin analysoitavaksi. Valintani oli ````wpa-Induction.pcap````. Latasin sen sivustolta koneelleni.


<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/28c56245-a4aa-4f8f-bbb2-fb28d18bc50a" />

#### 

Tein harjoitusta varten uuden kansion ja siirsin tiedoston sinne.

````
mkdir H7

mv ~/Downloads/wpa-Induction.pcap ~/H7
````

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/46627b36-8cd3-4dd7-a380-5ff540efbb05" />

Seuraavaksi avasin ````Wiresharkilla```` tiedoston.

````
wireshark wpa-Induction.pcap
````

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/2e1e0e55-09bc-4272-93e1-2da236569c53" />


#### 

Tämä valitsemani signaalij pätkä sisältää 802.11 -standardin mukaista langatonta liikennettä. Koska analysoitavana ei ollut omaa verkkoni, tutkiminen ja sen julkaisu on turvallista ilman, että kenenkään oikeita tietoja päätyy julkiseen repooni. Analyysityökaluna käytin ainoastaan Wiresharkia.

Wiresharkista näin heti, että suurin osa liikenteestä on niin sanottuja Beacon -kehyksiä. Ne ovat tukiaseman ````Access Point```` lähettämiä ````"mainoksia"````, joilla se kertoo verkosta kaikille lähialueen laitteille. Pelkästään näitä kehyksiä tutkimalla selvisi erittäin nopeasti:

````
* Verkon nimi (SSID): Coherer

* Tukiaseman osoite (BSSID): Cisco-Linksys -valmistajan laite

* Kanava: Kanava, jolla verkko toimii
````

Kyllä on. Tämä ongelma on itse asiassa erittäin hyvä esimerkki siitä, miksi langattoman verkon tiedustelu on niin tehokasta. Pelkästään passiivisesti kuuntelemalla (ilman että kirjautuu verkkoon tai lähettää itse mitään) saa selville verkon rakenteen kannalta kriittiset tiedot. Tieto on toimintakelpoista, koska:

* Kanavan ja BSSID:n avulla hyökkääjä voi kohdistaa jatkotoimenpiteet (kuten deauth-hyökkäyksen tai kättelyn kaappauksen) juuri oikealle taajuudelle ja laitteelle.

* Valmistajan perusteella voidaan päätellä reitittimen malli ja etsiä siihen liittyviä tunnettuja haavoittuvuuksia.

Mikä yllätti?
Eniten yllätti se, kuinka paljon tietoa Wiresharkista löytyi pelkästään "Management"-kehyksistä (kuten juuri Beaconit). Koska kyseessä on harjoitustiedosto, se ei sisältänyt oikeaa salasanaa tai WPA3-kättelyä, mutta se osoitti konkreettisesti, että verkon perustiedot ovat aina julkisesti nähtävillä. Tämä vahvisti käsitystä siitä, että WLANin turvallisuutta ei voi koskaan perustaa verkon piilotteluun (esim. SSID:n piilottamiseen), koska radioaallot leviävät ympäristöön ja ne on aina mahdollista kaapata.



## Lähteet:


