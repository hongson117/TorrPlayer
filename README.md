# ⚡ TorrPlayer — Trình Phát Media Nhân Rust (4K HDR • Giao Thức Mở)

**TorrPlayer** là trình phát đa phương tiện trung lập thế hệ mới xây dựng trên nhân **Rust** siêu nhẹ — tương thích hệ sinh thái giao thức mở (`manifest.json`, chuẩn Stremio/Nuvio, HLS, HTTP, P2P), tối ưu phát mượt **4K HDR / Dolby Vision** trực tiếp **không cần thuê Debrid hay TorBox**.

---

## 📥 Tải Xuống Chính Thức (Official Downloads)

| Nền tảng | Liên kết tải / đăng ký | Ghi chú cài đặt |
|---|---|---|
| **Android / Android TV / Tablet** | [Đăng ký Tester (Web)](https://play.google.com/apps/testing/vn.lienson.torrplayer) → [Tải trên Google Play](https://play.google.com/store/apps/details?id=vn.lienson.torrplayer) | Đang mở **Closed Testing** trên Google Play |
| **iPhone / iPad (iOS 17+)** | [Tải TorrPlayer-S-iOS-v1.0.0.ipa](https://github.com/hongson117/TorrPlayer/releases/latest/download/TorrPlayer-S-iOS-v1.0.0.ipa) | Cài qua Sideloadly / AltStore / SideStore / ESign |
| **Apple TV (tvOS 17+)** | [Tải TorrPlayer-S-tvOS-v1.0.0.ipa](https://github.com/hongson117/TorrPlayer/releases/latest/download/TorrPlayer-S-tvOS-v1.0.0.ipa) | Cài qua Sideloadly / TVSideload |

> Xem toàn bộ bản phát hành và mã kiểm tra `SHA256SUMS.txt` tại mục **[Releases](https://github.com/hongson117/TorrPlayer/releases)**.

---

## ✨ Điểm Ưu Việt Của TorrPlayer

- **🦀 Nhân Rust (Native Core Engine):** Xử lý mạng đa luồng tốc độ cao cùng bộ đệm vòng trên RAM (**RAM Ring-Buffer**), không ghi rác bộ nhớ trong, chạy mượt cả TV Box cấu hình thấp.
- **⚡ Xem Nhanh Qua JSON — Không Cần Debrid Hay TorBox:** Tự nhận diện link `manifest.json` / HLS / HTTP và chạy xác thực thực tế **BEP-15 UDP Scrape**, tự động ưu tiên nguồn có Seed + Peer sống thật và loại bỏ nguồn ảo/chết.
- **📱 LAN Studio (`:8190`) Quét QR 1-Chạm:** Tự động dò địa chỉ IP mạng Wi-Fi nội bộ; quét QR từ điện thoại hoặc máy tính để nạp nhanh tệp `.txt`, khóa API siêu dữ liệu hoặc dán URL nguồn mà không cần gõ phím trên điều khiển TV.
- **💬 Phụ Đề Thông Minh & Âm Thanh Đa Kênh:** Tự lọc phụ đề theo ngôn ngữ ưu tiên (Tiếng Việt / Tiếng Anh), hỗ trợ khớp mã băm OSDB, đồng bộ thời gian phụ đề tùy chỉnh và chuyển đổi kênh âm thanh trực tiếp khi đang xem.
- **▶ Lịch Sử Xem Tiếp Cục Bộ:** Tự động lưu tiến độ xem mỗi 10 giây ngay trên thiết bị, cho phép xem tiếp 1 chạm từ màn hình chính hoặc đổi sang nguồn khác mà vẫn giữ đúng mốc thời gian.
- **🔒 Riêng Tư Tuyệt Đối:** Không yêu cầu tạo tài khoản, không SDK quảng cáo theo dõi, mọi cấu hình lưu 100% cục bộ trên máy.

---

## 🇬🇧 English Overview

**TorrPlayer** is a lightweight, neutral open-protocol media player powered by a native **Rust** core for **Android TV, Android Phones/Tablets, Apple TV (tvOS), and iPhone/iPad (iOS)**.

- Paste any user-configured `manifest.json`, direct HLS playlist, or `.txt` profile via the built-in **LAN Studio (:8190)** QR portal.
- Real-time **BEP-15 live swarm filtering** and an in-memory **RAM ring buffer** deliver fast 4K HDR / Dolby Vision startup without requiring paid third-party Debrid/TorBox intermediaries.
- Includes built-in **Creative Commons CC-BY 3.0 Open Movies** (Blender Foundation) for instant playback testing.

---

## 📄 Pháp Lý & Quyền Riêng Tư (Legal & Privacy)

- [Chính Sách Quyền Riêng Tư / Privacy Policy](PRIVACY_POLICY.md)
- [Tuyên Bố Miễn Trừ Trách Nhiệm / Disclaimer](DISCLAIMER.md)

*TorrPlayer là công cụ trình phát media trung lập, không lưu trữ và không tích hợp sẵn nội dung thương mại bản quyền của bên thứ ba. Người dùng tự chịu trách nhiệm đối với các đường dẫn nguồn do mình chủ động cấu hình.*
