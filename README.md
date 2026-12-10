# Ghi nhớ nhanh (React Native Pretest)

Ứng dụng ghi nhớ nhanh được xây dựng bằng React Native trên nền tảng Expo Snack. Ứng dụng cho phép nhập nội dung, nhấn **Lưu** (tự động loại bỏ khoảng trắng ở đầu và cuối, không lưu nếu nội dung rỗng hoặc chỉ chứa khoảng trắng) và nhấn **Xóa** để đưa ứng dụng về trạng thái ban đầu.
+ Họ và tên: Hồ Sỹ Ngọc Hải
+ Mã sinh viên: CDCNTT18B10
+ **Link Expo Snack:** https://snack.expo.dev/@ngochai0808/bai-kiem-tra-react-native-1

## Cấu trúc thư mục

+ `App.js`: Mã nguồn chính của ứng dụng.
+ `TRA_LOI.md`: Nội dung câu trả lời và giải thích.
+ `README.md`: Hướng dẫn sử dụng và chạy ứng dụng.
+ `evidence/`: Thư mục chứa ảnh chụp màn hình chạy thử (`Ketqua_Luu.png`, `KetQua_Xoa.png`).

## Cách xây dựng và chạy ứng dụng

Ứng dụng được viết code và chạy trực tiếp trên nền tảng Expo Snack thông qua trình duyệt web, không cần cài đặt môi trường lập trình trên máy tính.

### Các bước thực hiện:
1. Truy cập [Expo Snack](https://snack.expo.dev/)
2. Tạo một dự án React Native mới têm là "Bai kiem tra React native 1".
3. Viết mã nguồn trực tiếp trong file `App.js` trên giao diện Expo Snack.
4. Quan sát kết quả ứng dụng tại khung xem trước (**Web**, **Android** hoặc **iOS**).
5. Thử nghiệm chức năng **Lưu** và **Xóa** để kiểm tra kết quả hoạt động.

## Hình ảnh minh họa (`evidence/`)

| Trạng thái sau khi Lưu (`Ketqua_Luu.png`) | Trạng thái sau khi Xóa (`KetQua_Xoa.png`) |
| :---: | :---: |
| ![Trạng thái sau khi Lưu](./evidence/Ketqua_Luu.png) | ![Trạng thái sau khi Xóa](./evidence/KetQua_Xoa.png) |
| Nhập `"Bài kiểm tra"` và bấm **Lưu** → hiển thị `"Nội dung đã lưu: Bài kiểm tra"`. | Bấm **Xóa** → ô nhập trở về gợi ý `"Nhập nội dung cần ghi nhớ..."` và hiển thị `"Chưa lưu nội dung"`. |
