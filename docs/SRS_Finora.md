# TÀI LIỆU SRS

*Software Requirements Specification*

| Trường | Nội dung |
| :--- | :--- |
| **Tên dự án** | Fiona |
| **Mã tài liệu** | SRS-001 |
| **Phiên bản** | v1.1 |
| **Người soạn** | Trần Gia Huy |

---

## 1. Kiểm soát tài liệu

| Version | Ngày | Người sửa | Nội dung sửa đổi | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| 1.0 | 23/12/2026 | Trần Gia Huy | Phê duyệt | Approved |
| 1.1 | 26/12/2026 | Trần Gia Huy | Đồng bộ schema, BR/NFR và đặc tả với UCS-001 | Approved |

---

## 2. Giới thiệu và phạm vi

### 2.1 Mục tiêu

**Vấn đề cần giải quyết:**
Nhiều người gặp khó khăn trong việc ghi chép chi tiêu hằng ngày một cách đều đặn, thiếu cái nhìn tổng quan về tỷ lệ chi tiêu theo danh mục và dễ vượt hạn mức ngân sách tháng.

**Kết quả mong đợi:**
- Người dùng ghi nhận thu/chi nhanh chóng (trong vài thao tác) và phân loại theo danh mục rõ ràng.
- Cung cấp dashboard trực quan (biểu đồ theo tháng/danh mục, số dư còn lại, cảnh báo khi chạm ngưỡng ngân sách).

### 2.2 Phạm vi dự án

#### 1/ In Scope
- Thiết lập ngân sách tháng (tổng tháng và/hoặc theo danh mục) + cảnh báo khi đạt 80%/100%.
- Xuất dữ liệu CSV cơ bản.
- Thống kê biểu đồ cơ bản (theo ngày/tháng/danh mục), tìm kiếm & lọc giao dịch.
- Đăng ký/đăng nhập, quản lý hồ sơ và đơn vị tiền tệ mặc định (VND).

#### 2/ Out of Scope
- Tư vấn tài chính tự động bằng AI có tính pháp lý.
- Chia hóa đơn nhóm nâng cao / sổ quỹ gia đình phân quyền phức tạp (để ở Phase 2+).
- Kế toán doanh nghiệp, thuế, hóa đơn VAT, đa chi nhánh.
- Quản lý đầu tư nâng cao (chứng khoán, crypto, tính ROI/P&L chuyên sâu).
- Kết nối Open Banking / tự động đọc SMS/biến động số dư ngân hàng.
- Quản lý khoản chi định kỳ và theo dõi nợ vay cá nhân (để ở Phase 2+).

---

## 3. Bối cảnh hệ thống và giả định

**1/ Tác nhân / vai trò và mục tiêu của từng vai trò:**
- **Người dùng cá nhân (Firebase Auth User):** Đăng nhập, ghi thu/chi, tạo ví/danh mục, đặt ngân sách tháng, xem biểu đồ, xuất CSV.
- **Khách (chưa đăng nhập):** Màn hình Auth (đăng ký/đăng nhập/quên mật khẩu).

**Giả định và ràng buộc phụ thuộc:**
- Dữ liệu cô lập theo `uid` của từng người dùng qua Firestore Security Rules.
- Tận dụng cache offline của Firestore SDK để vẫn xem/nhập tạm khi mất mạng rồi tự đồng bộ.
- Phụ thuộc gói miễn phí (Spark Plan) của Firebase: giới hạn đọc/ghi/lưu trữ theo ngày.

---

## 4. Danh mục yêu cầu (Requirement Catalog)

| ID | Nhóm / tên yêu cầu | Ưu tiên | Nguồn | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| FR-001 | Đăng ký / Đăng nhập / Đăng xuất (Firebase Auth) | Must | Cá nhân | Approved |
| FR-002 | Ghi nhận giao dịch thu / chi (Firestore) | Must | Cá nhân | Approved |
| FR-003 | Sửa / Xóa giao dịch | Must | Cá nhân | Approved |
| FR-004 | Quản lý ví & danh mục | Must | Cá nhân | Approved |
| FR-005 | Ngân sách tháng & cảnh báo 80%/100% | Should | Cá nhân | Approved |
| FR-006 | Biểu đồ thống kê & xuất CSV | Could | Cá nhân | Approved |
| NFR-001 | Security (Phân quyền dữ liệu theo `uid`) | Must | Security Rules | Approved |
| NFR-002 | Security (Bảo vệ phiên & thiết bị) | Must | Firebase Auth | Approved |
| NFR-003 | Offline & Sync (Độ tin cậy) | Should | Firestore SDK | Approved |
| NFR-004 | Performance (Tốc độ phản hồi) | Should | Cá nhân | Approved |
| NFR-005 | Cost / Quota (Tối ưu Firebase) | Must | Spark Plan | Approved |
| NFR-006 | Usability (Dễ dùng) | Should | Cá nhân | Approved |
| NFR-007 | Compatibility (Tương thích) | Should | Cá nhân | Approved |
| NFR-008 | Data Integrity (Toàn vẹn dữ liệu) | Must | Firestore SDK | Approved |

---

## 5. Đặc tả yêu cầu chức năng

### 5.1 [FR-001] — Đăng ký / Đăng nhập / Đăng xuất (Firebase Auth)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Xác thực người dùng cá nhân và bảo vệ phiên làm việc trên thiết bị. |
| **Tác nhân / quyền** | Khách (chưa đăng nhập) cho đăng ký/đăng nhập; User đã đăng nhập cho đăng xuất. |
| **Trigger / tiền điều kiện** | Mở app khi chưa có session hợp lệ (đăng ký/đăng nhập/quên mật khẩu); bấm Đăng xuất trong Cài đặt. |
| **Dữ liệu đầu vào** | Email, mật khẩu (hoặc token Google Sign-In nếu bật); email khôi phục (khi quên mật khẩu). |
| **Luồng chính** | 1. Nhập thông tin hoặc chọn Google. 2. Gọi Firebase Auth. 3. Tạo document khởi tạo `users/{uid}` (nếu đăng ký lần đầu) và vào màn Home. 4. Quên mật khẩu: nhập email → gọi `sendPasswordResetEmail` → nhận email đặt lại mật khẩu. |
| **Luồng thay thế / lỗi** | E1: Sai email/mật khẩu hoặc email trùng → báo lỗi rõ ràng. E2: Đăng xuất → xóa cache phiên local, quay về màn Login, dừng listener Firestore. |
| **Business Rules** | BR-004, BR-005 |
| **Kết quả / hậu điều kiện** | Có `uid` hợp lệ hoặc phiên đã đóng sạch sẽ. |
| **Acceptance Criteria** | AC-001: Đăng nhập thành công rồi kill app mở lại vẫn giữ phiên; đăng xuất xong bấm Back không vào lại Home. |
| **Tham chiếu UI / API** | `LoginScreen`, `RegisterScreen`, `ForgotPasswordScreen`, `SettingsScreen`; Firebase Authentication. |

### 5.2 [FR-002] — Ghi nhận giao dịch thu / chi

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Lưu nhanh khoản thu/chi và cập nhật số dư ví ngay trên app. |
| **Tác nhân / quyền** | User đã đăng nhập (`request.auth.uid == uid`). |
| **Trigger / tiền điều kiện** | Bấm `+` trên màn Home; có ít nhất 1 ví hoạt động. |
| **Dữ liệu đầu vào** | `walletId`, `categoryId`, `type` (`expense`/`income`), `amount` (`> 0`), `occurredAt` (`Timestamp`), `monthKey` (`yyyy_mm`, tự sinh từ `occurredAt`), `note` (tối đa 200 ký tự). |
| **Luồng chính** | 1. Nhập số tiền, chọn ví/danh mục, ngày giờ. 2. Bấm Lưu. 3. Ghi `users/{uid}/transactions/{txId}` và cập nhật `balance` ví bằng Firestore `WriteBatch` (kèm increment số dư). |
| **Luồng thay thế / lỗi** | E1: `amount <= 0` → chặn lưu & báo lỗi. E2: Mất mạng → SDK lưu pending, báo đang chờ đồng bộ. |
| **Business Rules** | BR-001, BR-002, BR-003, BR-004 |
| **Kết quả / hậu điều kiện** | Có giao dịch mới, số dư ví cập nhật, kiểm tra lại ngưỡng ngân sách tháng. |
| **Acceptance Criteria** | AC-001: Tạo chi 50.000 ở ví 200.000 → ví còn 150.000 và giữ nguyên sau khi mở lại app. |
| **Tham chiếu UI / API** | `AddTransactionScreen`; Firestore `users/{uid}/transactions`, `users/{uid}/wallets/{walletId}`, `users/{uid}/budgets/{yyyy_mm}`. |

### 5.3 [FR-003] — Sửa / xóa giao dịch

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Chỉnh sửa nhầm lẫn hoặc xóa giao dịch mà không làm lệch số dư ví. |
| **Tác nhân / quyền** | User đã đăng nhập (chủ sở hữu bản ghi). |
| **Trigger / tiền điều kiện** | Chọn 1 giao dịch trong lịch sử → bấm Sửa hoặc Xóa. |
| **Dữ liệu đầu vào** | `txId`, các trường chỉnh sửa (`amount`, `type`, `walletId`, `categoryId`, `occurredAt`, `monthKey` tự cập nhật theo `occurredAt`, `note`). |
| **Luồng chính** | 1. Sửa: hoàn tác chênh lệch số dư cũ, áp dụng số dư mới và cập nhật document bằng Firestore `WriteBatch` (increment). 2. Xóa: xác nhận, hoàn tác số dư ví và xóa/đánh dấu `isDeleted = true` trong `WriteBatch`. 3. Tính lại ngưỡng ngân sách tháng nếu thay đổi khoản chi. |
| **Luồng thay thế / lỗi** | E1: Hủy xác nhận xóa → giữ nguyên dữ liệu. E2: Mất mạng → SDK lưu pending, tự đồng bộ khi có mạng lại; xung đột đồng bộ → báo lỗi rõ ràng và cho phép thử lại. |
| **Business Rules** | BR-001, BR-003, BR-004, BR-006 |
| **Kết quả / hậu điều kiện** | Lịch sử, số dư ví và trạng thái ngân sách tháng khớp nhau. |
| **Acceptance Criteria** | AC-001: Sửa giao dịch chi 50.000 thành 80.000 → số dư ví giảm thêm 30.000. |
| **Tham chiếu UI / API** | `TransactionDetailScreen`; Firestore `users/{uid}/transactions/{txId}`, `users/{uid}/wallets/{walletId}`. |

### 5.4 [FR-004] — Quản lý ví & danh mục

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Tạo/đổi tên/ẩn ví và danh mục thu chi phù hợp thói quen cá nhân. |
| **Tác nhân / quyền** | User đã đăng nhập. |
| **Trigger / tiền điều kiện** | Vào mục Ví / Danh mục từ menu hoặc Cài đặt. |
| **Dữ liệu đầu vào** | Tên ví/danh mục, loại (`expense`/`income` đối với danh mục; `cash`/`bank`/`ewallet`/`card` đối với ví), biểu tượng, số dư ban đầu (với ví). |
| **Luồng chính** | 1. Thêm/sửa/archive ví hoặc danh mục. 2. Lưu vào `users/{uid}/wallets` hoặc `users/{uid}/categories`. |
| **Luồng thay thế / lỗi** | E1: Trùng tên (trong toàn bộ ví hoặc trong cùng loại danh mục) hoặc bỏ trống → báo lỗi. E2: Ví/danh mục đang có giao dịch → cho archive (`isArchived = true`) thay vì xóa mất lịch sử. |
| **Business Rules** | BR-002, BR-004, BR-007 |
| **Kết quả / hậu điều kiện** | Danh sách chọn ví/danh mục cập nhật trên toàn app. |
| **Acceptance Criteria** | AC-001: Ví đã archive không hiện ở danh sách tạo giao dịch mới nhưng vẫn giữ ở lịch sử cũ. |
| **Tham chiếu UI / API** | `WalletsScreen`, `CategoriesScreen`; Firestore subcollections. |

### 5.5 [FR-005] — Ngân sách tháng & cảnh báo 80%/100%

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Đặt hạn mức chi tiêu theo tháng/danh mục và nhận cảnh báo sớm khi sắp vượt. |
| **Tác nhân / quyền** | User đã đăng nhập. |
| **Trigger / tiền điều kiện** | Vào màn Ngân sách hoặc sau khi lưu/sửa/xóa giao dịch chi. |
| **Dữ liệu đầu vào** | Tháng (`yyyy_mm`), `totalLimit` (tùy chọn nếu có `categoryLimits`; `> 0` khi nhập), danh sách hạn mức theo `categoryId` (`categoryLimits`; `> 0` khi nhập). |
| **Luồng chính** | 1. Nhập hạn mức & lưu vào `users/{uid}/budgets/{yyyy_mm}`. 2. Tính tỷ lệ chi / hạn mức. 3. Hiển thị thanh tiến độ và cảnh báo 80%/100%. |
| **Luồng thay thế / lỗi** | E1: Không nhập hạn mức nào hoặc có hạn mức `<= 0` → báo lỗi. E2: Chưa đặt ngân sách → hiển thị trạng thái trống + nút tạo nhanh. |
| **Business Rules** | BR-003, BR-004 |
| **Kết quả / hậu điều kiện** | Trạng thái ngân sách cập nhật theo thời gian thực. |
| **Acceptance Criteria** | AC-001: Chi đạt 80% hạn mức → hiện cảnh báo Warning; đạt 100%+ → hiện cảnh báo Exceeded. |
| **Tham chiếu UI / API** | `BudgetsScreen`; Firestore `users/{uid}/budgets/{yyyy_mm}`, `users/{uid}/transactions`. |

### 5.6 [FR-006] — Biểu đồ và thống kê xuất CSV

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Mục tiêu** | Nhìn nhanh tổng thu/chi, cơ cấu danh mục và xuất file để lưu trữ/phân tích ngoài. |
| **Tác nhân / quyền** | User đã đăng nhập. |
| **Trigger / tiền điều kiện** | Mở tab Thống kê hoặc bấm Xuất CSV theo khoảng ngày. |
| **Dữ liệu đầu vào** | Bộ lọc `fromDate`, `toDate`, tùy chọn ví/danh mục. |
| **Luồng chính** | 1. Truy vấn giao dịch theo kỳ (`monthKey` / `occurredAt`). 2. Vẽ biểu đồ cột/tròn. 3. Xuất file `.csv` (UTF-8 BOM để mở tiếng Việt trên Excel/Sheets) và mở share sheet. |
| **Luồng thay thế / lỗi** | E1: Không có giao dịch trong kỳ → báo trống, không xuất file rỗng. E2: Lỗi quyền lưu file → báo lỗi. |
| **Business Rules** | BR-001, BR-004, BR-008 |
| **Kết quả / hậu điều kiện** | Biểu đồ hiển thị đúng; file CSV tải/chia sẻ được. |
| **Acceptance Criteria** | AC-001: Mở file CSV xuất ra bằng Excel/Sheets không bị lỗi font tiếng Việt. |
| **Tham chiếu UI / API** | `StatsScreen`; local export + Android/iOS Share Sheet. |

---

## 6. Business Rules

| Rule ID | Quy tắc | Nguồn / người xác nhận | Yêu cầu liên quan |
| :--- | :--- | :--- | :--- |
| BR-001 | Số tiền giao dịch (`amount`) phải lớn hơn 0; lưu dạng số nguyên theo đơn vị tiền tệ (ví dụ VND) hoặc làm tròn đồng nhất theo cấu hình ví. | Cá nhân (Dev/PO) | FR-002, FR-003, FR-006 |
| BR-002 | Không cho phép chọn ví/danh mục có trạng thái `archived` khi tạo giao dịch mới; ví hoặc danh mục đã có giao dịch chỉ được chuyển sang `archived` (`isArchived = true`) thay vì xóa cứng làm mất lịch sử. | Cá nhân (Dev/PO) | FR-002, FR-004 |
| BR-003 | Cảnh báo ngân sách tháng kích hoạt khi `chi_tieu_thang / han_muc` đạt 80% (Warning) và 100% trở lên (Exceeded); tính dựa trên các giao dịch `expense` hợp lệ trong kỳ `yyyy_mm`. | Cá nhân (Dev/PO) | FR-002, FR-003, FR-005 |
| BR-004 | Mọi thao tác đọc/ghi trên Firestore chỉ được phép khi `request.auth != null` và `request.auth.uid == uid` (cô lập hoàn toàn dữ liệu theo từng tài khoản). | Firebase Security Rules | FR-001, FR-002, FR-003, FR-004, FR-005, FR-006 |
| BR-005 | Mật khẩu đăng ký tối thiểu 6 ký tự (hoặc cao hơn theo cấu hình Auth); khi đăng xuất phải hủy listener Firestore và xóa phiên local để tránh rò rỉ dữ liệu trên máy dùng chung. | Firebase Auth / Cá nhân | FR-001 |
| BR-006 | Khi sửa hoặc xóa giao dịch (FR-003), hệ thống phải hoàn tác số dư cũ trước khi áp dụng số dư mới bằng Firestore `WriteBatch` (kèm increment) để tránh lệch số dư ví và hỗ trợ đồng bộ offline. | Cá nhân (Dev/PO) | FR-003 |
| BR-007 | Tên ví và tên danh mục không được rỗng, tối đa 50 ký tự; trong cùng một `uid`, tên ví không được trùng nhau và tên danh mục không được trùng trong cùng một loại (`expense`/`income`). | Cá nhân (Dev/PO) | FR-004 |
| BR-008 | File CSV xuất ra phải mã hóa UTF-8 (có BOM nếu mở trên Excel) và giữ nguyên dấu phẩy/dấu nháy kép theo chuẩn escape để không vỡ cột khi mở lại. | Cá nhân (Dev/PO) | FR-006 |

---

## 7. Yêu cầu phi chức năng (NFR)

| ID | Thuộc tính | Điều kiện / chỉ số đo | Phương pháp kiểm tra |
| :--- | :--- | :--- | :--- |
| NFR-001 | Security (Phân quyền dữ liệu) | User A không đọc, sửa hoặc xóa được dữ liệu dưới `users/{uidB}/...`; mọi thao tác yêu cầu `request.auth != null` và `request.auth.uid == uid`. | Test trên Firebase Security Rules Playground hoặc Firebase Emulator. |
| NFR-002 | Security (Bảo vệ phiên & thiết bị) | Không lưu mật khẩu dạng plain text; token phiên do Firebase Auth SDK quản lý; khi đăng xuất phải xóa sạch listener Firestore và cache phiên local. | Kiểm tra log/storage local sau khi đăng xuất và thử bấm Back. |
| NFR-003 | Offline & Sync (Độ tin cậy) | Xem được lịch sử giao dịch gần nhất và tạo mới/sửa tạm khi mất mạng; khi có mạng trở lại tự động đồng bộ lên Firestore mà không mất bản ghi. | Bật Airplane Mode trên máy thật, tạo giao dịch rồi bật mạng lại kiểm tra. |
| NFR-004 | Performance (Tốc độ phản hồi) | Thời gian mở màn Home và hiển thị danh sách giao dịch tháng hiện tại (20–30 dòng đầu) thường dưới ~1–2 giây trên mạng 4G/Wi‑Fi ổn định; cuộn danh sách mượt, không giật khung hình rõ rệt. | Đo thủ công bằng đồng hồ bấm giờ / Profiler trên máy thật với dataset ~500 giao dịch. |
| NFR-005 | Cost / Quota (Tối ưu Firebase) | Hạn chế dùng real-time listener cho toàn bộ lịch sử; truy vấn theo kỳ tháng (`yyyy_mm`) và có phân trang để giữ lượt đọc/ghi trong giới hạn gói miễn phí Spark Plan. | Theo dõi tab Usage trên Firebase Console trong 1 tuần test thực tế. |
| NFR-006 | Usability (Dễ dùng) | Thao tác thêm 1 giao dịch thu/chi cơ bản (số tiền, danh mục, ví) hoàn thành trong tối đa ~4–5 chạm; hỗ trợ hiển thị số tiền có dấu phân cách hàng nghìn rõ ràng (ví dụ: 50.000 đ). | Test trải nghiệm thực tế trên điện thoại (dùng một tay). |
| NFR-007 | Compatibility (Tương thích) | Hoạt động ổn định trên các phiên bản hệ điều hành mục tiêu (ví dụ Android 10+ hoặc iOS 15+) và không vỡ layout trên màn hình nhỏ (~5.5") lẫn lớn (~6.7"). | Chạy thử trên ít nhất 1 máy thật + 1 cấu hình màn hình khác. |
| NFR-008 | Data Integrity (Toàn vẹn dữ liệu) | Cập nhật giao dịch và số dư ví thực hiện bằng Firestore `WriteBatch` (kèm increment) để hạn chế lệch số dư khi người dùng bấm lưu nhiều lần hoặc mất mạng giữa chừng. | Test kịch bản tạo/sửa/xóa liên tiếp và ngắt mạng đột ngột. |
