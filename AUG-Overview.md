Tài liệu này hướng dẫn cách sử dụng [giao diện Admin](hopcaquehuong.org/v3.1/admin) 

# Khuyến cáo

* Do nhu cầu chuyên biệt của người dùng. Tài liệu này được viết cho người Việt biết tiếng Pháp. Người dùng không cần hiểu biết nhiều về kỹ thuật. 
* Để ngắn gọn Tài liệu này sẽ dùng thuật ngữ "Chú" để đại diện cho "người dùng"

# Đăng Nhập

* Tất cả mọi người đều có thể sử dụng login/mot de passe comptes gmail để đăng nhập vào giao diện Admin.
* Nhưng người bình thường sẽ chỉ vào được ứng dụng **Admin en Lecture seule**. Chỉ có 1 số người dùng nhất định (như Chú) mới đăng nhập được vào ứng dụng **Admin Complete**.
* Giao diện **Admin en Lecture seule** hoàn toàn giống với giao diện **Admin Complete**. Nhưng En lecture seule, mỗi khi người dùng thực thi những lệnh Xóa, Sửa, Tạo bài viết.. Serveur sẽ rejecter với lỗi 401 - Operation non authorisé. Chỉ có Administrator thực sự (như Chú) mới có quyền thực thi những lệnh này.

# Giao diện Admin - Terminology

![Real admin UI](https://cloud.githubusercontent.com/assets/1638594/11527972/4503f1f2-98e4-11e5-9c60-fb89ffc4a7f1.png)

Typiquement, giao diện Admin sẽ có những thành phần như sau

![admin overview](https://cloud.githubusercontent.com/assets/1638594/10443438/91d21a0a-715b-11e5-894e-0448ab07994b.png)

* Khu vực **Tiroir** chứa nhiều thẻ: **Carte Répertoire** (viết tắt là **CR**)
* Khu vực **Bureau** sẽ thay đổi giao diện tùy theo **CR** mà Chú sélectionner. Bureau thường được chia làm 2 khu:
  * Phía trên là khu **Contenu du Répertoire** (viết tắt là **COR**)
  * Bên dưới là khu **Contenu du Fichier** (viết tắt là **COF**)
* **COR** chứa 1 danh sách các thẻ "Carte Fichier" (viết tắt là **CF**)
* Mỗi thẻ **CF** đại diện cho 1 fichier
* Mỗi thẻ **CR** đại diện cho 1 répertoire
  * Khi Chú bấm vào 1 thẻ **CR**, danh sách các fichier trong đó sẽ được hiển thị trong **COR**
  * Chú có 1 hộp dụng cụ **BOR** dùng để "upload fichier" tức là mang fichier từ máy Chú nhét vào trong **COR** này
* Khi chú bấm vào 1 **CF** nội dung của nó sẽ được hiển thị ở khu vực **COF**. 
  * Nếu khi bấm vào 1 **CF** mà không thấy gì hiển thị ở đây có nghĩa là fichier đó quá đặc biệt, máy không biết cách hiển thị
  * Nếu **CF** mà Chú bấm vào là 1 bài viết, hay 1 fichier text thì Chú có thể sửa nội dung nó trong **COF** rồi nhấn nút "Save" (sauvegarder).
  * Nếu **CF** mà Chú bấm vào là 1 ảnh, **COF** sẽ hiển thị ảnh đó với kích thước thật.
   
## Thẻ CF và CR
  
![Card](https://cloud.githubusercontent.com/assets/1638594/11528032/8ed2fa94-98e4-11e5-9e6c-af0243e9a499.png)
![Card Image](https://cloud.githubusercontent.com/assets/1638594/11535400/069e04f4-9914-11e5-9864-3a903d577845.png)
 
Thông thường trên 1 thẻ (CF hoặc CR), Chú có thể làm 3 opérations sau
 * Xóa - Xóa fichier hoặc répertoire mà thẻ này đại diện
 * Đổi tên - Đổi tên fichier hoặc répertoire mà thẻ này đại diện
 * Thăm - thăm bài viết trên trang Web, hoặc tải fichier về máy 

Những thẻ **CF** đại diện cho fichier image, ngoài hiển thị tên fichier, còn hiển thị thumbnail của ảnh

Có 1 số Fichier hay Répertoire không cho phép bất kỳ opérations nào, hoặc không cho phép Xóa hay Đổi tên, trong trường hợp đó các Nút bấm sẽ không hiện ra. Vậy sẽ có lúc Chú nhìn thấy những thẻ chỉ có 1 nút bấm: Ví dụ
 
![Card one button](https://cloud.githubusercontent.com/assets/1638594/11535445/393a640c-9914-11e5-8927-f4c409b1ebf8.png)

hoặc không có nút bấm nào:

![Card without button](https://cloud.githubusercontent.com/assets/1638594/11535489/6be2edde-9914-11e5-866a-9969c415bed9.png)
 
# Refresh lại trang Web

Mỗi khi thay đổi nội dung trang Web (Thêm/Sửa/Xóa bài viết, ảnh thành viên), để thấy được sự thay đổi trên trang Web chính, phải refresh lại trang Web 
* hoặc tắt trang Web đi rồi mở ra lại.
* hoặc nhấn **Ctrl+F5** để refresh lại trang Web.

# Quản lý Banner

Banner là tập hợp các Trang ảnh được hiển thị lần lượt trên Trang chủ.

* Bấm vào **CR** tên là `banner` trong **Tiroir**
* Chú có thể dùng **BOR** để đưa thêm ảnh banner vào trong répertoire `banner` này
* Sửa fichier `config.txt`, liệt kê ra tất cả các **trang ảnh**
  * Mỗi **trang ảnh** được ngăn cách bằng 1 dòng `--`
  * Mỗi **trang ảnh** được quyền chứa
    * 1 ảnh (images) - Chú phải viết đúng tên ảnh nhìn thấy trong **COR**
    * 1 tựa đề lớn (title)
    * 1 đoạn text nhỏ (body)
    * 1 nút bấm - link tới 1 bài viết hoặc 1 trang web khác.
  * Tất cả đều là optionel, 1 **trang ảnh** có khi chỉ cần chứa mỗi ảnh, không chứa thêm nội dung gì khác.
  
Ví dụ `config.txt`

```
image: madeleine.png
title: 23 Janvier 2016 à Eglise La Madeleine
body: Eglise La Madeleine, Rencontres internationales Chant choral de Paris, organisé par l’Association Music & Friends
post: 2009-08-04 Bai viet 04
--
image: japan.jpg
body: Xem bài viết Tiếng Nhật
post: 2009-08-03 Bai viet 03
--
image: piano.jpg
title: Mái nhà thứ hai
--
image: vtv4.jpg
title: Hợp Ca Quê Hương trên VTV4
post: https://www.youtube.com/watch?v=kcankBqI0kQ&feature=youtu.be&t=1h38m13s
--
image: buoi_tap.jpg
--
image: partition_bien_thuy.png
```
Ví dụ trên mô tả cấu hình của 6 **trang ảnh**, theo thứ tự từ trên xuống
- Trang 1 sẽ hiển thị đầy đủ các thành phần, khi visitor bấm nút, họ sẽ được đưa tới `Bài viết 04`
- Trang 2 chỉ hiển thị tựa đề lớn và nút bấm, khi visitor bấm nút, họ sẽ được đưa tới `Bài viết 03`
- Trang 3 chỉ hiển thị tựa đề lớn, không có nút bấm.
- Trang 4 hiển thị tựa đề lớn và nút bấm, khi visitor bấm nút, họ sẽ được đưa tới trang youtube
- Trang 5, và 6 chỉ hiển thị mỗi hình ảnh

**Xem thêm:** 
 * [Tiêu chuẩn ảnh Banner]
 * [Refresh lại trang Web]
 * [Commentaires cho `config.txt`]

# Quản lý ảnh Thành viên

* Bấm vào **CR** tên là `members` trong **Tiroir**
* Chú có thể dùng **BOR** để đưa thêm ảnh thành viên vào trong répertoire `members` này
* Sửa fichier `config.txt`, liệt kê ra tất cả các ảnh thành viên mà Chú muốn hiển thị trên trang web
  * Mỗi ảnh thành viên được ngăn cách bằng 1 dòng `--` 

Ví dụ `config.txt`

```
image: ngan-ha.jpg
--
image: tich-ky.jpg
--
image: phu-hiep.jpg
--
image: quynh-nga.jpg
```

* Ví dụ trên liệt kê 4 ảnh thành viên trên trang Web
* Chú cần bảo đảm tất cả những fichier ảnh liệt kê trong này đều tồn tại (nhìn thấy carte **CF** của ảnh trong **COR**)

**Xem thêm** 
 * [Tiêu chuẩn Ảnh thành viên]
 * [Refresh lại trang Web]
 * [Commentaires cho `config.txt`]

# Commentaires cho `config.txt`

`config.txt` trong Banner và ảnh Thành viên có thể chứa các đoạn commentaire nằm trong dấu ngoặc kép (accolades)

Ví dụ 1:
```
{Đây là configuration mục Ảnh Thành viên}
image: ngan-ha.jpg
--
{
image: tich-ky.jpg
--
image: phu-hiep.jpg
--
}
image: quynh-nga.jpg
```
Toàn bộ nội dung nằm trong accolades sẽ bị ignoré khi hệ thống xử lý. Như vậy, trong ví dụ trên, trang Web sẽ chỉ hiển thị 2 ảnh thành viên: `ngan-ha.jpg`, và `quynh-nga.jpg`

Ví dụ 2:
```
--
{Đây là configuration cho Banner}
image: japan.jpg
{body: Xem bài viết Tiếng Nhật
post: 2009-08-03 Bai viet 03}
{--
image: piano.jpg
title: Mái nhà thứ hai
--
image: vtv4.jpg
title: Hợp Ca Quê Hương trên VTV4
post: https://www.youtube.com/watch?v=kcankBqI0kQ&feature=youtu.be&t=1h38m13s
--
image: buoi_tap.jpg
}
```
trong Ví dụ trên, trang Web sẽ chỉ hiển thị 1 banner duy nhất với ảnh `japan.jpg`, không text, không button, vì toàn bộ nội dung còn lại đều nằm trong accolades và sẽ bị ignorés khi xử lý.

# Quản lý Bài viết

Xem thêm: [Tutoriel chuyển bài viết từ trang Web Cũ sang trang Web mới](https://github.com/duongphuhiep/hcqh/wiki/Migration) bằng cách tạo bài viết mới
  
## Cấu trúc bài viết
  
 * Trong **Tiroir** Phần lớn các **CR** là đại diện cho các bài viết, ngoại trừ 1 số **CR** đặc biệt như `banner`, `members`...
 * Như vậy mỗi Bài viết là 1 répertoire.
   * Tên của répertoire (ví dụ `2015-05-30 Bai viet so 1`) chính là **Identifiant của Bài viết**  gồm 2 phần 
     * [Date de publication]
     * [Tên bài viết]
   * Như vậy Chú có thể dùng nút "Đổi tên" trên thẻ **CR** để thay đổi ngày đăng bài và [Tên bài viết]
 * Mỗi répertoire bài viết sẽ chứa những fichiers sau:
     * `vi.md` (bắt buộc)
     * `en.md` (optionel)
     * `fr.md` (optionel)
     * các fichiers images sử dụng trong bài viết (optionel)
 * Mỗi bài viết bắt buộc phải có chứa fichier `vi.md`, đây chính là nội dung bài viết bằng Tiếng Việt, tất cả những fichiers khác đều là optionel. 
 
## Cấu trúc bản dịch

- 1 Bài viết có thể có 3 bản dịch khác nhau: `vi.md`, `fr.md`, `en.md` (bản dịch tiếng Việt `vi.md` là bắt buộc) 
- Mỗi bản dịch là 1 fichier text viết bằng format [Markdown]

Ví dụ đây là bản dịch`vi.md`

```
<!--
title: Tập học viết Markdown
author: Hiệp
-->

# Giới thiệu

Định dạng Markdown được nhiều Nhà văn, Nhà báo sử dụng khi viết bài, 
viết sách, và viết các báo cáo.. Thay vì sử dụng các công cụ truyền thống 
như Microsoft Word. Chỉ với 1 hộp soạn thảo cơ bản không định dạng, 
họ có thể viết bài bất cứ lúc nào
```

* Mỗi bản dịch có 1 **En-tête** bao bọc bởi `<!--` và `-->`
* Phần còn lại sẽ là nội dung của bản dịch [viết bằng Markdown][Markdown]
* Trong **En-tête** bắt buộc phải có:
    * Tiêu đề bài viết (`title`)
    * Tác giả (`author`)

    Đây là 2 thông tin sẽ được hiển thị trên trang web. 

## Tình trạng bản dịch  

- Ngoài `title` và  `author`, trên **En-tête** có thể chứa thông tin về Tình trạng bài viết (`status`). Ví dụ

```
<!--
title: Tập học viết Markdown
author: Hiệp
status: completed
-->
```

- `status` của bản dịch có thể là bất cứ gì: `completed`, `draft`, `hidden`, thậm chí là `cần Chú xem lại`, `chờ sửa lỗi chính tả` v.v..
- Trang web sẽ chỉ hiển thị những bản dịch có `status: completed` hoặc không có `status` trong **En-tête**
- Tuy nhiên visitor vẫn có thể xem được các bản dịch non-completed nếu biết link tới bản dịch đó. Trong trường hợp này, trang Web sẽ hiển thị 1 warning
- Như vậy cách ẩn đi 1 bản dịch mà không cần phải xóa nó đi là thay đổi `status` của nó thành cái gì đó khác với `completed` (`status: hidden` chẳng hạn). Một cách khác nữa là đổi tên bản dịch thêm '_' vào thành `_fr.md` cũng đem lại hiệu quả tương tự.

## Lựa chọn hiển thị `textAlign` và `centerImages`

**En-tête** có thể có 2 options giúp ta định dạng (format) bài viết
 * `textAlign`: có thể nhận các giá trị `left`, `right`, `center` ou `justify`. La valeur par défaut est `justify`
 * `centerImages` có thể nhận các giá trị `true`,`false`, `yes`, `no`. La valeur par défaut est `false`

Ví dụ:
```
<!--
title: ...
author: ...
textAlign: left
centerImages: true
-->
```
* Trong ví dụ trên, `textAlign: left` tức là **toàn bộ** text trong bài viết sẽ được căn lề trái. `centerImages: true` tức là tất cả hình ảnh sẽ được căn lề giữa.

* Khi `centerImages: true`, mỗi hình ảnh sẽ được hiển thị trên 1 paragraph riêng và được căn giữa (Nói cách khác, hệ thống sẽ không bao giờ hiển thị 2 hình cạnh nhau trên cùng 1 dòng, mà sẽ hiển thị mỗi hình sẽ trên 1 dòng riêng).

* Khi `textAlign: center`: toàn bộ bài viết (cả text và hình ảnh) đều sẽ được căn giữa. Không cần thiết phải chỉ định `centerImages: true`.
 
## Tên bài viết khác Tựa đề bài viết

Nhớ là **Tên bài viết** khác với **Tựa đề bài viết**:

* **Tên bài viết** nhập ở đây phải ngắn gọn và hơi liên quan đến nội dung bài viết. 
    * Mục đích chỉ để giúp ta xác định được bài viết dễ dàng hơn trong **Tiroir** giữa một rừng các bài viết khác. 
    * Không được sử dụng các ký tự đặc biệt hay các ký tự tiếng Việt có dấu cho **Tên bài viết**. 
    * **Tên bài viết** không bao giờ được hiển thị trên trang Web (thực ra vistor có thể thấy nó trong thanh địa chỉ của trình duyệt chứ không phải trên trang Web) 
* **Tựa đề bài viết** thì được định nghĩa trong **En-tête** các bản dịch như ở trên, mỗi bản dịch sẽ định 1 tựa đề khác nhau cho bài viết, đây mới là cái được hiển thị trên trang Web.

## Tạo bài viết mới
  
- Nhấn nút "New Post" trên **Navbar**, nhập [Tên bài viết].
- Nhập nội dung Tiếng Việt cho bài viết (dùng syntax [Markdown]).
- Lưu lại bài viết Bấm `Save` trong khu vực **COF**
- Có thể visiter ngay bài viết vừa tạo bằng nút visite trong **CR**
- Để bài viết được hiển thị trên trang Web, nhớ chỉnh lại trạng thái bài viết thành `status: completed` trên **En-tête** rôi bấm `Save`

## Thay đổi publication date hoặc [Tên bài viết]

- Dùng nút "Đổi tên" của **CR** đại diện cho Bài viết trong **Tiroir**
- Nhớ là publication date phải đúng format: Năm-Tháng-Ngày. Năm có 4 chữ số, Tháng và Ngày có 2 chữ số.
- [Tên bài viết] có thể là bất cứ gì nhưng không được dùng ký tự đặc biệt.

**Rất QUAN TRỌNG** Nhớ kỹ: 
 * Trước khi đổi tên thư mục bài viết phải đảm bảo bản dịch đã được "Save" (không thấy dòng chữ "Don't forget to save")
 * Sau khi đổi tên thư mục bài viết (tức [identifiant của bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt)), CẦN PHẢI: 
  * đi tới một bài viết khác rồi quay trở lại.
  * hoặc phải bấm Ctrl+F5 để refresh lại trang Admin, rồi select lại bài viết trong tiroir.

(Hiệp sẽ sửa lại ứng dụng Admin để trong tương lai không cần phải làm vậy)

Xem thêm: [Tutoriel đổi Publication Date của bài viết](https://github.com/duongphuhiep/hcqh/wiki/Migration#b%C6%B0%E1%BB%9Bc-5-s%E1%BB%ADa-date-de-publication)

## Xóa hoặc ẩn bài viết

- Dùng nút "Xóa" của **CR** đại diện cho Bài viết trong **Tiroir**
- Sẽ có 1 dialog de confirmation nhảy ra, hỏi lại "Bạn có chắc chắn muốn xóa không?"
- Nếu muốn ẩn bài viết, dùng nút "Đổi tên", thêm bất kỳ 1 ký tự nào đó (`_` chẳng hạn) vào trước [Identifiant của bài viết]
Ví dụ đổi identifiant `2015-04-29 Hat choisy` thành `_2015-04-29 Hat choisy` là bài viết sẽ bị ẩn đi 

## Chèn hình ảnh vào bản dịch

Bước 1: upload hình ảnh vào **COR** của bài viết, nên đổi lại tên fichier thành cái gì đó dễ nhớ dễ viết.

Bước 2: chèn ảnh vào bản dịch với cú pháp sau. Syntax:

```
![](anh-chup.jpg)
```

Ví dụ trong `vi.md`
```
<!--
title: Sinh nhật Hợp Ca 6 tuổi
author: Hiệp
-->
Ảnh sinh nhật hợp ca
 
![](sinh-nhat.jpg)
```

**Xem thêm**: format [Markdown], [Refresh lại trang Web]


# Sửa các đoạn text trên trang chủ

* Bấm vào mục `locales` trong **Tiroir**
* Sửa các fichier Từ điển (Dictionary) trong đó (nhớ bấm Save mỗi khi sửa xong)
* Mở trang Web hợp ca, hoặc nếu đã mở rồi thì Refresh lại trang Web (bấm Ctrl+F5) sẽ nhìn thấy thay đổi.

**Cảnh báo**: Không được Xóa hay đổi tên các fichier dictionaire trong này.

# Thay đổi giao diện trang Web

Trong 1 số dịp lễ tết hoặc đặc biệt ta có thể thay đổi giao diện trang Web một chút.
* Bấm vào mục `Themes` trong **Tiroir**
* Khu vực **Bureau** sẽ hiển thị danh sách các giao diện. Bấm `Apply` vào Giao diện muốn thay đổi
* Mở trang Web hợp ca, hoặc nếu đã mở rồi thì Refresh lại trang Web (bấm Ctrl+F5) sẽ nhìn thấy giao diện mới.

# Theo dõi hoạt động trang Web

Trang Web dùng Google Analytics để ghi lại thông tin các hoạt động. Chú sẽ biết được trong một ngày (hay một tháng), có bao nhiều người thăm trang Web, từ thành phố nào, sử dụng thiết bị nào (Máy tính, Tablet, Smartphone..), và nhiều tham số khác.

1. Chú đăng nhập vào [analytics.google.com](https://analytics.google.com). Ngay sau khi đăng nhập Chú sẽ thấy rất nhiều thông tin về trang Web. (Login và mot de passe chính là hòm thư gmail của Chú)

2. Hiệp đã chia sẻ cho Chú 1 trang "dashboard" chứa những thông tin quan trọng nhất về hoạt động trang web. Để xem được nó, bấm vào khu khoanh màu đó trong hình. Chú có thể chọn xem các periode khác nhau ở khu khoanh vòng xanh trong hình.

![Google Analytics](https://cloud.githubusercontent.com/assets/1638594/10524065/dae11e02-737d-11e5-993b-f1e801432d8a.png)

# Một số "bệnh" của ứng dụng Admin

Sau đây là 1 số "bệnh" của giao diện admin và cách khắc phục
 - Ứng dụng Admin không chạy trên Internet Explorer (chỉ chạy trên Firefox và Google Chrome).
 - Sau khi đổi [tên Thư mục Bài viết (hay identifiant bài viết)](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt), không được viết bài ngay lập tức, vì sẽ không thể lưu lại được nội dung bài viết.  
   Khắc phục: **Ctrl+F5** (hoặc chuyển qua bài viết khác, rồi quay trở lại). Xem thêm [Đổi tên và ngày tháng của bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#thay-%C4%91%E1%BB%95i-publication-date-ho%E1%BA%B7c-t%C3%AAn-b%C3%A0i-vi%E1%BA%BFt),



[Tiêu chuẩn Ảnh thành viên]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality-(vn)#ti%C3%AAu-chu%E1%BA%A9n-%E1%BA%A2nh-th%C3%A0nh-vi%C3%AAn
[Tiêu chuẩn ảnh Banner]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality-(vn)#ti%C3%AAu-chu%E1%BA%A9n-%E1%BA%A3nh-banner
[Tiêu chuẩn hình ảnh khi đưa lên trên trang Web]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality-(vn)#ti%C3%AAu-chu%E1%BA%A9n-h%C3%ACnh-%E1%BA%A3nh-khi-%C4%91%C6%B0a-l%C3%AAn-tr%C3%AAn-trang-web
[Công cụ tối ưu hóa ảnh]: https://github.com/duongphuhiep/hcqh/wiki/Images-Optimize-Tools-(vn)#th%E1%BA%BF-n%C3%A0o-l%C3%A0-t%E1%BB%91i-%C6%B0u-hay-n%C3%A9n-%E1%BA%A2nh
[Tên bài viết]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#t%C3%AAn-b%C3%A0i-vi%E1%BA%BFt-kh%C3%A1c-t%E1%BB%B1a-%C4%91%E1%BB%81-b%C3%A0i-vi%E1%BA%BFt
[Identifiant của bài viết]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt
[Markdown]: https://github.com/duongphuhiep/hcqh/wiki/Mardown-(vn)
[Date de publication]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#thay-%C4%91%E1%BB%95i-publication-date-ho%E1%BA%B7c-t%C3%AAn-b%C3%A0i-vi%E1%BA%BFt
[Refresh lại trang Web]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#refresh-l%E1%BA%A1i-trang-web
[Commentaires cho `config.txt`]: https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#commentaires-cho-configtxt