---
id: s-op-va-can-bang-cung-cau
title: "S&OP & cân bằng cung cầu"
slug: /erp-nghiep-vu/ke-hoach/s-op-va-can-bang-cung-cau
sidebar_position: 3010
description: "Chu trình S&OP năm bước: đầu vào dự báo, năng lực và tài chính; đầu ra một kế hoạch cung cầu chốt; cách xử lý khi cung nhỏ hơn cầu; quản trị thay đổi và các bẫy khiến S&OP chạy tách rời MRP."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, s-op, can-bang-cung-cau, quy-trinh]
---

# S&OP & cân bằng cung cầu

Mọi bài trước đều trả lời câu hỏi *"làm thế nào để tính đúng"*. S&OP trả lời câu hỏi khác và khó hơn: **ai quyết định làm bao nhiêu, khi cung không đủ cầu, và ai chịu trách nhiệm về quyết định đó**. Không có S&OP, mỗi bộ phận tối ưu phần mình: Kinh doanh hứa hết, Sản xuất nhận hết, Thu mua mua theo MRP, Tài chính phát hiện vốn thiếu vào cuối quý. Kết quả là một kế hoạch không ai thực sự đồng ý nhưng ai cũng phải chịu.

Bài này mô tả chu trình S&OP, đầu vào và đầu ra của nó, cách xử lý khi cung nhỏ hơn cầu, và các bẫy khiến S&OP thành cuộc họp hình thức. Nó **không** thay thế các bài tính toán: dự báo ở [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md), tầng kế hoạch ở [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md), năng lực ở [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md).

## Nguyên lý (áp dụng mọi ERP)

1. **S&OP là một quy trình ra quyết định, không phải một báo cáo.** Giá trị của nó nằm ở chỗ có **một** kế hoạch cung cầu được các bên đồng ý, không phải ở chỗ có nhiều biểu đồ đẹp.
2. **S&OP làm việc bằng gói tháng, nhìn xa 12–18 tháng.** Nó không thay MPS (theo tuần) và không thay MRP (theo ngày). Ba tầng này phải khớp nhau: S&OP chốt hướng, MPS chốt tuần, MRP chốt vật tư.
3. **Một con số dự báo, một bộ số cung, một kế hoạch.** Nếu Kinh doanh giữ dự báo riêng, Sản xuất giữ năng lực riêng, Tài chính giữ doanh thu riêng, thì không có S&OP — chỉ có ba cuộc họp.
4. **Cung nhỏ hơn cầu là trạng thái bình thường, không phải sự cố.** Việc của S&OP là **chọn cách phân bổ sự thiếu hụt** và ghi rõ ai chịu hệ quả, thay vì để hệ thống tự hứa cho tất cả.
5. **S&OP phải có quyết định ghi lại được.** Biên bản phải ghi: chốt sản xuất bao nhiêu, cho nhóm khách nào, hy sinh đơn nào, ai duyệt. Không có biên bản thì tháng sau tranh cãi lại từ đầu.
6. **S&OP phải nhìn cả tiền.** Một kế hoạch sản xuất khả thi về năng lực nhưng không khả thi về vốn lưu động vẫn là kế hoạch hỏng. Tài chính là thành viên bắt buộc, không phải khách mời.
7. **S&OP và MRP phải nối bằng dữ liệu, không bằng trí nhớ.** Kế hoạch S&OP chốt phải chảy vào MPS và MRP dưới dạng dữ liệu có phiên bản; nếu người ta phải "nhớ" để nhập lại, nó sẽ lệch trong vòng một tháng.
8. **Chu trình đều đặn quan trọng hơn chu trình hoàn hảo.** Họp đúng ngày, ra quyết định đúng hạn, còn hơn họp thật kỹ nhưng thất thường.
9. **S&OP không sửa dữ liệu gốc.** Nếu dự báo sai vì thiếu tín hiệu thị trường, sửa ở quy trình dự báo. Nếu năng lực sai, sửa ở dữ liệu năng lực. S&OP chỉ ra quyết định trên dữ liệu đã có.

### Thuật ngữ cần nắm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **S&OP** | Sales and Operations Planning — chu trình cân bằng cung cầu định kỳ ở tầng quản trị |
| **Kế hoạch cung cầu (supply-demand plan)** | Bản chốt: bán bao nhiêu, làm bao nhiêu, mua bao nhiêu, tồn bao nhiêu |
| **Khoảng cách cung cầu (gap)** | Chênh lệch giữa nhu cầu và khả năng cung trong một gói |
| **Phân bổ thiếu hụt (allocation)** | Chia phần cung có hạn cho các nhóm khách hoặc đơn hàng |
| **Kịch bản (scenario)** | Phương án giả định: nếu cầu tăng 10% thì sao, nếu thiếu 2 tuần thì sao |
| **Đồng thuận (consensus)** | Con số dự báo đã được Kinh doanh, Sản xuất và Tài chính thống nhất |
| **Kế hoạch tài chính tích hợp** | Dịch kế hoạch cung cầu sang doanh thu, chi phí, vốn lưu động |
| **Chốt kế hoạch (plan freeze)** | Thời điểm kế hoạch S&OP không đổi nữa trong kỳ |
| **Cuộc họp tiền S&OP (pre-S&OP)** | Họp kỹ thuật trước, để cuộc họp chính chỉ còn quyết định |
| **Ban điều hành S&OP (executive S&OP)** | Cấp ra quyết định cuối cùng khi các bên không đồng ý |

### Ba tầng kế hoạch phải khớp nhau

| Tầng | Gói thời gian | Chân trời | Người chốt | Nội dung |
|---|---|---|---|---|
| **S&OP** | Tháng | 12–18 tháng | Ban điều hành | Bán bao nhiêu, làm bao nhiêu, đầu tư gì |
| **MPS** | Tuần | 4–12 tuần | Kế hoạch SX + Sản xuất | Làm mã nào, tuần nào |
| **MRP** | Ngày | Theo lead time | Hoạch định | Mua gì, làm gì, khi nào |

Ba tầng này **không thay thế nhau**. S&OP chốt tháng mà không có MPS tuần thì xưởng không biết làm gì thứ Hai. MPS tuần mà không có S&OP tháng thì không ai biết có nên nhận thêm đơn hay không.

## 1. Luồng vận hành

```mermaid
flowchart TB
    subgraph IN["1. Đầu vào"]
        FC["Dự báo bán hàng<br/>đã đồng thuận"]
        ORD["Đơn hàng thực<br/>và tồn đọng"]
        CAP["Năng lực khả dụng<br/>RCCP"]
        INV["Tồn kho, hàng đang về"]
        FIN["Ràng buộc tài chính<br/>vốn lưu động"]
    end
    IN --> GAP["2. Tính khoảng cách cung cầu<br/>theo tháng, theo họ sản phẩm"]
    GAP --> SCEN["3. Dựng kịch bản<br/>tăng ca, thuê ngoài, phân bổ thiếu"]
    SCEN --> PRE["4. Họp tiền S&OP<br/>chốt kỹ thuật, chuẩn bị phương án"]
    PRE --> EXEC["5. Họp S&OP<br/>chọn một phương án, ghi biên bản"]
    EXEC --> PLAN["6. Kế hoạch cung cầu chốt<br/>có phiên bản, có người duyệt"]
    PLAN --> MPS["7. Chảy vào MPS<br/>rồi MRP"]
    MPS -.->|"kết quả thực tế<br/>so với kế hoạch"| IN
```

**Đọc sơ đồ:** vòng lặp từ kết quả thực tế về đầu vào là chỗ S&OP học được. Nếu vòng này không có — nghĩa là không ai đo thực tế so với kế hoạch — S&OP sẽ lặp lại cùng sai lầm mỗi tháng.

### Ví dụ có số: cung 8.000, cầu 9.500

**Dữ liệu.** Một họ sản phẩm, kế hoạch tháng tới:

| Chỉ tiêu | Số lượng |
|---|---|
| Dự báo bán hàng (đã đồng thuận) | 9.500 |
| Đơn hàng đã ký chưa giao | 2.100 (nằm trong 9.500) |
| Tồn kho đầu kỳ | 1.200 |
| Tồn an toàn mục tiêu | 800 |
| Năng lực sản xuất khả dụng (RCCP) | **8.000** |
| Hàng đang về (PO đã đặt) | 500 |

**Bước 1: tính khoảng cách cung cầu.**

```
Cung khả dụng = Tồn đầu 1.200 + Sản xuất 8.000 + Hàng về 500 = 9.700
Cầu cần đáp ứng = Dự báo 9.500 + Tồn an toàn 800        = 10.300
Khoảng cách = 9.700 − 10.300 = −600  → thiếu 600
```

**Bước 2: dựng kịch bản.** Không phải một phương án, mà ba, để ban điều hành chọn:

| Kịch bản | Cách làm | Cung mới | Khoảng cách | Cái giá |
|---|---|---|---|---|
| **K1: Tăng ca** | Tăng ca thêm 600 sản phẩm (khoảng 7,5% năng lực) | 10.300 | 0 | Chi phí tăng ca; cần người thật, kiểm tra khả thi |
| **K2: Thuê ngoài** | Gia công ngoài 600 sản phẩm | 10.300 | 0 | Chi phí gia công cao hơn; lead time và rủi ro chất lượng |
| **K3: Phân bổ thiếu** | Giữ sản xuất 8.000, thiếu 600 | 9.700 | −600 | Phải cắt 600 khỏi nhu cầu; mất doanh thu hoặc trễ giao |

**Bước 3: chi tiết hóa kịch bản phân bổ (K3).** Đây là phần khó nhất và cũng là phần S&OP tồn tại để làm. Thiếu 600 chia thế nào?

| Nhóm khách | Nhu cầu | Phân bổ | Cắt | Lý do |
|---|---|---|---|---|
| Hợp đồng khung có phạt | 3.000 | **3.000** | 0 | Cắt sẽ bị phạt, chi phí phạt > lợi nhuận |
| Khách chiến lược dài hạn | 2.500 | 2.400 | 100 | Giữ quan hệ, chấp nhận trễ một phần |
| Đơn lẻ, biên lợi nhuận cao | 1.800 | 1.800 | 0 | Giữ doanh thu cao |
| Đơn lẻ, biên lợi nhuận thấp | 1.500 | 1.200 | 300 | Ưu tiên thấp nhất về lợi nhuận |
| Dự báo chưa có đơn | 700 | 500 | 200 | Phần mềm dẻo nhất, cắt trước |
| **Tổng** | **9.500** | **8.900** | **600** | |

Lưu ý: cung khả dụng 9.700, nhưng phải giữ tồn an toàn 800, nên chỉ phân bổ được **8.900** cho khách. Nếu phân bổ hết 9.700 thì tồn cuối kỳ về 0 và tháng sau mất khả năng chống biến động.

**Bước 4: ghi biên bản quyết định.** Đây là đầu ra quan trọng nhất của S&OP, và nó phải đủ cụ thể để thực thi:

| Nội dung | Ghi nhận |
|---|---|
| Phương án chọn | K1 (tăng ca) + phân bổ dự phòng K3 nếu tăng ca không đạt |
| Sản xuất chốt | 8.600 (8.000 kế hoạch + 600 tăng ca) |
| Phân bổ cho khách | Theo bảng trên, ưu tiên hợp đồng khung |
| Đơn bị cắt | 600, danh sách cụ thể do Kinh doanh xác nhận |
| Người duyệt | Giám đốc điều hành, có chữ ký |
| Ngày hiệu lực | Từ ngày 01 tháng sau |
| Điều kiện xem lại | Nếu đơn hợp đồng khung vượt 3.200 thì họp lại |

**Bước 5: kiểm tra tính khả thi về tiền.** Tăng ca 600 sản phẩm, giả sử chi phí tăng ca thêm 15% trên đơn giá công đoạn then chốt:

```
Chi phí sản xuất thêm  = 600 × 120.000 = 72.000.000 đồng
Phụ trội tăng ca 15%   = 72.000.000 × 0,15 = 10.800.000 đồng
Doanh thu giữ được nhờ tăng ca thay vì cắt = 600 × 250.000 = 150.000.000 đồng
```

Tăng ca có lợi nếu biên lợi nhuận đủ lớn. Nhưng nếu kịch bản là **thuê ngoài với giá 180.000 đồng/cái**, chi phí thêm là 108.000.000 — vẫn có lợi so với mất 150.000.000 doanh thu, nhưng Tài chính phải xác nhận có đủ tiền mặt trả trước. **Đây chính là lý do Tài chính phải ngồi trong cuộc họp, không phải đọc biên bản sau.**

## 2. Ai làm gì ở module nào

| Bước | Kinh doanh | Kế hoạch / S&OP | Sản xuất | Thu mua | Tài chính | Ban điều hành |
|---|---|---|---|---|---|---|
| Chuẩn bị dự báo đồng thuận | ✅ sở hữu | Tổng hợp, thách thức | Góp ý khả năng | Góp ý lead time | Đọc | — |
| Tổng hợp đơn hàng, tồn đọng | ✅ cung cấp | ✅ tổng hợp | — | — | — | — |
| Tính năng lực khả dụng (RCCP) | — | ✅ tính | ✅ xác nhận thực tế | — | — | — |
| Tính khoảng cách cung cầu | Đọc | ✅ sở hữu | Đọc | Đọc | Đọc | — |
| Dựng kịch bản | Góp ý nhu cầu | ✅ sở hữu | Góp ý khả năng | Góp ý nguồn | ✅ tính chi phí, vốn | — |
| Họp tiền S&OP | ✅ | ✅ chủ trì | ✅ | ✅ | ✅ | — |
| Họp S&OP quyết định | ✅ | ✅ trình bày | ✅ | ✅ | ✅ | ✅ chốt |
| Phân bổ thiếu hụt cho khách | ✅ đề xuất | ✅ tính khả thi | — | — | Đọc | ✅ duyệt |
| Chốt kế hoạch cung cầu | Đọc | ✅ thực thi | Đọc | Đọc | Đọc | ✅ duyệt |
| Chuyển kế hoạch vào MPS/MRP | — | ✅ thực thi | Đọc | ✅ nhận qua MRP | — | — |
| Đo thực tế so với kế hoạch | ✅ giải trình | ✅ báo cáo | ✅ giải trình | ✅ giải trình | ✅ | ✅ xem xét |

**Ranh giới cốt lõi:** **Kinh doanh sở hữu dự báo nhưng không tự quyết định phân bổ thiếu hụt**; **Sản xuất sở hữu năng lực nhưng không tự chọn khách**; **Tài chính có quyền phủ quyết kế hoạch vượt khả năng vốn**; **chỉ ban điều hành chốt khi các bên không đồng ý**. Người lập kế hoạch không tự duyệt kế hoạch của mình. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 3. Hạch toán

S&OP **không tạo bút toán**. Nó là quy trình quyết định. Nhưng nó quyết định gần như mọi con số tài chính của kỳ sau:

| Quyết định S&OP | Hệ quả tài chính | Ghi nhận ở đâu |
|---|---|---|
| Sản xuất thêm để đủ cầu | Tăng chi phí sản xuất, tăng tồn kho | Giá thành, tồn kho |
| Cắt đơn của khách | Mất doanh thu, có thể mất khách | Doanh thu |
| Tăng ca, thuê ngoài | Chi phí cao hơn đơn giá chuẩn | Giá thành, chênh lệch |
| Giữ tồn an toàn cao | Vốn lưu động bị chôn | Bảng cân đối |
| Nhận đơn vượt năng lực | Doanh thu tăng, chi phí giao gấp và phạt tăng | Doanh thu, chi phí ngoài sản xuất |
| Đầu tư thêm máy, thêm ca | Khấu hao, chi phí cố định tăng | Tài sản, chi phí |

Điểm cần nói rõ: **kế hoạch cung cầu chốt là cơ sở để lập ngân sách và dự báo dòng tiền**. Nếu S&OP chốt sản xuất 8.600 mà Tài chính vẫn lập ngân sách trên 8.000, thì một trong hai con số sẽ bị sửa vào cuối tháng, và thường là sửa số liệu thay vì sửa kế hoạch. Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md); kết quả đo lường ở [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md).

## 4. Điểm chạm & rủi ro

- **Dự báo và đo sai số dự báo**: [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- **Chuyển kế hoạch S&OP thành lịch tuần**: [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- **Kiểm tra năng lực cho kịch bản**: [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- **Nhiều site và phân bổ giữa các kho**: [Kế hoạch nhiều kho & chuyển kho](./2050-ke-hoach-nhieu-kho-va-chuyen-kho.md)
- **Chỉ số đo kết quả S&OP**: [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- **Cam kết giao hàng cho khách sau phân bổ**: [Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)
- **Năng lực thực tế của nhà máy**: [Work Center & năng lực](../4-san-xuat/1000-work-center-va-nang-luc.md)
- **Nguồn cung ngoài khi thuê ngoài**: [Gia công ngoài](../4-san-xuat/2010-gia-cong-ngoai.md)

**Rủi ro chính:**

- **S&OP thành cuộc họp báo cáo** — có số liệu, không có quyết định, không có biên bản.
- **Ba con số dự báo** — Kinh doanh một số, Sản xuất một số, Tài chính một số, không ai chịu trách nhiệm số cuối.
- **Không có kịch bản** — chỉ trình một phương án, ban điều hành chỉ có thể đồng ý hoặc hoãn.
- **Không phân bổ thiếu hụt** — hệ thống hứa cho tất cả, rồi trễ cho tất cả.
- **S&OP tách rời MRP** — kế hoạch chốt xong không chảy vào MPS, xưởng vẫn làm theo đơn lẻ.
- **Không có Tài chính** — kế hoạch khả thi về năng lực nhưng không khả thi về vốn.
- **Không đo thực tế so với kế hoạch** — lặp lại sai lầm mỗi tháng mà không biết.
- **Chu trình thất thường** — họp khi có sự cố, không họp khi mọi thứ "bình thường", đến lúc phát hiện thì đã muộn.
- **Kế hoạch không có phiên bản** — sửa liên tục, cuối tháng không biết đã chốt cái gì.
- **Phân bổ thiếu hụt không minh bạch** — khách bị cắt không biết vì sao, Kinh doanh mất uy tín với khách.

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ

| Khái niệm | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Kế hoạch cung cầu | Demand Planning / ASCP plan* | Epicor S&OP (nếu có module)*; thường dùng BAQ + dashboard* | Integrated Business Planning (IBP) hoặc S&OP trong PP/DS* | Không có chuẩn* |
| Kịch bản | Plan scenarios, simulations* | What-if trong APS*; kiểm chứng* | Simulation trong IBP, version* | Không có chuẩn* |
| Phân bổ thiếu hụt | Allocation rules trong ASCP* | Allocation / order priority* | Allocation trong ATP, aATP, backorder processing* | Tùy biến* |
| Phiên bản kế hoạch chốt | Plan name, snapshot* | Snapshot kế hoạch* | Planning version, snapshot* | Không có chuẩn* |
| RCCP cho S&OP | Rough-cut capacity trong ASCP* | Rough Cut Capacity* | CM01/CM21, gói tháng* | Không có chuẩn* |
| Kế hoạch tài chính tích hợp | Demantra + EPM* | Epicor Financial Planning*; kiểm chứng* | IBP for Finance, SAC* | Không có chuẩn* |
| Biên bản và quyết định | Ngoài ERP, thường dùng tài liệu riêng | Ngoài ERP | Ngoài ERP hoặc workflow* | Ngoài ERP |

**Lưu ý chung:** không ERP nào lưu "biên bản S&OP" theo nghĩa quy trình quản trị. Phần lớn doanh nghiệp giữ biên bản ngoài hệ thống, nhưng **kế hoạch chốt phải nằm trong hệ thống** dưới dạng phiên bản có người duyệt. Nếu cả hai đều ở ngoài, S&OP không nối được với MPS và MRP.

### B. Hệ thống tự xây: thiết kế tối thiểu

```sql
-- 1. Kỳ S&OP và phiên bản kế hoạch
CREATE TABLE SOP_Cycle (
    Cycle_ID       BIGINT IDENTITY PRIMARY KEY,
    Cycle_Month    DATE NOT NULL,               -- tháng kế hoạch, luôn là ngày 1
    Horizon_Months INT NOT NULL,
    Status         VARCHAR(12) NOT NULL,        -- DRAFT | PRE_SOP | APPROVED | SUPERSEDED
    Created_By     VARCHAR(50) NOT NULL,
    Approved_By    VARCHAR(50) NULL,
    Approved_At    DATETIME2 NULL,
    CONSTRAINT UQ_SOP_Month UNIQUE (Cycle_Month),
    CONSTRAINT CK_SOP_Appr  CHECK (Status <> 'APPROVED'
                                   OR (Approved_By IS NOT NULL AND Approved_By <> Created_By))
);

-- 2. Kế hoạch cung cầu theo họ sản phẩm, theo tháng
CREATE TABLE SOP_Plan_Line (
    Cycle_ID        BIGINT NOT NULL REFERENCES SOP_Cycle(Cycle_ID),
    Product_Family  VARCHAR(50) NOT NULL,
    Site_ID         VARCHAR(20) NOT NULL,
    Bucket_Month    DATE NOT NULL,
    Demand_Qty      DECIMAL(18,4) NOT NULL,     -- cầu đã đồng thuận
    Supply_Qty      DECIMAL(18,4) NOT NULL,     -- cung chốt (sản xuất + mua + tồn)
    Opening_Qty     DECIMAL(18,4) NOT NULL,
    Closing_Qty     DECIMAL(18,4) NOT NULL,
    Safety_Stock    DECIMAL(18,4) NOT NULL DEFAULT 0,
    Gap_Qty         AS (Supply_Qty - Demand_Qty - Safety_Stock),
    PRIMARY KEY (Cycle_ID, Product_Family, Site_ID, Bucket_Month),
    CONSTRAINT CK_SOP_Bal CHECK (Closing_Qty = Opening_Qty + Supply_Qty - Demand_Qty)
);

-- 3. Kịch bản được xem xét (không phải kịch bản nào cũng được chọn)
CREATE TABLE SOP_Scenario (
    Scenario_ID    BIGINT IDENTITY PRIMARY KEY,
    Cycle_ID       BIGINT NOT NULL REFERENCES SOP_Cycle(Cycle_ID),
    Scenario_Name  VARCHAR(100) NOT NULL,
    Action_Type    VARCHAR(20) NOT NULL,        -- OVERTIME | OUTSOURCE | ALLOCATE | BUY | INVEST
    Qty_Impact     DECIMAL(18,4) NOT NULL,
    Cost_Impact    DECIMAL(18,2) NULL,
    Lead_Time_Days INT NULL,
    Is_Selected    BIT NOT NULL DEFAULT 0,
    CONSTRAINT CK_SOP_Scen CHECK (Action_Type IN ('OVERTIME','OUTSOURCE','ALLOCATE','BUY','INVEST'))
);

-- 4. Phân bổ thiếu hụt cho nhóm khách
CREATE TABLE SOP_Allocation (
    Allocation_ID  BIGINT IDENTITY PRIMARY KEY,
    Cycle_ID       BIGINT NOT NULL REFERENCES SOP_Cycle(Cycle_ID),
    Product_Family VARCHAR(50) NOT NULL,
    Customer_Group VARCHAR(50) NOT NULL,
    Demand_Qty     DECIMAL(18,4) NOT NULL,
    Allocated_Qty  DECIMAL(18,4) NOT NULL,
    Cut_Qty        AS (Demand_Qty - Allocated_Qty),
    Priority       INT NOT NULL,
    Reason         VARCHAR(400) NOT NULL,
    Approved_By    VARCHAR(50) NULL,
    CONSTRAINT CK_SOP_Alloc CHECK (Allocated_Qty >= 0 AND Allocated_Qty <= Demand_Qty)
);

-- 5. Biên bản quyết định: đầu ra quan trọng nhất của S&OP
CREATE TABLE SOP_Decision (
    Decision_ID    BIGINT IDENTITY PRIMARY KEY,
    Cycle_ID       BIGINT NOT NULL REFERENCES SOP_Cycle(Cycle_ID),
    Decision_Text  VARCHAR(1000) NOT NULL,
    Owner_Role     VARCHAR(50) NOT NULL,
    Due_Date       DATE NOT NULL,
    Decided_By     VARCHAR(50) NOT NULL,
    Decided_At     DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
```

Năm ràng buộc bắt buộc:

1. **Mỗi `Cycle_Month` có đúng một phiên bản `APPROVED`**; phiên bản cũ chuyển `SUPERSEDED`, không xóa.
2. **`Supply_Qty`, `Demand_Qty`, `Opening_Qty`, `Closing_Qty` phải cân**; `Closing_Qty` của tháng n bằng `Opening_Qty` của tháng n+1.
3. **Không được `APPROVED` nếu còn `Gap_Qty` âm mà không có kịch bản `Is_Selected = 1` hoặc dòng `SOP_Allocation` tương ứng.**
4. **`SOP_Allocation` phải có `Reason`** và `Approved_By` khác người lập kế hoạch.
5. **`SOP_Decision` bắt buộc có `Owner_Role` và `Due_Date`** — quyết định không có người và hạn là quyết định không tồn tại.

### C. Truy vấn kiểm soát

**Kỳ S&OP đã chốt nhưng còn khoảng cách cung cầu âm không có phương án xử lý:**

```sql
SELECT p.Product_Family, p.Site_ID, p.Bucket_Month,
       p.Demand_Qty, p.Supply_Qty, p.Safety_Stock, p.Gap_Qty
FROM SOP_Plan_Line p
JOIN SOP_Cycle c ON c.Cycle_ID = p.Cycle_ID AND c.Status = 'APPROVED'
WHERE p.Gap_Qty < 0
  AND NOT EXISTS (
      SELECT 1 FROM SOP_Scenario s
      WHERE s.Cycle_ID = p.Cycle_ID AND s.Is_Selected = 1)
  AND NOT EXISTS (
      SELECT 1 FROM SOP_Allocation a
      WHERE a.Cycle_ID = p.Cycle_ID AND a.Product_Family = p.Product_Family)
ORDER BY p.Gap_Qty;
```

**Kế hoạch không cân bằng (tồn cuối khác tồn đầu cộng cung trừ cầu):**

```sql
SELECT Cycle_ID, Product_Family, Site_ID, Bucket_Month,
       Opening_Qty, Supply_Qty, Demand_Qty, Closing_Qty,
       Opening_Qty + Supply_Qty - Demand_Qty - Closing_Qty AS Lech
FROM SOP_Plan_Line
WHERE ABS(Opening_Qty + Supply_Qty - Demand_Qty - Closing_Qty) > 0.0001;
```

**Phân bổ vượt cung khả dụng (hứa nhiều hơn có thể giao):**

```sql
SELECT a.Cycle_ID, a.Product_Family,
       SUM(a.Allocated_Qty)                    AS Tong_Phan_Bo,
       SUM(p.Supply_Qty - p.Safety_Stock)      AS Cung_Phan_Bo_Duoc
FROM SOP_Allocation a
JOIN SOP_Plan_Line p ON p.Cycle_ID = a.Cycle_ID
                    AND p.Product_Family = a.Product_Family
GROUP BY a.Cycle_ID, a.Product_Family
HAVING SUM(a.Allocated_Qty) > SUM(p.Supply_Qty - p.Safety_Stock);
```

**Kịch bản được chọn nhưng không có chi phí ước tính (không thể duyệt ngân sách):**

```sql
SELECT s.Cycle_ID, s.Scenario_Name, s.Action_Type, s.Qty_Impact, s.Cost_Impact
FROM SOP_Scenario s
WHERE s.Is_Selected = 1
  AND s.Cost_Impact IS NULL;
```

**Quyết định S&OP quá hạn chưa thực hiện:**

```sql
SELECT d.Cycle_ID, d.Decision_Text, d.Owner_Role, d.Due_Date,
       DATEDIFF(DAY, d.Due_Date, CAST(GETDATE() AS DATE)) AS Ngay_Tre
FROM SOP_Decision d
JOIN SOP_Cycle c ON c.Cycle_ID = d.Cycle_ID AND c.Status = 'APPROVED'
WHERE d.Due_Date < CAST(GETDATE() AS DATE)
ORDER BY Ngay_Tre DESC;
```

**Kế hoạch S&OP chốt nhưng chưa chảy vào MPS (kế hoạch treo):**

```sql
SELECT c.Cycle_Month, c.Approved_At,
       DATEDIFF(DAY, c.Approved_At, SYSDATETIME()) AS Ngay_Treo
FROM SOP_Cycle c
WHERE c.Status = 'APPROVED'
  AND NOT EXISTS (
      SELECT 1 FROM MPS_Version v
      WHERE v.Status = 'APPROVED'
        AND v.Horizon_Start >= c.Cycle_Month)
ORDER BY Ngay_Treo DESC;
```

## 6. Bẫy thực chiến & Checklist

| # | Bẫy | Triệu chứng | Cách phòng tránh |
|---|---|---|---|
| 1 | S&OP thành họp báo cáo | Có số liệu, không có quyết định | Mỗi cuộc họp phải ra ít nhất một quyết định có người và hạn |
| 2 | Ba con số dự báo | Kinh doanh, Sản xuất, Tài chính dùng số khác nhau | Một dự báo đồng thuận, có phiên bản, có người duyệt |
| 3 | Chỉ trình một phương án | Ban điều hành chỉ có thể đồng ý hoặc hoãn | Bắt buộc ít nhất hai kịch bản có chi phí |
| 4 | Không phân bổ thiếu hụt | Hệ thống hứa cho tất cả, trễ cho tất cả | Bảng phân bổ theo nhóm khách, có lý do, có duyệt |
| 5 | S&OP tách rời MPS/MRP | Kế hoạch chốt nằm ngoài hệ thống, xưởng làm theo đơn lẻ | Kế hoạch chốt phải chảy vào MPS dưới dạng dữ liệu có phiên bản |
| 6 | Thiếu Tài chính | Kế hoạch khả thi về năng lực, bất khả thi về vốn | Tài chính là thành viên bắt buộc, có quyền phủ quyết |
| 7 | Không đo thực tế so với kế hoạch | Lặp lại sai lầm mỗi tháng | Đầu mỗi kỳ, so kỳ trước: chốt bao nhiêu, làm được bao nhiêu, vì sao lệch |
| 8 | Chu trình thất thường | Họp khi có sự cố, bỏ khi bình thường | Lịch cố định, có người chủ trì, có thư ký ghi biên bản |
| 9 | Kế hoạch không có phiên bản | Sửa liên tục, cuối tháng không biết đã chốt gì | Phiên bản DRAFT/APPROVED, không xóa bản cũ |
| 10 | Phân bổ thiếu hụt không minh bạch | Khách bị cắt không biết lý do | Ghi lý do và tiêu chí ưu tiên; Kinh doanh giải thích được với khách |
| 11 | Kịch bản không có chi phí | Không duyệt được ngân sách, quyết định không thực thi | Mỗi kịch bản bắt buộc có `Cost_Impact` |
| 12 | S&OP cố sửa dữ liệu gốc | Cuộc họp dành để tranh cãi số dự báo và năng lực | Sửa dữ liệu ở quy trình gốc; S&OP quyết định trên dữ liệu đã có |

**Checklist trước go-live:**

- [ ] Đã chốt lịch S&OP cố định: ngày họp tiền S&OP, ngày họp chính, người chủ trì, thư ký.
- [ ] Một dự báo đồng thuận có phiên bản, có người duyệt từ Kinh doanh và Kế hoạch.
- [ ] Có kế hoạch năng lực sơ bộ (RCCP) theo tháng cho các họ sản phẩm chính.
- [ ] Có bảng tính khoảng cách cung cầu theo tháng, theo họ sản phẩm.
- [ ] Mỗi kỳ có ít nhất hai kịch bản, mỗi kịch bản có chi phí ước tính.
- [ ] Có quy trình phân bổ thiếu hụt, tiêu chí ưu tiên và người duyệt.
- [ ] Kế hoạch chốt có phiên bản, chảy được vào MPS, và kiểm tra được đã chảy chưa.
- [ ] Tài chính tham gia và có quyền phủ quyết kế hoạch vượt khả năng vốn.
- [ ] Có biên bản quyết định với người và hạn, và theo dõi được quyết định quá hạn.
- [ ] Đầu mỗi kỳ có báo cáo thực tế so với kế hoạch kỳ trước, có giải trình.
- [ ] Đã chạy các truy vấn kiểm soát ở mục 5C và xử lý hết kết quả.

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- [Kế hoạch nhiều kho & chuyển kho](./2050-ke-hoach-nhieu-kho-va-chuyen-kho.md)
- [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- [Bẫy thực chiến kế hoạch](./9000-bay-ke-hoach.md)
- [Bán hàng: Tiếp nhận đơn & ATP](../5-ban-hang/2000-tiep-nhan-don-va-atp.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
