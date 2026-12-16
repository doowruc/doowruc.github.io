---
layout: default
title: Home
---

# doowruc

I'm a .NET developer in the UK. I plan first, agree the design, then build in small steps. This is where I
write up the things I make and what I learn along the way.

## Projects

- [Add Files Fast](https://github.com/doowruc/add-files-fast): a JetBrains Rider plugin for adding
  several files and folders from one box, ported from Mads Kristensen's Visual Studio extension.
- [This site](https://github.com/doowruc/doowruc.github.io): Jekyll on GitHub Pages with the hacker theme.

More on the [About page]({{ '/about/' | relative_url }}).

## Posts

{% for post in site.posts %}
- {{ post.date | date: "%-d %B %Y" }}: [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
