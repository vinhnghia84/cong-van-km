# Tạo công văn khuyến mại từ Excel

Trang web tĩnh: kéo file Excel vào, tải công văn Word về. Mọi xử lý chạy trong trình duyệt, không có máy chủ và không gửi dữ liệu ra ngoài.

## Không đưa lên kho này
- `cau-hinh-cong-van.json` (mẫu công văn và danh mục khách hàng)
- File Excel chương trình, file công văn

`.gitignore` đã chặn các loại file này.

## Bật trang web
Settings > Pages > Deploy from a branch > `main` / `root`.

## Sử dụng
1. Lần đầu trên mỗi máy: chọn file `cau-hinh-cong-van.json` được cấp nội bộ.
2. Kéo file Excel (mẫu có sheet `KA` hoặc `SAP`) vào trang.
3. Xem cảnh báo, điền số công văn, bấm **Tải công văn Word**.
