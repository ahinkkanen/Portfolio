# H7 Analyysi


## x) Luntti. 

### (Tehtävässä hyödynnetty Claude Sonnet 5 Low -kielimallia luomaan cheatsheet).

---

## 1. Radiospektri & WebSDR / ADS-B (H1)

- Spektri: radioaallot (FM/AM) → mikroaallot (BT/WiFi/4G/5G) → IR → röntgen/sädehoito.
- Käänteinen suhde: ↑ aallonpituus ↔ ↓ taajuus ↔ ↑ läpäisevyys, ↓ nopeus/kantama datalle.
- Aallonpituuden laskukaava: `λ = c / f`, c ≈ 299 792 458 m/s.
- WebSDR (websdr.org): valitse kanava → vieritä taajuutta signaalin voimakkuusmittarista → vaihda modulaatiota (LSB/USB/AM/FM) signaalin tyypin mukaan.
  - LSB/USB: kaukaiset/heikot signaalit (amatööriradio, lyhytaalto).
  - AM: lähempänä olevat yleisradiokanavat.
- ADS-B-seuranta: globe.adsbexchange.com — hex-koodi, kutsutunnus, rekisteri, barometrinen korkeus kaikki julkisesti saatavilla ilman mitään kirjautumista.

### Oma lisäys
- RTL-SDR-tikuilla pääsee itse vastaanottamaan ADS-B:tä: `rtl_adsb` tai `dump1090 --interactive`.
- 433/868/915 MHz ISM-taajuudet (IoT, kaukosäätimet, sääasemat) linkittyvät suoraan H3:een — sama laitteisto (RTL-SDR/HackRF) kattaa kaiken tässä osiossa.

---

## 2. Wireshark / tcpdump / tshark (H2)

### Kaappaus
```bash
sudo wireshark                                    # GUI, valitse liitäntä
sudo wireshark -i wlan0mon &
wireshark tiedosto.pcap
sudo tcpdump -i eth0 -w cap.pcap
sudo tcpdump -i eth0 -w cap.pcap -s 0              # ei truncate
sudo tcpdump -i eth0 -n port 80 -A                 # tulosta HTTP teksti suoraan
sudo tshark -i eth0 -w cap.pcap -a duration:60
tshark -r cap.pcap -Y "http.request"
tshark -r cap.pcap -T fields -e ip.src -e ip.dst -e frame.time
```

### Linux-verkkokomennot
```bash
ip a                       # liitännät (en*=Ethernet, wl*=WLAN, lo=loopback, systemd-nimeää)
ip route
iwconfig
arp -n
```

### Hyödylliset display-suodattimet
```bash
dns.flags.response == 0                           # lähtevät DNS-kyselyt
dns.flags.response == 1
tls.handshake.type == 1                           # Client Hello
tls.handshake.extensions_server_name              # SNI — paljastaa kohteen vaikka DNS salattu (DoH/DoT)
http.request
http contains "password"
ftp or ftp-data or telnet                         # selväkieliset protokollat, hae aina ensin
icmp
arp.duplicate-address-detected                    # ARP-myrkytyksen merkki
tcp.flags.syn==1 and tcp.flags.ack==0              # SYN flood / scan -jälki
tcp.analysis.retransmission
eapol                                             # WPA-kättely
wlan.fc.type_subtype == 0x08                      # Beacon frame
wlan.fc.type_subtype == 0x0c                      # Deauth frame
```

### Data/credential extraction
```bash
File > Export Objects > HTTP            # purkaa siirretyt tiedostot
Follow > TCP/HTTP/TLS Stream            # koko istunto luettavaksi
tshark -r cap.pcap --export-objects http,./out/
strings cap.pcap | grep -i pass
```

### TCP/IP-kerrokset (muista nimetä analyysissä aina kaikki neljä)
```bash
Linkkikerros: Ethernet II, MAC-osoitteet
Internetkerros: IPv4/IPv6, src/dst-osoite
Kuljetuskerros: TCP/UDP, src/dst-portti
Sovelluskerros: TLS/HTTP/DNS/...
```

### Oma lisäys
- Satunnaistettu/yksityinen MAC: jos toinen heksamerkki on **2, 6, A tai E** (esim. `02:xx:..`), osoite on lokaalisti hallittu/satunnaistettu → maclookup.app ei anna valmistajaa, täysin normaalia modernissa laitteessa/VM:ssä.
- QUIC = UDP/443, TLS/HTTPS = TCP/443. Paljon UDP/443-liikennettä Google/YouTube-palvelimille = QUIC.
- `tls.handshake.extensions_server_name` on tehokkaampi kuin pelkkä DNS-suodatin, koska toimii myös kun DNS on salattu.

---

## 3. RF-signaalien demodulointi: rtl_433 & URH (H3)

### rtl_433
```bash
sudo apt install rtl-433
rtl_433                                    # live-kuuntelu, oletustaajuus 433.92M
rtl_433 -f 868.3M                          # eri taajuus
rtl_433 -r tiedosto.cu8                    # analysoi tallennettu tiedosto
rtl_433 tiedosto.cs8 -s 2M -f 433.92M      # jos sample rate/taajuus poikkeaa oletuksesta (-s = sample rate)
rtl_433 -A                                 # analyze mode: tuntemattoman protokollan pulssianalyysi
rtl_433 -F json                            # JSON-output jatkokäsittelyyn
```
Tiedostomuoto-muunnos (URH `.complex16s` ↔ rtl_433 `.cs8`, sama raakaformaatti):

```bash
cp nauhoitus.complex16s nauhoitus.cs8
```

### URH (Universal Radio Hacker)
```bash
sudo apt install pipx
pipx install urh
pipx ensurepath
urh
```

GUI-workflow: avaa tiedosto → **Signal View → Demodulated** (bittitaso, raakabittien kestot µs) → **Analysis** (protokollan automaattinen tunnistus) → **Generator** (signaalin rakennus/replay-lähetys).
Info-painike (sininen, vas. yläkulma) näyttää keston, sample countin ja taajuuden suoraan tiedostosta.

### Oma lisäys
- Työnkulku CTF:ssä: kaappaa/saa tiedosto → tarkista tiedostopääte+taajuus (usein tiedoston nimessä, esim. `433_92MHz-2MSps`) → aja ensin `rtl_433` automaattitunnistukseen → jos ei tunnista, URH:iin manuaaliseen bittianalyysiin.
- Toistuva sama House Code/ID kolmesti/neljästi peräkkäin = tarkoituksellinen redundanssi (varmistetaan perillemeno), ei kolme eri laitetta.
- Monilla halvoilla 433 MHz -laitteilla ei ole rolling code -suojausta → raakasignaalin tallennus + suora toisto (replay) toimii sellaisenaan.

---

## 4. NFC / RFID (H4)

- Taajuusluokat (muista ulkoa):
  - **LF 125 kHz**: vanhat kulkukortit, eläinsirut — ei salausta, helposti kloonattavissa.
  - **HF 13,56 MHz**: NFC, Mifare (bussikortit, kirjastokortit) — osa salattu (DESFire), osa ei (Classic = tunnetusti murrettavissa).
  - **UHF 860–960 MHz**: pitkä kantama, logistiikka.
- APDU-rakenne (ISO/IEC 7816-4):
  - Komento: `CLA INS P1 P2 [Lc Data] [Le]`
  - Vastaus: `[Data] SW1 SW2` — `90 00` = onnistui.
- Relay-hyökkäys: APDU-viestit välitetään reaaliajassa kortin ja lukijan välillä ilman salauksen murtoa.

### Työkaluja
```bash
# Androidilla/iOS:
NFC Tools (App Store / Play Store)         # lue/kirjoita tagit

# Linuxilla (jos NFC-lukija kytketty):
nfc-list                                   # libnfc: listaa lähellä olevat tagit
nfc-poll
mfoc -O dump.mfd                           # Mifare Classic -avainten/datan purku (heikko salaus)
mfdread / mfdwrite                         # Mifare Classic dump-työkalut
```

### Oma lisäys
- Puolustus relay-hyökkäystä vastaan: RFID-suojattu lompakko/kotelo (estää fyysisen kantaman sisäisen luvun), koska hyökkäys vaatii lukijan fyysisesti lähelle korttia.
- Mifare Classic -kortit murrettavissa `mfoc`/`mfcuk`-työkaluilla heikon avainalgoritmin takia — CTF:ssä ensimmäinen asia mitä kokeilla jos kortti on Mifare Classic.

---

## 5. ARP-myrkytys, ICMP Spoofing, TCP Hijacking, SYN Flood (H5)

### Mininet-ympäristön pystytys
```bash
ryu-manager ryu.app.simple_switch_13
sudo mn --topo single,3 --mac --switch ovsk --controller remote
pingall                                            # testaa yhteydet
xterm h1                                           # avaa host-terminaali
```

### ARP-myrkytys
```bash
arp -n                                             # ARP-taulu ennen/jälkeen
sudo arpspoof -i eth0 -t 10.0.0.1 10.0.0.2          # dsniff-paketin työkalu
ettercap -T -M arp:remote /10.0.0.1// /10.0.0.2//   # vaihtoehto GUI/CLI
sshesame -port 22 -listen_address 0.0.0.0           # väärennetty SSH-palvelin kredentiaalien sieppaukseen
ssh-keygen -R <host>                                # poista vanha host-avain jos uhri yhdistää "oikeaan" koneeseen myrkytyksen jälkeen
```


Toimintaperiaate: väärät ARP-vastaukset → kohteet luulevat toisen IP:n kuuluvan hyökkääjän MAC:lle → liikenne kulkee hyökkääjän kautta (MITM).

### ICMP Spoofing
```bash
python sniff_icmp.py          # (labran oma skripti) kuuntele ICMP echo request/reply
ping 10.0.0.1                 # generoi liikennettä toiselta hostilta
hping3 -1 -a <spoofed_ip> <target>   # väärennetty lähdeosoite ICMP-paketissa
```


Periaate: ICMP ei sisällä todennusta → kuka tahansa verkossa voi väärentää lähdeosoitteen.

### TCP Session Hijacking
```bash
python tcp_server.py
python tcp_client.py
python sniff_tcp_session.py   # kuuntele sekvenssinumerot
python tcp_hijack.py          # lähetä väärennetty paketti oikealla seq/ack-numerolla
```

### TCP SYN Flood (turvallinen simulaatio)
```bash
sudo python simple_tree_top.py
PYTHONPATH=: ryu-manager main.py
sudo python3 tree_topology.py
hping3 -S -p 80 --flood --rand-source <target>      # oikea SYN flood (vain omassa/luvallisessa ympäristössä!)
```

### Oma lisäys
- Yhteinen juurisyy kaikille kolmelle: ARP/ICMP/TCP eivät sisällä kryptografista todennusta lähettäjästä.
- Suojautuminen:
  - ARP: **Dynamic ARP Inspection (DAI)** kytkimillä, staattiset ARP-taulut kriittisissä koneissa.
  - Hijacking: TLS/SSH-salaus (sisältö ei paljastu vaikka seq-numero arvattaisiin).
  - SYN Flood: **SYN cookies**, rate limiting palomuurilla.
- `netstat -ant` / `ss -ant` nopeaan TCP-yhteyksien tilan tarkastukseen hyökkäyksen aikana.

---

## 6. WiFi-tiedustelu: airmon-ng / airodump-ng / mdk4 (H6)

### Monitor mode & peruskuuntelu
```bash
sudo airmon-ng check kill                 # tapa häiritsevät prosessit (NetworkManager yms.)
sudo airmon-ng start wlan0                # käynnistä monitor mode (wlan0 -> wlan0mon)
sudo airmon-ng stop wlan0mon              # palauta normaalitila
iwconfig                                  # tarkista liitäntä monitor-tilassa
```

### airodump-ng — tiedustelu
```bash
sudo airodump-ng wlan0mon
sudo airodump-ng wlan0mon -w scan --manufacturer --wps --band abg      # koko skannaus, kaikki kanavat
sudo airodump-ng wlan0mon -w scanc11 --manufacturer --wps -c 11        # rajaa yhteen kanavaan (paljastaa lisää clienttejä!)
sudo airodump-ng wlan0mon --bssid <AP-MAC> -c <kanava> -w handshake    # kohdista yhteen AP:iin, WPA-kättelyn kaappaukseen
```


Sarakkeista: `BSSID` = AP:n MAC, `STATION` = asiakaslaitteen MAC (älä sekoita näitä keskenään), `PWR` = signaalivoimakkuus, `CH` = kanava, `PROBES` = laitteen aiemmin käyttämät/muistamat SSID:t (vuotaa vaikka laite ei yhdistettynä).

### Deauth-hyökkäys (piilotetun SSID:n paljastus / handshake-kaappaus)
```bash
sudo aireplay-ng --deauth 10 -a <AP-BSSID> wlan0mon                    # aircrack-ng-paketin deauth
sudo aireplay-ng --deauth 10 -a <AP-BSSID> -c <client-MAC> wlan0mon    # kohdista yhteen clientiin
sudo mdk4 wlan0mon d -b blacklist.txt                                  # massadeauth
sudo mdk4 wlan0mon p -t <AP-BSSID> -f wordlist.txt                     # probe-flood: paljastaa piilotetun SSID:n
```

### WPA-kättelyn murto handshake-tiedostosta
```bash
aircrack-ng -w rockyou.txt -b <AP-BSSID> handshake-01.cap
hashcat -m 22000 handshake.hc22000 rockyou.txt                        # nopeampi GPU-pohjainen vaihtoehto
```

### Oma lisäys
- 802.11 **management-kehykset** (beacon, deauth, probe) ovat suojaamattomia ennen **PMF/802.11w**:tä → perinteinen deauth ei toimi jos AP pakottaa PMF:n.
- Passiivinen (pelkkä airodump-ng) vs. aktiivinen (deauth/mdk4) tiedustelu: passiivinen ei jätä jälkeä mutta ei näe piilotettua SSID:tä ilman, että joku liittyy; aktiivinen tehokkaampi mutta huomattavissa/lokiutuu.
- `wifi-rockyou.txt`-tyyppiset sanalistat (`/usr/share/wordlists/rockyou.txt`) ovat CTF:n peruslista brute-forceen.
- Muista aina tarkistaa `iwconfig`/`airmon-ng` ennen ja jälkeen jokaisen komennon — moni CTF-tehtävä kaatuu väärään liitäntänimeen (`wlan0` vs `wlan0mon`).

---

## 7. Beacon-kehykset & yleinen 802.11-analyysi (H7-pohja)

- Beacon-kehys paljastaa passiivisesti ilman kirjautumista: **SSID**, **BSSID** (→ valmistaja → tunnetut haavoittuvuudet mallikohtaisesti), **kanava**.
- Kanava+BSSID riittää kohdistamaan jatkotoimet (deauth, handshake-kaappaus) oikealle taajuudelle/laitteelle.
- Wiresharkissa 802.11-tallenteen pikatarkastus:
```bash
wlan.fc.type_subtype == 0x08       # Beacon
wlan.fc.type_subtype == 0x04       # Probe Request
wlan.fc.type_subtype == 0x05       # Probe Response
wlan.fc.type_subtype == 0x0c       # Deauthentication
wlan_mgt.ssid                      # SSID-kenttä
wlan.bssid == <mac>
```

---

## 8. Lista työkaluista:

| Tavoite | Työkalu / komento |
|---|---|
| Passiivinen pakettikaappaus | `tcpdump`, `wireshark`, `tshark` |
| Radiosignaalin dekoodaus (IoT, 433 MHz) | `rtl_433` |
| Radiosignaalin manuaalinen bittianalyysi | `urh` |
| WiFi-monitorointi | `airmon-ng`, `airodump-ng` |
| Deauth / piilotetun SSID:n paljastus | `aireplay-ng`, `mdk4` |
| WPA-kättelyn murto | `aircrack-ng`, `hashcat -m 22000` |
| ARP-myrkytys | `arpspoof`, `ettercap`, `sshesame` |
| ICMP/TCP spoofaus | `hping3`, räätälöidyt Python-skriptit (scapy) |
| NFC/RFID-luku | NFC Tools (mobiili), `libnfc` (`nfc-list`), `mfoc` |
| Host/porttiskannaus | `nmap` |

---








## Claude:n tekemä CTF -pohjainen listaus lisä


---

## 1. Siepatun liikenteen analyysi (Wireshark)

### 1.1 Perustarkistukset ensin

Avaa tallenne:
```bash
wireshark tallenne.pcap
```

Yleiskuva ennen mitään muuta:
- Yläpalkki: **Statistics > Protocol Hierarchy** — näet mitä protokollia tallenteessa on.
- Yläpalkki: **Statistics > Conversations** — ketkä puhuvat kenelle.
- Yläpalkki: **Statistics > Endpoints** — kaikki IP/MAC-osoitteet.

### 1.2 Hae selväkielinen data

Kirjoita Wiresharkin suodatinkenttään (ylhäällä, kynän kuvan vieressä), paina Enter:
```
ftp or ftp-data or telnet or http
```

Jos löytyy tiedostosiirtoja: **File > Export Objects > HTTP** (tai FTP) → valitse tiedosto → **Save**. Tallennu kansio kysytään, valitse mikä tahansa, esim. työpöytä.

### 1.3 Jos kaikki on salattua (TLS/QUIC)

Suodattimet:
```
dns.flags.response == 0
```
```
tls.handshake.extensions_server_name
```

### 1.4 Koko keskustelu kerralla luettavaksi

1. Klikkaa hiiren oikealla mitä tahansa TCP/HTTP-pakettia.
2. Valitse **Follow > TCP Stream** (tai HTTP Stream).
3. Uusi ikkuna näyttää koko keskustelun tekstinä.

### 1.5 Nopea tekstihaku koko tiedostosta (terminaalissa)

Avaa terminaali. Siirry kansioon jossa pcap on, esim.:
```bash
cd ~/Downloads
```
Aja:
```bash
strings tallenne.pcap | grep -i flag
```
Tämä tulostaa suoraan rivit, joissa lukee "flag" (isot/pienet kirjaimet ei väliä `-i`).

Hex-muotoisen "flag"-sanan haku (jos data on hexinä eikä suorana tekstinä):
```bash
tshark -r tallenne.pcap -T fields -e data.data | grep -i "666c6167"
```
(`666c6167` = sana "flag" hexinä)

### 1.6 Muut tavat

**ICMP-paketin data-kenttä:**
1. Suodatin: `icmp`
2. Klikkaa yksi paketti.
3. Alapaneelissa laajenna **"Internet Control Message Protocol"** ja katso **Data**-rivi.
4. Oikealla hex-paneelissa (View > Show Packet Bytes jos ei näy) näet raa'an datan — lue se tavallisena tekstinä tai ASCII:na.

**DNS-kyselyn nimikenttä:**
1. Suodatin: `dns`
2. Katso **Queries > Name**-kenttä jokaisessa kyselyssä — jos nimi näyttää oudolta/pitkältä merkkijonolta tavallisen domainin sijaan, se voi olla koodattua dataa.

**Pakettien kommentit:**
1. Yläpalkki: **Statistics > Capture File Properties** — katso onko koko tiedostoon lisätty kommentti.
2. Yksittäisen paketin kommentti: klikkaa paketti hiiren oikealla → **Edit or Add Packet Comment**.

---

## 2. Radiosignaalit: rtl_433 ja URH

### 2.1 rtl_433 — ensimmäinen yritys

Avaa terminaali, siirry kansioon jossa signaalitiedosto on:
```bash
cd ~/Downloads
```
Aja suoraan:
```bash
rtl_433 -r tallenne.cu8
```

**Jos tulee virhe tai ei tunnista mitään**, tarkista tiedoston nimestä sample rate (esim. `2MSps` = 2M) ja taajuus (esim. `433_92MHz`), anna ne käsin:
```bash
rtl_433 tallenne.cs8 -s 2M -f 433.92M
```

### 2.2 Tiedostopäätteen muunto (jos tiedosto on `.complex16s`)

```bash
cp tallenne.complex16s tallenne.cs8
```
Tämä vain kopioi tiedoston uudella nimellä (sama data, rtl_433 vaatii tunnistettavan päätteen).

### 2.3 URH — jos rtl_433 ei tunnista mitään

Avaa terminaali, aja:
```bash
urh
```
Ohjelman GUI aukeaa.

1. **File > Open** → valitse signaalitiedosto.
2. Jos ohjelma kysyy sample rate -arvoa, anna sama arvo mikä oli tiedoston nimessä (esim. `2000000` jos nimessä lukee 2MSps).
3. Yläreunan välilehdistä valitse **"Analysis"** (joskus nimetty myös "Demodulated View").
4. Jos bittijono näyttää kohinalta, kokeile yläpalkin **"Autodetect"**-nappia ennen manuaalista säätöä.
5. Kun bitit näyttävät selkeältä toistuvalta kuviolta (ei satunnaiselta), siirry seuraavaan vaiheeseen (2.4).

### 2.4 Bittijonon muunto ASCII-tekstiksi — TÄYSI ESIMERKKI

Oletetaan että sait URH:sta/rtl_433:sta tämän bittijonon (kopioi se talteen, esim. Muistioon):
```
0110011001101100011000010110011101111011011100100110011001011111001100010011001100110011011101111101
```

**Vaihe 1 — Avaa teksti­editori** (esim. nano-tekstieditori terminaalissa):
```bash
nano bitit.txt
```
Liitä bittijono tiedostoon (ei välilyöntejä, kaikki yhdellä rivillä). Tallenna: paina `Ctrl+O`, sitten `Enter`, sulje: `Ctrl+X`.

**Vaihe 2 — Kirjoita Python-skripti, joka muuntaa bitit tekstiksi**

Avaa uusi tiedosto:
```bash
nano muunna.py
```
Kirjoita tiedostoon TÄSMÄLLEEN tämä (korvaa itse bittijono tarvittaessa omallasi, tai jätä se lukemaan `bitit.txt`-tiedostosta):
```python
with open("bitit.txt") as f:
    bits = f.read().strip()

tavut = [bits[i:i+8] for i in range(0, len(bits), 8)]
flagi = "".join(chr(int(tavu, 2)) for tavu in tavut)
print(flagi)
```
Tallenna: `Ctrl+O`, `Enter`, sulje: `Ctrl+X`.

**Vaihe 3 — Aja skripti**

Varmista että olet samassa kansiossa jossa `bitit.txt` ja `muunna.py` ovat (esim. `~/Downloads`), sitten:
```bash
python3 muunna.py
```
Tuloste näkyy suoraan terminaalissa, esim:
```
flag{rf_1337}
```

### 2.5 Toinen tapa, jos eka ei toimi:

**Korjaus A: bittijärjestys väärinpäin**

Muokkaa `muunna.py`-tiedostoa (`nano muunna.py`), lisää `[::-1]` kääntämään jokainen tavu:
```python
with open("bitit.txt") as f:
    bits = f.read().strip()

tavut = [bits[i:i+8] for i in range(0, len(bits), 8)]
flagi = "".join(chr(int(tavu[::-1], 2)) for tavu in tavut)
print(flagi)
```
Aja uudelleen: `python3 muunna.py`

**Korjaus B: CyberChef (ei vaadi terminaalia)**

1. Avaa selaimella CyberChef (gchq.github.io/CyberChef/).
2. Vasemmasta Operations-listasta hae ja raahaa "From Binary" keskelle (Recipe-alueelle).
3. Liitä bittijono yläoikealle Input-kenttään.
4. Tulos näkyy automaattisesti Output-kentässä.
5. Jos tulos on roskaa, raahaa "Reverse" ennen "From Binary" -operaatiota ja kokeile uudelleen.

### 2.6 rtl_433:n numerokentän purku hexiksi (jos flag on esim. `id`-kentässä)

Jos saat rtl_433:lta tulosteen jossa on epäilyttävä numero, esim. `"id":1718579058`:

Avaa terminaali, aja suoraan (ei tarvitse tiedostoa):
```bash
python3 -c "print(hex(1718579058))"
```
Tuloste on hex-muotoinen numero, esim. `0x666c6167`. Jaa se kahden merkin pareihin alusta lukien ja tarkista CyberChefin "From Hex" -operaatiolla, tai avaa `nano hex.py` ja kirjoita:
```python
numero = 1718579058
hex_arvo = hex(numero)[2:]   # poistaa "0x"-alun
tavut = [hex_arvo[i:i+2] for i in range(0, len(hex_arvo), 2)]
teksti = "".join(chr(int(t, 16)) for t in tavut)
print(teksti)
```
Aja: `python3 hex.py`

### 2.7 URH:n edistyneemmät toiminnot 

1. **Autodetect-nappi** Signal View -näkymässä — yrittää arvata modulaation ja bittikeston automaattisesti.
2. **Analysis-välilehti** — ryhmittelee viestit automaattisesti lähettäjittäin ("Participants") ja ehdottaa kenttätyyppejä (length, address, checksum).
3. **CRC-tunnistustyökalu** (Analysis-välilehden sisällä) — kokeilee automaattisesti eri tarkistussummatyyppejä (CRC-8, CRC-16 jne.) ja kertoo mikä täsmää.
4. **Simulator-välilehti** — protokollan tilakoneen rakennukseen, jos tehtävä vaatii kysely-vastaus-tyyppisen vuorovaikutuksen.
5. **Fuzzing-välilehti** — yhden kentän arvojen systemaattiseen läpikäyntiin ja uudelleenlähetykseen (Generator-tab).

Käytännön järjestys: avaa signaali → paina **Autodetect** → siirry **Analysis**-tabiin → katso ehdottaako se kenttiä/tarkistussummia automaattisesti ennen kuin alat tekemään mitään käsin.

---

## 3. NFC / RFID (Samsung-puhelin + writable-tagit)

### 3.1 Perusluku

1. Asenna/avaa **NFC Tools** -sovellus Samsung-puhelimessa (jos ei asennettuna: Play Store → hae "NFC Tools" → Asenna).
2. Avaa sovellus, valitse **Read**-välilehti (yleensä alhaalla).
3. Aseta puhelimen takaosa (NFC-anturi, yleensä yläosassa) tagin päälle ja pidä paikallaan ~1-2 sekuntia.
4. Tulos ilmestyy ruudulle — selaa **kaikki** listatut tietueet (recordit), ei vain ensimmäistä.

### 3.2 Jos teksti näyttää koodatulta (base64)

Esimerkki: tagilta luet `ZmxhZ3t0ZXN0fQ==`.

Avaa terminaali (jos käytössä tietokone) ja aja:
```bash
echo "ZmxhZ3t0ZXN0fQ==" | base64 -d
```
Tuloste: `flag{test}`

Jos vain puhelin käytössä (ei terminaalia): käytä selaimen kautta CyberChef-sivustoa, liitä teksti Input-kenttään, raahaa "From Base64" Recipe-alueelle.

### 3.3 Jos data on hexinä (MIME-record / raakadata)

Esimerkki: luet hex-jonon `666c61677b746573747d`.

Terminaalissa:
```bash
python3 -c "print(bytes.fromhex('666c61677b746573747d').decode())"
```
Tuloste: `flag{test}`

### 3.4 Useampi tagi

Kerää kaikki tagit ensin talteen (lue jokainen, kirjoita muistiin sen sisältö ja mahdollinen numerointi/UID), ja kokoa flagi vasta kun kaikki palat on luettu — järjestys ei välttämättä ole ilmeinen pelkästä fyysisestä sijainnista.

---

## 4. MITM / ARP-myrkytys / ICMP Spoofing / TCP Hijacking — tunnistus pcapista

### 4.1 ARP-myrkytyksen merkit

Wireshark-suodatin:
```
arp.duplicate-address-detected
```
Tarkista myös: **Statistics > Endpoints** → vertaa näkyykö sama IP-osoite kahdella eri MAC-osoitteella.

### 4.2 ICMP Spoofing -merkit

Suodatin:
```
icmp.type == 8 or icmp.type == 0
```
Klikkaa muutama paketti samasta väitetystä lähde-IP:stä ja vertaa **TTL**-kenttää (laajenna "Internet Protocol Version 4" -osio alapaneelissa) — jos TTL vaihtelee samalta IP:ltä, kyse on todennäköisesti väärennöksestä.

### 4.3 TCP Session Hijacking -merkit

Suodattimet:
```
tcp.analysis.retransmission
```
```
tcp.flags.reset == 1
```
Klikkaa hiiren oikealla TCP-pakettia → **Follow > TCP Stream** → katso kohta jossa keskustelu muuttuu oudoksi tai "vaihtaa puhujaa".

### 4.4 Nopea flagin haku näistä pcapeista

Terminaalissa, samassa kansiossa missä pcap on:
```bash
strings tallenne.pcap | grep -i flag
```
Jos ei löydy, kokeile hex-haku:
```bash
tshark -r tallenne.pcap -T fields -e data.data | grep -i "666c6167"
```

Todennäköisimmät flagin sijainnit: väärennetyn palvelimen (esim. feikki SSH/HTTP) lähettämä vastaus/banneri, ICMP-paketin data-kenttä, tai hijackatun TCP-istunnon sisällä lähetetty väärennetty viesti (löytyy Follow TCP Stream -näkymästä).

---

## 5. WiFi-murto (airmon-ng, airodump-ng, aircrack-ng)

Suorita kaikki komennot terminaalissa, `sudo`-komennot kysyvät salasanan — kirjoita se ja paina Enter (salasana ei näy kirjoitettaessa, se on normaalia).

### 5.1 Monitor mode käyttöön

```bash
sudo airmon-ng check kill
```
```bash
sudo airmon-ng start wlan0
```
Tarkista että toimi:
```bash
iwconfig
```
Pitäisi näkyä liitäntä nimeltä `wlan0mon` ja teksti `Mode:Monitor`.

### 5.2 Kohdeverkon etsintä

```bash
sudo airodump-ng wlan0mon
```
Odota kunnes näet kohdeverkon listassa. Kirjoita paperille/muistioon ylös:
- **BSSID** (muotoa `AA:BB:CC:DD:EE:FF`)
- **CH** (kanavanumero, esim. 6)

Pysäytä tämä komento painamalla `Ctrl+C`.

### 5.3 Handshaken kaappaus

Luo ensin kansio johon tallennat kaappauksen:
```bash
mkdir ~/wifi-crack
```
Aja (korvaa `<BSSID>` ja `<kanava>` edellisessä vaiheessa ylös kirjoittamillasi arvoilla):
```bash
sudo airodump-ng wlan0mon --bssid <BSSID> -c <kanava> -w ~/wifi-crack/handshake
```
Jätä tämä ikkuna auki ja pyörimään.

### 5.4 Pakota handshake (uusi terminaali-ikkuna)

Avaa **uusi** terminaali-ikkuna (älä sulje edellistä!). Aja:
```bash
sudo aireplay-ng --deauth 10 -a <BSSID> wlan0mon
```
Odota ~10-20 sekuntia, katso edellistä ikkunaa (5.3) — oikeassa yläkulmassa pitäisi ilmestyä teksti `WPA handshake: <BSSID>`.

### 5.5 Tarkista handshake tallentui

```bash
aircrack-ng ~/wifi-crack/handshake-01.cap
```
Jos tuloste sanoo "1 handshake", jatka seuraavaan.

### 5.6 Murra salasana

```bash
aircrack-ng -w /usr/share/wordlists/rockyou.txt -b <BSSID> ~/wifi-crack/handshake-01.cap
```
Jos sanalistaa ei löydy tuosta polusta, etsi se:
```bash
locate rockyou.txt
```
ja käytä löytynyttä polkua.

Odota — tämä voi kestää. Kun salasana löytyy, se tulostetaan suoraan ruudulle kohdassa "KEY FOUND!".

### 5.7 Vaihtoehtoinen, nopeampi murto (hashcat)

```bash
hcxpcapngtool -o ~/wifi-crack/handshake.hc22000 ~/wifi-crack/handshake-01.cap
```
```bash
hashcat -m 22000 ~/wifi-crack/handshake.hc22000 /usr/share/wordlists/rockyou.txt
```

### 5.8 Piilotetun SSID:n paljastus

```bash
sudo mdk4 wlan0mon p -t <BSSID> -f /usr/share/wordlists/rockyou.txt
```
SSID ilmestyy ruudulle kun oikea nimi löytyy listalta.

### 5.9 Lopuksi — palauta normaalitila

```bash
sudo airmon-ng stop wlan0mon
```
```bash
sudo service NetworkManager restart
```

---

## 6. Pikareferenssi: kaikki flagin sijaintivaihtoehdot yhdellä silmäyksellä

| Aihe | Todennäköisin flagin muoto |
|---|---|
| Wireshark-pcap | Selväkielinen teksti HTTP/FTP:ssä, tai ASCII ICMP/DNS-kentässä |
| rtl_433 | Koodattu numerokenttä (`id`), muunna hexiksi → ASCII |
| URH | Bittijono → tavut → ASCII, tarkista bittijärjestys jos roskaa |
| NFC/RFID | Suora teksti, base64, tai hex tagin sisällä |
| MITM/hijack-pcap | Väärennetyn palvelimen vastaus tai kaapatun istunnon sisältö |
| WiFi-murto | Itse WiFi-salasana, tai verkon takana oleva palvelu |

**Yleispätevä ensimmäinen komento minkä tahansa tiedoston kanssa:**
```bash
strings tiedosto | grep -i flag
```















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

Tämä valitsemani signaalin pätkä sisältää 802.11 -standardin mukaista langatonta liikennettä. Koska analysoitavana ei ollut omaa verkkoni, tutkiminen ja sen julkaisu on turvallista ilman, että kenenkään oikeita tietoja päätyy julkiseen repooni. Analyysityökaluna käytin ainoastaan Wiresharkia.

Wiresharkista näin heti, että suurin osa liikenteestä on niin sanottuja Beacon -kehyksiä. Ne ovat tukiaseman ````Access Point```` lähettämiä ````"mainoksia"````, joilla se kertoo verkosta kaikille lähialueen laitteille. Pelkästään näitä kehyksiä tutkimalla selvisi erittäin nopeasti:

````
* Verkon nimi (SSID): Coherer

* Tukiaseman osoite (BSSID): Cisco-Linksys -valmistajan laite

````

Tässä on mielestäni erittäin hyvä esimerkki siitä, miksi langattoman verkon tiedustelu on niin tehokasta. Pelkästään passiivisesti kuuntelemalla eli ilman, että kirjautuu verkkoon tai lähettää itse mitään saa jo selville verkon rakenteen kannalta kriittiset tiedot. 


### Hyökkäyspinta-alaa kasvattamista

````
* Kanavan ja BSSID:n avulla hyökkääjä voi kohdistaa jatkotoimenpiteet, kuten deauth-hyökkäyksen tai kättelyn kaappauksen juuri oikealle taajuudelle ja laitteelle.

* Valmistajan perusteella voidaan päätellä reitittimen malli ja etsiä siihen liittyviä tunnettuja haavoittuvuuksia ja payloadeja, joita jo olemassa.
````


## Lähteet:

* Claude Sonnet 5 Low
* Karvinen, T. 2026. Verkkoon tunkeutuminen ja tiedustelu. Luettavissa: https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/. Luettu: 2.12.2026.
* Wireshark. SampleCaptures. Luettavissa: https://wiki.wireshark.org/SampleCaptures. Luettu: 2.12.2026
