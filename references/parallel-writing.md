# Parallel Writing Strategy — Viết guides song song với subagents

## Tổng quan

Khi có nhiều guide độc lập, subagent song song có thể giảm thời gian viết. Chỉ dùng khi runtime hiện tại hỗ trợ, người dùng đã cho phép phạm vi tài liệu, và các agent không ghi đè cùng file.

## Chiến lược chia công

### Option A: 1 agent / phase (phù hợp dự án trung bình)

```
Agent 1 → Phase 1 (Foundation) — ~30 files
Agent 2 → Phase 2 (Shopping Flow) — ~15 files
Agent 3 → Phase 3 (Admin Dashboard) — ~13 files
Agent 4 → Phase 4 + 5 (AI + Community) — ~22 files
```

### Option B: 1 agent / function group (cho dự án lớn)

```
Agent 1 → Phase 1: setup + database
Agent 2 → Phase 1: auth
Agent 3 → Phase 1: product + upload
Agent 4 → Phase 1: storefront
```
→ Sau khi Phase 1 xong, spawn thêm 4 agents cho Phase 2-5.

### Khi nào dùng Option nào?

| Điều kiện | Chọn |
|---|---|
| ≤ 60 files tổng | Option A — số agent theo giới hạn runtime và số phase độc lập |
| > 60 files, Phase 1 > 25 files | Option B — Chia Phase 1 nhỏ hơn |
| Phase có > 20 files | Chia function groups trong phase |

## Cấu trúc prompt cho subagent

Mỗi subagent prompt PHẢI có đủ 4 phần:

### 1. Context chung (ĐẦU TIÊN)
```
**Context chung:**
- Backend: {framework} ({language}), quản lý bởi {package manager}
- DB: {database} + {cache}
- Cấu trúc: {architecture pattern}
- ORM: {orm} {version}
- Frontend: {framework} + {UI lib} + {state management}
- Tiền tệ: {currency format}
```

### 2. Danh sách files cần viết (CỤ THỂ)
```
Viết nội dung cho N file trong `{absolute_path}`:

### File 1: `path/to/file1.md`
Tiêu đề: "..."
Nội dung cần viết:
- Point 1
- Point 2
- ...

### File 2: `path/to/file2.md`
...
```

### 3. Format template (BẮT BUỘC)
```
**Format mỗi file:**
(paste format template từ references/guide-format.md)
```

### 4. Quy tắc (CUỐI CÙNG)
```
VIẾT BẰNG {ngôn ngữ}.
Code mẫu COPY-PASTE ĐƯỢC.
MỖI FILE RIÊNG BIỆT.
```

## Quản lý tiến độ

### Kiểm tra tiến độ

Dùng cơ chế trạng thái tác vụ của runtime nếu có. Nếu không có, chờ kết quả từng agent và kiểm tra file đã được giao trước khi tiếp tục; không giả định API timer hay thời lượng cố định.

### Khi agent xong
1. Check message từ agent → xác nhận files đã viết
2. Nếu tất cả xong → verify 0 file rỗng
3. Nếu còn agent chạy → set timer tiếp

### Verify cuối cùng
```powershell
# Đếm files có nội dung (> 100 bytes)
$files = Get-ChildItem "docs/phase*" -Recurse -File -Filter "*.md"
$total = $files.Count
$nonEmpty = ($files | Where-Object { $_.Length -gt 100 }).Count
Write-Output "Total: $total, Written: $nonEmpty, Empty: $($total - $nonEmpty)"
```

## Xử lý lỗi

| Vấn đề | Xử lý |
|---|---|
| Agent bị stuck (>10 phút) | Kill + spawn lại với prompt giảm scope |
| API overloaded | Đợi 2-3 phút, spawn lại |
| Agent viết thiếu file | Send message nhắc viết file còn thiếu |
| Agent viết sai format | Send message kèm format template |
| File bị ghi đè (conflict) | Kiểm tra file size, viết lại nếu cần |

## Tối ưu chi phí

- Chọn model theo chất lượng, chi phí và khả năng runtime hiện có; không phụ thuộc một tên model cụ thể.
- Giới hạn số agent theo năng lực runtime, giới hạn rate và số nhóm công việc độc lập.
- Gom files nhỏ vào 1 agent thay vì spawn nhiều agents
- Kill agents idle ngay sau khi hoàn thành
