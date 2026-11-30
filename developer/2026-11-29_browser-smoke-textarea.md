# Kiểm thử trình duyệt browser-smoke hỏng vì ô email cảnh báo

- **Ngày phát hiện:** 2026-11-29
- **Trạng thái:** Đã giải quyết
- **Thành phần liên quan:** `frontend/tests/browser-smoke.cjs`, tab Cảnh báo (`frontend/src/workspace/AlertsTab.tsx`)

## Vấn đề

`node tests/browser-smoke.cjs` dừng ở dòng 92 với lỗi Playwright `strict mode violation: locator('textarea') resolved to 2 elements`. Kiểm thử chọn ô từ khóa bằng `page.locator('textarea')`, nhưng tab Cảnh báo nay có thêm ô nhập email nhận cảnh báo (placeholder `ten@congty.vn`), nên bộ chọn khớp hai ô. Các bước phía sau (lưu cấu hình, thu thập, xem bình luận) không được kiểm.

## Bằng chứng

Chạy cục bộ ngày 29/11/2026 trên PostgreSQL 18 tạm, API `tests.e2e_server`, Vite và Chrome; lỗi xuất hiện trước mọi bước liên quan đến thay đổi của nhánh `TL-backend-sua-logic`.

## Nguyên nhân

Đã xác minh từ DOM thực tế khi chạy Playwright: `ApiApp.tsx` giữ các tab đã mở trong DOM bằng thuộc tính `hidden` theo thứ tự `panel('alerts')` đứng trước `panel('settings')`. Khi bước kiểm thử trước đó mở tab Cảnh báo (dòng 47), thành phần `AlertRecipients` gắn thêm `<textarea placeholder="ten@congty.vn">` vào DOM:
1. `page.locator('textarea')` ở các dòng 92, 96, 102 bị vi phạm strict mode của Playwright vì khớp cả hai phần tử `<textarea>`.
2. `document.querySelector('textarea')` trong `page.waitForFunction(...)` ở dòng 94 và 101 trả về phần tử `<textarea>` đầu tiên trong DOM (tức ô email cảnh báo đang ẩn, không phải ô từ khóa trong tab Cấu hình), làm dòng 94 không đợi tải xong cấu hình và dòng 101 hết thời gian chờ vì đọc nhầm giá trị rỗng của ô email.

## Hướng giải quyết

Các phương án đã cân nhắc:
- Chỉ thêm `.last()` hoặc lọc `:visible`: ngắn nhưng dễ gãy nếu sau này tab Cấu hình có thêm trường văn bản nhiều dòng khác.
- Chọn theo vai trò và nhãn hiển thị `page.getByRole('textbox', { name: 'Từ khóa (mỗi dòng một từ)' })` kết hợp `document.querySelector('textarea[required]')` trong `waitForFunction`: tường minh đúng ngữ nghĩa người dùng, phân biệt dứt điểm với ô email không bắt buộc (`required` chỉ gắn trên ô từ khóa). Chọn phương án này.

## Kết quả và kiểm chứng

Đã cập nhật `frontend/tests/browser-smoke.cjs` dùng hàm trợ giúp `keywordsField(page)` (`getByRole('textbox', { name: 'Từ khóa (mỗi dòng một từ)' })`) cho toàn bộ thao tác trên ô từ khóa và `document.querySelector('textarea[required]')` ở dòng 94, 101. Chạy lại `browser-smoke.cjs` bằng Playwright + Chrome headless cục bộ (in `Browser smoke test passed`, `0` lỗi trang), `npm run build` và `18/18` kiểm thử đơn vị frontend đều đạt.
