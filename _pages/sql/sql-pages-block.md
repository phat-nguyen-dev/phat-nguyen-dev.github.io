---
title: "SQL Pages/Blocks"
permalink: /sql/sql-pages-blocks/
layout: single
sidebar:
  nav: docs
---

Như tiêu đề, trang này sẽ viết về Pages/Blocks của Database

# Pages/Blocks là gì?
Tưởng tượng bạn có một cuốn sổ danh bạ điện thoại, trong cuốn sổ đó bạn ghi mỗi dòng gồm tên: số điện thoại. Thì khi bạn muốn gọi điện cho một ai đó, bạn cần dò tìm Số điện thoại trong cuốn sổ đó. Bạn sẽ phải lật từng Trang để dò tìm Số điện thoại trong đó. Trong mỗi Trang có thể có một hoặc nhiều Số điện thoại, bạn phải dò trong một trang đó để tìm ra số điện thoại mình mong muốn. Nghĩa là, bạn phải tương tác với một Trang để tìm ra một Số điện thoại.

Thì trong Database cũng vậy, mỗi Record ở đây bạn có thể xem nó tương tự như một Số điện thoại, khi bạn ghi hay bạn dò tìm một Record, bạn đều phải tương tác với một Trang (Page). Một số Database sẽ gọi khác đi như là Block, nhưng về mặt ý nghĩa thì tương tự.

Tuỳ thuộc vào Database là OLTP hay OLAP mà có độ lớn nhỏ khác nhau. Thường OLAP sẽ có Page/Block kích thước mặc định lớn hơn.

Thí dụ:
- Một Page mặc định của PostgreSQL, SQL Server sẽ có kích thước là 8KB.
- Một Data Block của Oracle sẽ có kích thước mặc định là 8KB.
- Một Block của AWS Redshift sẽ có kích thước mặc định là 1MB.
