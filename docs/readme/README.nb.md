<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo for Kick Miner">
</p>

<h1 align="center">Kick Miner for Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Hver Kick Miner-konto som en enhet i Home Assistant: hva den ser på, dens Drops og dens kanalpoeng, med hendelser og handlinger til automasjonene dine.</strong><br>
  Integrasjonen til <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, som samler Kick Drops, kanalpoeng og nivåutfordringer på så mange kontoer du vil.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Siste versjon"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Nedlastinger av Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 eller nyere"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="MIT-lisens"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Legg til repositoriet i din Home Assistant-instans"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installer</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Dokumentasjon</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Rapporter en feil</a>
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
  <a href="README.nl.md">Nederlands</a> ·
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
  <strong>Norsk&nbsp;bokmål</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="To kontoer på et dashbord laget med Home Assistants egne kort"><br>
  <sub>To kontoer på et dashbord laget med Home Assistants egne kort</sub>
</p>

## Hvilken trenger jeg?

| App | Integrasjon |
|---|---|
| Kjører Kick Miner på maskinen med Home Assistant. Krever Home Assistant OS. | Viser og styrer Kick Miner i Home Assistant, uansett hvor det kjører: i appen, i Docker, på en NAS eller på en annen datamaskin. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrasjon Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

De fungerer sammen: appen kjører Kick Miner, og integrasjonen henter kontoene inn i dashbordene og automasjonene dine.

## Dette får du

| Funksjon | I Home Assistant |
|---|---|
| **En enhet per konto** | Status, kanalen som ses på og kategorien dens, kanalpoeng, Drop-kampanje med fremdrift, neste kampanje |
| **Drops** | Hvor mange som er hentet i dag, venter på å bli hentet eller venter på en tilknyttet konto |
| **Kanaler og nivå** | Poengene i kanalene du velger, kontoens nivå og dagsrekken |
| **Bryter og knapper** | Sett en konto på pause, fortsett den, oppdater den og hent Drops |
| **Hendelser** | Drop hentet, kampanje fullført, nivå nådd, spådom vunnet eller tapt, konto logget ut …: som hendelsesentitet og som enhetsutløsere |
| **Handlinger** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problemer** | En sensor per konto med årsaken, og en reparasjon når en konto må logge inn på nytt |
| **Kick Miner** | Hvor mange kontoer som samler, og en oppdateringsentitet med versjonsnotatene. Appen Kick Miner oppdateres av Home Assistant selv |
| **Sidepanel** | Med integrasjonen viser sidepanelet Kick Miners eget ikon |

Hver entitet, hendelse og handling er beskrevet i [dokumentasjonen til Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (på engelsk).

### Eksempel

Et varsel for hver Drop som hentes. Bytt ut `notify.mobile_app_phone` med handlingen til din egen telefon.

```yaml
alias: Drop hentet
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

## Krav

Home Assistant 2026.10 eller nyere, og Kick Miner 1.0.0 eller nyere som kjører et sted der Home Assistant kan nå det: Kick Miner-appen for Home Assistant, Docker, en server eller skrivebordsappen med **Appinnstillinger › Sikkerhet & proxy › Lokalt API › Tilgjengelig fra** satt til **Det lokale nettverket**.

Integrasjonens egne skjermer er på engelsk og fransk.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installer

1. Velg **Legg til fra lenke** i **Innstillinger › Marketplace** og skriv inn `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Før Home Assistant 2026.11 er dette **HACS › ⋮ › Tilpassede pakkelagre**, med typen **Integrasjon**.
2. Åpne **Kick Miner** og installer. Med HACS starter du deretter Home Assistant på nytt.
3. Åpne **Appinnstillinger › Sikkerhet & proxy › Lokalt API** i Kick Miner og opprett et token: **Kun lesing** for sensorene og hendelsene, **Kontroll** også for bryteren, knappene og handlingene.
4. Skriv inn adressen til Kick Miner og dette tokenet i vinduet som åpnes i Home Assistant. Hvis det ikke åpnes noe vindu, går du til **Innstillinger › Enheter og tjenester**, velger **Legg til integrasjon** og deretter **Kick Miner**.

Uten Marketplace kopierer du `custom_components/kick_miner` fra den [nyeste versjonen](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) til mappen `custom_components` i Home Assistant-konfigurasjonen din og starter deretter Home Assistant på nytt.
<!-- ha-marketplace:exclude-end -->

## Bytt fra Kick Miner-repositoriet

En integrasjon installert fra `SunkwiBOT/kick-miner` fortsetter å virke, men Home Assistant tilbyr en oppdatering av den, og ber om en omstart, ved hver versjon av Kick Miner. Er den installert herfra, skjer det bare når selve integrasjonen endres.

Bare filene til integrasjonen erstattes. Enhetene, entitetene, navnene, automasjonene, dashbordene og historikken din blir værende, så lenge du **ikke sletter Kick Miner fra Enheter og tjenester** og ikke godtar **Slett og avinstaller**.

<details>
<summary><strong>Med Home Assistant 2026.11 eller nyere</strong></summary>

1. Slett mappen `custom_components/kick_miner` i Home Assistant-konfigurasjonen din, for eksempel med appen Samba share, Studio Code Server eller Terminal & SSH (appen File editor sletter bare tomme mapper).
2. Start Home Assistant på nytt. Frem til trinn 5 vises Kick Miner som ikke lastet, entitetene er utilgjengelige, og Home Assistant kan melde fra om automasjonene som bruker det: la alt være som det er.
3. Fjern `SunkwiBOT/kick-miner` i **Innstillinger › Marketplace › ⋮ › Egendefinerte kodelager**.
4. Velg **Legg til fra lenke**, skriv inn `https://github.com/SunkwiBOT/home-assistant-kick-miner`, åpne deretter **Kick Miner** i Marketplace og installer. Lukk vinduet «Connect a Kick Miner» som åpnes: integrasjonen din er der fortsatt.
5. Start Home Assistant på nytt én gang til.

</details>

<details>
<summary><strong>Med HACS, før Home Assistant 2026.11</strong></summary>

1. Åpne **Kick Miner** i **HACS** og velg **⋮ › Fjern**. HACS sier at integrasjonen er konfigurert: velg **Ignorere** og deretter **Fjern**.
2. Fjern `SunkwiBOT/kick-miner` i **HACS › ⋮ › Tilpassede pakkelagre** og legg til `https://github.com/SunkwiBOT/home-assistant-kick-miner`, type **Integrasjon**.
3. Åpne **Kick Miner** og velg **Laste ned**.
4. Start Home Assistant på nytt.

</details>

## Versjoner

En versjon er et år, en måned og et nummer, som `2026.12.0`. Den følger ikke versjonen av Kick Miner: oppdater hver av dem når du vil. En ny versjon kommer bare når integrasjonen endres.

## Rapporter et problem

Integrasjonen utvikles sammen med Kick Miner: rapporter et problem eller foreslå en endring under [sakene til Kick Miner](https://github.com/SunkwiBOT/kick-miner/issues).

## Lisens

[MIT](../../LICENSE)
