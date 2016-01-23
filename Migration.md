# Migration plan

|Người chuyển|Toàn bộ bài trong|Tình trạng|
|------------|------------------|----------|
|Linh (trinhtuanlinh91@gmail.com)|[Mục "Hồi Ký" Trang 2](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/2/)|xong|
|a Việt (quocvietle@gmail.com) |[Mục "Hồi Ký" Trang 4](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/4/)|xong|
|Quân* (hopcaquehuong@gmail.com)|[Mục "Hồi Ký" Trang 5](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/5/)|xong|
|Tuấn (tuancdp@gmail.com)|[Mục "Hồi Ký" Trang 6](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/6/)|xong|
|Dũng (ducdung.cu@gmail.com)|[Mục "Hồi Ký" Trang 7](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/7/)|xong|
|Nga (quynhnga.k59spt@gmail.com) |[Mục "Hồi Ký" Trang 8](http://hopcaquehuong.org/category/h%E1%BB%93i-ky/page/8/)|xong|
|Hồng Hà (micky08031982@gmail.com)|[Mục "Góc Hiểu Biết" Trang 1](http://hopcaquehuong.org/category/goc-hieu-biet/)|xong|
|Hồng Hà (micky08031982@gmail.com)|[Mục "Góc Hiểu Biết" Trang 2](http://hopcaquehuong.org/category/goc-hieu-biet/page/2/)|xong|
|Đợi người xung phong|[Mục "Góc Hiểu Biết" Trang 3](http://hopcaquehuong.org/category/goc-hieu-biet/page/2/)|xong|
|Đợi người xung phong|[Mục "Góc Hiểu Biết" Trang 4](http://hopcaquehuong.org/category/goc-hieu-biet/page/2/)|xong|

* Dead line: 2015-01-15
* Có thể rải rác 1 vài bài đã được import rồi. Vậy các bạn import bài nào nhớ kiểm tra trước xem có bị trùng không.

**Xin cảm ơn mọi người rất nhiều**

**Tips:** Hiệp thiết kế hệ thống mở hoàn toàn, kể cả mã nguồn. Thậm chí tất cả mọi người đều có thể truy cập vào [Trang Admin](http://hopcaquehuong.org/v3.1/admin) thông qua login / password của hòm thư gmail của họ. Nhưng chỉ những tài khoản gmail trên đây mới có "Write Permission" (được quyền Upload, Save, Rename...). những người khác khi login vào sẽ chỉ "read-only".

# Hướng dẫn chuyển bài viết từ trang Web V2 sang trang Web V3

Bắt buộc phải sử dụng [Firefox](https://www.mozilla.org/en-US/firefox/new/?product=firefox-3.6.8&os=osx%E2%8C%A9=en-US) hoặc [Google Chrome](https://www.google.com/chrome/browser/desktop/). Trang Web mới có chạy trên Internet Explorer, nhưng phần Admin của trang Web mới sẽ không chạy trên Internet Explorer. 

Ghi nhớ hoặc lưu vào Favorite của Chrome/Firefox một số đường link sau đây:

 - Địa chỉ trang Web cũ (V2): [hopcaquehuong.org](http://hopcaquehuong.org/)
 - Địa chỉ trang Web mới (V3): [hopcaquehuong.org/v3.1](http://hopcaquehuong.org/v3.1/)
 - Địa chỉ Admin trang Web (V3): [hopcaquehuong.org/v3.1/admin](http://hopcaquehuong.org/v3.1/admin)
 - Link tới tài liệu mà bạn đang đọc

## Bước 1) Mở bài viết cần import ở trang Web cũ ra 
Xem sơ qua nội dung. Chỉ cần để ý đến
 - Tiêu đề
 - Ngày viết bài (trong Ví dụ dưới ngày viết là mùng 6 tháng 12 năm 2012, tức `2012-12-06`)
 - Tác giả (ở Ví dụ dưới tác giả là `Tích kỳ`)
 
Ví dụ: 
Tutorial này sẽ chuyển [bài viết này](http://hopcaquehuong.org/2012/12/h%E1%BB%A3p-tac-v%E1%BB%9Bi-asso-van-canh-les-invalides-10nov2010/) sang [trang Web mới](http://hopcaquehuong.org/v3.1/#post/2012-12-06 Bao tang quan doi Phap)
![Bai viet sample](https://cloud.githubusercontent.com/assets/1638594/11768978/2ed73efa-a1dd-11e5-830c-def761de319f.png)

## Bước 2) Vào [Admin trang Web V3](http://hopcaquehuong.org/v3.1/admin) 
 * Mở 1 cửa sổ / hoặc 1 tab mới ra, vào [hopcaquehuong.org/v3.1/admin](http://hopcaquehuong.org/v3.1/admin)
 * Nếu bị hỏi login / password, thì sử dụng login / password hòm thư gmail . 

## Bước 3) Tạo bài viết mới 
 * Ở góc trên bên phải, bấm ![Create post](https://cloud.githubusercontent.com/assets/1638594/11768998/e3121098-a1dd-11e5-87fd-ca3b3a01b37d.png) 
 * Đặt tên cho bài viết: 
  * chọn 1 cái tên ngắn gọn hơi liên quan đến bài viết 
  * không viết tiếng Việt có dấu hoặc dùng các ký tự đặc biệt

Xem thêm: [Tên bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#t%C3%AAn-b%C3%A0i-vi%E1%BA%BFt-kh%C3%A1c-t%E1%BB%B1a-%C4%91%E1%BB%81-b%C3%A0i-vi%E1%BA%BFt)

![image](https://cloud.githubusercontent.com/assets/1638594/11769056/22f1c860-a1df-11e5-90d3-7ddd8b469930.png)

Sau khi bấm OK, thư mục bài viết sẽ hiện ra trong "tiroir" (bên trái) cùng với 1 fichier `vi.md` được pré-remplir với 1 số nội dung mặc định (par défaut). Fichier này sẽ chứa nội dung tiếng Việt của bài viết.

Nội dung mặc định này sẽ được sửa lại theo bài viết gốc (trên trang Web cũ) trong những bước tiếp theo 

![image](https://cloud.githubusercontent.com/assets/1638594/11769147/ade3210c-a1e0-11e5-960c-1fb76a5f52be.png)

## Bước 4) Chuyển nội dung bài viết trên trang cũ sang bài viết mới

### 4.1) Lưu lại tất cả hình ảnh của bài viết cũ về máy

Nếu bài viết không chứa hình ảnh có thể bỏ qua bước này.

- Phải chuột, "Enregistre image sous.."
- Đặt lại tên fichier image

**Lời khuyên:** Khi lưu hình về máy, nên đặt lại tên fichier image thành những tên đơn giản như `1.jpg`, `2.jpg`..
nếu có thể nghĩ ra những tên file ngắn gọn và có ý nghĩa liên quan tới nội dung tấm hình thì càng tốt. Không nên đặt những tên fichier dài và vô nghĩa, sẽ gây khó khăn trong những bước tiếp theo

![image](https://cloud.githubusercontent.com/assets/1638594/11769218/72a3c72a-a1e2-11e5-832e-f863f5f0bfcf.png)

**Tips:** Nên tạo ra 1 thư mục rỗng trên máy rồi lưu ảnh vào đó và lần lượt từ trên xuống dưới từ trái sang phải theo thứ tự và đánh số `1.jpg`, `2.jpg`.. để bước tiếp theo đưa hình lên trang Web mới và chèn hình vào bài viết được dễ dàng hơn, không bị nhầm lẫn hình nọ hình kia.

### 4.2) Upload tất cả hình ảnh lên trang Web mới

Nếu bài viết không chứa hình ảnh có thể bỏ qua bước này. 

Bài viết trên chứa 8 bức hình đã được lưu về máy Hiệp theo thứ tự từ trên xuống dưới, trái sang phải.

Để đưa chúng lên trang Web mới:
- Hoặc bấm "Choose Files" chọn cùng lúc 8 tấm hình
- Hoặc kéo thả chúng vào dải màu trắng "No file chosen"

![image](https://cloud.githubusercontent.com/assets/1638594/11769301/6fdba574-a1e4-11e5-902f-47e67ec154fd.png) 

### 4.3) Copie coller nội dung text từ bài viết cũ sang bài viết mới

 * Select toàn bộ nội dung bài viết cũ kể cả images (chỉ select body, không select title).
 * Copier / Coller vào bài viết vừa tạo

![image](https://cloud.githubusercontent.com/assets/1638594/11769417/fe97ecc6-a1e6-11e5-9f54-f0f5f0f43a43.png)

 * Sửa lại `title` và `author` trong bài viết mới (cũng copie / coller từ trang Web Cũ)
 * Bấm "Save" (nhớ bấm thường xuyên mỗi khi có thay đổi)

![image](https://cloud.githubusercontent.com/assets/1638594/11769462/e950d1f6-a1e7-11e5-96d0-7f5be8479662.png)

### 4.4) Chèn hình ảnh vào bài viết mới

Nếu bài viết không chứa hình ảnh có thể bỏ qua bước này. 

Lúc này bài viết chỉ chứa text, những vị trí đáng lẽ ra phải chứa hình ảnh thì bị thay thế
* hoặc thành những dòng rỗng (empty line)
* hoặc thành những chuỗi text vô nghĩa (trích từ những cái tên fichier vô nghĩa trước kia ra)

Chúng ta cần chèn lại các ảnh `1.jpg`, `2.jpg`.. vào bài viết sử dụng [syntax markdown](https://github.com/duongphuhiep/hcqh/wiki/Mardown-(vn)#ch%C3%A8n-h%C3%ACnh-%E1%BA%A3nh) như sau:

![image](https://cloud.githubusercontent.com/assets/1638594/11769580/1a499920-a1eb-11e5-8030-d0eda025dc30.png)

**Tips:** Trong [syntax mardown](https://github.com/duongphuhiep/hcqh/wiki/Mardown-(vn)) Mọi thứ đều nằm cùng một dòng, trừ khi dòng trước đó kết thúc bằng 2 dấu cách. Hoặc có 1 dòng trống (empty line) ngăn cách giữa 2 paragraphs

Nhớ bấm "Save" thường xuyên

### 4.5) Chỉnh chữ đậm, chữ nghiêng 

 * Trong bài viết cũ có một số chỗ in đậm, in nghiêng.
 * Nếu thực sự những chỗ in đậm in nghiêng đó có nội dung nhấn mạnh thì ta sẽ áp lên bài viết mới dùng [syntax markdown](https://github.com/duongphuhiep/hcqh/wiki/Mardown-(vn)#xu%E1%BB%91ng-d%C3%B2ng-line-break)
 * Ở bước này, các bạn tùy cơ ứng biến. Các bạn không cần thiết phải format cho giống y hệt bài viết gốc. Miễn sao nhìn tổng thể Bài viết "đẹp bình thường là đủ". 
* Hiệp không hướng dẫn các bạn cách căn lề giữa, cứ để mặc lề bên trái hết..

```
**Chữ đậm được bao bọc bởi 2 dấu sao**
*Chữ nghiêng được bao bọc bởi 1 dấu sao*
```

Các bạn tùy ý dùng [syntax markdown](https://github.com/duongphuhiep/hcqh/wiki/Mardown-(vn)) format lại bài viết cho hợp lý, không cần máy móc theo nguyên bản cũ...

## Xem thử kết quả

Bất cứ lúc nào bạn cũng có thể xem (preview) được Bài viết trên trang Web chính 
 * Đừng quên "Save" trước đó
 * Bấm nút "visit" sẽ mở ra một tab mới chính là bài viết của bạn

![image](https://cloud.githubusercontent.com/assets/1638594/11769717/ec87defe-a1ed-11e5-990e-26c12727993f.png)

Trong trường hợp bài viết đã được mở sẵn ra, có thể bấm Ctrl+F5 để refresh lại, trừ khi bạn đổi tên thư mục bài viết.

Xem thêm: Thư mục bài viết hay [identifiant bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt)

## Bước 5) Sửa date de publication

**Quan trọng:** Nhớ "Save" trước khi bắt đầu bước này (không được để dòng chữ "Don't forget to Save" hiện ra)

Bài viết cũ được viết vào mùng 6 tháng 12 năm 2012, tức `2012-12-06`, nhưng khi tạo bài viết trên trang Web mới, nó sẽ lấy *date de publication par défaut* là ngày hôm nay.

Chúng ta sẽ dùng nút "Rename" (để đổi lại) ngày này:

![image](https://cloud.githubusercontent.com/assets/1638594/11769786/a769f4c2-a1ef-11e5-832d-12ee1f7facbd.png)

Chú ý: Date publication phải có độ dài đúng 10 caractères, respecter le format `AAAA-MM-JJ`

![image](https://cloud.githubusercontent.com/assets/1638594/11769801/10cb0e2e-a1f0-11e5-9f2b-2cc2a0d6b5ef.png)

Sau khi đổi tên xong
 * Hoặc nhấn Ctrl+F5. 
 * Hoặc đi tới thư mục khác rồi quay trở lại.

**Rất QUAN TRỌNG** Nhớ kỹ: Sau mỗi lần đổi tên thư mục bài viết cần phải: 
 * đi tới một bài viết khác rồi quay trở lại
 * hoặc phải bấm Ctrl+F5 để refresh lại trang Admin, rồi select lại bài viết trong tiroir 

(Hiệp sẽ sửa lại ứng dụng Admin để trong tương lai không cần phải làm vậy)

Xem thêm: 
 * [Tên thư mục bài viết tức là identifiant bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#c%E1%BA%A5u-tr%C3%BAc-b%C3%A0i-vi%E1%BA%BFt)
 * [Cách đổi identifiant bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#thay-%C4%91%E1%BB%95i-publication-date-ho%E1%BA%B7c-t%C3%AAn-b%C3%A0i-vi%E1%BA%BFt)

## Bước 6) Sửa status cuả bài viết

Lúc này bài viết đã hình thành, nhưng ở dạng nháp nên bị ẩn đi, bạn là người duy nhất biết được link tới bài viết.

Chúng ta sẽ sửa lại status của nó thành "completed" để bài viết visible trong danh sách bài viết của trang Web

![image](https://cloud.githubusercontent.com/assets/1638594/11770580/820b1c34-a202-11e5-92be-b94c0a5653d3.png)

Xem thêm: [Status của bài viết](https://github.com/duongphuhiep/hcqh/wiki/AUG-Overview#t%C3%ACnh-tr%E1%BA%A1ng-b%E1%BA%A3n-d%E1%BB%8Bch)

**Tips:** 

Để tiết kiệm thời gian có thể làm Bước 6 trước Bước 5 (Tức là gộp chung bước 4 và bước 6, khi chỉnh 'title' ở bước 4 thì nhân thể chỉnh luôn 'status' thành 'completed'). 

Nhưng về nguyên tắc chỉ khi bài viết đã "hoàn hảo" thì ta mới đổi status của nó thành "completed" (Tức là chưng ra publique cho mọi người xem). 

Nếu làm bước 6 trước bước 5 tức là ta để bài viết ra publique trước khi sửa *Date de publication* về ngày đúng của nó.. Nhưng không sao vì hiện nay trang Web mới vẫn chưa có visitor.