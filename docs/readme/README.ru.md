<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Логотип Kick Miner">
</p>

<h1 align="center">Kick Miner для Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Каждый аккаунт Kick Miner становится устройством в Home Assistant: что он смотрит, его Drops и баллы канала, а также события и действия для ваших автоматизаций.</strong><br>
  Интеграция для <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, который фармит Kick Drops, баллы канала и испытания уровня на скольких угодно аккаунтах.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Последний релиз"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Загрузки Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 или новее"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Лицензия MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Добавить репозиторий в ваш Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Установка</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Документация</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Приложение для Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Сообщить об ошибке</a>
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
  <strong>Русский</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Два аккаунта на панели из собственных карточек Home Assistant"><br>
  <sub>Два аккаунта на панели из собственных карточек Home Assistant</sub>
</p>

## Что мне нужно?

| Приложение | Интеграция |
|---|---|
| Запускает Kick Miner на устройстве с Home Assistant. Требуется Home Assistant OS. | Показывает Kick Miner в Home Assistant и управляет им, где бы он ни работал: в приложении, в Docker, на NAS или на другом компьютере. |
| [![Приложение Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Интеграция Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Они работают вместе: приложение запускает Kick Miner, а интеграция добавляет его аккаунты в ваши панели и автоматизации.

## Что вы получаете

| Возможность | В Home Assistant |
|---|---|
| **Устройство для каждого аккаунта** | Статус, просматриваемый канал и его категория, баллы канала, кампания Drops с прогрессом, следующая кампания |
| **Drops** | Сколько получено сегодня, сколько ждёт получения и сколько ждёт привязки аккаунта |
| **Каналы и уровень** | Баллы выбранных вами каналов, уровень аккаунта и его серия дней |
| **Переключатель и кнопки** | Приостановить, возобновить и обновить аккаунт, а также получить его Drops |
| **События** | Drop получен, кампания завершена, уровень достигнут, прогноз выигран или проигран, аккаунт вышел из системы…: как объект события и как триггеры устройства |
| **Действия** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Проблемы** | Датчик для каждого аккаунта с причиной и запрос на исправление, когда аккаунту нужно войти снова |
| **Kick Miner** | Сколько аккаунтов фармит, и объект обновления с примечаниями к выпуску. Само приложение Kick Miner обновляется через Home Assistant |
| **Боковая панель** | С интеграцией боковая панель показывает собственный значок Kick Miner |

Каждый объект, событие и действие описаны в [документации Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (на английском).

### Пример

Уведомление о каждом полученном Drop. Замените `notify.mobile_app_phone` действием своего телефона.

```yaml
alias: Drop получен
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

## Требования

Home Assistant 2026.10 или новее и Kick Miner 1.0.0 или новее, запущенный там, где Home Assistant может к нему подключиться: приложение для Home Assistant, Docker, сервер или настольное приложение, в котором для **Настройки приложения › Безопасность & прокси › Локальный API › Доступен с** выбрано **Локальной сети**.

Экраны самой интеграции доступны на английском и французском.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Установка

1. В **Настройки › Marketplace** выберите **Добавить по ссылке** и введите `https://github.com/SunkwiBOT/home-assistant-kick-miner`. До Home Assistant 2026.11 это **HACS › ⋮ › Пользовательские репозитории** с типом **Интеграция**.
2. Откройте **Kick Miner** и установите его. С HACS затем перезапустите Home Assistant.
3. В Kick Miner откройте **Настройки приложения › Безопасность & прокси › Локальный API** и создайте токен: **Только чтение** для датчиков и событий, **Управление** ещё и для переключателя, кнопок и действий.
4. В окне, которое откроется в Home Assistant, введите адрес Kick Miner и этот токен. Если окно не открылось, перейдите в **Настройки › Устройства и службы**, выберите **Добавить интеграцию**, затем **Kick Miner**.

Без Marketplace скопируйте `custom_components/kick_miner` из [последнего выпуска](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) в папку `custom_components` вашей конфигурации Home Assistant и перезапустите Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Переход с репозитория Kick Miner

Интеграция, установленная из `SunkwiBOT/kick-miner`, продолжает работать, но Home Assistant предлагает её обновить и просит перезапуск при каждом выпуске Kick Miner. Если она установлена отсюда, это происходит, только когда меняется сама интеграция.

Заменяются только файлы интеграции. Ваши устройства, объекты, имена, автоматизации, панели и история остаются, если вы **не удалите Kick Miner из раздела Устройства и службы** и не согласитесь на **Удалить и деинсталлировать**.

<details>
<summary><strong>С Home Assistant 2026.11 или новее</strong></summary>

1. Удалите папку `custom_components/kick_miner` из вашей конфигурации Home Assistant, например с помощью приложения Samba share, Studio Code Server или Terminal & SSH (приложение File editor удаляет только пустые папки).
2. Перезапустите Home Assistant. До шага 5 Kick Miner отображается как незагруженный, его объекты недоступны, а Home Assistant может сообщать об автоматизациях, которые его используют: оставьте всё как есть.
3. В **Настройки › Marketplace › ⋮ › Пользовательские репозитории** удалите `SunkwiBOT/kick-miner`.
4. Выберите **Добавить по ссылке**, введите `https://github.com/SunkwiBOT/home-assistant-kick-miner`, затем откройте **Kick Miner** в Marketplace и установите его. Закройте открывшееся окно «Connect a Kick Miner»: ваша интеграция всё ещё на месте.
5. Ещё раз перезапустите Home Assistant.

</details>

<details>
<summary><strong>С HACS, до Home Assistant 2026.11</strong></summary>

1. В **HACS** откройте **Kick Miner** и выберите **⋮ › Удалить**. HACS сообщит, что интеграция настроена: выберите **Игнорировать**, затем **Удалить**.
2. В **HACS › ⋮ › Пользовательские репозитории** удалите `SunkwiBOT/kick-miner` и добавьте `https://github.com/SunkwiBOT/home-assistant-kick-miner`, тип **Интеграция**.
3. Откройте **Kick Miner** и выберите **Скачать**.
4. Перезапустите Home Assistant.

</details>

## Версии

Версия состоит из года, месяца и номера, например `2026.12.0`. Она не зависит от версии Kick Miner: обновляйте каждую, когда захотите. Новая версия выходит, только когда меняется интеграция.

## Сообщить о проблеме

Интеграция разрабатывается вместе с Kick Miner: сообщите о проблеме или предложите изменение в [его разделе Issues](https://github.com/SunkwiBOT/kick-miner/issues).

## Лицензия

[MIT](../../LICENSE)
