# H7 Analyysi


## x) Luntti.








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

Valitsin analysoitavaksi signaaliksi julkisen Wiresharkin harjoituskaappauksen ````wpa-Induction.pcap````. Tämä sisältää 802.11-standardin mukaista langatonta liikennettä. Koska analysoitavana ei ollut omaa verkkoa, sain harjoitella turvallisesti ilman, että kenenkään oikeita tietoja päätyy julkiseen repooni. Analyysityökaluna käytin Wiresharkia.

Mitä signaalista selvisi?
Kun avasin tiedoston Wiresharkiin, näin heti, että suurin osa liikenteestä on niin sanottuja Beacon-kehyksiä. Ne ovat tukiaseman (Access Point) lähettämiä "mainoksia", joilla se kertoo verkosta kaikille lähialueen laitteille. Pelkästään näitä kehyksiä tutkimalla selvisi erittäin nopeasti:

* Verkon nimi (SSID): Coherer

* Tukiaseman osoite (BSSID): Cisco-Linksys -valmistajan laite

* Kanava: Kanava, jolla verkko toimii

Onko tieto toimintakelpoista? (Is it actionable?)
Kyllä on. Tämä ongelma on itse asiassa erittäin hyvä esimerkki siitä, miksi langattoman verkon tiedustelu on niin tehokasta. Pelkästään passiivisesti kuuntelemalla (ilman että kirjautuu verkkoon tai lähettää itse mitään) saa selville verkon rakenteen kannalta kriittiset tiedot. Tieto on toimintakelpoista, koska:

* Kanavan ja BSSID:n avulla hyökkääjä voi kohdistaa jatkotoimenpiteet (kuten deauth-hyökkäyksen tai kättelyn kaappauksen) juuri oikealle taajuudelle ja laitteelle.

* Valmistajan perusteella voidaan päätellä reitittimen malli ja etsiä siihen liittyviä tunnettuja haavoittuvuuksia.

Mikä yllätti?
Eniten yllätti se, kuinka paljon tietoa Wiresharkista löytyi pelkästään "Management"-kehyksistä (kuten juuri Beaconit). Koska kyseessä on harjoitustiedosto, se ei sisältänyt oikeaa salasanaa tai WPA3-kättelyä, mutta se osoitti konkreettisesti, että verkon perustiedot ovat aina julkisesti nähtävillä. Tämä vahvisti käsitystä siitä, että WLANin turvallisuutta ei voi koskaan perustaa verkon piilotteluun (esim. SSID:n piilottamiseen), koska radioaallot leviävät ympäristöön ja ne on aina mahdollista kaapata.



## Lähteet:


