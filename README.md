# Video Dịch

Phần mềm dịch và lồng tiếng video Trung → Việt trên Windows 10/11 (64-bit).

**[Tải bản mới nhất](https://github.com/dunglvtvd-collab/tvd-videodich-app/releases/latest)**: ở mục *Assets*, tải file `GuiKhach_VideoDich_….zip` (khoảng 80 MB).

## Máy cần có

- Windows 10/11 64-bit, có Internet khi cài.
- Ổ đĩa còn trống ít nhất 20 GB.
- Nên có card NVIDIA. Không có vẫn chạy được, chỉ chậm hơn.

## Cài đặt

1. Giải nén file zip ra một thư mục cố định, ví dụ `D:\VideoDich`.
2. Bấm đúp `1_CaiDat.bat`, chờ đến khi hiện "Xong". Bước này tải Python và thư viện, khoảng 3 GB nếu máy có card NVIDIA.
3. Bấm đúp `2_MoApp.bat`. Trình duyệt tự mở phần mềm.
4. Vào **Cài đặt, kiểm tra**, dòng nào chấm đỏ thì bấm nút **Tải** bên cạnh.
5. Vào **Bản quyền**, gửi mã máy cho TVD để nhận license rồi dán vào và bấm **Kích hoạt**.

## Những gì phần mềm tự tải thêm

| Thành phần | Dung lượng | Dùng để |
|---|---|---|
| Model nhận dạng tiếng Trung (Whisper) | 0,5 đến 3 GB, tùy máy | Nghe lời gốc, kiểm giọng đọc |
| Model giọng clone viXTTS | 1,8 GB | Đọc tiếng Việt, kèm sẵn 10 giọng mẫu nam, nữ |
| Ollama + qwen3:4b, không bắt buộc | 2,5 GB | Dịch miễn phí trên máy |

Không dùng Ollama thì nhập khóa Gemini, OpenAI hoặc Claude của bạn trong **Cài đặt, kiểm tra**.

Model viXTTS chỉ cho phép dùng phi thương mại, xem [giấy phép của model](https://huggingface.co/capleaf/viXTTS). Chỉ clone giọng của bạn hoặc giọng đã được chủ giọng đồng ý.

## Cập nhật

Từ bản 1.1: vào **Cài đặt, kiểm tra** → **Phiên bản** → **Cập nhật**. Bản 1.0: tắt phần mềm rồi chép đè gói mới lên thư mục cũ.
