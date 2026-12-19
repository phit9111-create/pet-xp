# Pet XP — kho phát hành

Repo này chứa file cập nhật cho Pet XP (app Windows, phi thương mại):
`version.json` phục vụ qua GitHub Pages, file zip nằm ở Releases.
Trang tải: https://muse.ai/s/gia-dinh-pet-xp-12-con-giap-eq6xx8xxpcqi0/Z6iMZ_dR06sdvfiQgqWh2Bh3Z81MQppFd8nLqpdKQzM

## Quy ước tag và tên file

| Dòng | Tag Release | Tên file | Ghi chú |
|---|---|---|---|
| App Windows | `v<version>` (vd `v0.10.40`) | `pet-xp-v<version>-gon.zip` | Mỗi bản một Release, **không xóa/ghi đè** bản cũ để rollback |
| Gói pet | `pets` (kho cố định) | `<id>-pet.zip` | Tên cố định không chứa version, bản sửa ghi đè `--clobber`, link không đổi |
| Module | `modules` (kho cố định) | `<id>-module.zip` | Như gói pet |

Không dùng link `releases/latest/download/...`: "latest" là Release mới
nhất toàn repo, dễ trỏ nhầm dòng. App luôn đọc URL chính xác trong
`version.json`. Không đổi tên repo/tài khoản vì mọi link sẽ chết.

## version.json (schema 2)

- Khối app ở gốc file (`version`, `zip_url`, `sha256`, `size`, `notes`,
  `page_url`) giữ cho bản app cũ; `apps.windows` là khối chính từ
  v0.10.40. Sau này thêm nền tảng thì thêm khóa cạnh `windows`
  (bản điện thoại để phát triển sau, hiện chỉ Windows).
- `pets[]` / `modules[]`: `id`, `name`, `version` (số nguyên tăng dần,
  khớp `version` trong `pet.json` / `pack_version` trong `module.json`),
  `url` (link asset cố định), `sha256`, `size`, `requires_app`, `notes`.
- App bỏ qua khóa lạ; gói có `requires_app` cao hơn app hiện tại chưa
  được báo. Người dùng vẫn tải tay gói pet/module rồi thêm vào app.

## Gói pet/module

- Chỉ chứa dữ liệu (ảnh/chữ/âm thanh), không mã chạy; đường dẫn tương
  đối; `pet.json`/`module.json` có `version`/`pack_version` nguyên,
  `platforms: ["windows"]`, `license`, `author`.
- Sửa nội dung gói thì tăng version lên 1, đóng zip lại, ghi đè asset
  cùng tên ở kho `pets`/`modules`, cập nhật `version.json`.
- Add gói đè trong app: dựng thư mục tạm rồi đổi tên, giữ 1 bản sao lưu
  ở `data/pets/.backup/<id>` (hoặc `data/modules/.backup/<id>`).

## Quy trình phát hành

Chạy `release.py` (đóng zip app, kiểm manifest, tính hash, ghi
`version.json`, in checklist lệnh `gh`). Thứ tự bắt buộc:

1. Upload zip app (Release `v<version>` mới) và gói pet/module
   (`--clobber` vào kho `pets`/`modules`).
2. Kiểm tra link công khai tải được, đúng dung lượng/hash.
3. Cuối cùng mới push `version.json` (và README này) lên branch `main`
   để GitHub Pages phục vụ.

Không commit token/mật khẩu vào repo. Bật xác thực hai lớp cho tài
khoản GitHub và lưu mã khôi phục nơi an toàn.

## Trang tải GitHub Pages (19/12/2026)

Trang tải chính: https://phit9111-create.github.io/pet-xp/
(`index.html` + `assets/` ảnh WebP tách riêng, tải lười; nút tải app
trỏ zip cùng thư mục trên Pages, gói pet/module link Releases).
Trang muse.ai cũ không dùng làm trang tải chính vì nút tải trong
khung nhúng phải F5/Enter mới tải.

Quy trình mỗi bản mới: đóng zip → tạo Release app → kiểm link/hash
công khai → cập nhật `index.html`/`assets` nếu giao diện đổi →
push `version.json` sau cùng. Zip app trên nhánh main chỉ xóa sau khi
nút tải và `version.json` đã trỏ Releases một thời gian.
