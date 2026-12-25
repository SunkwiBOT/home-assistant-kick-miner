<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logotyp för Kick Miner">
</p>

<h1 align="center">Kick Miner för Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Varje Kick Miner-konto som en enhet i Home Assistant: vad det tittar på, dess Drops och dess kanalpoäng, med händelser och åtgärder för dina automatiseringar.</strong><br>
  Integrationen för <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, som farmar Kick Drops, kanalpoäng och nivåutmaningar på så många konton du vill.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Senaste versionen"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Nedladdningar av Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 eller senare"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="MIT-licens"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Lägg till repot i din Home Assistant-instans"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installera</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Dokumentation</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Rapportera en bugg</a>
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
  <strong>Svenska</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Två konton på en instrumentpanel med Home Assistants egna kort"><br>
  <sub>Två konton på en instrumentpanel med Home Assistants egna kort</sub>
</p>

## Vilken behöver jag?

| App | Integration |
|---|---|
| Kör Kick Miner på maskinen med Home Assistant. Kräver Home Assistant OS. | Visar och styr Kick Miner i Home Assistant, var det än körs: i appen, i Docker, på en NAS eller på en annan dator. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

De fungerar tillsammans: appen kör Kick Miner och integrationen för in dess konton i dina instrumentpaneler och automatiseringar.

## Det här får du

| Funktion | I Home Assistant |
|---|---|
| **En enhet per konto** | Status, kanalen som tittas på och dess kategori, kanalpoäng, Drop-kampanj med förlopp, nästa kampanj |
| **Drops** | Hur många som hämtats i dag, väntar på att hämtas eller väntar på ett länkat konto |
| **Kanaler och nivå** | Poängen i kanalerna du väljer, kontots nivå och dess dagssvit |
| **Brytare och knappar** | Pausa eller återuppta ett konto, uppdatera det och hämta dess Drops |
| **Händelser** | Drop hämtad, kampanj klar, nivå uppnådd, förutsägelse vunnen eller förlorad, konto utloggat …: som händelseentitet och som enhetsutlösare |
| **Åtgärder** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problem** | En sensor per konto med orsaken, och en reparation när ett konto måste logga in igen |
| **Kick Miner** | Hur många konton som farmar, och en uppdateringsentitet med versionsnyheterna. Appen Kick Miner uppdateras av Home Assistant självt |
| **Sidofält** | Med integrationen visar sidofältet Kick Miners egen ikon |

Varje entitet, händelse och åtgärd beskrivs i [dokumentationen för Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (på engelska).

### Exempel

En avisering för varje hämtad Drop. Byt ut `notify.mobile_app_phone` mot din egen telefons åtgärd.

```yaml
alias: Drop hämtad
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

Home Assistant 2026.10 eller senare, och Kick Miner 1.0.0 eller senare som körs där Home Assistant kan nå det: dess Home Assistant-app, Docker, en server eller skrivbordsappen med **Appinställningar › Säkerhet & proxy › Lokalt API › Nåbar från** satt till **Det lokala nätverket**.

Integrationens egna skärmar är på engelska och franska.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installera

1. Välj **Lägg till från länk** i **Inställningar › Marketplace** och ange `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Före Home Assistant 2026.11 är det **HACS › ⋮ › Anpassade arkiv**, med typen **Integration**.
2. Öppna **Kick Miner** och installera. Med HACS startar du sedan om Home Assistant.
3. Öppna **Appinställningar › Säkerhet & proxy › Lokalt API** i Kick Miner och skapa en token: **Endast läsning** för sensorerna och händelserna, **Kontroll** även för brytaren, knapparna och åtgärderna.
4. Ange adressen till Kick Miner och denna token i fönstret som öppnas i Home Assistant. Om inget öppnas går du till **Inställningar › Enheter och tjänster**, väljer **Lägg till integration** och sedan **Kick Miner**.

Utan Marketplace kopierar du `custom_components/kick_miner` från den [senaste versionen](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) till mappen `custom_components` i din Home Assistant-konfiguration och startar sedan om Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Byt från repot för Kick Miner

En integration som installerats från `SunkwiBOT/kick-miner` fortsätter att fungera, men Home Assistant erbjuder en uppdatering av den, och ber om en omstart, vid varje version av Kick Miner. Om den installeras härifrån sker det bara när själva integrationen ändras.

Bara integrationens filer ersätts. Dina enheter, entiteter, namn, automatiseringar, instrumentpaneler och din historik finns kvar, så länge du **inte tar bort Kick Miner från Enheter och tjänster** och inte godkänner **Ta bort och avinstallera**.

<details>
<summary><strong>Med Home Assistant 2026.11 eller senare</strong></summary>

1. Ta bort mappen `custom_components/kick_miner` i din Home Assistant-konfiguration, till exempel med appen Samba share, Studio Code Server eller Terminal & SSH (appen File editor tar bara bort tomma mappar).
2. Starta om Home Assistant. Fram till steg 5 visas Kick Miner som ej laddad, dess entiteter är otillgängliga och Home Assistant kan rapportera de automatiseringar som använder den: låt allt vara kvar.
3. Ta bort `SunkwiBOT/kick-miner` i **Inställningar › Marketplace › ⋮ › Anpassade förråd**.
4. Välj **Lägg till från länk**, ange `https://github.com/SunkwiBOT/home-assistant-kick-miner`, öppna sedan **Kick Miner** i Marketplace och installera. Stäng fönstret ”Connect a Kick Miner” som öppnas: din integration finns kvar.
5. Starta om Home Assistant igen.

</details>

<details>
<summary><strong>Med HACS, före Home Assistant 2026.11</strong></summary>

1. Öppna **Kick Miner** i **HACS** och välj **⋮ › Ta bort**. HACS säger att integrationen är konfigurerad: välj **Ignorera** och sedan **Ta bort**.
2. Ta bort `SunkwiBOT/kick-miner` i **HACS › ⋮ › Anpassade arkiv** och lägg till `https://github.com/SunkwiBOT/home-assistant-kick-miner`, typ **Integration**.
3. Öppna **Kick Miner** och välj **Ladda ner**.
4. Starta om Home Assistant.

</details>

## Versioner

En version är ett år, en månad och ett nummer, som `2026.12.0`. Den följer inte versionen av Kick Miner: uppdatera var och en när du vill. En ny version kommer bara när integrationen ändras.

## Rapportera ett problem

Integrationen utvecklas tillsammans med Kick Miner: rapportera ett problem eller föreslå en ändring bland [dess ärenden](https://github.com/SunkwiBOT/kick-miner/issues).

## Licens

[MIT](../../LICENSE)
