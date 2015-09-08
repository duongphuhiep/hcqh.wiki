#Use case

We need to render the collection of the blog post: ie: http://hopcaquehuong.org/v3/#blog

#Database

![image](https://cloud.githubusercontent.com/assets/1638594/9411005/beef38da-4823-11e5-9671-16ddd1815599.png)

`vi.md` example
```
<!--
title: Tập học viết Markdown
author: Hiep
lang: jp
-->

# Giới thiệu
Định dạng Markdown được nhiều Nhà văn, Nhà báo sử dụng khi viết bài, viết sách, và viết các báo cáo.. Thay vì sử dụng các công cụ truyền thống như Microsoft Word. Chỉ với 1 hộp soạn thảo cơ bản không định dạng, họ có thể viết bài bất cứ lúc nào
```
## Explanation

The `/content` folder contains the contents and configurations of every pages
* the `/content/home` folder contains the configuration of the homepage, the banner...
* the `/content/locals` folder contains the general translation text (as a dictionary)
* the `/content/blog` folder contains all the blog posts, each post is a folder (post folder).

### Post folder

A post folder contains the post content in markdown format and all images of the post. It is a sub folder of `/content/blog`, 
* The post folder name is the `postId` = `publishedDate` + space + `postName` 
  * `publishedDate` format is yyyy-MM-dd (i.e. `2015-08-19`)
  * `postName` (i.e `Tap hoc Mardown`) is optional (can be empty). **It inot the title of the post.**
* The post folder **MUST** to contain the file `vi.md` which is the post content in Vietnamese. all other files/images are optional. 
* `en.md` is the content in english, `fr.md` is the content in french..

### Post header

Each `*.md` file contains a header which is a collection of meta-data `key:value`. Example:

    ```
    <!--
    title: Tập học viết Markdown
    author: Hiep
    lang: jp
    -->
    ```

* The meta data `title` and `author` are required, all other meta-data are optional.
* The meta data `lang` is optional. The `vi.md` might not contain a vietnamese content, but a japanese content. In this case, the writer will add the meta data `lang: jp` to the header. 
  * if the meta data `lang` is not present in the header of `vi.md`, then the actual language of the post is `vi`
  * if the meta data `lang` is not present in the header of `fr.md`, then the actual language of the post is `fr`
  * if the meta data `lang` is not present in the header of `en.md`, then the actual language of the post is `en`

#Language fallback Rule

On both frontend and backend, if the language request is not found, it must to fallback to `vi`

#Server Side API

##Post collection 

A request to 
  `backend/blog.php?page=1&lang=fr`

returns the extraction of the first 10 blog posts in the chronological order

```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /* actual language of the post*/
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post stripped markdown format"
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky"
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      ...            /* other metadata found in the header of "vi.md" */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer"
    }
    ...
  ]
}
```

And so on with `?page=2`, `?page=3`..

Example:

A request to  
  `backend/blog.php?page=1&lang=fr`
The back-end API will
* `ls /content/blog` all the folders whose name is a valid `postId`, and ignore other meaningless folder.
* parse the `fr.md` in the first 10 folders or fallback to `vi.md` (if the `fr.md` is not found in the post folder)
  * post folders which do not contains `vi.md` are considered meaningless
* for each `*.md` (either `fr.md` or `vi.md`) file 
  * it must to compute the "excerpt" text by reading the first 200 characters and stripping the markdown format (convert markdown format to text plain) 
  * parse the header: 
    * compute the actual `lang` meta data. if the `lang` meta data is not present in the header, so it is the file name (without the `md` extension of course)
    * parse other `key: value` meta data
* construct and return the json

## Recent post (No need for now)

A request to 

  `backend/recentpost.php&lang=fr`

returns the title (and publish date) of the 20 last recent posts in the chronological order 

 ```
{
  "page": 1,
  "totalpages": 7,
  "totalposts": 125
  "lang":"fr", /*lang from the request*/
  "posts": 
  [
    {
      "publish": "2015-08-19", 
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /*lang of the post*/
      ...            /* other metadata found in the header of "fr.md" */
      "excerpt": "First 200 characters of the blog post"
    },
    {
      "publish": "2015-08-18", 
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky"
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      ...            /* other metadata found in the header of "vi.md" */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer"
    }
    ...
  ]
}
```

## Search (No need for now)

A request to 

  `backend/search.php&s=Choisy%20le%20roi&page=1&lang=fr`

returns the 20 first extraction of the post which contains `Choisy le roi` in french (same format as `blog.php`)