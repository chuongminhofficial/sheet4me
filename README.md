<p align="center">
  <img src="assets/logo.png" alt="Sheet4Me Studio Pro 2.0" width="136" height="136">
</p>

<h1 align="center">Sheet4Me Studio Pro 2.0</h1>

<p align="center">
  <strong>Phần Mềm Tách Nhạc 4-Stem Đa Luồng · Khắc Tổng Phổ 5 Dòng Kéo Thả Trực Quan · Chuyển Đổi Hai Chiều MIDI ↔ Sheet &amp; Music ↔ Sheet</strong><br>
  <em>Chuẩn Pro-Studio Matte Charcoal Workstation · 20 Nhạc Cụ Vật Lý &amp; Formant · Windows 10 / 11 (x64) Ký Số SHA-256</em>
</p>

<p align="center">
  <a href="https://github.com/chuongminhofficial/sheet4me/releases/latest"><strong>⬇ Tải Bộ Cài Đặt Win64 (.exe)</strong></a> ·
  <a href="https://github.com/chuongminhofficial/sheet4me/releases/latest"><strong>⬇ Bản Chạy Ngay Portable (.exe)</strong></a> ·
  <a href="https://github.com/chuongminhofficial/sheet4me/releases/latest"><strong>⬇ Gói Microsoft Store (.msix)</strong></a> ·
  <a href="docs/KEYBOARD_SHORTCUTS.md"><strong>Phím Tắt &amp; Hướng Dẫn Kéo Thả</strong></a>
</p>

---

## Giao diện Phòng Thu Chuyên Nghiệp (Pro-Studio Workstation)

![Giao diện chính Sheet4Me Studio Pro 2.0 & Kéo thả nốt trực quan](assets/screenshots/studio-main.png)

---

## Điểm Nổi Bật Trong Phiên Bản 2.0

### 1. Kéo Thả & Chỉnh Sửa Trực Quan Ngay Trên Sheet Nhạc 5 Dòng
- **Kéo nốt trực tiếp trên khuông nhạc:** Giữ chuột kéo nốt lên/xuống qua từng dòng kẻ và khe nhạc (tự sinh dòng kẻ phụ, đổi hướng đuôi nốt, phát thử tiếng đàn thời gian thực và sáng phím tương ứng trên đàn 88 phím); kéo ngang để dời phách/ô nhịp hoặc giữ `Alt + Kéo` để nhân bản nốt/hợp âm.
- **Kéo thả từ Bảng Ký Hiệu (`Left Dock`):** Kéo trực tiếp Khóa nhạc (`Sol`, `Fa`, `Đô Alto`, `Khuông đôi`), Hóa biểu, Số chỉ nhịp, Dấu hóa (`#`, `b`, `♮`), Khớp âm (`Staccato`, `Fermata`, `Trill`), Sắc thái (`ppp`–`fff`), Dấu to/nhỏ dần, Pedal hoặc Hợp âm thả thẳng vào bất kỳ ô nhịp hay nốt nhạc nào.
- **Kéo dời Hợp âm & Sắc thái trên bản nhạc:** Nắm trực tiếp ký hiệu hợp âm (`Cmaj7`, `G7`) hoặc sắc thái (`mf`, `f`) để chuyển hoặc sao chép (`Alt + Kéo`) sang ô nhịp khác.
- **Thả tệp trực tiếp vào bàn giấy:** Kéo tệp `.wav`, `.mp3`, `.flac`, `.ogg` từ Windows Explorer thả vào trang nhạc để tự động tách 4-Stem & dựng khuông 5 dòng, hoặc thả `.mid`, `.musicxml`, `.s4m` để mở ngay tổng phổ.

### 2. Chuyển Đổi Hai Chiều `MIDI ↔ Sheet` (2 Lựa Chọn Rõ Ràng) & `Music ↔ Sheet` Toàn Diện
- **`MIDI → Sheet` & `Sheet → MIDI` với 2 Chế Độ Xử Lý Tùy Chọn (`Ctrl+Shift+M` / `Ctrl+Alt+M`):**
  1. **Lựa chọn 1 — Cloud Xử Lý (`cloud_server`):** Xử lý trên máy chủ Cloud AI của Sheet4Me để tự động lượng tử hóa nhịp, suy luận ký hiệu hợp âm cho từng ô nhịp (`MIDI → Sheet`) và diễn cảm hóa vận tốc phách mạnh/nhẹ (`Sheet → MIDI`), trừ 1 lượt Cloud theo gói đang kích hoạt.
  2. **Lựa chọn 2 — Tự Dùng API Tương Thích Hoặc Bên Thứ 3 (`compatible_third_party` · Miễn phí 0 ₫):** Sử dụng ngay bộ chuyển đổi chuẩn mở bên thứ 3 (*BasicPitch / Standard MIDI Format 0 & 1* — không cần API Key) hoặc tự gắn API tương thích *OpenAI / OpenRouter / Groq / Ollama / Google Gemini / Klangio* mã hóa `ChaCha20-Poly1305` cục bộ trên máy, hoàn toàn miễn phí `0 ₫` và không trừ lượt máy chủ.
- **Bộ Phát Tổng Phổ Thời Gian Thực Không Trễ & Chống Rè (`Lookahead Audio Scheduler < 20ms`):** Lập lịch âm thanh theo cửa sổ trượt `25ms` kết hợp bảng sóng hài băng thông giới hạn (`PeriodicWave`), mạng phản xạ buồng vang Stereo Hall siêu nhẹ và bộ nén/giới hạn mềm `2x Oversampled Soft-Clipper` giúp bấm **Play** phát ngay lập tức, mượt mà và trong trẻo kể cả trên tổng phổ dày nhiều bè hợp âm.
- **AI Local Eco (`< 45 MB RAM` — Miễn phí 0 ₫):** Dành cho laptop văn phòng và máy cấu hình thấp, chạy ngoại tuyến 100% không giới hạn lượt.
- **AI Local Studio (`44.1 kHz` — Miễn phí 0 ₫):** Phân tách 4 kênh độc lập (*Vocal, Piano, Bass, Trống*) bằng STFT/ISTFT đa nhân, nhận diện cao độ YIN và tổng hợp ngược kèm buồng vang *Schroeder Hall Reverb* chuẩn `-14 LUFS`.
- **Tự Gọi API Ngoài (`BYOK` — Miễn phí 0 ₫) & Cloud AI Máy Chủ (`Music ↔ Sheet`):** Linh hoạt chọn tự gắn khóa cá nhân miễn phí hoặc dùng cổng Cloud máy chủ tính phí theo lượt.

![Hộp thoại 2 lựa chọn chuyển đổi MIDI ↔ Sheet: Cloud xử lý hoặc Tự dùng API tương thích / Bên thứ 3 miễn phí](assets/screenshots/midi-2modes-dialog.png)

![Chuyển đổi hai chiều MIDI ↔ Sheet, Music ↔ Sheet & Chế độ BYOK Miễn phí](assets/screenshots/bidirectional-converter.png)

### 3. Hệ 20 Nhạc Cụ Mô Phỏng Vật Lý/Formant & Thác Nốt Căn Chuẩn Từng Phím
- **20 Nhạc cụ Phòng thu Chân thực:** Mô phỏng âm học riêng biệt cho từng nhạc cụ trên cả WebAudio thời gian thực và kết xuất WAV 44.1 kHz: *Đại dương cầm Concert C7, Electric Piano Rhodes FM, Harpsichord, Đại phong cầm Pipe Organ, Celesta/Music Box, Guitar Acoustic Nylon, Violin Stradivari, Dàn dây Giao hưởng, Violoncello, Sáo Concert Flute (kèm hơi thổi chiff), Clarinet Gỗ, Alto Saxophone, Trumpet, French Horn, Giọng hát Vocal & Hợp xướng Choir Formant ("Aah"), Guitar Bass Điện, Contrabass, Analog Synth Lead* và *Bộ Trống Phòng Thu (Kick, Snare, Hi-Hat, Cymbal, Tom)*.
- **Chế độ `Thác nốt` (`Falling-Note MIDI Waterfall`):** Mở rộng toàn màn hình, tự động đo tọa độ thực của 88 phím Piano bên dưới để căn thẳng tuyệt đối (`0px` sai lệch), in trực tiếp tên nốt (`C4 · D4` hoặc `Đô · Rê · Mi`) bên trong từng thanh rơi, phân màu rõ Tay Phải / Tay Trái / Giai Điệu, đồng bộ chính xác khung lặp `|: :|` và hỗ trợ kéo/lăn chuột tua phách trực tiếp.
- **Kết nối Phần cứng & Xuất bản Đa chuẩn:** Hỗ trợ USB MIDI In/Out, Bluetooth BLE-MIDI, VST3 Host, bàn đạp 3 Pedal (`CC64/CC66/CC67`) & lật trang Bluetooth (`F6`/`F7`/`PageDown`), máy lên dây Chromatic Tuner `440 Hz`, kiểm lỗi nhạc lý (`Ctrl+Shift+V`), Vòng tròn Bậc 5 (`Ctrl+Shift+K`) và xuất bản **Master WAV, Standard MIDI, MusicXML 4.0, PDF**.
- **Kho 6 Tác Phẩm Không Bản Quyền (`Public Domain CC0`):** Tích hợp sẵn 6 bản phối cổ điển & dân ca cho phép biểu diễn và sử dụng thương mại hợp pháp.

![Chế độ Thác nốt biểu diễn đồng bộ bàn phím 88 phím](assets/screenshots/waterfall-piano.png)

---

## Tải Xuống & Cài Đặt (Windows 10 / 11 64-bit)

| Gói phát hành | Định dạng | Mô tả |
|---|---|---|
| **Bộ cài đặt Windows chuẩn** | `Sheet4Me-Studio-Pro-2.0.0-win64-setup.exe` | Tự động tạo lối tắt Desktop & Start Menu, hỗ trợ cài ngầm `/S` |
| **Bản chạy ngay (Portable)** | `Sheet4Me-Studio-Pro-2.0.0-x64-portable.exe` | Một tệp thực thi duy nhất ~10.7 MB, không cần cài đặt |
| **Gói Microsoft Store** | `Sheet4Me-Studio-Pro_2.0.0.0_x64.msix` | Đóng gói chuẩn MSIX AppContainer kèm bộ biểu tượng Store |

---

## Cấu Hình Khuyến Nghị
- **Hệ điều hành:** Windows 10 (1809+) hoặc Windows 11 (64-bit) kèm Microsoft Edge WebView2 Runtime.
- **RAM:** Tối thiểu `2 GB` (chế độ *Local Eco* tiêu thụ `< 45 MB RAM`); khuyến nghị `4 GB+` cho *Local Studio 44.1 kHz*.
- **Thiết bị ngoại vi (tùy chọn):** Đàn MIDI USB / Bluetooth BLE-MIDI, bàn đạp Sustain / bàn đạp lật trang Bluetooth.

---

© 2026 **Chương Minh Studio** (`Sheet4Me Audio Labs`). Tất cả các tổng phổ mẫu đi kèm thuộc phạm vi công cộng (**CC0 1.0 Public Domain**).
