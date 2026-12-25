<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logotipo de Kick Miner">
</p>

<h1 align="center">Kick Miner para Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Cada cuenta de Kick Miner como un dispositivo en Home Assistant: lo que ve, sus Drops y sus puntos de canal, con eventos y acciones para tus automatizaciones.</strong><br>
  La integración de <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, que farmea Drops, puntos de canal y desafíos de nivel de Kick en tantas cuentas como quieras.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Última versión"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Descargas de Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 o posterior"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Licencia MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Añadir el repositorio a tu instancia de Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Instalar</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Documentación</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">App de Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Informar de un error</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>Español&nbsp;(España)</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Dos cuentas en un panel hecho con las tarjetas de Home Assistant"><br>
  <sub>Dos cuentas en un panel hecho con las tarjetas de Home Assistant</sub>
</p>

## ¿Cuál necesito?

| App | Integración |
|---|---|
| Ejecuta Kick Miner en la máquina de Home Assistant. Necesita Home Assistant OS. | Muestra y controla Kick Miner en Home Assistant, se ejecute donde se ejecute: en la app, en Docker, en un NAS o en otro ordenador. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integración Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Funcionan juntas: la app ejecuta Kick Miner y la integración lleva sus cuentas a tus paneles y automatizaciones.

## Qué obtienes

| Función | En Home Assistant |
|---|---|
| **Un dispositivo por cuenta** | Estado, canal que ve y su categoría, puntos de canal, campaña de Drops con su progreso, siguiente campaña |
| **Drops** | Cuántos se han reclamado hoy, están por reclamar o esperan una cuenta vinculada |
| **Canales y nivel** | Los puntos de los canales que elijas, el nivel de la cuenta y su racha de días |
| **Interruptor y botones** | Pausar, reanudar y actualizar una cuenta, y reclamar sus Drops |
| **Eventos** | Drop reclamado, campaña terminada, nivel alcanzado, predicción ganada o perdida, cuenta con la sesión cerrada…: como entidad de evento y como disparadores de dispositivo |
| **Acciones** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problemas** | Un sensor por cuenta con la causa, y una reparación cuando una cuenta tiene que volver a iniciar sesión |
| **Kick Miner** | Cuántas cuentas farmean, y una entidad de actualización con las notas de la versión. La app Kick Miner la actualiza el propio Home Assistant |
| **Barra lateral** | Con la integración, la barra lateral muestra el icono propio de Kick Miner |

Cada entidad, evento y acción se describe en [la documentación de Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (en inglés).

### Ejemplo

Una notificación por cada Drop reclamado. Sustituye `notify.mobile_app_phone` por la acción de tu teléfono.

```yaml
alias: Drop reclamado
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

## Requisitos

Home Assistant 2026.10 o posterior, y Kick Miner 1.0.0 o posterior en ejecución donde Home Assistant pueda acceder a él: su app de Home Assistant, Docker, un servidor o la app de escritorio con **Ajustes de la app › Seguridad & proxy › API local › Accesible desde** en **La red local**.

Las pantallas de la integración están en inglés y francés.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Instalar

1. En **Configuración › Marketplace**, selecciona **Añadir desde enlace** e introduce `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Antes de Home Assistant 2026.11, es **HACS › ⋮ › Repositorios personalizados**, con el tipo **Integración**.
2. Abre **Kick Miner** e instálalo. Con HACS, reinicia después Home Assistant.
3. En Kick Miner, abre **Ajustes de la app › Seguridad & proxy › API local** y crea un token: **Solo lectura** para los sensores y los eventos, **Control** para tener también el interruptor, los botones y las acciones.
4. En la ventana que se abre en Home Assistant, introduce la dirección de Kick Miner y este token. Si no se abre ninguna, ve a **Configuración › Dispositivos y servicios**, selecciona **Añadir integración** y luego **Kick Miner**.

Sin el Marketplace, copia `custom_components/kick_miner` de la [última versión](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) en la carpeta `custom_components` de tu configuración de Home Assistant y reinicia Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Cambiar desde el repositorio de Kick Miner

Una integración instalada desde `SunkwiBOT/kick-miner` sigue funcionando, pero Home Assistant ofrece una actualización, y pide un reinicio, con cada versión de Kick Miner. Instalada desde aquí, solo lo hace cuando cambia la propia integración.

Solo se sustituyen los archivos de la integración. Tus dispositivos, entidades, nombres, automatizaciones, paneles e historial se quedan, siempre que **no elimines Kick Miner de Dispositivos y servicios** ni aceptes **Eliminar y desinstalar**.

<details>
<summary><strong>Con Home Assistant 2026.11 o posterior</strong></summary>

1. Elimina la carpeta `custom_components/kick_miner` de tu configuración de Home Assistant, por ejemplo con la app Samba share, Studio Code Server o Terminal & SSH (la app File editor solo elimina carpetas vacías).
2. Reinicia Home Assistant. Hasta el paso 5, Kick Miner aparece como no cargado, sus entidades no están disponibles y Home Assistant puede avisar de las automatizaciones que lo usan: déjalo todo como está.
3. En **Configuración › Marketplace › ⋮ › Repositorios personalizados**, quita `SunkwiBOT/kick-miner`.
4. Selecciona **Añadir desde enlace**, introduce `https://github.com/SunkwiBOT/home-assistant-kick-miner`, luego abre **Kick Miner** en el Marketplace e instálalo. Cierra la ventana «Connect a Kick Miner» que se abre: el tuyo sigue ahí.
5. Reinicia Home Assistant otra vez.

</details>

<details>
<summary><strong>Con HACS, antes de Home Assistant 2026.11</strong></summary>

1. En **HACS**, abre **Kick Miner** y selecciona **⋮ › Eliminar**. HACS avisa de que la integración está configurada: selecciona **Ignorar** y luego **Eliminar**.
2. En **HACS › ⋮ › Repositorios personalizados**, quita `SunkwiBOT/kick-miner` y añade `https://github.com/SunkwiBOT/home-assistant-kick-miner`, tipo **Integración**.
3. Abre **Kick Miner** y selecciona **Descargar**.
4. Reinicia Home Assistant.

</details>

## Versiones

Una versión es un año, un mes y un número, como `2026.12.0`. No sigue la de Kick Miner: actualiza cada uno cuando quieras. Solo sale una versión nueva cuando cambia la integración.

## Informar de un problema

La integración se desarrolla junto con Kick Miner: informa de un problema o propón un cambio en [sus issues](https://github.com/SunkwiBOT/kick-miner/issues).

## Licencia

[MIT](../../LICENSE)
