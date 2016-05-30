Markdown là kiểu format tài liệu giản lược, hướng người viết chú trọng vào nội dung text của bài viết. Chỉ hỗ trợ 1 vài phương tiện sơ đẳng để viết chữ nghiêng chữ đậm, chèn hình ảnh.. bằng cú pháp (syntax) gọn nhẹ.

Tất cả tài liệu trong Wiki này đều được viết bằng Markdown (xem cột mục lục bên phải). Hình thức chỉ "vừa đủ đẹp", nhưng dễ đọc, đặt trọng tâm vào nội dung.

**Tài liệu này trình bày 1 vài cú pháp Markdown cơ bản, vừa đủ cho việc viết bài cho trang Web.**

# Các tiêu đề lớn trong bài viết

```
# Title
## Sub title
### Sub sub title
```
Nhớ là sau dấu `#` (sharp) phải có 1 dấu cách (space)

# Xuống dòng (line break)
```
Kết thúc dòng với 2 dấu cách _ _  
Thì nội dung sau sẽ được xuống dòng
 
Nếu không thì nội dung sau 
sẽ luôn cùng dòng với nội dung trước 
```

# Chữ nghiêng, chữ đậm
```
**Chữ đậm được bao bọc bởi 2 dấu sao**
*Chữ nghiêng được bao bọc bởi 1 dấu sao*
```
# Chèn hình ảnh
```
![](abc.png)
```
hoặc
```
![Caption mô tả về hình ảnh](abc.jpg)
```

Chú ý: hình ảnh phải tồn tại trong cùng répertoire với bài viết (Chú phải nhìn thấy được nó trong khu vực **COR** của bài viết)

Ta có thể chèn bất cứ hình ảnh nào ở bên ngoài trang Web vào bài viết. Ví dụ
```
Ảnh này từ 1 trang web nào đó 
![Mẫu đàn Piano](http://www.steinway.com/images/piano-model/GP215EP.png)

Ảnh này lấy trên facebook 
![Tết Baltar](https://scontent-cdg2-1.xx.fbcdn.net/hphotos-xfa1/t31.0-8/10974410_584848218284692_7547637332320388673_o.jpg)
```
**Xem thêm**: [Yêu cầu chất lượng hình ảnh](https://github.com/duongphuhiep/hcqh/wiki/Image-Quality-(vn))

# Chèn link tới 1 bài viết khác hoặc 1 trang khác
 
Cú pháp chèn link, rất giống cú pháp chèn hình ảnh ở trên, chỉ không có dấu chấm than "!"

Ví dụ:
```
[Bài viết về Choisy](#post/2015-02-26%20Hat%20voi%20Choisy)

[Trang youtube](http://www.youtube.com)
```

## Chèn Link tới bài viết khác

Ta lần lượt gõ như sau vào bài viết để chèn link: 

 1) Mở "ngoặc vuông", gõ "nhãn" (label) của link, đóng ngoặc vuông
```
[Bài viết về Choisy]
```
 2) tiếp theo mở "ngoặc đơn", gõ chữ "`#post/`" kèm theo [identifiant] của bài viết cần link tới, đóng ngoặc đơn
```
[Bài viết về Choisy](#post/2015-02-26 Hat voi Choisy)
```
 3) Thay thế tất cả các "dấu cách" trong [identifiant] của bài viết thành "chữ" `%20`
```
[Bài viết về Choisy](#post/2015-02-26%20Hat%20voi%20Choisy)
```
Như vậy là Chú đã chèn được link tới bài viết `2015-02-26 Hat voi Choisy` vào bài viết hiện tại

Ví dụ khác:
```
Các bạn có thể đọc bài viết khác [ở đây](#post/2015-11-26%20Bieu%20dien%o%Rouen)
```
Trong ví dụ trên chữ `ở đây` sẽ biến thành link tới bài viết có [identifiant] là `2015-11-26 Bieu dien o Rouen`  

## Chèn Link tới 1 trang khác bên ngoài
```
Các bạn có thể nghe nhiều nhạc hay trên [trang này](https://www.youtube.com/)
```
Trong ví dụ trên chữ `trang này` sẽ biến thành link mà khi visitor bấm vào sẽ được chuyển đến trang `youtube.com`

# Nhúng video youtube

Ta có thể nhúng 1 đoạn video youtube vào bài viết:

Vào đoạn video trên youtube, bấm `Share`, `Embed` rồi copy nội dung màu vàng vào bài viết 

![image](https://cloud.githubusercontent.com/assets/1638594/10461767/53f8b416-71db-11e5-94cf-b2d8ef8c4785.png)

Ví dụ:

```
<!--
title: Tết Unesco
author: Hiệp
-->

Đây là đoạn video Giai điệu tổ quốc với solist Đậu Tuấn 

<iframe width="560" height="315" src="https://www.youtube.com/embed/uH-5wAqspDg" frameborder="0" allowfullscreen></iframe>
```

Ta có thể ajuster lại kích thước đoạn video trong bài viết bằng cách sửa lại giá trị `width="560" height="315"`
 
# Nhúng 1 địa điểm trên google map

Ta có thể nhúng 1 địa điểm trên Google map vào bài viết
TODO

Làm tương tự như với chèn video youtube

# Hiển thị danh sách

Dùng dầu `*` và các dấu cách

Ví dụ:

```
danh sách đơn giản

* Soprano
* Alto
* Ténor
* Basse

hoặc danh sách phức tạp hơn

* Quê Hương
  * Nhạc trưởng Ngân Hà
  * Soprano
    * Hằng
    * Như
    * Thúy
  * Alto
    * Xuân Oanh
    * Catherine
  * Ténor
    * Đạt
    * Tuấn
  * Basse
    * Tích Kỳ
    * Pierre
* Choisy
  * Nhạc trưởng Laurent Boer
  * Soprano
  * Alto
  * Ténor
  * Basse 
```

[identifiant]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt
