# Phase 1: Foundation — Nền Tảng

> Mục tiêu: Dựng xong backend core, database, auth, CRUD core entity, và frontend cơ bản.

## Thứ tự thực hiện (BẮT BUỘC tuân theo)

### 00-setup/ — Khởi tạo dự án
| # | File | Mô tả | Dependencies |
|---|---|---|---|
| 1 | `00-setup/00-project-init.md` | Khởi tạo backend, package manager, cấu trúc thư mục | Không |
| 2 | `00-setup/01-docker-compose.md` | Database + Cache Docker containers | #1 |
| 3 | `00-setup/02-framework-skeleton.md` | App entrypoint, config, database connection, core/ | #1, #2 |
| 4 | `00-setup/03-migration-setup.md` | Migration tool init, env config, first migration | #3 |

### 01-database/ — Models & Migrations
| # | File | Mô tả | Dependencies |
|---|---|---|---|
| 5 | `01-database/00-base-models.md` | ORM Base, Mixins, toàn bộ models | #4 |
| 6 | `01-database/01-seed-data.md` | Seed categories, default data | #5 |

### 02-auth/ — Xác thực & Phân quyền
| # | File | Mô tả | Dependencies |
|---|---|---|---|
| 7 | `02-auth/FR-AUTH-005.md` | JWT/Auth middleware ⭐ (LÀM TRƯỚC) | #3 |
| 8 | `02-auth/FR-AUTH-006.md` | Role-based access control | #7 |
| 9 | `02-auth/FR-AUTH-001.md` | Đăng ký | #7, #5 |
| 10 | `02-auth/FR-AUTH-002.md` | Đăng nhập | #9 |

### 03-{core-entity}/ — CRUD entity chính
| # | File | Mô tả | Dependencies |
|---|---|---|---|
| 11+ | `03-xxx/FR-XXX-001.md` | Tạo entity | #8 |
| ... | ... | ... | ... |

### 0N-frontend-basic/ — Frontend cơ bản
| # | File | Mô tả | Dependencies |
|---|---|---|---|
| N | `0N-frontend/00-setup.md` | Framework setup, UI lib, state, API client | Backend API chạy |
| N+1 | `0N-frontend/01-layout.md` | Header, Footer, Nav, Theme | #N |
| N+2 | `0N-frontend/02-homepage.md` | Homepage sections | #N+1 |

---

**Tổng: ~25-30 guides** | **Ưu tiên**: setup → database → auth → core CRUD → frontend

> [!NOTE]
> Đây là MẪU INDEX cho Phase 1. Điều chỉnh theo dự án cụ thể:
> - Thay `{core-entity}` bằng entity chính (product, post, course, ...)
> - Thêm/bớt function groups tùy scope
> - Số thứ tự (#) phải liên tục và phản ánh dependency thực tế
