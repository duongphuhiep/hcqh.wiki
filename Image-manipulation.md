Redimensionner et Recadrage d'image avec [Inkscape](https://inkscape.org/fr/)

Dans ce tutorial, on va créer une image Banner 1920 x 600 à partir d'une grande image de haut qualité.

# 1) Ouvrir une image

Drag et drop d'image dans Inkscape, select Embed

![image](https://cloud.githubusercontent.com/assets/1638594/11187045/068a2e98-8c85-11e5-89d0-87805a486d51.png)

# 2) Vérifier la dimension d'image

Selectionner l'image, on va voir la dimension est 3504 x 2336. Elle est plus grand que 1920 x 600, donc cet image est qualifié d'être "banner". Si elle est plus petit, on ne doit pas l'agrandir. L'agrandissmenet va saturer la qualité d'image.

![image](https://cloud.githubusercontent.com/assets/1638594/11187114/64ad9000-8c85-11e5-8cd4-79d59cb86835.png)

# 3) Redimensionner d'image

Le largeur 3504 px est trop grand, on va réduir le largeur à 1920 en gardant la proportion d'image.

* Click sur la vérouille de proportion d'image et entrer le largeur désiré: 1920 

![image](https://cloud.githubusercontent.com/assets/1638594/11187660/84f32bfc-8c87-11e5-9d8f-1f137c817904.png)

* puis tap "Entrer", le hauteur va changer automatiquement

![image](https://cloud.githubusercontent.com/assets/1638594/11187716/c39e27a8-8c87-11e5-8fb4-a8d40aa6962c.png)

# 4) Encadrer d'image

## 4.1) tracer un rectangle 1920 x 600, 

Selectionner un couleur (par example rouge) avec transparent, alors on peut voir le contenu derrière le rectangle 

![image](https://cloud.githubusercontent.com/assets/1638594/11187949/df6ddd92-8c88-11e5-8706-4e26aa197a67.png)

## 4.2) déplacer le rectangle sur la zone d'image souhaité

Le rectangle doit bien aligner avec l'image:
* Comparer la position X, Y de l'image et la postion X, Y de du rectangle
* La position X de l'image et du rectangle doivent être la même. Dans cette example: la postion X (des deux) est -1377

![image](https://cloud.githubusercontent.com/assets/1638594/11188400/ebc1e000-8c8a-11e5-91dc-69359cd085dc.png)

## 4.3) Appliquer le cadrage

* En même temps Select l'image et la rectangle rouge (Appuyer sur Ctrl, puis selectionner les deux)
* Menu Object > Clip > Set

![image](https://cloud.githubusercontent.com/assets/1638594/11188169/d48a2024-8c89-11e5-9938-0c04e15c1ae5.png)

ça va donner le contenu intersection entre le rectangle et d'image, vérifier si la taille est bien 1920 x 600

![image](https://cloud.githubusercontent.com/assets/1638594/11188606/0ae604a6-8c8c-11e5-85b3-602a6c4e0c95.png)

# 5) Exporter l'image

5.1) Selection d'image

5.2) File > Export Bitmap

![image](https://cloud.githubusercontent.com/assets/1638594/11188698/731baba2-8c8c-11e5-9dde-4aa0cce22920.png)

5.3) Choisir l'onglet selectionner car on ne veut pas exporter tous la page, on va exporter que l'image qu'on a selectionner à l'étape 5.1

![image](https://cloud.githubusercontent.com/assets/1638594/11188733/a7478fb8-8c8c-11e5-996d-4c953e9854a4.png)

Choisir le nom et l'emplacement, puis clique sur Export

# Lưu ý

Ảnh exporté từ inkscape có format PNG không nén. **Ta nên convertir ra format JPG trước khi đưa lên trang Web.**

Xem thêm: [Công cụ tối ưu ảnh cho Web](https://github.com/duongphuhiep/hcqh/wiki/Images-Optimize-Tools-(vn))