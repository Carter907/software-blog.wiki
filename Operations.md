### How do you add blog pages?

go to [se-blog-sources](https://github.com/Carter907/se-blog-sources.git) and add mdx files following this format:

```
---
title: [the title]
date: [the date e.g. 2025-04-06]
tags:
  - [various tags each starting with a - on a new line]
draft: [false/true] [determines if it will be marked as a draft or not] 
summary: [sub section below title in the catalog]
---
[markdown content]
```

### What about pictures and other assets?

These can be added by simply referencing them in the mdx file with respect to the root directory of the cloned [sources repo](https://github.com/Carter907/se-blog-sources.git).

### How do I update the site?

You can update the site with the new blog content by replacing the `./data/blog` in the root with the cloned sources repository.