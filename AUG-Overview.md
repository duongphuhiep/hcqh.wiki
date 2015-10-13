# Khuyến cáo

* Do nhu cầu chuyên biệt của người dùng. Tài liệu này được viết cho người Việt biết tiếng Pháp. Người dùng không cần hiểu biết nhiều về kỹ thuật. 
* Để ngắn gọn Tài liệu này sẽ dùng thuật ngữ "Chú" để đại diện cho "người dùng"

# Đăng Nhập

* Bất kỳ người nào có hòm thư gmail đều có thể đăng nhập vào ứng dụng **Admin en Lecture seule**. Chỉ có 1 số người dùng nhất định (như Chú) mới đăng nhập được vào ứng dụng **Admin Complete**.
* Giao diện **Admin en Lecture seule** hoàn toàn giống với giao diện **Admin Complete**. Nhưng En lecture seule, mỗi khi người dùng thực thi những lệnh Xóa, Sửa, Tạo bài viết.. Serveur sẽ rejecter với lỗi 401 - Operation non authorisé. Chỉ có Administrator thực sự (như Chú) mới có quyền thực thi những lệnh này.

# Giao diện Admin - Terminology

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
  
 ![Card](https://cloud.githubusercontent.com/assets/1638594/10444267/dc7f4cae-7164-11e5-8e2a-ad77b07f2dc8.png)
 
Thông thường trên 1 thẻ (CF hoặc CR), Chú có thể làm 3 opérations sau
 * Xóa - Xóa fichier hoặc répertoire mà thẻ này đại diện
 * Đổi tên - Đổi tên fichier hoặc répertoire mà thẻ này đại diện
 * Thăm - thăm bài viết trên trang Web, hoặc tải fichier về máy 

Những thẻ **CF** đại diện cho fichier image, ngoài hiển thị tên fichier, còn hiển thị thumbnail của ảnh

Có 1 số Fichier hay Répertoire không cho phép bất kỳ opérations nào, hoặc không cho phép Xóa hay Đổi tên, trong trường hợp đó các Nút bấm sẽ không hiện ra. Vậy sẽ có lúc Chú nhìn thấy những thẻ chỉ có 1 nút bấm hoặc không có nút bấm nào.

**Yêu cầu:** Chú cần thuộc hết tên gọi các éléments ở trên và có thể chỉ được chúng trên giao diện quản trị
 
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

**Xem thêm:** [Tiêu chuẩn ảnh Banner]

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

**Xem thêm** [Tiêu chuẩn Ảnh thành viên]
 
# Quản lý Bài viết
  
## Cấu trúc bài viết
  
 * Trong **Tiroir** Phần lớn các **CR** là đại diện cho các bài viết, ngoại trừ 1 số **CR** đặc biệt như `banner`, `members`...
 * Như vậy mỗi bài viết là 1 répertoire.
   * Tên của répertoire chính là Identifiant của bài viết (ví dụ `2015-05-30 Bai viet so 1`) gồm 2 phần 
     * Date de publié (Ngày đăng bài)
     * Tên bài viết (optionel)
   * Như vậy Chú có thể dùng nút Đổi tên trên thẻ **CR** để thay đổi ngày đăng bài và tên bài viết
 * Mỗi répertoire bài viết sẽ chứa những fichiers sau:
   * `vi.md` (bắt buộc)
   * `en.md` (optionel)
   * `fr.md` (optionel)
   * các fichiers image sử dụng trong bài viết (optionel)
 * Mỗi bài viết bắt buộc phải có chứa fichier `vi.md` chính là nội dung bài viết bằng Tiếng Việt, tất cả những fichiers khác đều là optionel. 

**Xem thêm:** [Tiêu chuẩn hình ảnh khi đưa lên trên trang Web]

[Tiêu chuẩn Ảnh thành viên]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality---vn#ti%C3%AAu-chu%E1%BA%A9n-%E1%BA%A2nh-th%C3%A0nh-vi%C3%AAn
[Tiêu chuẩn ảnh Banner]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality---vn#ti%C3%AAu-chu%E1%BA%A9n-%E1%BA%A3nh-banner
[Tiêu chuẩn hình ảnh khi đưa lên trên trang Web]: https://github.com/duongphuhiep/hcqh/wiki/Image-Quality-(vn)#ti%C3%AAu-chu%E1%BA%A9n-h%C3%ACnh-%E1%BA%A3nh-khi-%C4%91%C6%B0a-l%C3%AAn-tr%C3%AAn-trang-web
[Công cụ tối ưu hóa ảnh]: https://github.com/duongphuhiep/hcqh/wiki/Images-Optimize-Tools-(vn)#th%E1%BA%BF-n%C3%A0o-l%C3%A0-t%E1%BB%91i-%C6%B0u-hay-n%C3%A9n-%E1%BA%A2nh