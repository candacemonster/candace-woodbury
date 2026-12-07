---
layout: page
title: "Candid Nook: Book Reviews"
permalink: /book-reviews/
---

I read because I love it. This is where I write about the books that stay with me after I close them, the ones I press into other people's hands, and the ones I argue with a little. No schedule, no assignments, just books I felt like talking about.

<p class="book-links">
  <a href="https://candidnook.com/">Buy the books at my Bookshop</a> ·
  <a href="https://a.co/d/07e8XqkY">My Amazon storefront</a> ·
  <a href="https://www.goodreads.com/user/show/206040897?ref_src=ios_share">Goodreads</a> ·
  <a href="https://fable.co/fabler/candace-woodbury-134765144929?referralID=ZUqGIqqxvh">Fable</a>
</p>

<p class="book-note">Bookshop and Amazon links are affiliate links. If you buy through them, I may earn a small commission at no extra cost to you. My book lists live on the <a href="{{ '/candid-nook/' | relative_url }}">Candid Nook shop page</a>.</p>

<div class="blog-page">
  <div class="blog-feed">
  {% assign reviews = site.categories["book-reviews"] %}
  {% if reviews %}
    {% for post in reviews %}
    <article class="blog-entry">
      <header class="blog-header">
        <span class="blog-date">{{ post.date | date: "%B %d, %Y" }}</span>
      </header>

      <h2 class="blog-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h2>

      <p class="blog-body">{{ post.excerpt | strip_html | truncatewords: 40 }}</p>
    </article>
    <hr class="blog-divider">
    {% endfor %}
  {% else %}
    <p>No reviews yet. The first one is on its way.</p>
  {% endif %}
  </div>
</div>
