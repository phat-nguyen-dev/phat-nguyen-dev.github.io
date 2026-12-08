---
title: "Fact, Dimension Table, Star Schema và 4 bước thiết kế mô hình dữ liệu đa chiều"
date: 2026-12-08
last_modified_at: 2026-12-08
show_date: true
permalink: /data-warehouse/fact-dimension/
layout: single
sidebar:
  nav: docs
---

Có nhiều cách thiết kế mô hình dữ liệu cho Data Warehouse. Một trong những cách phổ biến là Star Schema của Kimball. Có những cách khác như Snowflake Schema hay Data Vault, nhưng bài viết này sẽ không tập trung vào điều đó.

Để hiểu về Star Schema, trước tiên mình sẽ nói về Fact Table, Dimension Table.

# Fact Table là gì và Dimension Table là gì?
Fact Table là bảng để ghi nhận lại các sự kiện đã diễn ra, thí dụ như bán hàng, khách hàng gọi điện hay nhập hàng hoá. Mỗi một record của Fact Table ghi nhận lại một lần sự kiện diễn ra. Thí dụ như, mình bán được một cốc cà phê, thì cái sự kiện một lần bán hàng đó, sẽ được ghi nhận lại thành một record trong Fact Table. Fact Table chứa những giá trị số có thể sử dụng trong thống kê và khoá ngoại đến các Dimension Table (cần phân biệt giá trị số có thể sử dụng trong thống kê với giá trị số không có ý nghĩa như số điện thoại, không ai lấy trung bình hay tổng của số điện thoại để thống kê cả).

Dimension Table là bảng dùng để ghi nhận lại các thông tin bổ trợ cho bảng Fact, các thông tin trong Dimension Table sẽ giúp trả lời các câu hỏi 5W1H:
1. Who? Sự kiện có mặt những ai? (khách hàng, nhân viên)
2. What? Đối tượng của sự kiện? (sản phẩm, dịch vụ)
3. Where? Sự kiện diễn ra ở đâu? (cửa hàng, khu vực)
4. When? Thời điểm diễn ra sự kiện? (ngày, giờ)
5. Why? Vì sao có sự kiện này? (khuyến mãi)
6. How? Cách thức sự kiện diễn ra? (tại quầy, online)

# Star Schema
Star Schema là một cách tổ chức dữ liệu đơn giản cho Data Warehouse, giúp dễ dàng phục vụ cho việc báo cáo và phân tích. Có một Fact Table làm table chính và các Dimension Table xung quanh bổ trợ, tạo thành hình giống như ngôi sao

<figure style="width: 400px" class="align-center">
  <img src="{{ '/assets/images/data_warehouse/star-schema.png' | relative_url }}" alt="Star Schema">
  <figcaption style="width: 100%; text-align: center;">Star Schema</figcaption>
</figure>

<!-- 
Chèn ảnh như này
![]({{ '/assets/images/data_warehouse/star-schema.png' | relative_url }}){: style="width: 50%;" .align-center }  
-->

---

Cảm ơn bạn đã đọc đến cuối bài viết. Hẹn gặp lại trong những bài viết tiếp theo!

Nguồn mà mình sử dụng để tham khảo:

[Dimensional Modeling Technique - Kimball Group](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)

[Design phase - IBM IBM InfoSphere Data Architect](https://www.ibm.com/docs/en/ida/9.2.x?topic=flow-design-phase)