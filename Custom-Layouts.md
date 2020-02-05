The following layouts for our Jekyll theme come out of the [use cases](https://github.com/demery/penn-libraries-jekyll-theme/wiki/Use-Cases).

Outstanding questions:

- How granular do we have to get? Can we assume users will be able to customize layouts to some degree, or will they expect a layout for each individual task?

#### Page

The page layout can be used for any type of basic text file you want, including marketing or promotional material, guides for using tools or collections, schedules for events, biographies, etc. Pages take the following front matter:

```
---
layout: page
title: This is My Title
permalink: /path-to-page/
---
```
Then, write your content below the front matter in [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

#### Blog

To create a blog post, save your file in the _posts directory. File names should be saved in the following format with the date and the title: YYYY-MM-DD-this-is-my-title.md (for example, 2020-01-22-How-to-write-a-blog-post.md). Jekyll uses the data in your title to assign a date to the post and correctly sort the posts by date. 

Blog posts should include the following front matter:

```
---
layout: post
title: "This is My Title"
author: sample_author
---
```

If you are including authors, you will need to update the information in the authors.yml file, located in the _data directory. Enter authors in the file like such:

```
bfranklin:
    name: Benjamin Franklin
    pic: /images/path-to-file.jpg
    bio: "Benjamin Franklin was really important!"
williampenn:
    name: William Penn
    pic: /images/path-to-file.png
    bio: "William Penn founded Pennsylvania. Wow!"
```

The identifier you use in the blog post's front matter must match the identifier in the authors.yml file exactly. If you do not want author data to appear in your post, simply leave the author field out of the front matter. Author portraits should go in the "images" directory. If you don't want to include a portrait, just leave out the "pic: " field.

- Blog
    - individual post
    - info about author (name, bio? external website?)
    - landing page for posts
    - theme includes disqus plug-in for comments by default. Do we want to keep this or nix it?
    - basic tools of blog can also be used for archive of newsletters. Do we need to make a unique layout for that?
- Page
    - as differentiated from "default"
    - could be used for basic marketing site, descriptions of projects, documentation, event pages (i.e. "Accommodations", "Schedule", etc.)
- Bibliography
    - load data from CSV?
- Exhibits
    - gallery view?
    - individual pages with metadata about images
    - longer prose description about a single object or small set of objects
    - steal tools from Wax?
- Editions
    - not sure what functionality is needed here. Can others suggest?
    - steal tools from Ed?
