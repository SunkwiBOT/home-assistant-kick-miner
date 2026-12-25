<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo do Kick Miner">
</p>

<h1 align="center">Kick Miner para o Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Cada conta do Kick Miner como um dispositivo no Home Assistant: o que ela assiste, seus Drops e seus pontos do canal, com eventos e ações para as suas automações.</strong><br>
  A integração do <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, que farma Drops, pontos do canal e desafios de nível da Kick em quantas contas você quiser.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Última versão"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Downloads do Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 ou mais recente"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Licença MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Adicionar o repositório à sua instância do Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Instalar</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Documentação</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">App do Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Reportar um bug</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <strong>Português&nbsp;(Brasil)</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Duas contas em um painel feito com os cartões do Home Assistant"><br>
  <sub>Duas contas em um painel feito com os cartões do Home Assistant</sub>
</p>

## De qual eu preciso?

| App | Integração |
|---|---|
| Executa o Kick Miner na máquina do Home Assistant. Precisa do Home Assistant OS. | Mostra e controla o Kick Miner no Home Assistant, onde quer que ele esteja rodando: no app, no Docker, em um NAS ou em outro computador. |
| [![App Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integração Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Os dois funcionam juntos: o app executa o Kick Miner e a integração leva as contas dele para os seus painéis e automações.

## O que você recebe

| Recurso | No Home Assistant |
|---|---|
| **Um dispositivo por conta** | Status, canal assistido e sua categoria, pontos do canal, campanha de Drops com o progresso, próxima campanha |
| **Drops** | Quantos foram resgatados hoje, estão para resgatar ou esperam uma conta vinculada |
| **Canais e nível** | Os pontos dos canais que você escolher, o nível da conta e a sequência de dias dela |
| **Interruptor e botões** | Pausar, retomar e atualizar uma conta, e resgatar os Drops dela |
| **Eventos** | Drop resgatado, campanha concluída, nível alcançado, palpite ganho ou perdido, conta com a sessão encerrada…: como entidade de evento e como gatilhos de dispositivo |
| **Ações** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Problemas** | Um sensor por conta com a causa, e um reparo quando uma conta precisa entrar de novo |
| **Kick Miner** | Quantas contas estão farmando, e uma entidade de atualização com as notas da versão. O app Kick Miner é atualizado pelo próprio Home Assistant |
| **Barra lateral** | Com a integração, a barra lateral mostra o ícone do próprio Kick Miner |

Cada entidade, evento e ação está descrito na [documentação do Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (em inglês).

### Exemplo

Uma notificação para cada Drop resgatado. Troque `notify.mobile_app_phone` pela ação do seu celular.

```yaml
alias: Drop resgatado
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

Home Assistant 2026.10 ou mais recente, e Kick Miner 1.0.0 ou mais recente em execução onde o Home Assistant consiga acessá-lo: o app dele para o Home Assistant, Docker, um servidor ou o app para computador com **Configurações do app › Segurança & proxy › API local › Acessível de** em **A rede local**.

As telas da própria integração estão em inglês e francês.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Instalar

1. Em **Configurações › Marketplace**, selecione **Adicionar a partir de link** e digite `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Antes do Home Assistant 2026.11, é **HACS › ⋮ › Repositórios personalizados**, com o tipo **Integração**.
2. Abra o **Kick Miner** e instale. Com o HACS, reinicie depois o Home Assistant.
3. No Kick Miner, abra **Configurações do app › Segurança & proxy › API local** e crie um token: **Só leitura** para os sensores e os eventos, **Controle** para ter também o interruptor, os botões e as ações.
4. Na janela que se abre no Home Assistant, digite o endereço do Kick Miner e este token. Se nenhuma se abrir, vá em **Configurações › Dispositivos e serviços**, selecione **Adicionar integração** e depois **Kick Miner**.

Sem o Marketplace, copie `custom_components/kick_miner` da [versão mais recente](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) para a pasta `custom_components` da sua configuração do Home Assistant e reinicie o Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Mudar do repositório do Kick Miner

Uma integração instalada de `SunkwiBOT/kick-miner` continua funcionando, mas o Home Assistant oferece uma atualização dela, e pede uma reinicialização, a cada versão do Kick Miner. Instalada daqui, só faz isso quando a própria integração muda.

Só os arquivos da integração são substituídos. Seus dispositivos, entidades, nomes, automações, painéis e histórico ficam, desde que você **não exclua o Kick Miner de Dispositivos e serviços** nem aceite **Excluir e desinstalar**.

<details>
<summary><strong>Com o Home Assistant 2026.11 ou mais recente</strong></summary>

1. Exclua a pasta `custom_components/kick_miner` da sua configuração do Home Assistant, por exemplo com o app Samba share, Studio Code Server ou Terminal & SSH (o app File editor só exclui pastas vazias).
2. Reinicie o Home Assistant. Até o passo 5, o Kick Miner aparece como não carregado, as entidades dele ficam indisponíveis e o Home Assistant pode avisar sobre as automações que o usam: deixe tudo como está.
3. Em **Configurações › Marketplace › ⋮ › Repositórios personalizados**, remova `SunkwiBOT/kick-miner`.
4. Selecione **Adicionar a partir de link**, digite `https://github.com/SunkwiBOT/home-assistant-kick-miner`, depois abra o **Kick Miner** no Marketplace e instale. Feche a janela “Connect a Kick Miner” que se abre: o seu continua lá.
5. Reinicie o Home Assistant de novo.

</details>

<details>
<summary><strong>Com o HACS, antes do Home Assistant 2026.11</strong></summary>

1. No **HACS**, abra o **Kick Miner** e selecione **⋮ › Remover**. O HACS avisa que a integração está configurada: selecione **Ignorar** e depois **Remover**.
2. Em **HACS › ⋮ › Repositórios personalizados**, remova `SunkwiBOT/kick-miner` e adicione `https://github.com/SunkwiBOT/home-assistant-kick-miner`, tipo **Integração**.
3. Abra o **Kick Miner** e selecione **Baixar**.
4. Reinicie o Home Assistant.

</details>

## Versões

Uma versão é um ano, um mês e um número, como `2026.12.0`. Ela não segue a do Kick Miner: atualize cada um quando quiser. Só sai uma versão nova quando a integração muda.

## Relatar um problema

A integração é desenvolvida junto com o Kick Miner: relate um problema ou sugira uma mudança nas [issues dele](https://github.com/SunkwiBOT/kick-miner/issues).

## Licença

[MIT](../../LICENSE)
