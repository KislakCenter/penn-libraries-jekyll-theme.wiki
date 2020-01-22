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

To create a blog post, save your file in the _posts directory. 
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
