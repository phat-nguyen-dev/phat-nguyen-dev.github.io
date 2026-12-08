---
title: "Slowly Changing Dimensions (SCDs)"
date: 2026-12-04
last_modified_at: 2026-12-05
show_date: true
permalink: /data-warehouse/slowly-changing-dimensions/
layout: single
sidebar:
  nav: docs
---

Tưởng tượng rằng một công ty du lịch muốn quảng cáo các chuyến đi của mình cho anh An, công ty này cần truy xuất vị trí của anh An trên cơ sở dữ liệu của mình để biết lộ trình di chuyển và xu hướng lựa chọn các địa điểm du lịch của anh ta. Vì thế công ty sẽ cần truy xuất vị trí của anh này ở hiện tại và ở cả quá khứ.

Công ty có thể lấy được bao nhiêu thông tin về vị trí của anh An, phụ thuộc vào cách công ty này áp dụng lưu trữ dữ liệu nơi ở anh này mỗi khi có thay đổi, và đó chính là Slowly Changing Dimensions (SCDs).

# Slowly Changing Dimensions (SCDs) là gì?
Slowly Changing Dimensions (SCDs) là cách để quản lý sự thay đổi của dữ liệu trong Data Warehouse.

# Các loại SCDs thông dụng
## 1. SCD type 0: Data cố định
Đây là những dữ liệu cố định, không thay đổi theo thời gian. Khi tạo bản ghi, bạn sẽ không cập nhật lại chúng.

Thí dụ: ngày tháng năm sinh, quê quán của một người.

## 2. SCD type 1: Lưu thông tin mới nhất
Khi có dữ liệu mới, sẽ ghi đè lên dữ liệu cũ.

Thí dụ: anh An cập nhật nơi ở hiện tại trên hệ thống là Hải Phòng thay cho Hà Nội cũ. Hệ thống xoá thông tin và không lưu lại Hà Nội, ghi nhận thông tin mới Hải Phòng.

Một số trường hợp dùng SCD type 1:
- Sửa lỗi đánh máy (Han Noi -> Ha Noi)
- Dữ liệu không cần truy xuất lịch sử

Trade off khi sử dụng SCD type 1:
- Không có thông tin lịch sử thay đổi của dữ liệu

## 3. SCD type 2: Tạo record mới mỗi lần cập nhật thông tin
Khi có dữ liệu mới, sẽ tạo một record mới để lưu lại, không xoá dữ liệu cũ.

Thí dụ: Hệ thống ghi nhận anh An cập nhật thông tin nơi ở hiện tại là Hải Phòng thay cho Hà Nội. Thông tin của anh An được ghi trên hệ thống như sau:

| PersonKey | PersonId | Name | Address   | Start_date | End_date   |
|-----------|----------|------|-----------|------------|------------|
| S101      | P001     | An   | Ha Noi    | 2020-01-01 | 2021-01-01 |
| S102      | P001     | An   | Hai Phong | 2021-01-02 | NULL       |

Thông tin của mỗi người sẽ có thêm các trường metadata như PersonKey (key tự tạo của hệ thống), Start_date và End_date để ghi nhận lại khoảng thời gian phiên bản dữ liệu có hiệu lực.

Trong một số trường hợp, để tiện cho việc xử lý dữ liệu, có thể tạo thêm một trường tên là Is_current để đánh dấu phiên bản dữ liệu hiện tại.

Một số trường hợp sử dụng SCD type 2:
- Truy xuất toàn bộ lịch sử thay đổi của dữ liệu để làm báo cáo (thí dụ: doanh thu công ty qua từng năm)

Trade off khi sử dụng SCD type 2:
- Quản lý nhiều bản ghi.
- Thiết kế phức tạp.
- Phải chú ý đến phiên bản dữ liệu khi query.

## 4. SCD type 3: Chỉ lưu dữ liệu cũ gần nhất
Khác với SCD type 2 là lưu tất cả lịch sử của dữ liệu, SCD type 3 chỉ tập trung lưu lại dữ liệu cũ gần nhất với thay đổi hiện tại.

Thí dụ: Thông tin của anh An trên hệ thống được lưu như sau

| PersonId | Name | Address   | Old_address |
|----------|------|-----------|-------------|
| P001     | An   | Ha Noi    | TPHCM       |

Sau khi cập nhật lại vị trí hiện tại của mình là Hải Phòng, thông tin của anh A trên hệ thống sẽ được lưu như sau:

| PersonId | Name | Address   | Old_address |
|----------|------|-----------|-------------|
| P001     | An   | Hai Phong | Ha Noi      |

Hệ thống chỉ lưu vị trí mới nhất và vị trí cũ gần nhất của anh An, lần lượt là Hải Phòng và Hà Nội, vị trí cũ hơn là TPHCM sẽ bị mất.

Dĩ nhiên tuỳ theo nhu cầu của hệ thống, kĩ sư có thể triển khai thêm các cột như Old_address2, Old_address3 để lưu thêm các dữ liệu cũ

Sử dụng SCD type 3 khi:
- Dữ liệu không thay đổi nhiều theo thời gian.
- Dữ liệu chỉ cần truy xuất lịch sử các phiên bản gần đây.

Trade off khi sử dụng SCD type 3:
- Không có toàn bộ lịch sử thay đổi của dữ liệu.

---

Cảm ơn bạn đã đọc đến cuối bài viết. Hẹn gặp lại trong những bài viết tiếp theo!

Nguồn mà mình sử dụng để tham khảo:

[Dimensional Modeling Technique - Kimball Group](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)