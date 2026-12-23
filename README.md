[Nederlands](README.md)

![Version](https://img.shields.io/badge/Version-1.0.0-red)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026%2B-blue.svg)](https://www.home-assistant.io/)

# 🚗 Laatste locatie van je geparkeerde auto terugvinden
<br>
<p align="center">
  <img src="Screenshot.png" width="500">
  <br>
  <em>Screenshot van de melding.</em>
</p>
<br>
<br>
<p align="center">
  <img src="Parkeren.png" width="500">
  <br>
  <em>2 buttons op je dashboard.</em>
</p>
<br>

Met deze automation en script kun je eenvoudig terugvinden waar je de auto hebt geparkeerd. <br>
Het systeem maakt gebruik van Bluetooth-verbindingen tussen de smartphones van Persoon1 en Persoon2 en het multimediasysteem van de auto. <br>
Zodra de laatste persoon de auto verlaat, wordt diens GPS-locatie opgeslagen. <br>
Vervolgens ontvangt de betreffende persoon een notificatie op diens smartphone met een actieknop waarmee Google Maps geopend kan worden om terug te navigeren naar de auto.

Het bestaat uit:
- Bluetooth-detectie van beide smartphones.
- Een prioriteitsregeling waarbij Persoon1 voorrang heeft.
- Automatische herkenning wanneer niemand meer in de auto zit.
- Opslag van de GPS-coördinaten.
- Notificaties met een directe Google Maps-link.
- Mogelijkheid om de opgeslagen locatie handmatig opnieuw op te vragen.

## Hoe werkt de Bluetooth-detectie?

Het systeem gebruikt twee Bluetooth-sensoren die controleren of de smartphones verbonden zijn met het multimediasysteem van de auto. <br>
Met andere woorden, beide smartphones moeten gepaird zijn met je auto. <br>
De sensoren hebben een aanvullende logica: Persoon1 heeft altijd prioriteit wanneer beide smartphones verbonden zijn. <br>

### Persoon1's sensor

Persoon1's sensor blijft onveranderd en staat op `on` zodra de smartphone van Persoon1 met de auto verbonden is. <br>
Wanneer de smartphone van Persoon1 de Bluetooth-verbinding verbreekt, wordt de sensor `off`.

### Persoon2's sensor

Wanneer Persoon1 verbonden is met de auto, wordt Persoon2's sensor automatisch off, zelfs wanneer de smartphone van Persoon2 nog verbonden is. <br>
Zodra Persoon1 niet meer verbonden is, wordt de Bluetooth-verbinding van Persoon2 opnieuw beoordeeld. Is de smartphone van Persoon2 nog steeds verbonden, dan wordt diens sensor weer `on`. <br>
Hierdoor krijgt Persoon1's Bluetooth-verbinding altijd voorrang.

### Wat gebeurt er in verschillende situaties?

| Situatie | Persoon1 | Persoon2 |
|---|---|---|
| Alleen Persoon1 verbonden | on | off |
| Alleen Persoon2 verbonden | off | on |
| Beide gelijktijdig verbonden | on | off |
| Persoon1 verbreekt verbinding, Persoon2 blijft verbonden | off | on |
| Persoon1 stapt later weer in | on | off |
| Persoon2 probeert te verbinden terwijl Persoon1 verbonden is | on | off |

**Belangrijk:** Persoon1's verbinding is dominant. Persoon2 kan pas als verbonden worden beschouwd wanneer Persoon1 niet verbonden is.

## Het MAC-adres van de auto achterhalen

Om de Bluetooth-detectie goed te laten werken, moet je eerst het MAC-adres van het multimediasysteem van de auto achterhalen. <br>
Dit doe je in Home Assistant met methode 1 of methode 2.

### Methode 1 – Tools → Template

1. Open Home Assistant.
2. Ga naar **Tools**.
3. Open het tabblad **Template**.
4. Plak onderstaande template:

```jinja2
{{ state_attr('sensor.sm_s721b_bluetooth_connection', 'connected_paired_devices') }}
```
*(Vervang deze sensor door de bijbehorende Bluetooth-sensor van je eigen smartphone. Mogelijk moet je deze eerst activeren in Home Assistant.)* <br>

5. Zet de auto aan en zorg dat de smartphone verbinding maakt met Bluetooth.
6. Bekijk het resultaat.

Je krijgt de verbonden Bluetooth-apparaten te zien. Zoek hierin het MAC-adres van het multimediasysteem van de auto.

### Methode 2 – Tools → States

Je kunt het MAC-adres ook rechtstreeks opzoeken:

1. Open **Tools → States**.
2. Zoek naar:

```text
sensor.sm_s721b_bluetooth_connection
```
*(Vervang deze sensor door de bijbehorende Bluetooth-sensor van je eigen smartphone. Mogelijk moet je deze eerst activeren in Home Assistant.)* <br>

3. Bekijk de attributen van deze sensor.
4. Zoek naar `paired_devices`.
5. Zet de auto aan en controleer welk MAC-adres bij het multimediasysteem hoort.

Noteer het MAC-adres. Dit heb je nodig bij het configureren van de Bluetooth-sensoren. <br>
Gebruik het MAC-adres van de auto en niet dat van een ander gekoppeld Bluetooth-apparaat.

## Benodigde helpers

Het project gebruikt enkele helpers om de GPS-locatie tijdelijk op te slaan en de werking in te schakelen.

| Helper | Type | Functie |
|---|---|---|
| `input_boolean.car_gps` | Input Boolean | Schakelt de automatische GPS-registratie in of uit. |
| `input_number.car_lat` | Input Number | Bewaart de breedtegraad (latitude). |
| `input_number.car_long` | Input Number | Bewaart de lengtegraad (longitude). |

Gebruik voor de `input_number.car_lat` de volgende instellingen:

- Min value: -90
- Max value: 90
- Display mode : input field
- Stepsize : 0,000001

Gebruik voor de `input_number.car_long` de volgende instellingen:

- Min value: -180
- Max value: 100
- Display mode : input field
- Stepsize : 0,000001


De twee `input_number` -helpers bewaren de laatst geregistreerde GPS-coördinaten. <br> 
Hierdoor blijven de opgeslagen waarden beschikbaar totdat ze opnieuw worden bijgewerkt. <br>
<br>
De GPS-schakelaar voorkomt dat de automation de locatie registreert wanneer deze functie is uitgeschakeld. <br>
Ik heb deze schakelaar op mijn dashboard 'Settings' geplaatst. Hiermee bepaal ik zelf wanneer de automation de parkeerlocatie mag registreren. <br>
Ik schakel deze functie alleen in wanneer ik naar gebieden (steden) ga die ik niet goed ken.

## Hoe wordt de parkeerlocatie geregistreerd?

De automation `Laatst geparkeerd` bewaakt de Bluetooth-sensoren van Persoon1 en Persoon2. <br>
Zodra een van de twee smartphones de Bluetooth-verbinding verbreekt, wacht Home Assistant eerst tien seconden. <br>
Vervolgens controleert Home Assistant of de andere persoon ook niet meer verbonden is. <br>
Dit is een belangrijke controle: de locatie wordt uitsluitend geregistreerd wanneer beide Bluetooth-sensoren op `off` staan.

### Persoon1 stapt als laatste uit

Wanneer Persoon1 de laatste persoon is die de auto verlaat:

1. De Bluetooth-sensor van Persoon1 wordt `off`.
2. Home Assistant controleert of Persoon2 ook niet meer verbonden is.
3. De GPS-coördinaten van Persoon1 worden opgeslagen.
4. Het navigatiescript van Persoon1 wordt gestart.
5. Persoon1 ontvangt een notificatie.

### Persoon2 stapt als laatste uit

Wanneer Persoon2 de laatste persoon is die de auto verlaat:

1. De Bluetooth-sensor van Persoon2 wordt `off`.
2. Home Assistant controleert of Persoon1 ook niet meer verbonden is.
3. Home Assistant wacht één minuut om de GPS-positie van Persoon2 beschikbaar te laten komen.
4. De GPS-coördinaten worden opgeslagen.
5. Het navigatiescript van Persoon2 wordt gestart.
6. Persoon2 ontvangt een notificatie.

## Navigeren naar de auto

Na het registreren van de parkeerlocatie wordt een notificatie verstuurd.

De notificatie bevat een actieknop:

**Open Google Maps**

Wanneer je op deze knop drukt, wordt Google Maps geopend met de locatie van de auto. <br>
Je kunt vervolgens de navigatie starten om terug te lopen of te rijden naar de geparkeerde auto. <br>
Er zijn afzonderlijke scripts voor Persoon1 en Persoon2, zodat de juiste persoon de notificatie ontvangt. <br>
Daarnaast zijn er scripts waarmee je via het dashboard handmatig de laatst opgeslagen locatie kunt opvragen.

## Dashboardbediening

Via het dashboard (`input_boolean.car_gps`) kun je de automatische GPS-registratie in- of uitschakelen zoals eerder vermeld. <br>
Voordat je vertrekt, zet je deze schakelaar op `on`. <br>
Daarnaast zijn er twee afzonderlijke knoppen beschikbaar waarmee je de laatst opgeslagen parkeerlocatie opnieuw kunt opvragen.

De knoppen gebruiken de volgende scripts:

- `script.stuur_locatie_auto_naar_Persoon1`
- `script.stuur_locatie_auto_naar_Persoon2`

Wanneer je op een van de knoppen drukt, ontvangt de betreffende persoon een notificatie met de actieknop **Open Google Maps**. <br>
Hiermee kun je direct de laatst bekende parkeerlocatie bekijken en de navigatie starten. <br>
De knoppen maken gebruik van de eerder opgeslagen locatie. Er wordt dus geen nieuwe GPS-locatie geregistreerd. <br>
Hierdoor kun je ook op een later moment de parkeerlocatie opnieuw opvragen, zonder dat je daarvoor opnieuw in of uit de auto hoeft te stappen.

## Entity-ID's aanpassen

De entity-ID's in dit project zijn voorbeelden uit mijn eigen Home Assistant-installatie. <br>
Vervang deze door de overeenkomstige entity-ID's uit jouw eigen installatie.

Controleer daarbij alle YAML-bestanden, waaronder:

- Templates.
- Automatiseringen.
- Helpers.
- Dashboard.
- Notificatieservices.

Meer informatie over het aanpassen van entity-ID's vind je in mijn aparte handleiding:

[Entities – Entity-ID's aanpassen](https://github.com/henkhoekema/Entities).

## Licentie en gebruiksvoorwaarden

Deze automatisering mag vrij worden gebruikt en aangepast voor eigen gebruik.

Bij het publiceren, verspreiden of delen van deze automatisering, of van geheel of gedeeltelijk daarop gebaseerde aangepaste versies, is bronvermelding verplicht. Daarbij moet de oorspronkelijke auteur worden vermeld en moet, waar redelijkerwijs mogelijk, een verwijzing naar de oorspronkelijke repository worden opgenomen.

Het is niet toegestaan deze automatisering of afgeleide versies als volledig eigen oorspronkelijk werk te presenteren zonder de oorspronkelijke auteur te erkennen.

Deze automatisering wordt aangeboden zonder enige garantie. Gebruik en aanpassing geschieden op eigen risico.








