---
layout: page
title: "candid nook"
permalink: /book-reviews/
---

i read because i love it. these are the books that stayed, the ones i press into other people's hands, and the ones i argued with a little. no schedule. no assignments.

<div class="book-links">
  <p class="book-links-row">
    <a href="https://candidnook.com/">buy the books at my bookshop</a>
    <a href="https://a.co/d/07e8XqkY">my amazon storefront</a>
  </p>
  <p class="book-links-row">
    <a href="https://www.goodreads.com/user/show/206040897?ref_src=ios_share">goodreads</a>
    <a href="https://fable.co/fabler/candace-woodbury-134765144929?referralID=ZUqGIqqxvh">fable</a>
  </p>
</div>

<p class="book-note">bookshop and amazon links are affiliate links. if you buy through them, i may earn a small commission at no extra cost to you. my book lists live on the <a href="{{ '/candid-nook/' | relative_url }}">candid nook shop page</a>.</p>

<div class="blog-page">
  <div class="blog-feed">
  {% assign reviews = site.categories["book-reviews"] %}
  {% if reviews %}
    {% for post in reviews %}
    <article class="blog-entry">
      <header class="blog-header">
        <span class="blog-date">{{ post.date | date: "%B %-d, %Y" }}</span>
      </header>

      <h2 class="blog-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h2>

      <p class="blog-body">{{ post.excerpt | strip_html | truncatewords: 40 }}</p>
    </article>
    {% endfor %}
  {% else %}
    <p>no reviews yet.</p>
  {% endif %}
  </div>
</div>
