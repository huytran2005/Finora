# TÀI LIỆU ĐẶC TẢ USE CASE (`UCS-001 v1.2`)

**Dự án:** Fiona • **Tác giả:** Trần Gia Huy • **Tham chiếu:** `SRS-001 v1.2`

---

## 1. Danh sách Tác nhân (Actors)

| Mã Actor | Actor | Phân loại | Mô tả vai trò & Mục tiêu |
| :--- | :--- | :--- | :--- |
| **ACT-00** | **Khách (Guest)** | Chính (Primary) | Người dùng chưa đăng nhập. Truy cập màn hình Auth để đăng ký tài khoản mới, đăng nhập (Email/Password hoặc Google) và khôi phục mật khẩu. |
| **ACT-01** | **Người dùng (Firebase Auth User)** | Chính (Primary) | Người dùng đã xác thực qua Firebase Auth (`request.auth.uid == uid`). Thực hiện toàn bộ thao tác ghi nhận thu/chi, sửa/xóa giao dịch, quản lý ví/danh mục, đặt ngân sách tháng, xem thống kê, xuất CSV và đăng xuất. |
| **ACT-02** | **Dịch vụ Firebase (Auth & Firestore)** | Hỗ trợ (Secondary) | Dịch vụ backend-as-a-service cung cấp xác thực người dùng, lưu trữ dữ liệu cô lập theo `uid` qua Security Rules, xử lý `WriteBatch` và hỗ trợ cache/đồng bộ offline. |
| **ACT-03** | **Hệ điều hành thiết bị (OS Local Storage & Share Sheet)** | Hỗ trợ (Secondary) | Quản lý cache phiên cục bộ theo SDK và cung cấp Share Sheet hệ thống để lưu/chia sẻ tệp `.csv`. |

---

## 2. Sơ đồ Use Case (Use Case Diagrams)

```mermaid
flowchart LR
    Guest(["Khách (Guest)"])
    User(["Người dùng (Firebase User)"])

    subgraph App["Ứng dụng Fiona (Mobile + Firebase)"]
        UC01["UC-01: Đăng ký / Đăng nhập / Đăng xuất"]
        UC02["UC-02: Ghi nhận giao dịch thu / chi"]
        UC03["UC-03: Sửa / Xóa giao dịch"]
        UC04["UC-04: Quản lý ví & danh mục"]
        UC05["UC-05: Quản lý ngân sách tháng & cảnh báo 80%/100%"]
        UC06["UC-06: Xem biểu đồ thống kê & xuất CSV"]
    end

    Guest --> UC01
    User --> UC01
    User --> UC02
    User --> UC03
    User --> UC04
    User --> UC05
    User --> UC06

    UC02 -. "<<include>> (Kiểm tra ngưỡng)" .-> UC05
    UC03 -. "<<include>> (Tính lại ngưỡng)" .-> UC05
```

*Hình 2.1: Sơ đồ Use Case tổng quan ứng dụng quản lý chi tiêu cá nhân Fiona*

---

## 3. Bảng tổng hợp Use Case (Use Case Catalog)

| UC ID | Tên Use Case | Tác nhân (Actor ID) | FR liên quan | BR liên quan | Edge Cases | Ưu tiên |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| UC-01 | Đăng ký / Đăng nhập / Đăng xuất | ACT-00, ACT-01, ACT-02 | FR-001 | BR-004, BR-005 | EC-06 | Must |
| UC-02 | Ghi nhận giao dịch thu / chi | ACT-01, ACT-02 | FR-002 | BR-001, BR-002, BR-003, BR-004, BR-006, BR-010 | EC-01, EC-05 | Must |
| UC-03 | Sửa / Xóa giao dịch | ACT-01, ACT-02 | FR-003 | BR-001, BR-003, BR-004, BR-006, BR-009, BR-010 | EC-01, EC-02, EC-05 | Must |
| UC-04 | Quản lý ví & danh mục | ACT-01, ACT-02 | FR-004 | BR-002, BR-004, BR-007 | EC-03 | Must |
| UC-05 | Quản lý ngân sách tháng & cảnh báo | ACT-01, ACT-02 | FR-005 | BR-003, BR-004, BR-010 | EC-02, EC-05 | Should |
| UC-06 | Xem biểu đồ thống kê & xuất CSV | ACT-01, ACT-02, ACT-03 | FR-006 | BR-001, BR-004, BR-008 | EC-04 | Could |

---

## 4. Đặc tả chi tiết từng Use Case

### UC-01: Đăng ký / Đăng nhập / Đăng xuất (Firebase Auth)

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-00` (Khách: đăng ký / đăng nhập / quên mật khẩu); `ACT-01` (Người dùng đã đăng nhập: đăng xuất); `ACT-02` (Firebase Auth). |
| **Mô tả** | Xác thực tài khoản cá nhân qua Firebase Authentication và quản lý phiên làm việc an toàn trên thiết bị di động. |
| **Tiền điều kiện** | Thiết bị có kết nối mạng khi đăng ký hoặc đăng nhập lần đầu. |
| **Kích hoạt (Trigger)** | Mở ứng dụng khi chưa có phiên hợp lệ, nhấn Quên mật khẩu trên màn Đăng nhập, hoặc nhấn Đăng xuất trong màn hình Cài đặt. |
| **Dữ liệu đầu vào** | Email, mật khẩu (tối thiểu 6 ký tự) hoặc token Google Sign-In (nếu kích hoạt); email khôi phục (nếu quên mật khẩu). |
| **Luồng chính (Main Flow)** | 1. Khách mở ứng dụng và chọn Đăng ký hoặc Đăng nhập.<br>2. Nhập Email/Mật khẩu (hoặc chọn Google Sign-In) và nhấn xác nhận.<br>3. Ứng dụng gửi yêu cầu xác thực tới Firebase Authentication.<br>4. Nếu đăng ký lần đầu, ứng dụng khởi tạo document `users/{uid}` với đơn vị tiền tệ mặc định là VND.<br>5. Chuyển hướng người dùng vào màn hình Home. |
| **Luồng thay thế & Ngoại lệ** | **E1 (Sai thông tin / Email trùng):** Hiển thị thông báo lỗi inline tương ứng mã lỗi từ Firebase Auth.<br>**E2 (Mật khẩu < 6 ký tự):** Chặn gửi yêu cầu và báo lỗi tại trường nhập theo BR-005.<br>**A1 (Đăng xuất — EC-06):** Người dùng vào Cài đặt → nhấn Đăng xuất → xác nhận → ứng dụng hủy toàn bộ Firestore listener, xóa cache phiên local và quay về màn Login (bấm Back không vào lại Home).<br>**A2 (Quên mật khẩu):** Người dùng nhấn Quên mật khẩu → nhập email đã đăng ký → ứng dụng gọi `sendPasswordResetEmail` tới Firebase Auth → hiển thị thông báo kiểm tra hộp thư để đặt lại mật khẩu. |
| **Hậu điều kiện** | Thành công: Có `uid` hợp lệ và phiên đăng nhập được duy trì. Đăng xuất: Phiên đóng sạch, không còn dữ liệu người dùng cũ trên bộ nhớ tạm. |
| **Business Rules** | BR-004, BR-005 (Edge Case: EC-06) |
| **Yêu cầu liên quan** | FR-001, NFR-001, NFR-002, NFR-009 |
| **Tham chiếu UI / Firebase** | `LoginScreen`, `RegisterScreen`, `ForgotPasswordScreen`, `SettingsScreen`; Firebase Authentication, `users/{uid}`. |

```mermaid
flowchart LR
    Guest(["Khách"])
    User(["Người dùng"])

    subgraph UC01["Fiona — Phân hệ Xác thực (UC-01)"]
        Reg["Đăng ký tài khoản"]
        Login["Đăng nhập (Email / Google)"]
        Forgot["Quên mật khẩu"]
        Logout["Đăng xuất"]
        Init["Khởi tạo hồ sơ users/{uid}"]
    end

    Guest --> Reg
    Guest --> Login
    Guest --> Forgot
    User --> Logout
    Reg -. "<<include>>" .-> Init
    Login -. "<<extend>> (lần đầu Google)" .-> Init
```

*Hình 4.1: Minh họa luồng / giao diện cho UC-01*

---

### UC-02: Ghi nhận giao dịch thu / chi

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-01` (Người dùng đã đăng nhập: `request.auth.uid == uid`), `ACT-02` (Firestore). |
| **Mô tả** | Thêm mới một khoản thu hoặc chi, đồng thời cập nhật số dư ví tức thì bằng Firestore `WriteBatch` (kèm increment). |
| **Tiền điều kiện** | Người dùng đã đăng nhập và có ít nhất 1 ví đang hoạt động (`isArchived = false`). |
| **Kích hoạt (Trigger)** | Người dùng nhấn nút `+` trên màn hình Home. |
| **Dữ liệu đầu vào** | `walletId` (string), `categoryId` (string), `type` (`expense`/`income`), `amount` (số nguyên `> 0`), `occurredAt` (`Timestamp`), `monthKey` (string `yyyy_mm`, tự sinh từ `occurredAt` theo múi giờ local — BR-010), `note` (tối đa 200 ký tự). |
| **Luồng chính (Main Flow)** | 1. Người dùng mở form thêm giao dịch từ nút `+`.<br>2. Chọn loại giao dịch (Thu hoặc Chi), nhập số tiền (`amount`).<br>3. Chọn ví (chưa archive), danh mục, ngày giờ và nhập ghi chú (tùy chọn).<br>4. Nhấn Lưu (khóa nút Lưu & tạo `txId` trước khi ghi để chống double-tap — EC-01).<br>5. Ứng dụng kiểm tra hợp lệ dữ liệu (`amount > 0`, ví/danh mục hoạt động) và sinh `monthKey` theo local timezone (EC-05).<br>6. Ghi bản ghi vào `users/{uid}/transactions/{txId}` và cập nhật `balance` ví trong cùng Firestore `WriteBatch` (kèm increment).<br>7. Kiểm tra lại ngưỡng ngân sách tháng (80% / 100%) nếu là khoản chi. |
| **Luồng thay thế & Ngoại lệ** | **E1 (`amount <= 0` hoặc thiếu trường bắt buộc):** Giữ nguyên form và báo lỗi trực tiếp tại trường.<br>**E2 (Mất kết nối mạng / bấm Lưu nhiều lần — EC-01):** Khóa nút Lưu chống ghi trùng; Firestore SDK lưu cache local ở trạng thái pending và hiển thị nhãn `'Đang chờ đồng bộ'` (tự sync khi có mạng lại). |
| **Hậu điều kiện** | Giao dịch mới xuất hiện ở đầu lịch sử; số dư ví thay đổi đúng dấu; trạng thái ngân sách tháng được cập nhật. |
| **Business Rules** | BR-001, BR-002, BR-003, BR-004, BR-006, BR-010 (Edge Cases: EC-01, EC-05) |
| **Yêu cầu liên quan** | FR-002, NFR-001, NFR-003, NFR-004, NFR-006, NFR-008, NFR-009 |
| **Tham chiếu UI / Firebase** | `AddTransactionScreen`; `users/{uid}/transactions/{txId}`, `users/{uid}/wallets/{walletId}`, `users/{uid}/budgets/{yyyy_mm}`. |

```mermaid
flowchart LR
    User(["Người dùng"])

    subgraph UC02["UC-02: Ghi nhận giao dịch thu / chi (Fiona)"]
        AddTx["Ghi nhận giao dịch thu / chi"]
        CheckBudget["Kiểm tra ngưỡng ngân sách 80% / 100%"]
        OfflineSync["Lưu tạm offline & đồng bộ sau"]
        UpdateWallet["Cập nhật số dư ví (WriteBatch + increment)"]
        PickWallet["Chọn ví & danh mục (chưa archive)"]
    end

    User --> AddTx
    AddTx -. "<<extend>> (giao dịch chi)" .-> CheckBudget
    AddTx -. "<<extend>> (mất mạng)" .-> OfflineSync
    AddTx -. "<<include>>" .-> UpdateWallet
    AddTx -. "<<include>>" .-> PickWallet
```

*Hình 4.2: Minh họa luồng / giao diện cho UC-02*

---

### UC-03: Sửa / Xóa giao dịch

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-01` (Người dùng đã đăng nhập — chủ sở hữu bản ghi), `ACT-02` (Firestore). |
| **Mô tả** | Chỉnh sửa thông tin hoặc xóa một giao dịch đã ghi mà vẫn đảm bảo số dư ví luôn chính xác. |
| **Tiền điều kiện** | Đã đăng nhập và có ít nhất 1 giao dịch trong danh sách lịch sử. |
| **Kích hoạt (Trigger)** | Chọn một giao dịch trong lịch sử → nhấn nút Sửa hoặc Xóa. |
| **Dữ liệu đầu vào** | `txId` cùng các trường chỉnh sửa (`amount`, `type`, `walletId`, `categoryId`, `occurredAt`, `note`). |
| **Luồng chính (Main Flow)** | 1. Người dùng mở màn hình chi tiết giao dịch.<br>2. **Trường hợp Sửa:** Cập nhật thông tin (tự cập nhật `monthKey` theo local timezone nếu đổi `occurredAt` — EC-05) → nhấn Lưu → ứng dụng chạy Firestore `WriteBatch` (kèm increment) để hoàn tác chênh lệch số dư ví cũ, áp dụng số dư mới (kể cả khi đổi `walletId` hoặc `type` — EC-02) và cập nhật document giao dịch.<br>3. **Trường hợp Xóa:** Nhấn Xóa → xác nhận trên hộp thoại → hoàn tác số dư ví và xóa (hoặc đánh dấu `isDeleted = true`) bản ghi giao dịch trong cùng Firestore `WriteBatch`.<br>4. Tính lại tỷ lệ ngân sách của cả `monthKey` cũ và `monthKey` mới (nếu thay đổi khoản chi hoặc đổi tháng). |
| **Luồng thay thế & Ngoại lệ** | **A1 (Hủy xác nhận xóa):** Đóng hộp thoại, giữ nguyên giao dịch và số dư ví.<br>**E1 (Mất kết nối mạng / bấm Lưu nhiều lần / xung đột — EC-01):** Khóa nút xác nhận chống ghi trùng; khi mất mạng, Firestore SDK lưu thay đổi pending và tự đồng bộ khi có mạng lại; nếu có xung đột khác, thông báo lỗi rõ ràng và cho phép thử lại. |
| **Hậu điều kiện** | Lịch sử giao dịch, số dư các ví liên quan và tiến độ ngân sách khớp hoàn toàn sau thao tác. |
| **Business Rules** | BR-001, BR-003, BR-004, BR-006, BR-009, BR-010 (Edge Cases: EC-01, EC-02, EC-05) |
| **Yêu cầu liên quan** | FR-003, NFR-001, NFR-003, NFR-008, NFR-009 |
| **Tham chiếu UI / Firebase** | `TransactionDetailScreen`; `users/{uid}/transactions/{txId}`, `users/{uid}/wallets/{walletId}`. |

```mermaid
flowchart LR
    User(["Người dùng"])

    subgraph UC03["UC-03: Sửa / Xóa giao dịch (Fiona)"]
        EditTx["Sửa giao dịch"]
        DelTx["Xóa giao dịch"]
        OfflineSync["Lưu tạm offline & đồng bộ sau"]
        RecalcBal["Hoàn tác số dư cũ & áp dụng số dư mới (WriteBatch + increment)"]
        RecalcBudget["Tính lại ngưỡng ngân sách tháng"]
        ConfirmDel["Xác nhận xóa"]
    end

    User --> EditTx
    User --> DelTx
    EditTx -. "<<extend>> (mất mạng)" .-> OfflineSync
    EditTx -. "<<include>>" .-> RecalcBal
    EditTx -. "<<extend>> (đổi khoản chi)" .-> RecalcBudget
    DelTx -. "<<extend>> (mất mạng)" .-> OfflineSync
    DelTx -. "<<include>>" .-> RecalcBal
    DelTx -. "<<extend>> (xóa khoản chi)" .-> RecalcBudget
    DelTx -. "<<include>>" .-> ConfirmDel
```

*Hình 4.3: Minh họa luồng / giao diện cho UC-03*

---

### UC-04: Quản lý ví & danh mục

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-01` (Người dùng đã đăng nhập), `ACT-02` (Firestore). |
| **Mô tả** | Tạo mới, chỉnh sửa tên/biểu tượng hoặc lưu trữ (archive) các ví tiền và danh mục thu/chi cá nhân. |
| **Tiền điều kiện** | Người dùng đã đăng nhập. |
| **Kích hoạt (Trigger)** | Vào mục Quản lý Ví hoặc Danh mục từ menu điều hướng / Cài đặt. |
| **Dữ liệu đầu vào** | Tên ví hoặc danh mục (`≤ 50` ký tự), loại (`expense`/`income` đối với danh mục; `cash`/`bank`/`ewallet`/`card` đối với ví), biểu tượng, số dư ban đầu (đối với ví). |
| **Luồng chính (Main Flow)** | 1. Người dùng mở màn hình Ví hoặc Danh mục.<br>2. Chọn Thêm mới, Chỉnh sửa hoặc Lưu trữ (Archive).<br>3. Nhập/điều chỉnh thông tin và nhấn Lưu.<br>4. Ứng dụng kiểm tra không rỗng, không vượt quá 50 ký tự; không trùng tên trong toàn bộ ví (với ví) hoặc trong cùng loại `expense`/`income` (với danh mục).<br>5. Ghi dữ liệu lên Firestore (`users/{uid}/wallets` hoặc `users/{uid}/categories`). |
| **Luồng thay thế & Ngoại lệ** | **E1 (Tên rỗng, > 50 ký tự hoặc trùng tên theo quy tắc ví/danh mục):** Chặn lưu và báo lỗi theo BR-007.<br>**A1 (Archive ví/danh mục đang có giao dịch — EC-03):** Chuyển `isArchived = true` thay vì xóa cứng; ví/danh mục ẩn khỏi dropdown tạo giao dịch mới nhưng vẫn giữ nguyên hiển thị ở lịch sử cũ (BR-002). |
| **Hậu điều kiện** | Danh sách ví và danh mục được cập nhật đồng bộ trên toàn ứng dụng. |
| **Business Rules** | BR-002, BR-004, BR-007 (Edge Case: EC-03) |
| **Yêu cầu liên quan** | FR-004, NFR-001, NFR-009 |
| **Tham chiếu UI / Firebase** | `WalletsScreen`, `CategoriesScreen`; `users/{uid}/wallets`, `users/{uid}/categories`. |

```mermaid
flowchart LR
    User(["Người dùng"])

    subgraph UC04["UC-04: Quản lý ví & danh mục (Fiona)"]
        CreateItem["Tạo ví / danh mục"]
        EditItem["Sửa ví / danh mục"]
        ArchiveItem["Lưu trữ (Archive) ví / danh mục"]
        ValidateName["Kiểm tra tên hợp lệ (<= 50 ký tự, không trùng)"]
        HideDropdown["Ẩn khỏi dropdown tạo giao dịch mới"]
    end

    User --> CreateItem
    User --> EditItem
    User --> ArchiveItem
    CreateItem -. "<<include>>" .-> ValidateName
    EditItem -. "<<include>>" .-> ValidateName
    ArchiveItem -. "<<include>>" .-> HideDropdown
```

*Hình 4.4: Minh họa luồng / giao diện cho UC-04*

---

### UC-05: Quản lý ngân sách tháng & cảnh báo 80%/100%

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-01` (Người dùng đã đăng nhập), `ACT-02` (Firestore). |
| **Mô tả** | Thiết lập hạn mức chi tiêu tổng tháng và/hoặc theo từng danh mục, đồng thời tự động hiển thị cảnh báo sớm khi sắp vượt hạn mức. |
| **Tiền điều kiện** | Người dùng đã đăng nhập. |
| **Kích hoạt (Trigger)** | Mở màn hình Ngân sách hoặc sau khi lưu/sửa/xóa giao dịch chi tiêu (include từ UC-02 / UC-03). |
| **Dữ liệu đầu vào** | Kỳ tháng (`yyyy_mm`), `totalLimit` (tùy chọn nếu có `categoryLimits`; `> 0` khi nhập), bản đồ hạn mức theo danh mục (`categoryLimits`; `> 0` khi nhập). |
| **Luồng chính (Main Flow)** | 1. Người dùng mở màn Ngân sách và chọn tháng (`yyyy_mm`).<br>2. Nhập hạn mức tổng và/hoặc hạn mức cho từng danh mục chi tiêu.<br>3. Nhấn Lưu để ghi vào `users/{uid}/budgets/{yyyy_mm}`.<br>4. Ứng dụng tổng hợp giao dịch `expense` hợp lệ trong kỳ (theo `monthKey` tính từ múi giờ local — EC-05) và tính tỷ lệ chi / hạn mức.<br>5. Hiển thị thanh tiến độ; kích hoạt cảnh báo Warning khi đạt 80% và Exceeded khi đạt 100%+. |
| **Luồng thay thế & Ngoại lệ** | **E1 (Không nhập hạn mức nào hoặc hạn mức <= 0):** Chặn lưu và báo lỗi.<br>**A1 (Chưa đặt ngân sách cho tháng hiện tại):** Hiển thị trạng thái trống kèm nút `'Thiết lập nhanh'`. |
| **Hậu điều kiện** | Ngân sách được lưu; thanh tiến độ và cảnh báo cập nhật theo dữ liệu chi tiêu thực tế. |
| **Business Rules** | BR-003, BR-004, BR-010 (Edge Cases: EC-02, EC-05) |
| **Yêu cầu liên quan** | FR-005, NFR-001, NFR-005, NFR-009 |
| **Tham chiếu UI / Firebase** | `BudgetsScreen`; `users/{uid}/budgets/{yyyy_mm}`, `users/{uid}/transactions`. |

```mermaid
flowchart LR
    User(["Người dùng"])

    subgraph UC05["UC-05: Quản lý ngân sách tháng & cảnh báo (Fiona)"]
        SetBudget["Thiết lập hạn mức tháng / danh mục"]
        ViewProg["Xem tiến độ ngân sách tháng"]
        CalcRatio["Tính tỷ lệ chi / hạn mức (yyyy_mm)"]
        Exceed["Cảnh báo Exceeded (đạt 100%+)"]
        Warn["Cảnh báo Warning (đạt 80%)"]
    end

    User --> SetBudget
    User --> ViewProg
    SetBudget -. "<<include>>" .-> CalcRatio
    ViewProg -. "<<include>>" .-> CalcRatio
    CalcRatio -. "<<extend>> (>= 100%)" .-> Exceed
    CalcRatio -. "<<extend>> (80% - <100%)" .-> Warn
```

*Hình 4.5: Minh họa luồng / giao diện cho UC-05*

---

### UC-06: Xem biểu đồ thống kê & xuất CSV

| Thuộc tính | Nội dung đặc tả |
| :--- | :--- |
| **Actor** | `ACT-01` (Người dùng đã đăng nhập), `ACT-02` (Firestore), `ACT-03` (OS Share Sheet). |
| **Mô tả** | Xem tổng quan thu/chi, cơ cấu theo danh mục qua biểu đồ trực quan và xuất dữ liệu ra tệp CSV để lưu trữ hoặc phân tích ngoài. |
| **Tiền điều kiện** | Người dùng đã đăng nhập. |
| **Kích hoạt (Trigger)** | Mở tab Thống kê hoặc nhấn nút Xuất CSV theo khoảng ngày. |
| **Dữ liệu đầu vào** | Khoảng ngày lọc (`fromDate`, `toDate`), bộ lọc tùy chọn theo ví/danh mục. |
| **Luồng chính (Main Flow)** | 1. Người dùng mở tab Thống kê và chọn khoảng thời gian.<br>2. Ứng dụng truy vấn giao dịch theo kỳ (`monthKey` / `occurredAt`) từ Firestore.<br>3. Tổng hợp số liệu và vẽ biểu đồ cột/tròn.<br>4. Khi người dùng nhấn Xuất CSV, ứng dụng tạo file `.csv` mã hóa UTF-8 (có BOM `\uFEFF`) với chuẩn escape dấu phẩy/ngoặc kép/xuống dòng theo RFC 4180 (EC-04).<br>5. Mở Share Sheet của hệ điều hành để lưu hoặc chia sẻ file. |
| **Luồng thay thế & Ngoại lệ** | **A1 (Không có giao dịch trong kỳ — EC-04):** Hiển thị trạng thái trống và không xuất file rỗng.<br>**E1 (Lỗi quyền lưu hoặc chia sẻ file):** Hiển thị thông báo lỗi hướng dẫn người dùng kiểm tra quyền. |
| **Hậu điều kiện** | Biểu đồ hiển thị chính xác theo bộ lọc; file CSV mở bằng Excel/Google Sheets không bị lỗi font tiếng Việt hoặc vỡ cột. |
| **Business Rules** | BR-001, BR-004, BR-008 (Edge Case: EC-04) |
| **Yêu cầu liên quan** | FR-006, NFR-001, NFR-004, NFR-005, NFR-009 |
| **Tham chiếu UI / Firebase** | `StatsScreen`; Local CSV Export + Android/iOS Share Sheet. |

```mermaid
flowchart LR
    User(["Người dùng"])

    subgraph UC06["UC-06: Xem biểu đồ thống kê & xuất CSV (Fiona)"]
        ExportCsv["Xuất file CSV (UTF-8 BOM)"]
        ViewStats["Xem biểu đồ thống kê thu / chi"]
        ShareCsv["Mở Share Sheet lưu / chia sẻ file"]
        EmptyState["Hiển thị trạng thái trống (không có dữ liệu)"]
        FilterStats["Lọc theo khoảng ngày, ví & danh mục"]
    end

    User --> ExportCsv
    User --> ViewStats
    User --> FilterStats
    ExportCsv -. "<<include>>" .-> ShareCsv
    ExportCsv -. "<<extend>> (không có giao dịch)" .-> EmptyState
    ViewStats -. "<<extend>> (không có giao dịch)" .-> EmptyState
    ViewStats -. "<<include>>" .-> FilterStats
```

*Hình 4.6: Minh họa luồng / giao diện cho UC-06*

---

## 5. Ma trận truy vết (Traceability Matrix)

Bảng dưới đây liên kết xuyên suốt giữa Tác nhân (`ACT`), Use Case (`UC`), Yêu cầu chức năng (`FR`), Quy tắc nghiệp vụ (`BR`), Trường hợp biên (`EC`), Yêu cầu phi chức năng (`NFR`) và cấu trúc Firestore trong dự án Fiona:

| UC ID | Tác nhân (`ACT`) | FR ID | BR ID | Edge Cases (`EC`) | NFR liên quan | Collection / Dịch vụ Firebase |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| UC-01 | ACT-00, ACT-01, ACT-02 | FR-001 | BR-004, BR-005 | EC-06 | NFR-001, NFR-002, NFR-009 | Firebase Auth, `users/{uid}` |
| UC-02 | ACT-01, ACT-02 | FR-002 | BR-001, BR-002, BR-003, BR-004, BR-006, BR-010 | EC-01, EC-05 | NFR-001, NFR-003, NFR-004, NFR-006, NFR-008, NFR-009 | `users/{uid}/transactions`, `wallets` |
| UC-03 | ACT-01, ACT-02 | FR-003 | BR-001, BR-003, BR-004, BR-006, BR-009, BR-010 | EC-01, EC-02, EC-05 | NFR-001, NFR-003, NFR-008, NFR-009 | `users/{uid}/transactions`, `wallets` |
| UC-04 | ACT-01, ACT-02 | FR-004 | BR-002, BR-004, BR-007 | EC-03 | NFR-001, NFR-009 | `users/{uid}/wallets`, `categories` |
| UC-05 | ACT-01, ACT-02 | FR-005 | BR-003, BR-004, BR-010 | EC-02, EC-05 | NFR-001, NFR-005, NFR-009 | `users/{uid}/budgets/{yyyy_mm}`, `transactions` |
| UC-06 | ACT-01, ACT-02, ACT-03 | FR-006 | BR-001, BR-004, BR-008 | EC-04 | NFR-001, NFR-004, NFR-005, NFR-009 | `users/{uid}/transactions` + CSV Local |

