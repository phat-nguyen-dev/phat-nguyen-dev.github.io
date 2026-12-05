---
title: "Database Pages/Blocks"
date: 2026-12-01
last_modified_at:
show_date: true
permalink: /database/pages-blocks/
layout: single
sidebar:
  nav: docs
---

Như tiêu đề, trang này sẽ viết về Pages/Blocks của Database

# 1. Pages/Blocks là gì?
Tưởng tượng bạn có một cuốn sổ danh bạ điện thoại, trong cuốn sổ đó bạn ghi mỗi dòng gồm tên: số điện thoại. Thì khi bạn muốn gọi điện cho một ai đó, bạn cần dò tìm Số điện thoại trong cuốn sổ đó. Bạn sẽ phải lật từng Trang để dò tìm Số điện thoại trong đó. Trong mỗi Trang có thể có một hoặc nhiều Số điện thoại, bạn phải dò trong một trang đó để tìm ra số điện thoại mình mong muốn. Nghĩa là, bạn phải tương tác với một Trang để tìm ra một Số điện thoại.

Thì trong Database cũng vậy, mỗi Record ở đây bạn có thể xem nó tương tự như một Số điện thoại, khi bạn ghi hay bạn dò tìm một Record, bạn đều phải tương tác với một Trang (Page). Một số Database sẽ gọi khác đi như là Block, nhưng về mặt ý nghĩa thì tương tự.

## Vì sao Database không tổ chức theo từng record mà theo Page/Blocks?
Tưởng tượng có một cái nhà kho lớn, một anh công nhân vận chuyển hàng hoá ra vào kho. Nếu anh công nhân này sử dụng xe máy để vận chuyển lượng hàng hoá mỗi lần vận chuyển sẽ ít và tốn thời gian. Nếu như nhà kho này đóng gói các hàng hoá thành các container và anh công nhân sử dụng xe container để vận chuyển, hiệu suất sẽ cao hơn và thời gian vận chuyển ít hơn.

Ở trong kiến trúc máy tính cũng có một vấn đề tương tự.

Việc đọc dữ liệu từ Disk sẽ có chi phí nhất định, nếu Database phải đọc dữ liệu riêng lẻ từ Disk sẽ có rất nhiều chi phí I/O nhỏ, gây ảnh hưởng về vấn đề hiệu suất. Thay vào đó, Database tổ chức dữ liệu theo Pages (hoặc Blocks). Mỗi Page chứa nhiều record và là đơn vị nhỏ nhất Database tương tác để truy xuất dữ liệu.

Tuỳ thuộc vào Database là OLTP hay OLAP mà có độ lớn nhỏ khác nhau. Thường OLAP sẽ có Page/Block kích thước mặc định lớn hơn.

Thí dụ:
- Một Page mặc định của PostgreSQL, SQL Server sẽ có kích thước là 8KB.
- Một Block của Oracle sẽ có kích thước mặc định là 8KB.
- Một Block của AWS Redshift sẽ có kích thước mặc định là 1MB.


<!--
Page cuối cùng sẽ như này
01 · Concept
Page/Block là gì?
- Page và block là gì?
- Vì sao database không đọc/ghi từng record mà thường tổ chức I/O theo page/block?
- Page size là gì?
- Page, block, extent, segment khác nhau như thế nào?


02 · Internal structure
Page/Block bên trong trông như thế nào?
- Một page thường có những thành phần nào?
- Page header, data area, slot directory...
- Heap page, index page, overflow page...
- Cấu trúc page khác nhau giữa các database ra sao?


03 · Database exploration
Khám phá Page/Block trên từng database
- PostgreSQL: heap page, index page.
- MySQL/InnoDB: index page, clustered index, secondary index.
- SQL Server: data page, index page.
- Oracle: data block.


04 · Hands-on
Dùng query để soi Page/Block
- Query hoặc system view nào để xem page/block?
- Xem page metadata.
- Xem page chứa record nào.
- Thử insert/update/delete rồi quan sát page thay đổi thế nào.
-->