Our database is file-based (no-sql) in the `/content` folder. Content and configurations of every pages is in here
* the `/content/home` folder contains the configuration of the homepage, the banner...
* the `/content/locals` folder contains the general translation text (as a dictionary)
* the `/content/blog` folder contains all the blog posts, each post is a folder (post folder).

![image](https://cloud.githubusercontent.com/assets/1638594/9411005/beef38da-4823-11e5-9671-16ddd1815599.png)

example `vi.md`
```
<!--
title: Tập học viết Markdown
author: Hiep
lang: jp
-->

# Giới thiệu
Định dạng Markdown được nhiều Nhà văn, Nhà báo sử dụng khi viết bài, viết sách, và viết các báo cáo.. Thay vì sử dụng các công cụ truyền thống như Microsoft Word. Chỉ với 1 hộp soạn thảo cơ bản không định dạng, họ có thể viết bài bất cứ lúc nào
```

# Post folder

A post folder contains the post content in markdown format and all images of the post. It is a sub folder of `/content/blog`, 
* The post folder name is the `postId` = `publishedDate` + space + `postName` 
  * `publishedDate` format is yyyy-MM-dd (i.e. `2015-08-19`)
  * `postName` (i.e `Tap hoc Mardown`) is optional (can be empty). **It inot the title of the post.**
* The post folder **MUST** to contain the file `vi.md` which is the post content in Vietnamese. all other files/images are optional. 
* `en.md` is the content in english, `fr.md` is the content in french..

# Post header - Meta-data

Each `*.md` file contains a header which is a collection of meta-data `key:value`. Example:
```
<!--
title: Tập học viết Markdown
author: Hiep
lang: jp
-->
```
The meta data `title` and `author` are required, all other meta-data are optional.

## `lang` meta-data
The `vi.md` might not contain a vietnamese content, but a japanese content. In this case, the writer will add the meta-data `lang: jp` to the header. 
  * if the meta data `lang` is not present in the header of `vi.md`, then the actual language of the post is `vi`
  * if the meta data `lang` is not present in the header of `fr.md`, then the actual language of the post is `fr`
  * if the meta data `lang` is not present in the header of `en.md`, then the actual language of the post is `en`

## `status` meta-data
The post is sometimes not completed and writer doesn't want it to be visible on the website. In this case, the writer will add the meta-data `status` with value `draft`, `hidden`, `need to be reviewed`.. or anything except `completed`. So a post should only be visible if its `status` is `completed` or is not set.

## Warning

Header parser must to be robust enough to parse weird header (writen by Chú)

Example
```
<!--[space][space][space]
title    :      Tập học viết Markdown
[space][space]
author       :    Hiep
lang  :    jp[space][space]

foo  :   barrrr[space][space]
-->[space][space][space]
```

The header Parser must return a healthy dictionary, triming all the space before and after the key and value,
handle the line break...
```
"title" => "Tập học viết Markdown"
"author" => "Hiep"
"lang" => "jp"
"foo" => "barrrr"
```
