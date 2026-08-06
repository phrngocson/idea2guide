# Phase Planning — Hướng dẫn chia phases và mapping FRs

## Nguyên tắc chia phases

### 1. Dependency-first
Phase sau PHẢI phụ thuộc vào phase trước, không ngược lại.

```
Phase 1 (Foundation) → không phụ thuộc gì
Phase 2 (Core Flow) → phụ thuộc Phase 1
Phase 3 (Management) → phụ thuộc Phase 1-2
Phase N (Polish/Deploy) → luôn cuối cùng
```

### 2. Phase chuẩn cho web app (có thể điều chỉnh)

| Phase | Tên gợi ý | Nội dung điển hình |
|---|---|---|
| 1 | Foundation | Setup, DB, Auth, Core CRUD, Basic UI |
| 2 | Core Business Flow | Luồng nghiệp vụ chính (giỏ hàng, đặt hàng, thanh toán) |
| 3 | Admin/Management | Dashboard, báo cáo, quản lý nâng cao |
| 4 | Advanced Features | AI, Realtime, IoT, tích hợp bên thứ 3 |
| 5 | Community & Polish | Social features, SEO, performance, deploy |

### 3. Số lượng phases
- **Minimum**: 3 phases (Foundation → Core → Deploy)
- **Maximum**: 6 phases (quá nhiều gây khó theo dõi)
- **Sweet spot**: 4-5 phases

---

## Mapping FRs vào files

### Quy tắc gom nhóm

| Tình huống | Cách xử lý | Ví dụ |
|---|---|---|
| FR phức tạp, >500 dòng guide | 1 file riêng | `FR-ORD-001.md` (atomic order) |
| FR đơn giản, cùng entity | Gom 3-6 FRs | `FR-CAT-001-005.md` (CRUD categories) |
| FR là CRUD cơ bản | Gom theo entity | `FR-VOUCH-001-005.md` |
| FR setup/infra | Đánh số thứ tự | `00-project-init.md` |
| FR frontend | Đánh số theo trang | `02-homepage.md` |

### Quy tắc đặt tên file

```
# Backend FR-based
FR-{MODULE}-{NNN}.md              → 1 FR riêng
FR-{MODULE}-{NNN}-{MMM}.md       → Gom liên tục (001-005)

# Setup/Infra
{NN}-{tên-ngắn}.md                → 00-project-init.md

# Frontend pages
{NN}-{tên-trang}.md               → 02-homepage.md
```

### Quy tắc đặt tên folder

```
docs/
├── phase1-foundation/            # kebab-case, có prefix phaseN
│   ├── 00-setup/                 # Đánh số + tên function group
│   ├── 01-database/
│   ├── 02-auth/                  # Theo domain module
│   ├── 03-product/
│   └── 05-storefront-basic/
├── phase2-shoppingFlow/          # camelCase cho multi-word OK
│   ├── 01-cart/
│   ├── 02-order/
│   └── 03-payment/
```

---

## Xác định dependency order trong phase

Mỗi INDEX.md phải có bảng dependency rõ ràng:

| # | File | Mô tả | Dependencies |
|---|---|---|---|
| 1 | 00-project-init.md | Khởi tạo project | Không |
| 2 | 01-docker-compose.md | PostgreSQL + Redis | #1 |
| 3 | 02-fastapi-skeleton.md | FastAPI core | #1, #2 |
| 4 | FR-AUTH-005.md | JWT middleware ⭐ | #3 |
| 5 | FR-AUTH-001.md | Đăng ký | #4 |

**Quy tắc**:
- Setup/infra luôn đứng đầu
- Middleware/dependency luôn trước consumer
- ⭐ đánh dấu file quan trọng (nền tảng cho nhiều file khác)

---

## Ước tính số files

| Quy mô dự án | Số FRs | Số guides | Số phases |
|---|---|---|---|
| Nhỏ (landing page, blog) | 10-20 | 15-25 | 3 |
| Trung bình (e-commerce, SaaS) | 50-100 | 50-80 | 4-5 |
| Lớn (marketplace, platform) | 100-200 | 80-150 | 5-6 |
