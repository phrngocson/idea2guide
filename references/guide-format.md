# Guide Format Template

Mỗi file hướng dẫn implementation phải tuân theo format sau. Đây là template chuẩn — agent viết guide PHẢI bám sát format này.

---

## Template cho FR-based guide (1 hoặc nhiều FRs)

```markdown
# FR-XXX-NNN: Tên Requirement Ngắn Gọn

## Tham chiếu
- **PRD**: FR-XXX-NNN (tên đầy đủ trong PRD)
- **Architecture**: Section X.Y (nếu có)
- **Dependencies**: FR-YYY-MMM (phải hoàn thành trước file này)
- **Phase**: Phase N — Tên Phase

## Mục tiêu
Mô tả ngắn gọn (1-3 câu) mục tiêu business của requirement này.
User/developer đọc xong phải hiểu TẠI SAO cần làm việc này.

## Files cần tạo/sửa

| File | Action | Mô tả |
|---|---|---|
| `path/to/models.py` | CREATE | SQLAlchemy model cho bảng X |
| `path/to/schemas.py` | CREATE | Pydantic request/response schemas |
| `path/to/service.py` | CREATE | Business logic |
| `path/to/router.py` | CREATE | API endpoints |
| `path/to/main.py` | MODIFY | Mount router |

## Hướng dẫn từng bước

### Bước 1: Tạo Model (nếu cần)

**File**: `backend/app/modules/xxx/models.py`

**Logic**: Mô tả ngắn model cần gì, relationship nào.

**Code**:
\```python
# Code mẫu ĐẦY ĐỦ, copy-paste được
class MyModel(Base, TimestampMixin):
    __tablename__ = "lc_xxx"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    # ... đầy đủ fields
\```

### Bước 2: Tạo Schema

**File**: `backend/app/modules/xxx/schemas.py`

**Code**:
\```python
class CreateRequest(BaseSchema):
    field1: str
    field2: int | None = None

class Response(BaseSchema):
    id: uuid.UUID
    field1: str
    # ... đầy đủ
\```

### Bước 3: Tạo Service

**File**: `backend/app/modules/xxx/service.py`

**Logic**: Giải thích business logic phức tạp (nếu có):
- Khi nào rollback?
- Tính toán gì?
- Side effects gì?

**Code**:
\```python
async def create_xxx(db: AsyncSession, data: CreateRequest) -> MyModel:
    # ... logic đầy đủ
\```

### Bước 4: Tạo Router

**File**: `backend/app/modules/xxx/router.py`

**API Spec**:
| Method | Path | Auth | Mô tả |
|---|---|---|---|
| POST | `/api/v1/xxx` | Admin | Tạo mới |
| GET | `/api/v1/xxx` | Public | Liệt kê |

**Code**:
\```python
router = APIRouter(prefix="/api/v1/xxx", tags=["XXX"])

@router.post("/", response_model=ResponseWrapper[Response])
async def create(data: CreateRequest, db = Depends(get_db), user = Depends(require_admin)):
    result = await service.create_xxx(db, data)
    return ResponseWrapper(data=Response.model_validate(result))
\```

### Bước 5: Mount Router

**File**: `backend/app/main.py`

**Thêm**:
\```python
from app.modules.xxx.router import router as xxx_router
app.include_router(xxx_router)
\```

## Kiểm tra

- [ ] `POST /api/v1/xxx` với data hợp lệ → 201 + response đúng format
- [ ] `POST /api/v1/xxx` với data thiếu field bắt buộc → 422
- [ ] `POST /api/v1/xxx` không có JWT → 401
- [ ] `GET /api/v1/xxx` → 200 + danh sách (có thể rỗng)
- [ ] Database: record được tạo đúng trong bảng `lc_xxx`

**curl mẫu**:
\```bash
# Tạo mới
curl -X POST http://localhost:8000/api/v1/xxx \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"field1": "test"}'

# Liệt kê
curl http://localhost:8000/api/v1/xxx
\```

## Ghi chú

- Edge case 1: Mô tả
- Edge case 2: Mô tả
- Gotcha: Lưu ý quan trọng
```

---

## Template cho Setup/Infra guide (không có FR)

```markdown
# Tên Guide (ví dụ: Docker Compose — PostgreSQL + Redis)

## Mục tiêu
Mô tả ngắn gọn.

## Prerequisites
- Tool X đã cài đặt
- Bước Y đã hoàn thành

## Hướng dẫn từng bước

### Bước 1: ...
**Command**:
\```bash
command here
\```
**Expected output**: Mô tả kết quả mong đợi.

### Bước 2: Tạo file config
**File**: `path/to/config`
**Code**:
\```yaml
# Nội dung đầy đủ
\```

## Kiểm tra
- [ ] Check 1
- [ ] Check 2

## Troubleshooting
- **Lỗi X**: Nguyên nhân → Cách fix
- **Lỗi Y**: Nguyên nhân → Cách fix
```

---

## Template cho Frontend guide

```markdown
# Tên Guide (ví dụ: Homepage — Banner + Featured Products)

## Tham chiếu
- Dependencies: Layout guide đã hoàn thành
- API cần: `GET /api/v1/products?featured=true`

## Mục tiêu
...

## Files cần tạo/sửa
| File | Action | Mô tả |
|---|---|---|

## Components cần tạo

### Component 1: `ProductCard`
**File**: `components/ProductCard.tsx`
**Props**: `{ product: Product }`
**Behavior**: Hiển thị ảnh, tên, giá, badge featured
**Code**: (code mẫu đầy đủ)

### Component 2: `FeaturedGrid`
...

## Trang/Route
**File**: `app/page.tsx` hoặc `app/(shop)/page.tsx`
**Code**: (code đầy đủ cho page)

## Kiểm tra
- [ ] Trang hiển thị đúng trên desktop (>1024px)
- [ ] Trang hiển thị đúng trên mobile (<768px)
- [ ] Click vào product → navigate đúng
- [ ] Loading state hiển thị khi fetch data
- [ ] Empty state khi không có data

## Ghi chú
```

---

## Quy tắc viết code mẫu

1. **PHẢI copy-paste được** — Không dùng `...` hoặc `// TODO`. Viết đầy đủ.
2. **Import statements** — Luôn ghi đầy đủ imports ở đầu code block.
3. **Type hints** — Python dùng type hints đầy đủ. TypeScript dùng strict types.
4. **Error handling** — Viết cả happy path và error path.
5. **Comments** — Chỉ comment khi logic phức tạp, không comment hiển nhiên.
6. **Naming** — Dùng convention của project (snake_case cho Python, camelCase cho TS).
