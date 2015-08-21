#Use case

We need to render the collection of the blog post: ie: http://hopcaquehuong.org/v3/#blog

#Database

![image](https://cloud.githubusercontent.com/assets/1638594/9411005/beef38da-4823-11e5-9671-16ddd1815599.png)

* the `/content` folder holds the content and configuration of every pages
* the `/blog` folder holds all blog posts
* each post is a folder which holds the post content in markdown format and all images in the post
  * The folder name is the `postId` = `publishedDate` + space + `postName` 
    * `publishedDate` format is yyyy-MM-dd (i.e. `2015-08-19`)
    * `postName` (i.e `Tap hoc Mardown`) is optional (can be empty). It is not post title.
  * The post folder **MUST** contain the file `vi.md` which is the post content in vietnamese. all other files/images is optional. 
  * `en.md` is the content in english, `fr.md` is the content in french..
  * In each `*.md` files we will find the `Author` and the post `Title` to display. Example:
```
<!---
Title: Tập học viết Markdown
Author: Hiep
-->

#Sample Markdown Cheat Sheet

This is a sample markdown file to help you write Markdown quickly :)
If you use the fabulous [Sublime Text 2/3 editor][ST] along with the [Markdown Preview plugin][MarkdownPreview], open your ST2 Palette with `CMD+⇧+P` then 
```

#Server Side

A request to 
  `blog.php?page=1&lang=vi`

must returns the extraction of the first 10 blog posts in chronological order

```
{
	"page": 1,
	"count": "10",
	"lang":"vi",
	"posts": [
		{
			"publish": "2015-08-19", 
			"name": "Tap hoc Markdown",
			"title": "Tập học viết Markdown",
			"excerpt": "First 200 characters of the blog post"
		},
		{
			"publish": "2015-08-18", 
			"name": "Lorem ipsum dolor sit ",
			"title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
			"excerpt": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus."
		}
		...
	]
}
```
###Language fallback

If the language request is not found, it must fallback to vi

A request to 
  `blog.php?page=1&lang=fr`

if there is no fr.md, we must to use vi.md