---
author: R. S. Doiel
dateCreated: 2026-12-06T00:00:00Z
dateModified: "2026-12-06"
datePublished: 2026-12-06T00:00:00Z
description: |
    A short article covering the four types of files that make the
    Markdown Web work.
keywords:
    - markdown web
    - file types
postPath: blog/2026/12/06/under_the_hood_markdown_web.md
title: Under the hood, simple parts make the Markdown Web

---


# Under the hood, simple parts make the Markdown Web

By R. S. Doiel, 2026-12-06

Dave Winer's [BonBon](https://github.com/scripting/bonBon/) shows us the Markdown Web. But how is it knit together? What types of files enable it? Where do those files live? The Markdown Web is incredibly simple, only slightly more than Markdown files served out over HTTP. It is built from [four types of files](https://raw.githubusercontent.com/scripting/bonBon/refs/heads/main/docs/charter.md). I think of them as servicing four purposes.

- content
- presentation
- navigation
- services

Content of course is the file type, Markdown. It's in the name, Markdown Web. It is the focal point of Dave's browser BonBon. It is what the writer writes. But BonBon understands more than Markdown. It understands files for presentation, navigation and services too.

Presentation resides reader side in BonBon. The language used to express it is [CSS](https://en.wikipedia.org/wiki/CSS). Unlike the HTML Web, the Markdown Web's CSS is browser side. This is a key point. It's under the control of the reader. Anyone can provide their own and have their BonBon use it so they can view the web in a form they like.

What about navigation? Why isn't this just embedded in the Markdown document? Early in the HTML Web people realized that what distinguishes a site from a page is in large part how you navigate through it. Two big organizations emerged, Wikis and Blogs. Both could contain the same content but their organization is determined by how you navigate through them.

What Wiki and Blogs demonstrate is hyperlinks come in different flavors. If I write an academic work I might link to my foot notes, end notes, an index or appendix. I am might link out to other resources related to the topic or link to citations I reference. The relationship of these two types of links remain constant regardless of where the document is hosted. It can be on a publisher site or in library's repository system. If we require the content document to embed navigation links in the document where that document works is restricted. That's going to brake down quickly. That's why embedding site navigation in our content documents is a bad idea.

We still need to be able to navigate within our site? How do we address that? Dave's solution is powerful and simple. It is provided by the file called `/.well-known/toc.opml`. The `toc.opml` file  describes the suggested reading relationship between pages. OPML is an XML format particularly good at describing lists and list like relationships. This also maps well to figuring out page relationships. Unlike a sitemap in the HTML Web which is designed to inventory a site's pages, the `toc.opml` shows us a reading path. This also shows us what is interesting to index in a site. BonBon uses the `toc.opml` and the other OPML files it's includes to create next and previous links for each page you view on a site. It facilitates an eBook like reading experience.

There's one more file type in our list that describes services. Services are things like search engines. They can provide dynamic content. A real-time weather site is another example. BonBon supports services using a JSON file called `/.well-known/bonbon.json`. It is read once per site visit by the BonBon browser. It may contain three attributes.  It can tell BonBon where to find the search service using the `urlSearch` attribute. It includes an optional `urlUpdateSocket` attribute which BonBon can use to monitor updates to a page you are viewing. This opens the door for things like RSS chat being native on the Markdown Web. Finally there is `urlMirrorOf` which is used to point at a canonical site, example scripting.com, that is made viewable on the Markdown Web at <http://dave.writersweb.org/scripting/>. 

With these four file types we can construct the Markdown Web. It's simple. Each file type itself is a well known format with a long history now. The insight Dave brings is in how we fit those pieces together. His is a distillation that gives us both power and flexibility as we make a simpler web friendly for writers and readers. It's a web we can own.

