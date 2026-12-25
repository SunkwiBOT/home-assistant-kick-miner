<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/kick_miner/brand/icon@2x.png" width="112" height="112" alt="Logo Kick Miner">
</p>

<h1 align="center">Kick Miner cho Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Mỗi tài khoản Kick Miner là một thiết bị trong Home Assistant: đang xem gì, Drops và điểm kênh, cùng các sự kiện và hành động cho tự động hóa của bạn.</strong><br>
  Tích hợp của <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a>, ứng dụng farm Kick Drops, điểm kênh và thử thách cấp độ trên bao nhiêu tài khoản tùy bạn.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-kick-miner?label=release&color=53fc18" alt="Bản phát hành mới nhất"></a>
  <a href="https://github.com/SunkwiBOT/kick-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkick-alerts.com%2Fminer-downloads.json&label=Kick%20Miner%20downloads" alt="Lượt tải Kick Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-53fc18?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 trở lên"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-53fc18" alt="Giấy phép MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Thêm kho lưu trữ vào Home Assistant của bạn"></a>
</p>

<p align="center">
  <a href="#install"><strong>Cài đặt</strong></a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/blob/main/docs/wiki/home-assistant.md">Tài liệu</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner">Kick Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/kick-miner">Ứng dụng Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/kick-miner/issues/new">Báo lỗi</a>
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
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <strong>Tiếng&nbsp;Việt</strong> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Hai tài khoản trên một bảng điều khiển làm từ các thẻ có sẵn của Home Assistant"><br>
  <sub>Hai tài khoản trên một bảng điều khiển làm từ các thẻ có sẵn của Home Assistant</sub>
</p>

## Tôi cần cái nào?

| Ứng dụng | Tích hợp |
|---|---|
| Chạy Kick Miner trên máy cài Home Assistant. Cần có Home Assistant OS. | Hiển thị và điều khiển Kick Miner trong Home Assistant, dù nó chạy ở đâu: trong ứng dụng, Docker, NAS hay một máy tính khác. |
| [![Ứng dụng Kick Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Tích hợp Kick Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-kick-miner&category=integration) |

Hai thứ hoạt động cùng nhau: ứng dụng chạy Kick Miner, còn tích hợp đưa các tài khoản của nó vào bảng điều khiển và tự động hóa của bạn.

## Bạn nhận được gì

| Tính năng | Trong Home Assistant |
|---|---|
| **Mỗi tài khoản một thiết bị** | Trạng thái, kênh đang xem và danh mục của kênh, điểm kênh, chiến dịch Drops cùng tiến độ, chiến dịch tiếp theo |
| **Drops** | Số Drops đã nhận hôm nay, đang chờ nhận hoặc đang chờ liên kết tài khoản |
| **Kênh và cấp độ** | Điểm của các kênh bạn chọn, cấp độ của tài khoản và chuỗi ngày |
| **Công tắc và nút** | Tạm dừng, tiếp tục và làm mới một tài khoản, và nhận Drops của tài khoản đó |
| **Sự kiện** | Đã nhận Drop, hoàn thành chiến dịch, đạt cấp độ, thắng hoặc thua dự đoán, tài khoản bị đăng xuất…: dưới dạng thực thể sự kiện và trình kích hoạt thiết bị |
| **Hành động** | `kick_miner.pause`, `kick_miner.resume`, `kick_miner.refresh`, `kick_miner.claim_drops` |
| **Sự cố** | Mỗi tài khoản một cảm biến cho biết nguyên nhân, và một mục sửa chữa khi tài khoản cần đăng nhập lại |
| **Kick Miner** | Số tài khoản đang farm, và một thực thể cập nhật kèm ghi chú phát hành. Ứng dụng Kick Miner do chính Home Assistant cập nhật |
| **Thanh bên** | Khi có tích hợp, thanh bên hiển thị biểu tượng riêng của Kick Miner |

Mọi thực thể, sự kiện và hành động đều được mô tả trong [tài liệu của Kick Miner](https://github.com/SunkwiBOT/kick-miner/blob/main/docs/HOME-ASSISTANT.md) (bằng tiếng Anh).

### Ví dụ

Một thông báo cho mỗi Drop đã nhận. Thay `notify.mobile_app_phone` bằng hành động của điện thoại bạn.

```yaml
alias: Đã nhận Drop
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

## Yêu cầu

Home Assistant 2026.10 trở lên, và Kick Miner 1.0.0 trở lên đang chạy ở nơi Home Assistant truy cập được: ứng dụng Kick Miner trong Home Assistant, Docker, máy chủ, hoặc ứng dụng máy tính với **Cài đặt ứng dụng › Bảo mật & proxy › API cục bộ › Truy cập được từ** đặt thành **Mạng cục bộ**.

Màn hình của chính tích hợp có tiếng Anh và tiếng Pháp.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Cài đặt

1. Trong **Cài đặt › Marketplace**, chọn **Thêm từ liên kết** và nhập `https://github.com/SunkwiBOT/home-assistant-kick-miner`. Trước Home Assistant 2026.11, đó là **HACS › ⋮ › Kho lưu trữ tùy chỉnh**, với loại **Bộ tích hợp**.
2. Mở **Kick Miner** và cài đặt. Với HACS, sau đó khởi động lại Home Assistant.
3. Trong Kick Miner, mở **Cài đặt ứng dụng › Bảo mật & proxy › API cục bộ** và tạo một token: **Chỉ đọc** cho cảm biến và sự kiện, **Điều khiển** để có thêm công tắc, các nút và hành động.
4. Trong cửa sổ mở ra ở Home Assistant, nhập địa chỉ của Kick Miner và token này. Nếu không có cửa sổ nào mở ra, vào **Cài đặt › Thiết bị & dịch vụ**, chọn **Thêm bộ tích hợp**, rồi chọn **Kick Miner**.

Nếu không dùng Marketplace, sao chép `custom_components/kick_miner` từ [bản phát hành mới nhất](https://github.com/SunkwiBOT/home-assistant-kick-miner/releases/latest) vào thư mục `custom_components` trong cấu hình Home Assistant của bạn, rồi khởi động lại Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Chuyển từ kho lưu trữ của Kick Miner

Tích hợp cài từ `SunkwiBOT/kick-miner` vẫn hoạt động, nhưng Home Assistant đề nghị cập nhật nó, và yêu cầu khởi động lại, ở mỗi bản phát hành của Kick Miner. Nếu cài từ đây, điều đó chỉ xảy ra khi chính tích hợp thay đổi.

Chỉ các tệp của tích hợp được thay thế. Thiết bị, thực thể, tên, tự động hóa, bảng điều khiển và lịch sử của bạn vẫn còn, miễn là bạn **không xóa Kick Miner khỏi Thiết bị & dịch vụ** và không chấp nhận **Xóa và gỡ cài đặt**.

<details>
<summary><strong>Với Home Assistant 2026.11 trở lên</strong></summary>

1. Xóa thư mục `custom_components/kick_miner` trong cấu hình Home Assistant của bạn, ví dụ bằng ứng dụng Samba share, Studio Code Server hoặc Terminal & SSH (ứng dụng File editor chỉ xóa được thư mục trống).
2. Khởi động lại Home Assistant. Cho đến bước 5, Kick Miner hiển thị là chưa được tải, các thực thể của nó không khả dụng, và Home Assistant có thể báo về các tự động hóa đang dùng nó: hãy để nguyên tất cả.
3. Trong **Cài đặt › Marketplace › ⋮ › Kho lưu trữ tùy chỉnh**, gỡ `SunkwiBOT/kick-miner`.
4. Chọn **Thêm từ liên kết**, nhập `https://github.com/SunkwiBOT/home-assistant-kick-miner`, rồi mở **Kick Miner** trong Marketplace và cài đặt. Đóng cửa sổ “Connect a Kick Miner” mở ra: cấu hình của bạn vẫn còn đó.
5. Khởi động lại Home Assistant một lần nữa.

</details>

<details>
<summary><strong>Với HACS, trước Home Assistant 2026.11</strong></summary>

1. Trong **HACS**, mở **Kick Miner** và chọn **⋮ › Xóa**. HACS báo rằng tích hợp đã được cấu hình: chọn **Bỏ qua**, rồi **Xóa**.
2. Trong **HACS › ⋮ › Kho lưu trữ tùy chỉnh**, gỡ `SunkwiBOT/kick-miner` và thêm `https://github.com/SunkwiBOT/home-assistant-kick-miner`, loại **Bộ tích hợp**.
3. Mở **Kick Miner** và chọn **Tải xuống**.
4. Khởi động lại Home Assistant.

</details>

## Phiên bản

Một phiên bản gồm năm, tháng và số, như `2026.12.0`. Phiên bản này không theo phiên bản của Kick Miner: cập nhật từng cái khi bạn muốn. Chỉ có phiên bản mới khi tích hợp thay đổi.

## Báo cáo sự cố

Tích hợp được phát triển cùng với Kick Miner: báo cáo sự cố hoặc đề xuất thay đổi trong [các issue của Kick Miner](https://github.com/SunkwiBOT/kick-miner/issues).

## Giấy phép

[MIT](../../LICENSE)
