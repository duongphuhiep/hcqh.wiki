# Thế nào là tối ưu (hay nén) Ảnh?

Tối ưu ảnh là làm kích cỡ (taille) fichier ảnh bé lại, trong khi không làm thay đổi chất lượng và kích thước (dimension) hình ảnh. 

Thuật ngữ khác: Image omptimizing (Optimisation d'image), Image compression

Ví dụ:

2 ảnh này đều có cùng kích thước: Dimension = 100px x 100px

Đây là ảnh trước khi nén (la taille est 16.2 KB)

![recruit](https://cloud.githubusercontent.com/assets/1638594/10456475/d4a03f22-71c1-11e5-8d45-fc384c1699c6.png)

Đây là ảnh sau khi nén (la taille est 4.8 KB)

![recruit](https://cloud.githubusercontent.com/assets/1638594/10456327/1448872a-71c1-11e5-9dda-8f06d953c646.png)

* 2 ảnh trên nhìn không khác gì nhau, nhưng ảnh dưới "nhẹ" bằng 1/3 ảnh trên. 
* Ta sẽ sử dụng ảnh dưới cho trang Web, như vậy sẽ đẩy nhanh được tốc độ của trang Web.

Nếu vẫn tiếp tục nén, chất lượng hình ảnh sẽ bị dégradé: 

![recruit](https://cloud.githubusercontent.com/assets/1638594/10466212/5008a894-71f3-11e5-9f56-80cccc78e364.png)

Với những ảnh kích thước bé như ví dụ này thì tolérable, nhưng những ảnh kích cỡ lớn (như Banner) hoặc cỡ vừa như Ảnh thành viên thì không nên nén quá nhiều.

# Outils d'optimisation d'images

* Cách đơn giản và hiệu quả nhất để nén ảnh là convertir ảnh sang format JPG. Outils en ligne:

http://image.online-convert.com/convert-to-jpg

* Nếu ảnh đã ở sẵn format JPG thì không cần làm gì thêm.

# Phụ lục: nén ảnh PNG

Nếu có nhu cầu dùng ảnh format PNG thì có thể nén với những outils sau đây

* En ligne
  * https://tinypng.com/
  * http://www.imageoptimizer.net/Pages/Home.aspx

* Sous Windows
  * http://luci.criosweb.ro/riot/

Ngoại trừ 1 số ảnh đặc biệt mới dùng format PNG, tất cả các ảnh khác cho trang Web (banner, thành viên, bài viết), ta chỉ nên dùng format JPG.