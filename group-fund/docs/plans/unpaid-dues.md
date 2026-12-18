# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, agent không tự commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` tính toán và trả về mảng dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in kết quả và đặt mã thoát. Dữ liệu chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn.
- Không sửa `data/`; không cài thêm gói npm; agent không tự commit.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo `src/dues.js` tính danh sách người chưa nộp đủ quỹ

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidLines` trong `src/dues.js`**

Lọc các khoản nộp (`amount > 0`) trong `entriesOfMonth(entries, month)`. Nếu chưa có khoản nộp nào, trả về `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`. Ngược lại, duyệt `members` có `active === true` theo đúng thứ tự, cộng dồn `amount > 0` khớp tên bằng `samePerson`; nếu tổng nhỏ hơn `MONTHLY_DUES`, thêm dòng `- <tên>: còn thiếu <vnd(MONTHLY_DUES - đã nộp)>`. Nếu không ai thiếu, trả về `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`; nếu có người thiếu, dòng đầu là `\`Tháng ${monthLabel(month)}: ${số người} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})\``.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Kiểm tra `unpaidLines` với tháng có người thiếu (`2026-11`), tháng đủ (`2026-10`) và tháng chưa có khoản nộp (`2026-12`).

- [ ] **Step 3: Chạy kiểm thử**

Run: `npm test`
Expected:
```
fail 0
mã thoát 0
```

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js`; `loadEntries`, `loadMembers` từ `src/ledger.js`; `parseMonth` từ `src/month.js`.
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js`.

- [ ] **Step 1: Thêm nhánh `unpaid` trong `src/app.js`**

Khi `command === 'unpaid'` và `month = parseMonth(monthText)` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả về `0`.

- [ ] **Step 2: Kiểm tra trên sổ quỹ thật**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
mã thoát 0
```

Run: `node src/app.js unpaid 2026-10`
Expected:
```
Tháng 10/2026: mọi người đã nộp đủ.
mã thoát 0
```

Run: `node src/app.js unpaid 2026-12`
Expected:
```
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
mã thoát 0
```

### Task 3: Xử lý lỗi thiếu tháng và tháng sai dạng cho lệnh `unpaid`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` từ `src/month.js`.
- Produces: thông báo lỗi qua `console.error` và mã thoát 1 khi thiếu tháng hoặc sai dạng; cập nhật danh sách lệnh hợp lệ thành `total, unpaid`.

- [ ] **Step 1: Bổ sung kiểm tra đối số tháng trong `src/app.js`**

Nếu `monthText === undefined`, in `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`. Nếu `!parseMonth(monthText)`, in `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả về `1`.

- [ ] **Step 2: Kiểm tra các trường hợp báo lỗi**

Run: `node src/app.js unpaid 2026-13`
Expected:
```
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
mã thoát 1
```

Run: `node src/app.js unpaid`
Expected:
```
Cách dùng: node src/app.js unpaid <YYYY-MM>
mã thoát 1
```

### Task 4: Kiểm tra hồi quy phần cũ và dữ liệu không đổi

**Files:**
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: `src/app.js`, `src/dues.js`, `data/ledger.json`, `data/members.json`.
- Produces: xác nhận toàn bộ test, lệnh `total` và dữ liệu `data/` không đổi.

- [ ] **Step 1: Chạy toàn bộ test và lệnh `total`**

Run: `npm test`
Expected:
```
fail 0
mã thoát 0
```

Run: `node src/app.js total 2026-11`
Expected:
```
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
mã thoát 0
```

Run: `git status --short -- data/`
Expected: không có tệp nào thay đổi trong `data/`, `mã thoát 0`.
