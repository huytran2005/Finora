# TÀI LIỆU THIẾT KẾ MÔ HÌNH DỮ LIỆU (`ERD-001 v1.2`)

*Entity Relationship Diagram & Firestore Data Dictionary*

| Trường | Nội dung |
| :--- | :--- |
| **Tên dự án** | Fiona |
| **Mã tài liệu** | ERD-001 |
| **Phiên bản** | v1.2 |
| **Tham chiếu** | `SRS-001 v1.2`, `UCS-001 v1.2` |
| **Người soạn** | Trần Gia Huy |

---

## 1. Tổng quan Kiến trúc Dữ liệu (Firestore NoSQL)

Hệ thống Fiona sử dụng **Cloud Firestore** với mô hình phân cấp subcollection cô lập hoàn toàn theo `uid` của từng người dùng (`users/{uid}/...`). Toàn bộ thao tác đọc/ghi chỉ được phép khi `request.auth != null && request.auth.uid == uid` (`BR-004`, `NFR-001`).

### 1.1 Sơ đồ Thực thể — Quan hệ (ERD)

```mermaid
erDiagram
    USER ||--o{ WALLET : "so huu (1..N)"
    USER ||--o{ CATEGORY : "quan ly (1..N)"
    USER ||--o{ TRANSACTION : "tao (1..N)"
    USER ||--o{ BUDGET : "thiet lap (1..N)"
    WALLET ||--o{ TRANSACTION : "chua giao dich (1..N)"
    CATEGORY ||--o{ TRANSACTION : "phan loai (1..N)"
    CATEGORY ||..o{ BUDGET : "ap dung han muc (categoryLimits)"

    USER {
        string uid PK "Firebase Auth UID"
        string email "Email tai khoan"
        string currency "Mac dinh VND"
        timestamp createdAt "Ngay tao"
        timestamp updatedAt "Ngay cap nhat"
    }

    WALLET {
        string walletId PK "ID vi"
        string uid FK "Chu so huu"
        string name "Ten vi (<=50 ky tu, unique)"
        string type "cash | bank | ewallet | card"
        string icon "Ma bieu tuong"
        int initialBalance "So du ban dau"
        int balance "So du hien tai (WriteBatch)"
        boolean isArchived "Luu tru mem (BR-002)"
        timestamp createdAt "Ngay tao"
        timestamp updatedAt "Ngay cap nhat"
    }

    CATEGORY {
        string categoryId PK "ID danh muc"
        string uid FK "Chu so huu"
        string name "Ten danh muc (<=50, unique/type)"
        string type "expense | income"
        string icon "Ma bieu tuong"
        boolean isArchived "Luu tru mem (BR-002)"
        timestamp createdAt "Ngay tao"
        timestamp updatedAt "Ngay cap nhat"
    }

    TRANSACTION {
        string txId PK "ID giao dich (chong trung EC-01)"
        string uid FK "Chu so huu"
        string walletId FK "Tham chieu WALLET"
        string categoryId FK "Tham chieu CATEGORY"
        string type "expense | income"
        int amount "So tien > 0 (BR-001)"
        timestamp occurredAt "Thoi gian phat sinh"
        string monthKey "yyyy_mm theo local tz (BR-010)"
        string note "Ghi chu (<=200 ky tu)"
        boolean isDeleted "Xoa mem tuy chon (FR-003)"
        timestamp createdAt "Ngay tao"
        timestamp updatedAt "Ngay cap nhat"
    }

    BUDGET {
        string monthKey PK "yyyy_mm (VD: 2026_12)"
        string uid FK "Chu so huu"
        int totalLimit "Han muc tong (>0, tuy chon)"
        map categoryLimits "Map categoryId -> int (>0)"
        timestamp updatedAt "Ngay cap nhat"
    }
```

*Hình 1.1: Sơ đồ ERD tổng quan cơ sở dữ liệu Firestore dự án Fiona*

---

## 2. Đặc tả Thực thể & Trường dữ liệu (Data Dictionary)

### 2.1 Thực thể `USER` — Đường dẫn: `users/{uid}`

| Tên trường | Kiểu dữ liệu | Khóa / Ràng buộc | Mô tả & Quy tắc nghiệp vụ (`BR` / `EC`) |
| :--- | :--- | :--- | :--- |
| `uid` | `string` | **PK** (Document ID) | Mã định danh duy nhất từ Firebase Authentication (`FR-001`). |
| `email` | `string` | Bắt buộc, hợp lệ | Địa chỉ email đăng ký tài khoản. |
| `currency` | `string` | Bắt buộc, mặc định `'VND'` | Đơn vị tiền tệ mặc định của hồ sơ (`SRS §2.2`, `UC-01`). |
| `createdAt` | `Timestamp` | Bắt buộc | Thời điểm khởi tạo tài liệu người dùng lần đầu. |
| `updatedAt` | `Timestamp` | Bắt buộc | Thời điểm cập nhật hồ sơ gần nhất. |

### 2.2 Thực thể `WALLET` — Đường dẫn: `users/{uid}/wallets/{walletId}`

| Tên trường | Kiểu dữ liệu | Khóa / Ràng buộc | Mô tả & Quy tắc nghiệp vụ (`BR` / `EC`) |
| :--- | :--- | :--- | :--- |
| `walletId` | `string` | **PK** (Document ID) | Mã định danh duy nhất của ví. |
| `uid` | `string` | **FK** (theo path `users/{uid}`) | Chủ sở hữu ví (`BR-004`). |
| `name` | `string` | Bắt buộc, `1..50` ký tự, Unique / `uid` | Tên ví; không được rỗng và không trùng trong toàn bộ ví của cùng `uid` (`BR-007`). |
| `type` | `string` | Bắt buộc, Enum | Loại ví: `'cash'` \| `'bank'` \| `'ewallet'` \| `'card'` (`FR-004`). |
| `icon` | `string` | Bắt buộc | Tên/mã biểu tượng hiển thị trên UI. |
| `initialBalance` | `int` | Bắt buộc, số nguyên | Số dư khởi tạo ban đầu theo đơn vị tiền tệ (`FR-004`, `BR-001`). |
| `balance` | `int` | Bắt buộc, số nguyên | Số dư hiện tại; chỉ thay đổi đồng bộ qua `WriteBatch` + `FieldValue.increment` (`BR-006`, `BR-009`). |
| `isArchived` | `boolean` | Bắt buộc, mặc định `false` | `true` khi ví đã lưu trữ: ẩn khỏi form tạo mới nhưng giữ lại ở lịch sử cũ (`BR-002`, `EC-03`). |
| `createdAt` | `Timestamp` | Bắt buộc | Thời điểm tạo ví. |
| `updatedAt` | `Timestamp` | Bắt buộc | Thời điểm cập nhật gần nhất. |

### 2.3 Thực thể `CATEGORY` — Đường dẫn: `users/{uid}/categories/{categoryId}`

| Tên trường | Kiểu dữ liệu | Khóa / Ràng buộc | Mô tả & Quy tắc nghiệp vụ (`BR` / `EC`) |
| :--- | :--- | :--- | :--- |
| `categoryId` | `string` | **PK** (Document ID) | Mã định danh duy nhất của danh mục. |
| `uid` | `string` | **FK** (theo path `users/{uid}`) | Chủ sở hữu danh mục (`BR-004`). |
| `name` | `string` | Bắt buộc, `1..50` ký tự, Unique / (`uid`, `type`) | Tên danh mục; không trùng trong cùng loại `expense`/`income` của một `uid` (`BR-007`). |
| `type` | `string` | Bắt buộc, Enum | Phân loại danh mục: `'expense'` (chi) \| `'income'` (thu) (`FR-004`). |
| `icon` | `string` | Bắt buộc | Tên/mã biểu tượng danh mục. |
| `isArchived` | `boolean` | Bắt buộc, mặc định `false` | `true` khi danh mục đã lưu trữ để bảo toàn lịch sử giao dịch cũ (`BR-002`, `EC-03`). |
| `createdAt` | `Timestamp` | Bắt buộc | Thời điểm tạo danh mục. |
| `updatedAt` | `Timestamp` | Bắt buộc | Thời điểm cập nhật gần nhất. |

### 2.4 Thực thể `TRANSACTION` — Đường dẫn: `users/{uid}/transactions/{txId}`

| Tên trường | Kiểu dữ liệu | Khóa / Ràng buộc | Mô tả & Quy tắc nghiệp vụ (`BR` / `EC`) |
| :--- | :--- | :--- | :--- |
| `txId` | `string` | **PK** (Document ID) | Sinh trước trên client để đảm bảo tính lũy đẳng khi bấm Lưu nhiều lần / offline (`EC-01`, `BR-006`). |
| `uid` | `string` | **FK** (theo path `users/{uid}`) | Chủ sở hữu giao dịch (`BR-004`). |
| `walletId` | `string` | **FK** → `WALLET.walletId`, Bắt buộc | Ví phát sinh giao dịch; phải là ví `isArchived == false` khi tạo mới (`BR-002`). |
| `categoryId` | `string` | **FK** → `CATEGORY.categoryId`, Bắt buộc | Danh mục giao dịch; phải cùng loại với `type` và `isArchived == false` khi tạo mới (`BR-002`). |
| `type` | `string` | Bắt buộc, Enum | `'expense'` \| `'income'` (`FR-002`). |
| `amount` | `int` | Bắt buộc, `> 0` | Số tiền giao dịch dương theo đơn vị nguyên (`BR-001`). |
| `occurredAt` | `Timestamp` | Bắt buộc | Ngày giờ thực tế phát sinh giao dịch (`FR-002`). |
| `monthKey` | `string` | Bắt buộc, định dạng `yyyy_mm` | Sinh từ `occurredAt` theo múi giờ local của thiết bị để truy vấn & tính ngân sách (`BR-010`, `EC-05`). |
| `note` | `string` | Tùy chọn, `≤ 200` ký tự | Ghi chú mô tả giao dịch; được escape chuẩn RFC 4180 khi xuất CSV (`FR-002`, `BR-008`, `EC-04`). |
| `isDeleted` | `boolean` | Mặc định `false` | Cờ xóa mềm trong `WriteBatch` (nếu áp dụng thay cho xóa cứng) (`FR-003`). |
| `createdAt` | `Timestamp` | Bắt buộc | Thời điểm tạo bản ghi. |
| `updatedAt` | `Timestamp` | Bắt buộc | Thời điểm chỉnh sửa gần nhất. |

### 2.5 Thực thể `BUDGET` — Đường dẫn: `users/{uid}/budgets/{monthKey}`

| Tên trường | Kiểu dữ liệu | Khóa / Ràng buộc | Mô tả & Quy tắc nghiệp vụ (`BR` / `EC`) |
| :--- | :--- | :--- | :--- |
| `monthKey` | `string` | **PK** (Document ID, `yyyy_mm`) | Khóa kỳ ngân sách theo tháng, ví dụ `'2026_12'` (`FR-005`). |
| `uid` | `string` | **FK** (theo path `users/{uid}`) | Chủ sở hữu ngân sách (`BR-004`). |
| `totalLimit` | `int` | Tùy chọn, `> 0` nếu nhập | Hạn mức tổng chi tiêu cả tháng; bắt buộc có ít nhất `totalLimit` hoặc `categoryLimits` (`FR-005`). |
| `categoryLimits` | `map<string, int>` | Tùy chọn, mỗi giá trị `> 0` | Ánh xạ `categoryId` (`CATEGORY` loại `'expense'`) → hạn mức chi tháng của danh mục đó (`FR-005`). |
| `updatedAt` | `Timestamp` | Bắt buộc | Thời điểm cập nhật cấu hình ngân sách gần nhất. |

---

## 3. Ma trận Quan hệ giữa các Thực thể

| Quan hệ | Thực thể nguồn | Thực thể đích | Bản số (Cardinality) | Liên kết khóa / Đường dẫn | Quy tắc toàn vẹn & Xử lý xóa |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `USER` | `WALLET` | `1 : N` (`1` — `0..*`) | Subcollection `users/{uid}/wallets` | Cô lập hoàn toàn theo `uid` qua Security Rules (`BR-004`). |
| **R2** | `USER` | `CATEGORY` | `1 : N` (`1` — `0..*`) | Subcollection `users/{uid}/categories` | Cô lập hoàn toàn theo `uid` qua Security Rules (`BR-004`). |
| **R3** | `USER` | `TRANSACTION` | `1 : N` (`1` — `0..*`) | Subcollection `users/{uid}/transactions` | Truy vấn phân trang theo `monthKey` / `occurredAt` (`NFR-005`). |
| **R4** | `USER` | `BUDGET` | `1 : N` (`1` — `0..*`) | Subcollection `users/{uid}/budgets` | Document ID định danh duy nhất theo tháng `yyyy_mm`. |
| **R5** | `WALLET` | `TRANSACTION` | `1 : N` (`1` — `0..*`) | `TRANSACTION.walletId` → `WALLET.walletId` | Nếu ví đã có giao dịch, chỉ được `isArchived = true`, cấm xóa cứng (`BR-002`, `EC-03`). Mọi ghi/sửa/xóa giao dịch phải cập nhật `WALLET.balance` trong cùng `WriteBatch` (`BR-006`, `BR-009`). |
| **R6** | `CATEGORY` | `TRANSACTION` | `1 : N` (`1` — `0..*`) | `TRANSACTION.categoryId` → `CATEGORY.categoryId` | Nếu danh mục đã có giao dịch, chỉ được `isArchived = true`, cấm xóa cứng (`BR-002`, `EC-03`). |
| **R7** | `CATEGORY` | `BUDGET` | `1 : N` (tham chiếu logic) | Key trong `BUDGET.categoryLimits` → `CATEGORY.categoryId` | Chỉ áp dụng cho danh mục loại `'expense'`; tỷ lệ cảnh báo 80% / 100%+ tính động từ tập `TRANSACTION` hợp lệ cùng `monthKey` (`BR-003`). |

---

## 4. Chỉ mục Truy vấn (Firestore Indexes) & Toàn vẹn Dữ liệu

### 4.1 Chỉ mục đề xuất (Tối ưu `NFR-005` Spark Plan)
1. **Lịch sử giao dịch theo tháng (Home & Stats):**
   - Collection: `users/{uid}/transactions`
   - Fields: `isDeleted (ASC)`, `monthKey (ASC)`, `occurredAt (DESC)`
2. **Lọc giao dịch theo ví trong kỳ:**
   - Collection: `users/{uid}/transactions`
   - Fields: `isDeleted (ASC)`, `walletId (ASC)`, `occurredAt (DESC)`
3. **Lọc giao dịch theo danh mục trong kỳ:**
   - Collection: `users/{uid}/transactions`
   - Fields: `isDeleted (ASC)`, `categoryId (ASC)`, `occurredAt (DESC)`

### 4.2 Nguyên tắc Toàn vẹn Giao dịch (`WriteBatch` & Offline)
- **Tạo mới (`FR-002`, `EC-01`):** Ghi `transactions/{txId}` + `wallets/{walletId}.balance += (+/- amount)` trong 1 `WriteBatch` với `txId` sinh sẵn trước khi gọi commit.
- **Chỉnh sửa (`FR-003`, `EC-02`):** Nếu đổi ví (`walletId` cũ ≠ mới), hoàn tác số dư ví cũ và cộng/trừ ví mới trong cùng 1 `WriteBatch`; nếu đổi `occurredAt` sang tháng khác, cập nhật lại `monthKey` và tính lại tiến độ ngân sách của cả 2 tháng.
- **Xóa (`FR-003`):** Hoàn tác số dư ví và xóa (hoặc đặt `isDeleted = true`) trong cùng 1 `WriteBatch`.
