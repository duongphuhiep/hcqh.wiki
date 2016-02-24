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
* 
* construct and return the json