---
id: bay-ke-hoach
title: "Bẫy thực chiến kế hoạch"
slug: /erp-nghiep-vu/ke-hoach/bay-ke-hoach
sidebar_position: 9000
description: "Những lỗi khiến kế hoạch sai mà hệ thống vẫn chạy không báo lỗi: chạy MRP trên dữ liệu chưa chốt, thông số đặt một lần rồi quên, ngoại lệ tồn đọng, kế hoạch không ai thực thi, số liệu báo cáo tự khen mình, và cách phát hiện bằng truy vấn."
date: 2026-12-08
last_update:
  date: 2026-12-08
tags: [erp, ke-hoach, bay, kiem-soat, troubleshooting]
---

# Bẫy thực chiến kế hoạch

Các bài trước mô tả cách kế hoạch **nên** chạy. Bài này mô tả cách nó **hỏng** — và đặc điểm chung của mọi lỗi trong bài: hệ thống vẫn chạy, không có thông báo lỗi nào, chỉ có kết quả sai. Kế hoạch sai không làm sổ sách lệch ngay; nó làm người ta mua dư, làm thiếu, hứa sai, và ba tháng sau mới biết.

Khác với bảng bẫy ở cuối mỗi bài (bẫy trong phạm vi bài đó), bài này tập trung vào **bẫy xuyên suốt chuỗi**: từ dự báo qua MPS, MRP, cân tải, đến S&OP và báo cáo. Mỗi bẫy đều kèm truy vấn phát hiện, vì mô tả lỗi mà không tìm được nó trong dữ liệu thì không dùng được.

## Nguyên lý (áp dụng mọi ERP)

1. **Lỗi kế hoạch là lỗi quy trình, không phải lỗi phần mềm.** Hệ thống tính đúng theo dữ liệu và thông số được đưa vào. Muốn sửa kết quả, phải sửa đầu vào và quy trình, không sửa báo cáo.
2. **Ba gốc lỗi phổ biến nhất:** dữ liệu chưa chốt khi chạy, thông số đặt một lần rồi quên, và kế hoạch không có người thực thi.
3. **Lỗi im lặng nguy hiểm hơn lỗi ồn ào.** Một đề xuất trễ hiện trên báo cáo thì có người xử lý. Một BOM sai hệ số thì không hiện gì cả, chỉ có hàng thiếu ba tháng sau.
4. **Mỗi bẫy phải có truy vấn phát hiện và người chịu trách nhiệm.** Không có hai thứ đó thì bẫy tồn tại vĩnh viễn.
5. **Chỉ số tự khen mình là chỉ số vô giá trị.** Nếu người lập kế hoạch vừa đo vừa được lợi từ con số, con số sẽ đẹp lên mà kế hoạch không tốt lên.
6. **Mọi thứ không được đo thì sẽ trôi.** Lead time, tồn an toàn, cỡ lô, số thẻ kanban, hiệu suất — tất cả đều lệch dần khỏi thực tế nếu không có kỳ đối chiếu.
7. **Kế hoạch không được thực thi thì không phải kế hoạch.** Một bảng MPS đẹp mà xưởng vẫn làm theo điện thoại là một tài liệu, không phải kế hoạch.
8. **Bẫy thường nằm ở chỗ giao giữa hai bộ phận.** Không ai sai trong phạm vi mình, nhưng dữ liệu bàn giao giữa hai bên lại sai.

## 1. Luồng vận hành: mười hai điểm gãy của chuỗi kế hoạch

```mermaid
flowchart LR
    FC["Dự báo"] -->|"B1: đếm đôi<br/>dự báo + đơn"| MPS["MPS"]
    FC -->|"B2: dự báo chỉnh sát ngày"| MPS
    MPS -->|"B3: không chốt phiên bản"| MRP["MRP"]
    MPS -->|"B4: không cân năng lực"| MRP
    MRP -->|"B5: chạy trên dữ liệu chưa chốt"| SUG["Đề xuất"]
    MRP -->|"B6: thông số đặt một lần"| SUG
    SUG -->|"B7: duyệt hàng loạt"| EXEC["Thực thi"]
    SUG -->|"B8: ngoại lệ tồn đọng"| EXEC
    EXEC -->|"B9: không ai thực thi"| RESULT["Kết quả"]
    RESULT -->|"B10: đo sai, tự khen"| KPI["Báo cáo"]
    KPI -->|"B11: báo cáo không dẫn tới hành động"| FC
    RESULT -->|"B12: mất truy vết chuỗi"| FC
```

**Đọc sơ đồ:** mỗi mũi tên là một chỗ dữ liệu bàn giao giữa hai bước. Bẫy không nằm trong một bước, mà nằm ở chỗ bàn giao — nơi không ai thấy mình có trách nhiệm.

## 2. Mười hai bẫy và cách phát hiện

### Bẫy 1 — Đếm đôi nhu cầu

**Triệu chứng.** Tổng nhu cầu trong MRP cao hơn thực tế 30–80%. Mua dư liên tục nhưng vẫn thiếu hàng ở một số mã.

**Nguyên nhân.** Dự báo và đơn thật cộng dồn mà không tiêu hao; hoặc dự báo cho cả mã cha lẫn mã con; hoặc nhu cầu nội bộ nhập tay trùng với nhu cầu nổ BOM.

**Truy vấn.** Mã vừa có dự báo active vừa là mã con trong BOM:

```sql
SELECT DISTINCT f.Item_ID, 'Vừa có dự báo riêng, vừa nhận nhu cầu từ BOM' AS Chan_Doan
FROM MRP_Forecast f
WHERE f.Is_Active = 1
  AND EXISTS (SELECT 1 FROM BOM_Line b WHERE b.Component_Item = f.Item_ID);
```

**Phòng tránh.** Chọn một quy tắc tiêu hao dự báo và ghi vào tài liệu thiết lập; chỉ dự báo ở cấp độc lập; chặn nhập tay nhu cầu cho mã đã có nhu cầu phụ thuộc.

---

### Bẫy 2 — Dự báo được chỉnh sát ngày

**Triệu chứng.** Báo cáo độ chính xác dự báo rất đẹp (WAPE dưới 5%) nhưng OTIF thấp và luôn thiếu hàng.

**Nguyên nhân.** So dự báo **đã chỉnh** sát ngày với thực tế, thay vì so bản dự báo có hiệu lực tại thời điểm cách kỳ đúng bằng lead time. Bản sửa sát ngày đã biết trước đơn hàng, nên luôn "đúng" một cách vô nghĩa.

**Truy vấn.** Bản ghi độ chính xác có `Lag_Weeks = 0` hoặc lag nhỏ hơn lead time của mã:

```sql
SELECT a.Item_ID, a.Period_Start, a.Lag_Weeks, p.Lead_Time_Days,
       CEILING(p.Lead_Time_Days / 7.0) AS Lead_Time_Tuan
FROM MRP_Forecast_Accuracy a
JOIN MRP_Item_Plan p ON p.Item_ID = a.Item_ID AND p.Site_ID = a.Site_ID
WHERE a.Lag_Weeks * 7 < p.Lead_Time_Days;
```

**Phòng tránh.** Lưu `Forecast_Qty` theo lag cố định bằng lead time, không sửa về sau; báo cáo phải ghi rõ lag.

---

### Bẫy 3 — MPS không có phiên bản chốt

**Triệu chứng.** Hai người cùng nói "kế hoạch tháng này" nhưng đọc hai con số khác nhau. MRP chạy ra kết quả khác nhau giữa hai lần trong cùng một ngày.

**Nguyên nhân.** MPS bị sửa trực tiếp trên bản đang dùng; không có DRAFT/APPROVED; MRP đọc bản nháp.

**Truy vấn.** Nhiều phiên bản MPS cùng mở cho cùng một mã:

```sql
SELECT l.Item_ID, l.Site_ID, COUNT(DISTINCT v.Version_ID) AS So_Phien_Ban_Mo
FROM MPS_Line l
JOIN MPS_Version v ON v.Version_ID = l.Version_ID
WHERE v.Status IN ('DRAFT', 'APPROVED')
GROUP BY l.Item_ID, l.Site_ID
HAVING COUNT(DISTINCT v.Version_ID) > 1;
```

**Phòng tránh.** MPS có phiên bản, người chốt khác người lập, MRP chỉ đọc `APPROVED`; bản cũ chuyển `SUPERSEDED` chứ không xóa.

---

### Bẫy 4 — Kế hoạch không cân năng lực

**Triệu chứng.** MRP đề xuất khối lượng lớn hơn năng lực xưởng, mọi đơn trễ, chi phí tăng ca và giao gấp cao. OTIF thấp dù kho đủ nguyên liệu.

**Nguyên nhân.** Không có bước RCCP trước khi chốt MPS, không có CRP trước khi phát hành lệnh. MRP giả định năng lực vô hạn.

**Truy vấn.** Work center quá tải theo tuần:

```sql
SELECT l.WC_ID, l.Bucket_Start,
       SUM(l.Load_Hours) AS Tai_Gio, a.Avail_Hours,
       SUM(l.Load_Hours) * 100.0 / NULLIF(a.Avail_Hours, 0) AS Ty_Le_Pct
FROM Capacity_Load l
JOIN Capacity_Available a ON a.WC_ID = l.WC_ID AND a.Bucket_Start = l.Bucket_Start
GROUP BY l.WC_ID, l.Bucket_Start, a.Avail_Hours
HAVING SUM(l.Load_Hours) > a.Avail_Hours
ORDER BY Tai_Gio - a.Avail_Hours DESC;
```

**Phòng tránh.** RCCP là bước bắt buộc trước khi chốt MPS; CRP trước khi phát hành lệnh; quá tải phải có quyết định xử lý có người duyệt.

---

### Bẫy 5 — Chạy MRP trên dữ liệu chưa chốt

**Triệu chứng.** Kết quả MRP thay đổi lớn giữa hai lần chạy cách nhau vài giờ. Người dùng mất tin vào hệ thống.

**Nguyên nhân.** Chạy MRP trong lúc đang nhập đơn, đang kiểm kê, đang nhận hàng; hoặc chạy khi còn nhiều chứng từ mở chưa xử lý.

**Truy vấn.** Có giao dịch kho hoặc đơn bán phát sinh trong khung giờ chạy MRP:

```sql
SELECT r.Run_ID, r.Started_At, r.Finished_At,
       (SELECT COUNT(*) FROM Inventory_Transaction t
        WHERE t.Created_At BETWEEN r.Started_At AND ISNULL(r.Finished_At, SYSDATETIME())) AS So_Giao_Dich_Kho,
       (SELECT COUNT(*) FROM SO_Header h
        WHERE h.Created_At BETWEEN r.Started_At AND ISNULL(r.Finished_At, SYSDATETIME())) AS So_Don_Ban
FROM MRP_Run r
WHERE r.Started_At >= DATEADD(DAY, -30, SYSDATETIME())
ORDER BY r.Started_At DESC;
```

**Phòng tránh.** Khung giờ chốt dữ liệu: ngừng nhập giao dịch kho và đơn bán trong lúc chạy; thông báo trước; ghi nhật ký chạy.

---

### Bẫy 6 — Thông số đặt một lần rồi quên

**Triệu chứng.** Đề xuất luôn trễ dù nhà cung cấp đã cải thiện; hoặc tồn an toàn cao từ nhiều năm trước vẫn còn, vốn bị chôn.

**Nguyên nhân.** Lead time, tồn an toàn, cỡ lô, MOQ không có kỳ đối chiếu; thay đổi thực tế nhưng thông số giữ nguyên.

**Truy vấn.** Lead time khai lệch thực tế quá 3 ngày (180 ngày gần nhất, tối thiểu 3 PO):

```sql
SELECT p.Item_ID, p.Lead_Time_Days AS Khai_Bao,
       AVG(DATEDIFF(DAY, h.Created_Date, r.Receipt_Date)) AS Thuc_Te,
       COUNT(*) AS So_PO
FROM MRP_Item_Plan p
JOIN PO_Line l    ON l.Item_ID = p.Item_ID
JOIN PO_Header h  ON h.PO_ID = l.PO_ID
JOIN PO_Receipt r ON r.PO_ID = l.PO_ID AND r.Item_ID = l.Item_ID
WHERE p.Make_Or_Buy = 'B'
  AND r.Receipt_Date >= DATEADD(DAY, -180, CAST(GETDATE() AS DATE))
GROUP BY p.Item_ID, p.Lead_Time_Days
HAVING ABS(AVG(DATEDIFF(DAY, h.Created_Date, r.Receipt_Date)) - p.Lead_Time_Days) >= 3
   AND COUNT(*) >= 3;
```

**Phòng tránh.** Lịch đối chiếu hằng quý; bảng audit thay đổi thông số; người duyệt khác người sửa.

---

### Bẫy 7 — Duyệt đề xuất hàng loạt

**Triệu chứng.** Mua dư mã đã ngưng dùng; mã giá trị lớn không ai kiểm tra; PO sinh ra không biết phục vụ đơn nào.

**Nguyên nhân.** Người dùng chọn tất cả rồi bấm duyệt; không lọc theo ngoại lệ; không có hạn mức phê duyệt.

**Truy vấn.** Đề xuất được chuyển đổi trong thời gian rất ngắn (dấu hiệu duyệt hàng loạt) và có mã ngưng dùng:

```sql
SELECT o.Item_ID, o.Qty, o.Release_Date, i.Lifecycle_Status, o.Converted_Doc
FROM MRP_Planned_Order o
JOIN Item_Master i ON i.Item_ID = o.Item_ID
WHERE o.Status = 'CONVERTED'
  AND i.Lifecycle_Status = 'OBSOLETE'
  AND o.Release_Date >= DATEADD(DAY, -30, CAST(GETDATE() AS DATE));
```

**Phòng tránh.** Rà soát theo thông điệp ngoại lệ, ưu tiên theo giá trị; chặn chuyển đổi mã ngưng dùng; hạn mức phê duyệt theo giá trị.

---

### Bẫy 8 — Ngoại lệ tồn đọng

**Triệu chứng.** Danh sách ngoại lệ vài trăm dòng, không ai nhận. Người dùng ngừng mở hệ thống, quay lại làm bằng Excel.

**Nguyên nhân.** Không gán người nhận, không có hạn xử lý, không có leo thang; ngoại lệ "hủy" và "dời muộn" không ai muốn đụng.

**Truy vấn.** Ngoại lệ mở quá 14 ngày, xếp theo giá trị:

```sql
SELECT e.Item_ID, e.Exception_Type, e.Doc_No, e.Value_Amt, e.Assigned_To,
       DATEDIFF(DAY, e.Created_At, SYSDATETIME()) AS Ngay_Mo
FROM MRP_Exception e
WHERE e.Status = 'OPEN'
  AND e.Created_At < DATEADD(DAY, -14, SYSDATETIME())
ORDER BY ISNULL(e.Value_Amt, 0) DESC;
```

**Phòng tránh.** Mỗi ngoại lệ có `Assigned_To` và hạn; leo thang khi quá hạn; báo cáo tồn đọng hằng tuần; đặc biệt ưu tiên loại "hủy" và "dời muộn".

---

### Bẫy 9 — Kế hoạch không ai thực thi

**Triệu chứng.** MPS và MRP đẹp, nhưng xưởng vẫn làm theo điện thoại và giấy nháp. Tuân thủ kế hoạch dưới 60%.

**Nguyên nhân.** Kế hoạch không được công bố; không có người chịu trách nhiệm thực thi; kế hoạch không khả thi nên mọi người tự điều chỉnh.

**Truy vấn.** Đề xuất đến hạn phát hành nhưng không được chuyển đổi:

```sql
SELECT o.Item_ID, o.Order_Type, o.Qty, o.Release_Date,
       DATEDIFF(DAY, o.Release_Date, CAST(GETDATE() AS DATE)) AS Ngay_Tre
FROM MRP_Planned_Order o
WHERE o.Status IN ('PLANNED', 'FIRM')
  AND o.Release_Date < CAST(GETDATE() AS DATE)
ORDER BY Ngay_Tre DESC;
```

**Phòng tránh.** Công bố kế hoạch có phiên bản; gán người thực thi từng phần; đo tuân thủ kế hoạch và đưa vào họp tuần; nếu kế hoạch không khả thi thì sửa kế hoạch, không để xưởng tự sửa.

---

### Bẫy 10 — Đo chỉ số tự khen mình

**Triệu chứng.** Báo cáo đẹp, thực tế xấu. Chỉ số cải thiện sau khi đổi người làm báo cáo, không phải sau khi đổi quy trình.

**Nguyên nhân.** Người lập kế hoạch vừa đo vừa được lợi từ con số; số liệu nhập tay; định nghĩa chỉ số thay đổi giữa các kỳ.

**Truy vấn.** Chỉ số không có chủ, không có ngưỡng:

```sql
SELECT k.KPI_Code, k.Item_Class
FROM (SELECT DISTINCT KPI_Code FROM MRP_KPI_Target) k
LEFT JOIN MRP_KPI_Target t ON t.KPI_Code = k.KPI_Code
WHERE t.Owner_Role IS NULL OR t.Warn_Value IS NULL;
```

**Phòng tránh.** Số liệu lấy từ hệ thống, không nhập tay; chủ sở hữu chỉ số khác người được lợi; định nghĩa chỉ số viết thành tài liệu và có phiên bản.

---

### Bẫy 11 — Báo cáo không dẫn tới hành động

**Triệu chứng.** Họp tháng nào cũng xem cùng một bộ biểu đồ, không ai nhớ kết luận. Tháng sau số liệu lại xấu như cũ.

**Nguyên nhân.** Chỉ số không có ngưỡng; không có danh sách hành động; không có người nhận và hạn.

**Truy vấn.** Chỉ số vượt ngưỡng nghiêm trọng nhưng không có hành động nào được ghi:

```sql
SELECT t.KPI_Code, t.Item_Class, t.Critical_Value, t.Owner_Role
FROM MRP_KPI_Target t
WHERE NOT EXISTS (
    SELECT 1 FROM SOP_Decision d
    WHERE d.Decision_Text LIKE '%' + t.KPI_Code + '%'
      AND d.Decided_At >= DATEADD(DAY, -60, SYSDATETIME()));
```

**Phòng tránh.** Mỗi chỉ số đỏ có một dòng hành động với người và hạn; biên bản họp lưu lại; kiểm tra quyết định quá hạn ở kỳ sau.

---

### Bẫy 12 — Mất truy vết chuỗi kế hoạch

**Triệu chứng.** Không trả lời được "vì sao hệ thống đề nghị mua 90 cái này". Không quy được trách nhiệm khi trễ.

**Nguyên nhân.** Không giữ liên kết giữa đề xuất và nhu cầu gốc (pegging); không lưu `Parent_Planned`; không lưu phiên bản BOM, MPS, thông số đã dùng trong lần chạy.

**Truy vấn.** Đề xuất không có liên kết nhu cầu gốc:

```sql
SELECT o.Planned_ID, o.Item_ID, o.Order_Type, o.Qty, o.Release_Date
FROM MRP_Planned_Order o
WHERE o.Status IN ('PLANNED', 'FIRM')
  AND o.Parent_Planned IS NULL
  AND NOT EXISTS (
      SELECT 1 FROM MRP_Demand d
      WHERE d.Item_ID = o.Item_ID AND d.Status = 'OPEN')
ORDER BY o.Qty DESC;
```

**Phòng tránh.** Giữ `Parent_Planned` và liên kết SO; lưu `Run_ID` cùng phiên bản BOM, MPS, thông số trong mỗi lần chạy; báo cáo phải bấm được từ tổng xuống mã và chứng từ.

## 3. Ai làm gì ở module nào

| Bẫy | Hoạch định | Kinh doanh | Kho | Sản xuất | Thu mua | Kế toán | Người phát hiện sớm nhất |
|---|---|---|---|---|---|---|---|
| Đếm đôi nhu cầu | ✅ sở hữu | ✅ kiểm tra dự báo | — | — | — | — | Hoạch định |
| Dự báo chỉnh sát ngày | ✅ sửa cách đo | ✅ chịu trách nhiệm số | — | — | — | — | Hoạch định |
| MPS không chốt | ✅ sở hữu | Đọc | — | ✅ xác nhận | — | — | Sản xuất |
| Không cân năng lực | ✅ tính | — | — | ✅ xác nhận năng lực | — | — | Điều độ |
| Chạy trên dữ liệu chưa chốt | ✅ sở hữu | — | ✅ ngừng nhập | ✅ ngừng báo cáo | — | — | Hoạch định |
| Thông số đặt một lần | ✅ sở hữu | — | Cung cấp thực tế | Xác nhận lead time SX | Xác nhận lead time mua | — | Hoạch định |
| Duyệt hàng loạt | ✅ sở hữu | — | — | — | ✅ duyệt theo hạn mức | ✅ duyệt theo giá trị | Kế toán |
| Ngoại lệ tồn đọng | ✅ giám sát | — | — | ✅ phần lệnh SX | ✅ phần PO | — | Hoạch định |
| Kế hoạch không thực thi | ✅ công bố | Đọc | Đọc | ✅ thực thi | ✅ thực thi | — | Sản xuất |
| Đo chỉ số tự khen | ✅ không tự chấm | ✅ | ✅ | ✅ | ✅ | ✅ đối chiếu | Kế toán |
| Báo cáo không hành động | ✅ chủ trì họp | ✅ | ✅ | ✅ | ✅ | ✅ | Ban điều hành |
| Mất truy vết chuỗi | ✅ sở hữu | — | — | — | — | — | Hoạch định |

**Ranh giới cốt lõi:** **người chạy kế hoạch không tự chấm điểm kế hoạch của mình**; **người duyệt PO khác người chạy MRP**; **số liệu chỉ số lấy từ hệ thống, không nhập tay**. Xem [Kiểm soát nội bộ & phân tách nhiệm vụ](../0-nen-tang/2010-kiem-soat-noi-bo-va-phan-tach-nhiem-vu.md).

## 4. Hạch toán

Các bẫy này **không tạo bút toán sai ngay**, nhưng đều dẫn tới hệ quả tài chính thật:

| Bẫy | Hệ quả tài chính | Xuất hiện ở đâu |
|---|---|---|
| Đếm đôi nhu cầu | Mua dư, tồn kho tăng | Bảng cân đối, dự phòng giảm giá |
| Dự báo chỉnh sát ngày | Tưởng dự báo tốt, không cải thiện gì; tiếp tục thiếu hàng | Chi phí giao gấp, mất doanh thu |
| MPS không chốt | Kế hoạch nhảy, setup lặp, chi phí sản xuất tăng | Giá thành, chênh lệch |
| Không cân năng lực | Tăng ca, giao gấp, phạt trễ | Giá thành, chi phí ngoài sản xuất |
| Chạy trên dữ liệu chưa chốt | Mua sai, hủy PO chịu phí | Chi phí mua |
| Thông số đặt một lần | Vốn chôn do tồn an toàn cao; hoặc trễ do lead time thấp | Bảng cân đối, doanh thu |
| Duyệt hàng loạt | Mua hàng không dùng, dự phòng giảm giá | Giá trị tồn kho |
| Ngoại lệ tồn đọng | Trả tiền cho hàng không cần, hoặc trễ giao | Chi phí mua, doanh thu |
| Kế hoạch không thực thi | Chi phí cơ hội, năng lực nhàn rỗi | Hiệu quả sử dụng tài sản |
| Đo chỉ số tự khen | Quyết định dựa trên số sai | Mọi quyết định đầu tư |
| Báo cáo không hành động | Vấn đề lặp lại, chi phí tích lũy | Toàn bộ báo cáo tài chính |
| Mất truy vết | Không quy được trách nhiệm, không cải tiến được | Chi phí ẩn |

Bút toán thật nằm ở [Hạch toán & tài khoản trung gian](../6-ke-toan/ke-toan-tong-hop/1000-hach-toan-va-tai-khoan-trung-gian.md); chỉ số đo ở [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md).

## 5. Triển khai tham chiếu ERP

:::caution
Các ô đánh dấu `*` chưa được xác minh trên hệ thống thật. Tên bảng, tên cột và tên màn hình thay đổi theo phiên bản và cấu hình; hãy đối chiếu trước khi đưa vào thiết kế. Xem [Cách đọc phần triển khai tham chiếu](../0-nen-tang/0000-cach-doc-tai-lieu.md).
:::

### A. Ánh xạ: công cụ phát hiện từng bẫy

| Bẫy | Oracle EBS R12 | Epicor ERP (E10.2) | SAP S/4HANA | Odoo |
|---|---|---|---|---|
| Đếm đôi nhu cầu | Forecast consumption trong plan options* | Forecast consumption trong MRP* | Consumption mode, planning strategy* | MPS + forecasted report* |
| Dự báo chỉnh sát ngày | Demantra accuracy, forecast comparison* | BAQ trên forecast và actual* | MP80, MPBT* | Báo cáo tùy biến* |
| MPS không chốt | Plan names, snapshot* | Snapshot MPS* | Version MPS* | Không có chuẩn* |
| Không cân năng lực | ASCP capacity plan* | APS capacity* | CM01/CM21* | Báo cáo work center load* |
| Chạy trên dữ liệu chưa chốt | Concurrent program log, cut-off* | MRP log* | MRP log, job scheduling* | Scheduler log* |
| Thông số đặt một lần | Item attributes, planning exception* | Part Plant review* | `MARC` review, MD06* | Reordering rule review* |
| Duyệt hàng loạt | Approval hierarchy, workflow* | PO approval* | Release strategy* | Tùy biến* |
| Ngoại lệ tồn đọng | Exception messages, `MRP_ITEM_EXCEPTIONS`* | Suggestion actions* | MD06 exception groups* | Không có chuẩn* |
| Kế hoạch không thực thi | Planner workbench, late order report* | Suggestions overdue* | MD04, MD06* | RFQ/MO nháp theo ngày* |
| Đo chỉ số tự khen | Report tùy biến, audit* | BAQ + dashboard* | Analytics, LIS* | Tùy biến* |
| Báo cáo không hành động | Ngoài ERP | Ngoài ERP | Ngoài ERP | Ngoài ERP |
| Mất truy vết | Pegging trong Planner Workbench* | Demand pegging* | Pegged requirements MD04* | Origin / source document* |

**Lưu ý chung:** không ERP nào tự phát hiện "kế hoạch không ai thực thi" hay "chỉ số tự khen mình" — đó là vấn đề quy trình. Hệ thống chỉ cung cấp dữ liệu để phát hiện; người phải đặt truy vấn, ngưỡng và người chịu trách nhiệm.

### B. Hệ thống tự xây: bảng kiểm soát dùng chung

Một bảng duy nhất ghi kết quả kiểm tra của tất cả bẫy, chạy theo lịch, có người nhận:

```sql
CREATE TABLE Plan_Health_Check (
    Check_ID      BIGINT IDENTITY PRIMARY KEY,
    Check_Code    VARCHAR(20) NOT NULL,         -- B01..B12 tương ứng bẫy
    Check_Name    NVARCHAR(200) NOT NULL,
    Check_SQL     NVARCHAR(MAX) NOT NULL,       -- câu truy vấn phát hiện
    Severity      VARCHAR(10) NOT NULL,         -- WARN | CRITICAL
    Owner_Role    VARCHAR(50) NOT NULL,
    Run_Frequency VARCHAR(10) NOT NULL,         -- DAILY | WEEKLY | MONTHLY
    Is_Active     BIT NOT NULL DEFAULT 1,
    Updated_At    DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    Updated_By    VARCHAR(50) NULL,
    CONSTRAINT CK_Health_Sev CHECK (Severity IN ('WARN','CRITICAL')),
    CONSTRAINT CK_Health_Freq CHECK (Run_Frequency IN ('DAILY','WEEKLY','MONTHLY'))
);

CREATE TABLE Plan_Health_Result (
    Result_ID     BIGINT IDENTITY PRIMARY KEY,
    Check_ID      BIGINT NOT NULL REFERENCES Plan_Health_Check(Check_ID),
    Run_At        DATETIME2 NOT NULL DEFAULT SYSDATETIME(),
    Row_Count     INT NOT NULL,
    Sample_Key    VARCHAR(100) NULL,            -- một khóa mẫu để truy ngược
    Status        VARCHAR(12) NOT NULL,         -- OPEN | ACKNOWLEDGED | RESOLVED
    Assigned_To   VARCHAR(50) NULL,
    Resolution_Note VARCHAR(400) NULL,
    CONSTRAINT CK_Health_Stat CHECK (Status IN ('OPEN','ACKNOWLEDGED','RESOLVED'))
);
```

Năm ràng buộc bắt buộc:

1. **Mỗi bẫy B01–B12 có đúng một dòng `Plan_Health_Check` đang hoạt động**, có `Check_SQL` chạy được và `Owner_Role`.
2. **`Severity = 'CRITICAL'` phải có người nhận trong 24 giờ**; quá hạn thì leo thang.
3. **`Row_Count > 0` với `Severity = 'CRITICAL'` chặn chốt kỳ kế hoạch** (nếu quy trình cho phép chặn).
4. **Mọi thay đổi `Check_SQL` phải ghi lịch sử** — nếu không, người ta sẽ sửa truy vấn để hết lỗi thay vì sửa dữ liệu.
5. **Kết quả kiểm tra không được xóa**; chỉ chuyển trạng thái.

### C. Truy vấn kiểm soát: bảng điều khiển sức khỏe kế hoạch

**Tổng hợp kết quả kiểm tra mới nhất theo mức nghiêm trọng:**

```sql
WITH Latest AS (
    SELECT r.Check_ID, MAX(r.Run_At) AS Last_Run
    FROM Plan_Health_Result r
    GROUP BY r.Check_ID
)
SELECT c.Check_Code, c.Check_Name, c.Severity, c.Owner_Role,
       r.Run_At, r.Row_Count, r.Status, r.Assigned_To
FROM Plan_Health_Check c
JOIN Latest l      ON l.Check_ID = c.Check_ID
JOIN Plan_Health_Result r ON r.Check_ID = c.Check_ID AND r.Run_At = l.Last_Run
WHERE c.Is_Active = 1
  AND r.Row_Count > 0
ORDER BY CASE c.Severity WHEN 'CRITICAL' THEN 1 ELSE 2 END, r.Row_Count DESC;
```

**Kiểm tra nghiêm trọng còn mở quá 24 giờ chưa có người nhận:**

```sql
SELECT c.Check_Code, c.Check_Name, r.Run_At, r.Row_Count, r.Assigned_To,
       DATEDIFF(HOUR, r.Run_At, SYSDATETIME()) AS Gio_Mo
FROM Plan_Health_Result r
JOIN Plan_Health_Check c ON c.Check_ID = r.Check_ID
WHERE c.Severity = 'CRITICAL'
  AND r.Status = 'OPEN'
  AND (r.Assigned_To IS NULL OR r.Run_At < DATEADD(HOUR, -24, SYSDATETIME()))
ORDER BY Gio_Mo DESC;
```

**Truy vấn kiểm tra đã bị sửa để "hết lỗi" (số dòng về 0 đột ngột sau khi đổi SQL):**

```sql
SELECT c.Check_Code, c.Check_Name, c.Updated_At, c.Updated_By,
       (SELECT TOP 1 r.Row_Count FROM Plan_Health_Result r
        WHERE r.Check_ID = c.Check_ID ORDER BY r.Run_At DESC) AS Row_Count_Gan_Nhat
FROM Plan_Health_Check c
WHERE c.Updated_At >= DATEADD(DAY, -30, SYSDATETIME())
ORDER BY c.Updated_At DESC;
```

## 6. Checklist phòng bẫy

| # | Việc phải có | Ai chịu trách nhiệm | Tần suất |
|---|---|---|---|
| 1 | Quy tắc tiêu hao dự báo được ghi tài liệu và áp dụng nhất quán | Hoạch định | Khi thiết lập, rà hằng quý |
| 2 | Đo dự báo theo lag bằng lead time, không dùng bản chỉnh sát ngày | Hoạch định | Hằng tháng |
| 3 | MPS có phiên bản DRAFT/APPROVED, người chốt khác người lập | Kế hoạch SX | Mỗi chu kỳ |
| 4 | RCCP trước khi chốt MPS, CRP trước khi phát hành lệnh | Kế hoạch SX | Mỗi chu kỳ |
| 5 | Khung giờ chốt dữ liệu trước khi chạy MRP, có thông báo | Hoạch định | Mỗi lần chạy |
| 6 | Lịch đối chiếu lead time, tồn an toàn, cỡ lô với thực tế | Hoạch định | Hằng quý |
| 7 | Rà soát đề xuất theo ngoại lệ; hạn mức phê duyệt PO | Hoạch định + Thu mua | Hằng tuần |
| 8 | Mỗi ngoại lệ có người nhận và hạn; leo thang khi quá hạn | Hoạch định | Hằng ngày |
| 9 | Công bố kế hoạch có phiên bản; đo tuân thủ kế hoạch | Kế hoạch SX | Hằng tuần |
| 10 | Chỉ số lấy từ hệ thống, chủ sở hữu khác người được lợi | Kế toán + Hoạch định | Hằng tháng |
| 11 | Mỗi chỉ số đỏ có hành động, người và hạn trong biên bản | Ban điều hành | Hằng tháng |
| 12 | Giữ pegging và phiên bản dữ liệu dùng trong mỗi lần chạy | Hoạch định | Mỗi lần chạy |
| 13 | Bảng `Plan_Health_Check` có đủ 12 kiểm tra, chạy theo lịch | IT / Hoạch định | Theo cấu hình |
| 14 | Kết quả kiểm tra nghiêm trọng được xem trong họp tuần | Hoạch định | Hằng tuần |
| 15 | Thay đổi truy vấn kiểm tra phải có lịch sử và người duyệt | IT | Mỗi lần đổi |

## Xem thêm

- [Tổng quan Kế hoạch](./0000-tong-quan-ke-hoach.md)
- [Thông số kế hoạch](./1000-thong-so-ke-hoach.md)
- [Dự báo & nhu cầu](./1010-du-bao-va-nhu-cau.md)
- [MRP: nổ BOM & nhu cầu ròng](./2000-mrp-no-bom-nhu-cau-rong.md)
- [Đề xuất mua & sản xuất](./2010-de-xuat-mua-va-san-xuat.md)
- [MPS & kế hoạch sản xuất theo tuần](./2030-mps-va-ke-hoach-san-xuat-tuan.md)
- [Kế hoạch năng lực & cân bằng tải](./2040-ke-hoach-nang-luc-va-can-bang-tai.md)
- [Báo cáo kế hoạch](./3000-bao-cao-ke-hoach.md)
- [S&OP & cân bằng cung cầu](./3010-s-op-va-can-bang-cung-cau.md)

<div align="center" style={{color: 'var(--ifm-color-primary)'}}>
  <strong>Chúc các bạn thành công và vui vẻ!</strong>
</div>
