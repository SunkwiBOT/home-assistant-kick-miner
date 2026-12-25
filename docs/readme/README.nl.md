<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo van Kick Miner">
</p>

<h1 align="center">Kick Miner voor Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Elk account van Kick Miner als apparaat in Home Assistant: wat het bekijkt, zijn Drops en zijn kanaalpunten, met gebeurtenissen en acties voor je automatiseringen.</strong><br>
  De integratie van <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, dat Kick Drops, kanaalpunten en leveluitdagingen farmt met zoveel accounts als je wilt.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Nieuwste release"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Downloads van Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 of nieuwer"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="MIT-licentie"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Voeg de repository toe aan je Home Assistant-installatie"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installeren</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Documentatie</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Bug melden</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <a href="README.it.md">Italiano</a> ·
  <strong>Nederlands</strong> ·
  <a href="README.pl.md">Polski</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.uk.md">Українська</a> ·
  <a href="README.cs.md">Čeština</a> ·
  <a href="README.hu.md">Magyar</a> ·
  <a href="README.ro.md">Română</a> ·
  <a href="README.bg.md">Български</a> ·
  <a href="README.el.md">Ελληνικά</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.sv.md">Svenska</a> ·
  <a href="README.da.md">Dansk</a> ·
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Twee accounts op een dashboard met de eigen kaarten van Home Assistant"><br>
  <sub>Twee accounts op een dashboard met de eigen kaarten van Home Assistant</sub>
</p>

## Welke heb ik nodig?

| App | Integratie |
|---|---|
| Draait Kick Miner op de machine van Home Assistant. Vereist Home Assistant OS. | Toont en bedient Kick Miner in Home Assistant, waar het ook draait: in de app, in Docker, op een NAS of op een andere computer. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integratie Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Ze werken samen: de app draait Kick Miner en de integratie brengt de accounts ervan naar je dashboards en automatiseringen.

## Wat je krijgt

| Functie | In Home Assistant |
|---|---|
| **Een apparaat per account** | Status, bekeken kanaal en de categorie ervan, kanaalpunten, Drop-campagne met voortgang, volgende campagne |
| **Drops** | Hoeveel er vandaag zijn geclaimd, geclaimd kunnen worden of op een gekoppeld account wachten |
| **Kanalen en level** | De punten van de kanalen die je kiest, het level van het account en de dagreeks |
| **Schakelaar en knoppen** | Een account pauzeren, hervatten en vernieuwen, en de Drops ervan claimen |
| **Gebeurtenissen** | Drop geclaimd, campagne voltooid, level bereikt, voorspelling gewonnen of verloren, account uitgelogd…: als gebeurtenisentiteit en als apparaattriggers |
| **Acties** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problemen** | Een sensor per account met de oorzaak, en een reparatie als een account opnieuw moet inloggen |
| **Kick Miner** | Hoeveel accounts farmen, en een update-entiteit met de releaseopmerkingen. De app Kick Miner wordt door Home Assistant zelf bijgewerkt |
| **Zijbalk** | Met de integratie toont de zijbalk het eigen pictogram van Kick Miner |

Elke entiteit, gebeurtenis en actie staat beschreven in [de documentatie van Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (in het Engels).

### Voorbeeld

Een melding voor elke geclaimde Drop. Vervang `notify.mobile_app_phone` door de actie van je eigen telefoon.

```yaml
alias: Drop geclaimd
triggers:
  - trigger: event
    event_type: kick_miner_event
    event_data:
      type: drop_claimed
actions:
  - action: notify.mobile_app_phone
    data:
      message: "{{ trigger.event.data.account }}: {{ trigger.event.data.drop_name }}"
```

## Vereisten

Home Assistant 2026.10 of nieuwer, en Kick Miner 1.0.0 of nieuwer op een plek waar Home Assistant het kan bereiken: de eigen Home Assistant-app, Docker, een server, of de desktop-app met **App-instellingen › Beveiliging & proxy › Lokale API › Bereikbaar vanaf** op **Het lokale netwerk**.

De schermen van de integratie zelf zijn in het Engels en het Frans.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installeren

1. Selecteer in **Instellingen › Marketplace** de optie **Via link toevoegen** en voer `https://github.com/SunkwiBOT/home-assistant-kick-miner` in. Vóór Home Assistant 2026.11 is dit **HACS › ⋮ › Aangepaste repositories**, met het type **Integratie**.
2. Open **Kick Miner** en installeer het. Als je HACS gebruikt, start je Home Assistant daarna opnieuw.
3. Open in Kick Miner **App-instellingen › Beveiliging & proxy › Lokale API** en maak een token: **Alleen-lezen** voor de sensoren en de gebeurtenissen, **Besturing** ook voor de schakelaar, de knoppen en de acties.
4. Voer in het venster dat in Home Assistant opent het adres van Kick Miner en dit token in. Opent er geen venster, ga dan naar **Instellingen › Apparaten en diensten**, selecteer **Integratie toevoegen** en daarna **Kick Miner**.

Zonder de Marketplace kopieer je `custom_components/kick_miner` uit de [nieuwste release](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) naar de map `custom_components` van je Home Assistant-configuratie en start je Home Assistant opnieuw.
<!-- ha-marketplace:exclude-end -->

## Overstappen van de repository van Kick Miner

Een integratie die vanuit `SunkwiBOT/kick-miner` is geïnstalleerd blijft werken, maar Home Assistant biedt er bij elke release van Kick Miner een update voor aan en vraagt om een herstart. Bij een installatie vanaf hier gebeurt dat alleen als de integratie zelf verandert.

Alleen de bestanden van de integratie worden vervangen. Je apparaten, entiteiten, namen, automatiseringen, dashboards en geschiedenis blijven, zolang je **Kick Miner niet verwijdert uit Apparaten en diensten** en **Verwijderen en deïnstalleren** niet accepteert.

<details>
<summary><strong>Met Home Assistant 2026.11 of nieuwer</strong></summary>

1. Verwijder de map `custom_components/kick_miner` uit je Home Assistant-configuratie, bijvoorbeeld met de app Samba share, Studio Code Server of Terminal & SSH (de app File editor verwijdert alleen lege mappen).
2. Start Home Assistant opnieuw. Tot stap 5 staat Kick Miner als niet geladen, zijn de entiteiten niet beschikbaar en kan Home Assistant de automatiseringen melden die het gebruiken: laat alles staan.
3. Verwijder `SunkwiBOT/kick-miner` in **Instellingen › Marketplace › ⋮ › Aangepaste repositories**.
4. Selecteer **Via link toevoegen**, voer `https://github.com/SunkwiBOT/home-assistant-kick-miner` in, open daarna **Kick Miner** in de Marketplace en installeer het. Sluit het venster ‘Connect a Kick Miner’ dat opent: je bestaande configuratie is er nog.
5. Start Home Assistant nog een keer opnieuw.

</details>

<details>
<summary><strong>Met HACS, vóór Home Assistant 2026.11</strong></summary>

1. Open **Kick Miner** in **HACS** en selecteer **⋮ › Verwijder**. HACS meldt dat de integratie is geconfigureerd: selecteer **Negeer** en daarna **Verwijder**.
2. Verwijder `SunkwiBOT/kick-miner` in **HACS › ⋮ › Aangepaste repositories** en voeg `https://github.com/SunkwiBOT/home-assistant-kick-miner` toe, type **Integratie**.
3. Open **Kick Miner** en selecteer **Download**.
4. Start Home Assistant opnieuw.

</details>

## Versies

Een versie is een jaar, een maand en een nummer, zoals `2026.12.0`. Ze volgt die van Kick Miner niet: werk beide bij wanneer je wilt. Er komt alleen een nieuwe versie als de integratie verandert.

## Een probleem melden

De integratie wordt samen met Kick Miner ontwikkeld: meld een probleem of stel een wijziging voor in [de issues ervan](https://github.com/SunkwiBOT/kick-miner/issues).

## Licentie

[MIT](../../LICENSE)
