---
layout: default
title: Request Received
description: Your Kora free access request has been sent.
page_class: marketing-page
---
{% assign docs_root = site.docs_root %}

<section class="marketing-page-hero trial-thanks">
  <div class="section-shell">
    <p class="eyebrow">Request Received</p>
    <h1>Thank you for your interest in Kora</h1>
    <p>Your details have been sent to the Kora team. A representative will contact you using the information you provided.</p>
    <div class="hero-actions">
      <a class="button button-primary" href="{{ '/' | relative_url }}">Return Home</a>
      <a class="button button-secondary" href="{{ docs_root | append: '/README.html' | relative_url }}">Explore Documentation</a>
    </div>
  </div>
</section>
