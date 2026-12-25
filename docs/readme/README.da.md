<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo for Kick Miner">
</p>

<h1 align="center">Kick Miner til Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Hver Kick Miner-konto som en enhed i Home Assistant: hvad den ser, dens Drops og dens kanalpoint, med hændelser og handlinger til dine automatiseringer.</strong><br>
  Integrationen til <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, som farmer Kick Drops, kanalpoint og niveauudfordringer på så mange konti, du vil.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Seneste udgivelse"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Downloads af Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 eller nyere"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="MIT-licens"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Tilføj repositoryet til din Home Assistant-instans"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installér</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Dokumentation</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Rapportér en fejl</a>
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
  <strong>Dansk</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="To konti på et dashboard lavet med Home Assistants egne kort"><br>
  <sub>To konti på et dashboard lavet med Home Assistants egne kort</sub>
</p>

## Hvilken har jeg brug for?

| App | Integration |
|---|---|
| Kører Kick Miner på maskinen med Home Assistant. Kræver Home Assistant OS. | Viser og styrer Kick Miner i Home Assistant, uanset hvor det kører: i appen, i Docker, på en NAS eller på en anden computer. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

De fungerer sammen: appen kører Kick Miner, og integrationen bringer dets konti ind i dine dashboards og automatiseringer.

## Det får du

| Funktion | I Home Assistant |
|---|---|
| **En enhed pr. konto** | Status, kanalen, der ses, og dens kategori, kanalpoint, Drop-kampagne med fremskridt, næste kampagne |
| **Drops** | Hvor mange der er hentet i dag, venter på at blive hentet eller venter på en tilknyttet konto |
| **Kanaler og niveau** | Pointene på de kanaler, du vælger, kontoens niveau og dens dagsstime |
| **Kontakt og knapper** | Sæt en konto på pause, genoptag den, opdatér den, og hent dens Drops |
| **Hændelser** | Drop hentet, kampagne færdig, niveau nået, forudsigelse vundet eller tabt, konto logget ud …: som hændelsesentitet og som enhedsudløsere |
| **Handlinger** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problemer** | En sensor pr. konto med årsagen og en reparation, når en konto skal logge ind igen |
| **Kick Miner** | Hvor mange konti der farmer, og en opdateringsentitet med udgivelsesnoterne. Appen Kick Miner opdateres af Home Assistant selv |
| **Sidepanel** | Med integrationen viser sidepanelet Kick Miners eget ikon |

Hver entitet, hændelse og handling er beskrevet i [dokumentationen til Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (på engelsk).

### Eksempel

En notifikation for hver hentet Drop. Erstat `notify.mobile_app_phone` med din egen telefons handling.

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

Home Assistant 2026.10 eller nyere og Kick Miner 1.0.0 eller nyere, der kører et sted, hvor Home Assistant kan nå det: dets Home Assistant-app, Docker, en server eller skrivebordsappen med **Appindstillinger › Sikkerhed & proxy › Lokal API › Tilgængelig fra** sat til **Det lokale netværk**.

Integrationens egne skærme er på engelsk og fransk.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installér

1. Vælg **Tilføj fra link** i **Indstillinger › Marketplace**, og indtast `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Før Home Assistant 2026.11 er det **HACS › ⋮ › Brugerdefinerede repositories** med typen **Integration**.
2. Åbn **Kick Miner**, og installér. Med HACS genstarter du derefter Home Assistant.
3. Åbn **Appindstillinger › Sikkerhed & proxy › Lokal API** i Kick Miner, og opret et token: **Kun læsning** til sensorerne og hændelserne, **Kontrol** også til kontakten, knapperne og handlingerne.
4. Indtast adressen på Kick Miner og dette token i det vindue, der åbner i Home Assistant. Åbner der ikke et vindue, så gå til **Indstillinger › Enheder & tjenester**, vælg **Tilføj integration** og derefter **Kick Miner**.

Uden Marketplace kopierer du `custom_components/kick_miner` fra den [seneste udgivelse](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) til mappen `custom_components` i din Home Assistant-konfiguration og genstarter derefter Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Skift fra Kick Miners repository

En integration installeret fra `SunkwiBOT/kick-miner` bliver ved med at virke, men Home Assistant tilbyder en opdatering af den og beder om en genstart ved hver udgivelse af Kick Miner. Er den installeret herfra, sker det kun, når selve integrationen ændres.

Kun integrationens filer erstattes. Dine enheder, entiteter, navne, automatiseringer, dashboards og din historik bliver, så længe du **ikke sletter Kick Miner fra Enheder & tjenester** og ikke accepterer **Slet og afinstallér**.

<details>
<summary><strong>Med Home Assistant 2026.11 eller nyere</strong></summary>

1. Slet mappen `custom_components/kick_miner` i din Home Assistant-konfiguration, for eksempel med appen Samba share, Studio Code Server eller Terminal & SSH (appen File editor sletter kun tomme mapper).
2. Genstart Home Assistant. Indtil trin 5 vises Kick Miner som ikke indlæst, dets entiteter er utilgængelige, og Home Assistant kan melde om de automatiseringer, der bruger det: lad det hele blive.
3. Fjern `SunkwiBOT/kick-miner` i **Indstillinger › Marketplace › ⋮ › Brugerdefinerede repositorier**.
4. Vælg **Tilføj fra link**, indtast `https://github.com/SunkwiBOT/home-assistant-kick-miner`, åbn derefter **Kick Miner** i Marketplace, og installér. Luk vinduet »Connect a Kick Miner«, der åbner: din integration er der stadig.
5. Genstart Home Assistant igen.

</details>

<details>
<summary><strong>Med HACS, før Home Assistant 2026.11</strong></summary>

1. Åbn **Kick Miner** i **HACS**, og vælg **⋮ › Fjern**. HACS siger, at integrationen er konfigureret: vælg **Ignorér** og derefter **Fjern**.
2. Fjern `SunkwiBOT/kick-miner` i **HACS › ⋮ › Brugerdefinerede repositories**, og tilføj `https://github.com/SunkwiBOT/home-assistant-kick-miner`, type **Integration**.
3. Åbn **Kick Miner**, og vælg **Download**.
4. Genstart Home Assistant.

</details>

## Versioner

En version er et år, en måned og et nummer, som `2026.12.0`. Den følger ikke versionen af Kick Miner: opdatér hver af dem, når du vil. En ny version kommer kun, når integrationen ændres.

## Rapporter et problem

Integrationen udvikles sammen med Kick Miner: rapporter et problem eller foreslå en ændring under [dets issues](https://github.com/SunkwiBOT/kick-miner/issues).

## Licens

[MIT](../../LICENSE)
