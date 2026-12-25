<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Логотип Kick Miner">
</p>

<h1 align="center">Kick Miner для Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Кожен акаунт Kick Miner стає пристроєм у Home Assistant: що він дивиться, його Drops і бали каналу, а також події й дії для ваших автоматизацій.</strong><br>
  Інтеграція для <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, який фармить Kick Drops, бали каналу й випробування рівня на стількох акаунтах, скільки захочете.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Останній реліз"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Завантаження Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 або новіша версія"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Ліцензія MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Додати репозиторій до вашого Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Установлення</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Документація</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Застосунок для Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Повідомити про помилку</a>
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
  <strong>Українська</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Два акаунти на панелі з власних карток Home Assistant"><br>
  <sub>Два акаунти на панелі з власних карток Home Assistant</sub>
</p>

## Що мені потрібно?

| Застосунок | Інтеграція |
|---|---|
| Запускає Kick Miner на пристрої з Home Assistant. Потрібна Home Assistant OS. | Показує Kick Miner у Home Assistant і керує ним, хоч би де він працював: у застосунку, у Docker, на NAS чи на іншому комп’ютері. |
| [![Застосунок Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Інтеграція Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Вони працюють разом: застосунок запускає Kick Miner, а інтеграція додає його акаунти до ваших панелей і автоматизацій.

## Що ви отримуєте

| Можливість | У Home Assistant |
|---|---|
| **Пристрій для кожного акаунта** | Статус, канал, який переглядається, і його категорія, бали каналу, кампанія Drops з прогресом, наступна кампанія |
| **Drops** | Скільки отримано сьогодні, скільки чекає на отримання й скільки чекає на прив’язку акаунта |
| **Канали та рівень** | Бали вибраних вами каналів, рівень акаунта та його серія днів |
| **Перемикач і кнопки** | Призупинити, відновити й оновити акаунт, а також отримати його Drops |
| **Події** | Drop отримано, кампанію завершено, рівня досягнуто, прогноз виграно або програно, акаунт вийшов із системи…: як об’єкт події та як тригери пристрою |
| **Дії** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Проблеми** | Сенсор для кожного акаунта з причиною та запит на виправлення, коли акаунту треба ввійти знову |
| **Kick Miner** | Скільки акаунтів фармить, і об’єкт оновлення з примітками до випуску. Home Assistant сам оновлює застосунок Kick Miner |
| **Бічна панель** | З інтеграцією бічна панель показує власний значок Kick Miner |

Кожен об’єкт, подію та дію описано в [документації Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (англійською).

### Приклад

Сповіщення про кожен отриманий Drop. Замініть `notify.mobile_app_phone` дією свого телефона.

```yaml
alias: Drop отримано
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

## Вимоги

Home Assistant 2026.10 або новіша версія та Kick Miner 1.0.0 або новішої версії, запущений там, де Home Assistant може до нього дістатися: його застосунок для Home Assistant, Docker, сервер або настільний застосунок, у якому **Налаштування застосунку › Безпека & проксі › Локальний API › Доступний з** має значення **Локальної мережі**.

Екрани самої інтеграції доступні англійською та французькою.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Установлення

1. У **Налаштування › Marketplace** виберіть **Додати з посилання** і введіть `https://github.com/SunkwiBOT/home-assistant-kick-miner`. До Home Assistant 2026.11 це **HACS › ⋮ › Custom repositories** з типом **Integration**.
2. Відкрийте **Kick Miner** і встановіть його. З HACS після цього перезапустіть Home Assistant.
3. У Kick Miner відкрийте **Налаштування застосунку › Безпека & проксі › Локальний API** і створіть токен: **Лише читання** для сенсорів і подій, **Керування** ще й для перемикача, кнопок і дій.
4. У вікні, що відкриється в Home Assistant, введіть адресу Kick Miner і цей токен. Якщо вікно не відкрилося, перейдіть у **Налаштування › Пристрої та сервіси**, виберіть **Додати інтеграцію**, а потім **Kick Miner**.

Без Marketplace скопіюйте `custom_components/kick_miner` з [останнього випуску](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) до теки `custom_components` вашої конфігурації Home Assistant і перезапустіть Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Перехід із репозиторію Kick Miner

Інтеграція, установлена з `SunkwiBOT/kick-miner`, і далі працює, але Home Assistant пропонує її оновити й просить перезапуск із кожним випуском Kick Miner. Установлена звідси робить це, лише коли змінюється сама інтеграція.

Замінюються лише файли інтеграції. Ваші пристрої, об’єкти, назви, автоматизації, панелі та історія залишаються, якщо ви **не видалите Kick Miner з розділу Пристрої та сервіси** і не погодитеся на **Видалити та деінсталювати**.

<details>
<summary><strong>З Home Assistant 2026.11 або новішою версією</strong></summary>

1. Видаліть теку `custom_components/kick_miner` зі своєї конфігурації Home Assistant, наприклад за допомогою застосунку Samba share, Studio Code Server або Terminal & SSH (застосунок File editor видаляє лише порожні теки).
2. Перезапустіть Home Assistant. До кроку 5 Kick Miner показано як незавантажений, його об’єкти недоступні, а Home Assistant може повідомляти про автоматизації, які його використовують: залиште все як є.
3. У **Налаштування › Marketplace › ⋮ › Користувацькі репозиторії** видаліть `SunkwiBOT/kick-miner`.
4. Виберіть **Додати з посилання**, введіть `https://github.com/SunkwiBOT/home-assistant-kick-miner`, потім відкрийте **Kick Miner** у Marketplace і встановіть його. Закрийте вікно «Connect a Kick Miner», що відкриється: ваша інтеграція досі на місці.
5. Ще раз перезапустіть Home Assistant.

</details>

<details>
<summary><strong>З HACS, до Home Assistant 2026.11</strong></summary>

1. У **HACS** відкрийте **Kick Miner** і виберіть **⋮ › Remove**. HACS повідомить, що інтеграцію налаштовано: виберіть **Ignore**, а потім **Remove**.
2. У **HACS › ⋮ › Custom repositories** видаліть `SunkwiBOT/kick-miner` і додайте `https://github.com/SunkwiBOT/home-assistant-kick-miner`, тип **Integration**.
3. Відкрийте **Kick Miner** і виберіть **Download**.
4. Перезапустіть Home Assistant.

</details>

## Версії

Версія складається з року, місяця й номера, наприклад `2026.12.0`. Вона не залежить від версії Kick Miner: оновлюйте кожну, коли захочете. Нова версія виходить, лише коли змінюється інтеграція.

## Повідомити про проблему

Інтеграція розробляється разом із Kick Miner: повідомте про проблему або запропонуйте зміну в [його зверненнях](https://github.com/SunkwiBOT/kick-miner/issues).

## Ліцензія

[MIT](../../LICENSE)
