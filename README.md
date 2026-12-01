# Catalog chủ đề SwitchU (cá nhân)

`index.json` là danh mục mà Cửa hàng chủ đề của SwitchU đọc. File chủ đề nằm trên Cloudflare R2 (URL tuyệt đối).
`index.json` được sinh/cập nhật tự động bởi `E:\switch\theme-shop\tools\r2_publish.py`; không cần sửa tay.

Mỗi mục trong `themes`:

| Khoá | Ý nghĩa |
|---|---|
| `id` | tên thư mục khi cài: `sd:/config/SwitchU/themes/<id>/` |
| `name`, `author`, `version` | hiển thị trên kệ |
| `path` | thư mục gốc của chủ đề (URL R2 hoặc đường dẫn trong repo này) |
| `manifest` | URL `theme.json` |
| `cover`, `screenshots` | ảnh bìa / ảnh xem trước |
| `hasIcons`, `hasMusic`, `hasSounds` | huy hiệu trên thẻ (ghi sẵn để app khỏi tải theme.json) |
| `addedAt`, `updatedAt` | ISO 8601, dùng cho sắp xếp "Mới nhất" |

Tuỳ chọn mảng `icons` (bộ icon riêng): `{id, name, author, version, path, manifest, cover, colour}`.
