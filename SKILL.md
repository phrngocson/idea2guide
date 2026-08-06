---
name: idea2guide
description: >
  Biến ý tưởng thành product docs và implementation guides chi tiết theo phase,
  đủ rõ để AI hoặc developer mới thực hiện. Dùng khi user muốn lên kế hoạch dự án,
  viết spec, tạo guides hoặc chỉ tạo docs mà không sửa source code. Kích hoạt khi
  user nói "$idea2guide", "lên kế hoạch", "viết spec", "tạo guides", "chỉ docs
  không code", hoặc muốn biến ý tưởng thành bộ tài liệu hướng dẫn chi tiết.
---

# idea2guide

Biến ý tưởng thành bộ tài liệu hướng dẫn implementation chi tiết, tổ chức theo phases → function folders → requirement files. Mỗi file chi tiết tới mức AI đọc → viết code đúng, intern coder đọc → làm theo được.

## Nguyên tắc cốt lõi

1. **Không sửa source code** — Chỉ tạo/cập nhật docs, specs, INDEX và guides. Guide được chứa code block minh họa, nhưng không tạo hay sửa file source thực thi của dự án.
2. **Chi tiết tới mức AI/intern làm theo** — Mỗi file guide phải có code mẫu copy-paste được, từng bước rõ ràng, checklist kiểm tra.
3. **Phase-based** — Chia dự án thành phases có dependency rõ ràng, mỗi phase có INDEX.md.
4. **Scaffold trước, viết sau** — Tạo TOÀN BỘ file rỗng trước (user nhìn thấy full picture), rồi viết nội dung theo phase.
5. **Parallel writing có kiểm soát** — Chỉ chia các guide độc lập khi runtime có khả năng và quyền chạy subagent; nếu không, viết tuần tự theo dependency order. Không giả định model, số agent hay timer cụ thể.
6. **User là người ra quyết định** — Agent chỉ phân tích, so sánh, đề xuất. User approve mỗi bước quan trọng.

## Workflow 6 bước

### Bước 1: DISCOVER — Khám phá context

**Mục tiêu**: Hiểu rõ bối cảnh, ràng buộc, mục tiêu của dự án.

**Hành động**:
- Đọc repo hiện có (nếu có): codebase, database schema, config files
- Khi cần, nghiên cứu nguồn công khai đáng tin cậy bằng công cụ đang có; lưu nguồn hoặc nêu rõ khi không thể kiểm chứng.
- Hỏi user các câu hỏi quan trọng nhất:
  - Mục tiêu dự án? Đối tượng sử dụng?
  - Tech stack preferences? Ràng buộc infra/budget?
  - Có codebase cũ cần tham khảo không?
  - Tính năng ưu tiên? Scope MVP?

**Kết quả**: Context document nội bộ (không cần artifact riêng).

**Gate**: User xác nhận đã cung cấp đủ thông tin.

---

### Bước 2: FRAME — Tạo Product Docs

**Mục tiêu**: Tạo 4 tài liệu gốc mô tả toàn bộ dự án.

**Hành động**: Tạo/cập nhật 4 artifact sau:

| File | Nội dung |
|---|---|
| `README.md` | Tổng quan dự án, tech stack, cách chạy |
| `docs/BRIEF.md` | Product Brief: mục tiêu, đối tượng, giá trị cốt lõi |
| `docs/PRD.md` | Product Requirements theo format `FR-MODULE-NNN`, đủ cho scope đã duyệt |
| `docs/ARCHITECTURE.md` | Kiến trúc: stack, DB schema (ERD), API design, deploy topology |

**PRD Format**:
- Mỗi requirement có ID duy nhất: `FR-AUTH-001`, `FR-PROD-002`, ...
- Nhóm theo module: AUTH, PROD, CAT, VAR, ORD, PAY, INV, FIN, VOUCH, COMBO, CHAT, NOTIF, AI-CUST, AI-SHOP, COMM, REV, UPLOAD
- Mỗi FR gồm: Actor, Precondition, Behavior, Observable Result, Persistence Effect, Authorization

**Gate**: User approve 4 tài liệu trước khi tiếp.

---

### Bước 3: REFINE — Làm rõ kiến trúc

**Mục tiêu**: Giải quyết open questions, chốt kiến trúc cuối cùng.

**Hành động**:
- Liệt kê các quyết định kiến trúc cần chốt (trade-offs)
- Mỗi quyết định: phân tích ưu/nhược, so sánh bảng, đề xuất
- Ví dụ: Monolith vs Microservice, REST vs GraphQL, WS vs Socket.IO
- Cập nhật ARCHITECTURE.md sau khi user chốt
- Giải quyết open questions từ PRD

**Gate**: User approve architecture changes.

---

### Bước 4: PLAN GUIDES — Lên cấu trúc phases

**Mục tiêu**: Mapping toàn bộ FRs vào cấu trúc phases → function folders → files.

**Hành động**:

1. **Chia phases** — Nhóm FRs thành 3-6 phases theo dependency tự nhiên:
   - Phase 1 luôn là Foundation (setup, DB, auth, core CRUD)
   - Phase cuối luôn là Polish & Deploy
   - Phases giữa theo luồng nghiệp vụ

2. **Mapping FRs → files**:
   - Mỗi FR quan trọng = 1 file riêng (ví dụ: `FR-ORD-001.md`)
   - FRs nhỏ liên quan gom 1 file (ví dụ: `FR-CAT-001-005.md`)
   - Setup/infra guides = file đánh số (ví dụ: `00-project-init.md`)

3. **Đặt tên folder**:
   ```
   docs/{phase-name}/{nn-function-name}/{file}.md
   ```
   - Phase: `phase1-foundation`, `phase2-shoppingFlow`, ...
   - Function: `00-setup`, `01-database`, `02-auth`, `03-product`, ...

4. **Tạo danh sách đầy đủ** — Artifact liệt kê tất cả files sẽ tạo (~50-100 files).

**Gate**: User approve danh sách files + cấu trúc phases.

---

### Bước 5: SCAFFOLD — Tạo toàn bộ file rỗng

**Mục tiêu**: User nhìn thấy full picture trước khi viết.

**Hành động**:

1. **Tạo tài liệu hàng loạt bằng công cụ native** — Dùng PowerShell/bash tạo tất cả directories + file Markdown rỗng:
   ```powershell
   $files = @("phase1/.../file1.md", "phase1/.../file2.md", ...)
   foreach ($f in $files) {
     $dir = Split-Path $f -Parent
     New-Item -ItemType Directory -Path $dir -Force | Out-Null
     New-Item -ItemType File -Path $f -Force | Out-Null
   }
   ```

2. **Tạo INDEX.md cho mỗi phase** — Xem format tại [examples/sample-index.md](examples/sample-index.md):
   - Mô tả mục tiêu phase
   - Bảng thứ tự: # | File link | Mô tả | Dependencies
   - Chia theo function groups

3. **Verify**: `Get-ChildItem -Recurse -File | Measure-Object` — đúng số lượng file.

**Gate**: Không cần approve — bước kỹ thuật thuần túy.

---

### Bước 6: WRITE GUIDES — Viết nội dung chi tiết

**Mục tiêu**: Điền nội dung cho tất cả files rỗng.

**Hành động**:

1. **Viết song song khi phù hợp** — Khi runtime hỗ trợ subagent và các file không phụ thuộc lẫn nhau:
   - Mỗi agent nhận: context chung + format template + danh sách files cụ thể
   - Chia công theo phase hoặc function group lớn; không giao hai agent ghi cùng file
   - Khi không có subagent hoặc dependency còn mở, viết tuần tự theo INDEX

2. **Context chung cho mỗi subagent**:
   - Tech stack (framework, ORM, DB, ...)
   - Cấu trúc thư mục project
   - Models đã định nghĩa
   - Convention (naming, tiền tệ, timezone, ...)
   - Format template (xem [references/guide-format.md](references/guide-format.md))

3. **Mỗi file guide tuân theo format chuẩn**:
   ```markdown
   # FR-XXX-NNN: Tên Requirement

   ## Tham chiếu
   - PRD: FR-XXX-NNN
   - Dependencies: FR-YYY-MMM

   ## Mục tiêu
   ...

   ## Files cần tạo/sửa
   | File | Action | Mô tả |

   ## Hướng dẫn từng bước
   ### Bước 1: ...
   **File**: `path/to/file`
   **Nội dung**: (code mẫu đầy đủ)

   ## Kiểm tra
   - [ ] Test case 1

   ## Ghi chú
   ```

4. **Kiểm tra tiến độ bằng cơ chế runtime có sẵn** — Chỉ theo dõi trạng thái tác vụ khi công cụ hiện tại hỗ trợ; không giả định timer hay API nội bộ.

5. **Verify cuối cùng**: 0 file rỗng (size > 100 bytes).

**Gate**: User review sample files từ Phase 1 trước khi viết phases tiếp (tùy chọn).

---

## Sử dụng cùng easy2dev

Skill này **bổ sung** cho easy2dev, không thay thế:

```
idea2guide (bước 1-6)     →  Tạo docs + guides
easy2dev   (bước 3-8)     →  Implement code theo guides
```

Quy trình kết hợp:
1. Chạy `$idea2guide` → ra bộ docs + ~80 guides
2. Chạy `$easy2dev` → đọc guides, implement từng phase
3. Mỗi guide file = 1 delivery slice của easy2dev

## Checklist hoàn thành

- [ ] 4 product docs (README, BRIEF, PRD, ARCHITECTURE)
- [ ] Architecture decisions đã chốt
- [ ] Tất cả phases có INDEX.md
- [ ] Tất cả guide files có nội dung (0 file rỗng)
- [ ] Mỗi guide file có: tham chiếu, mục tiêu, files cần tạo, từng bước, kiểm tra

## Lưu ý quan trọng

- **Viết bằng ngôn ngữ của user** (mặc định tiếng Việt nếu user dùng tiếng Việt)
- **Code mẫu phải copy-paste được** — Không viết pseudo-code trừ khi logic phức tạp
- **Dependency order rõ ràng** — Mỗi file ghi rõ phải hoàn thành files nào trước
- **Gom nhóm hợp lý** — FRs nhỏ liên quan gom 1 file, FRs phức tạp tách riêng
- **Đừng viết dư** — Mỗi file chỉ cover đúng scope của FR(s) tương ứng
- **Không ghi secret hoặc dữ liệu cá nhân** — Dùng tên biến môi trường minh họa, không ghi giá trị thật.
- **Không đưa hướng dẫn tải và chạy từ nguồn không xác minh** — Không thêm URL download, dependency VCS không khóa phiên bản, hoặc lệnh tự thực thi nội dung từ mạng nếu user chưa cung cấp nguồn và mục đích rõ ràng.

## Load references khi cần

- Đọc [references/phase-planning.md](references/phase-planning.md) trước Bước 4.
- Đọc [examples/sample-index.md](examples/sample-index.md) khi tạo `INDEX.md`.
- Đọc [references/guide-format.md](references/guide-format.md) trước khi viết guide chi tiết.
- Đọc [references/parallel-writing.md](references/parallel-writing.md) chỉ khi dùng subagent; luôn ưu tiên dependency order và khả năng runtime thực tế.
