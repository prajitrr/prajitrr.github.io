---
title: "Home"
layout: default
sitemap: false
permalink: /
---
{% assign me = site.data.pi[0] %}


# Prajit Rajkumar

## About

I'm currently a Member of Technical Staff at [Axiom Bio](https://axi.om). Previously, I've worked at [Enveda](https://enveda.com/) and at MIT under [Yunha Hwang](https://www.hwanglab.mit.edu/). I'm on leave from my undergraduate studies at UC San Diego, where I was a [Goldwater Scholar](https://goldwaterscholarship.gov/) and was advised by [Pieter Dorrestein](https://dorresteinlab.ucsd.edu/).

## Research

{::nomarkdown}
{% bibliography -f articles -q @*[published=True || preprint=True] %}
{:/nomarkdown}

## Links

- [X (Twitter)]({{ me.xtwitter }})
- [LinkedIn]({{ me.LinkedIn }})
- [GitHub]({{ me.github }})
- [Google Scholar]({{ me.scholar }})
