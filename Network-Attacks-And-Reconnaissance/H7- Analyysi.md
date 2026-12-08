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
