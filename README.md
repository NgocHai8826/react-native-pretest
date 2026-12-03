# Ghi nhớ nhanh (React Native Pretest)

Ứng dụng ghi nhớ nhanh viết bằng React Native: cho phép nhập nội dung, bấm **Lưu** (bỏ khoảng trắng đầu/cuối, không ghi đè nếu rỗng/toàn khoảng trắng) và bấm **Xóa** để đưa về trạng thái ban đầu.

## Cấu trúc thư mục

- `App.js`: Mã nguồn chính của ứng dụng.
- `TRA_LOI.md`: Nội dung câu trả lời / giải thích.
- `README.md`: Hướng dẫn chạy ứng dụng.
- `evidence/`: Ảnh chụp màn hình chạy thử (`KetQua_Luu.png`, `KetQua_Xoa.png`).

## Cách chạy ứng dụng

### Cách 1: Chạy trên Expo Snack (nhanh nhất)
1. Mở [Expo Snack](https://snack.expo.dev/).
2. Dán mã nguồn từ `App.js` vào trình soạn thảo.
3. Xem kết quả trực tiếp ở khung **Web**, **Android** hoặc **iOS**.

### Cách 2: Chạy local bằng Expo
1. Đảm bảo đã cài Node.js.
2. Tạo dự án hoặc mở dự án Expo có sẵn, thay thế nội dung file `App.js`.
3. Chạy lệnh trong terminal:
   ```bash
   npx expo start

### Hình ảnh minh họa (`evidence/`)

| Trạng thái sau khi Lưu (`Ketqua_Luu.png`) | Trạng thái sau khi Xóa (`KetQua_Xoa.png`) |
| :---: | :---: |
| ![Kết quả khi lưu nội dung](./evidence/Ketqua_Luu.png) | ![Kết quả khi xóa nội dung](./evidence/KetQua_Xoa.png) |
| Nhập `"Bài kiểm tra"` và bấm **Lưu** → hiển thị `"Nội dung đã lưu: Bài kiểm tra"` | Bấm **Xóa** → ô nhập về gợi ý `"Nhập nội dung cần ghi nhớ..."` và hiển thị `"Chưa lưu nội dung"` |
