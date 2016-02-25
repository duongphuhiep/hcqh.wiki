# Use case

Render a collection of posts in the page of "current" post.

# Language fallback Rule

On both frontend and backend, if the language request is not found, it must to fallback to `vi`

# Server Side API

## Post collection 

A request to 
  `backend/post.php?start=2&count=5&lang=fr`

returns the extraction of 5 posts from the 2nd post in the chronological order (from the newer to older posts)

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
      "index": "2",  
      "name": "Tap hoc Markdown",
      "title": "Tập học viết Markdown",
      "author": "Hiệp"
      "lang":"fr",   /* actual language of the post*/
      "excerpt": "First 200 characters of the blog post stripped markdown format"
    },
    {
      "publish": "2015-08-18", 
      "index": "3",  
      "name": "Lorem ipsum dolor sit ",
      "title": "Lorem ipsum dolor sit amet, consectetuer adipiscing",
      "author": "Tich Ky",
      "lang":"vi",   /* fallback to "vi" because "fr.md" not found */
      "excerpt": "Lorem ipsum dolor sit amet, consectetuer"
    },
    ...
  ]
}
```

Example:

A request to  
  `backend/post.php?start=2&count=5&lang=fr`

The service will
* `ls /content/blog` (cf. [Database]) all the folders whose name is a [**valid** `postId`][postId], and ignore other **invalid** folders.
* Parse the `fr.md` in **5 folders starting from 2nd folder** or fallback to `vi.md` (if the `fr.md` is not found in the post folder)
  * post folders which do not contains `vi.md` are considered **invalid**
* For each `*.md` (either `fr.md` or `vi.md`) file 
  * Parse the [header][meta-data]: 
    * check the [`status` meta-data]
      * If it is not present in the header, so the post is **valid**. 
      * If it is present but the value is NOT `completed` so this post is **invalid**.    
    * compute the actual language of the post. If the [`lang` meta-data] is not present, so the actual language is the file name (without the `md` extension)
    * parse other `key: value` [meta-data] **all meta-data must present** in the result
  * Compute the "excerpt" text by reading the first 200 characters and stripping the markdown format (convert markdown format to text plain) 
* construct and return the json  
