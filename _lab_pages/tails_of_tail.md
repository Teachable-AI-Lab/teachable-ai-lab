---
layout: post
title:  Tails of TAIL
date:   2024-08-14
permalink: /tails-of-tail/
comments: false
---

Some members of TAIL have four legs and a tail.

<div class="gallery">
  {%- assign files = site.static_files | sort: "path" -%}
  {%- for image in files -%}
    {%- if image.path contains '/dogs/' -%}
      <div class="photo">
        <a href="{{ image.path | relative_url }}" target="_blank">
          <img src="{{ image.path | relative_url }}" alt="{{ image.name }}">
        </a>
      </div>
    {%- endif -%}
  {%- endfor -%}
</div>

<style>
  .post-meta {
    display: none;
  }
  .gallery {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  .photo img {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  }
  .photo {
    flex: 1 1 calc(33.333% - 10px);
  }
</style>
