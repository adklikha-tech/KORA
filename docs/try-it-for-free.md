---
layout: default
title: Try Kora for Free
description: Tell us about your role and organization to request free access to Kora.
page_class: marketing-page
---
{% assign docs_root = site.docs_root %}

<section class="marketing-page-hero trial-page-hero">
  <div class="section-shell">
    <p class="eyebrow">Try Kora for Free</p>
    <h1>Start exploring governed automation</h1>
    <p>Share a few details and the Kora team will contact you about getting started with agents, low-code RPA workflows, and resource machines.</p>
  </div>
</section>

<section class="marketing-page-body trial-page-body">
  <div class="section-shell lead-form-layout">
    <div class="lead-form-intro">
      <p class="section-kicker">Access request</p>
      <h2>Tell us about your automation goals</h2>
      <p>Use this form for evaluation access, proof-of-concept discussions, or questions about deploying Kora in your Windows environment.</p>
      <ul class="lead-benefits">
        <li>Explore AI agents with approved automation tools.</li>
        <li>Build deterministic desktop and browser workflows.</li>
        <li>Start on one Windows machine and add resources as needed.</li>
      </ul>
      <p class="lead-contact-note">Prefer email? Contact <a href="mailto:ad.k.likha@gmail.com?subject=Kora%20Free%20Access%20Request">ad.k.likha@gmail.com</a>.</p>
    </div>

    <form class="lead-form" action="https://formsubmit.co/ad.k.likha@gmail.com" method="POST">
      <input type="hidden" name="_subject" value="New Kora Try it for Free request">
      <input type="hidden" name="_template" value="table">
      <input type="hidden" name="_next" value="https://adklikha-tech.github.io/KORA/docs/try-it-for-free-thanks.html">
      <input type="hidden" name="Request type" value="Try Kora for Free">
      <label class="lead-honeypot" aria-hidden="true">Leave this field empty<input type="text" name="_honey" tabindex="-1" autocomplete="off"></label>

      <div class="lead-form-grid">
        <label class="lead-field lead-field-wide">
          <span>Name</span>
          <input type="text" name="Name" autocomplete="name" maxlength="120" required>
        </label>

        <label class="lead-field">
          <span>Contact number</span>
          <input type="tel" name="Contact number" autocomplete="tel" maxlength="40" required>
        </label>

        <label class="lead-field">
          <span>Email</span>
          <input type="email" name="email" autocomplete="email" maxlength="160" required>
        </label>

        <label class="lead-field">
          <span>Role</span>
          <input type="text" name="Role" autocomplete="organization-title" maxlength="120" required>
        </label>

        <label class="lead-field">
          <span>Organization</span>
          <input type="text" name="Organization" autocomplete="organization" maxlength="160" required>
        </label>
      </div>

      <label class="newsletter-consent">
        <input type="checkbox" name="Newsletter consent" value="Yes">
        <span>I would like to receive Kora product news, release updates, and occasional automation insights.</span>
      </label>

      <p class="lead-privacy-note">By submitting, you agree that Kora may use these details to respond to your request. Newsletter messages will be sent only when the option above is selected. Form delivery is processed by FormSubmit.</p>

      <button class="button button-primary lead-submit" type="submit">Send request</button>
    </form>
  </div>
</section>
