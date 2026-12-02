<template>
  <div class="detail-page">
    <div class="detail-container">
      <div class="detail-main">
        <div class="breadcrumbs" aria-label="Breadcrumb">
          <NuxtLink to="/">Home</NuxtLink>
          <span>/</span>
          <span aria-current="page">Current Offers</span>
        </div>

        <div class="offers-hero">
          <span class="offers-badge">No active promotion</span>
          <h1 class="offers-hero-title">Watch this space</h1>
          <p class="offers-hero-sub">We run awesome discounts from time to time — there's no special running right now. Check back here for future offers, or get in touch and we'll tell you what's possible for your project.</p>
          <NuxtLink to="/contact" class="btn--ignite" data-umami-event="offers-hero-cta">Book a Free Scoping Call →</NuxtLink>
        </div>

        <h2>While you're here</h2>
        <p>Great work doesn't need a discount. Explore what we build day in and day out — and if an offer is live, you'll find it on this page.</p>

        <div class="offers-services">
          <div class="offer-card">
            <h3>Static &amp; Brochure</h3>
            <p>Landing pages, portfolio sites, and business websites that load fast, work on every screen, and are ready to be found.</p>
            <NuxtLink to="/services/static-sites" class="btn-glass">See Details</NuxtLink>
          </div>

          <div class="offer-card">
            <h3>App Starter</h3>
            <p>PocketBase-backed apps with auth, roles, databases, and admin dashboards — from MVPs to internal tools.</p>
            <NuxtLink to="/services/app-starter" class="btn-glass">See Details</NuxtLink>
          </div>

          <div class="offer-card">
            <h3>CMS Development</h3>
            <p>Custom WordPress and WooCommerce builds, themes, plugins, and migrations that fit the way your team works.</p>
            <NuxtLink to="/services/cms" class="btn-glass">See Details</NuxtLink>
          </div>
        </div>

        <div class="offers-note">
          <h2>Hearing about future offers</h2>
          <p>Discounts are announced here and alongside new service launches. Book a free scoping call and we'll tell you if any active offer applies to your project — no commitment.</p>
          <NuxtLink to="/contact" class="btn-glass">Get in touch →</NuxtLink>
        </div>
      </div>

      <div class="detail-sidebar">
        <div class="sidebar-card">
          <h3>At a glance</h3>
          <ul class="sidebar-list">
            <li><span>Status:</span> <strong>No active offer</strong></li>
            <li><span>Offers:</span> <strong>Announced from time to time</strong></li>
            <li><span>Questions:</span> <strong>Book a free scoping call</strong></li>
          </ul>
        </div>
        <div class="sidebar-card">
          <h3>Quick Links</h3>
          <div class="quick-links">
            <NuxtLink to="/services" class="btn-glass">← All Services</NuxtLink>
            <NuxtLink to="/services/static-sites" class="btn-glass">Static &amp; Brochure</NuxtLink>
            <NuxtLink to="/services/app-starter" class="btn-glass">App Starter</NuxtLink>
            <NuxtLink to="/services/cms" class="btn-glass">CMS Development</NuxtLink>
            <NuxtLink to="/contact" class="btn-glass">Book a Call</NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Former Spring Special page (expired 30 Nov 2026). The retired promo copy is
// preserved in git history; this route now serves as the "current offers" page
// so existing links and campaign short codes keep working.
useHead({
  title: 'Current Offers | NemesisNet',
  meta: [
    { name: 'description', content: 'No active promotion right now. NemesisNet runs awesome discounts from time to time — explore services or book a free scoping call.' },
    { property: 'og:title', content: 'Current Offers | NemesisNet' },
    { property: 'og:description', content: 'No active promotion right now. Awesome discounts from time to time — explore services or book a free scoping call.' },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://nemesisnet.co.za/promotions' },
    { property: 'og:image', content: 'https://nemesisnet.co.za/images/brand/Nemesis_Logo_Icon.png' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'Current Offers | NemesisNet' },
    { name: 'twitter:description', content: 'No active promotion right now. Awesome discounts from time to time — book a free scoping call.' },
    { name: 'twitter:image', content: 'https://nemesisnet.co.za/images/brand/Nemesis_Logo_Icon.png' }
  ],
  link: [
    { rel: 'canonical', href: 'https://nemesisnet.co.za/promotions' }
  ]
})
</script>

<style scoped>
.detail-page { background: var(--bg-gradient); min-height: 100vh; }
.detail-container { max-width: 1280px; margin: 0 auto; padding: 24px 20px 40px; display: grid; grid-template-columns: 1fr 300px; gap: 60px; }
.detail-main { text-align: left; line-height: 1.8; }
.detail-main h2 { font-size: 2rem; margin: 40px 0 20px; text-align: left; }
.detail-main h3 { font-size: 1.15rem; margin: 20px 0 10px; color: var(--text-color); }
.detail-main p { color: var(--text-muted); margin-bottom: 20px; }
.detail-sidebar { position: sticky; top: 100px; height: fit-content; display: flex; flex-direction: column; gap: 20px; }
.sidebar-card { background: var(--glass-bg); border: 1px solid var(--glass-border); border-radius: 20px; padding: 24px; backdrop-filter: blur(10px); }
.sidebar-card h3 { color: var(--accent-color); margin-bottom: 15px; font-size: 1rem; text-transform: uppercase; letter-spacing: 1px; }
.sidebar-list { list-style: none; padding: 0; margin: 0; font-size: 0.9rem; }
.sidebar-list li { margin-bottom: 10px; color: var(--text-muted); display: grid; grid-template-columns: 100px 1fr; gap: 8px; align-items: start; }
.sidebar-list li span { color: var(--text-muted); }
.sidebar-list li strong { color: var(--text-color); text-align: left; word-break: break-word; }
.quick-links { display: flex; flex-direction: column; gap: 10px; }
.quick-links .btn-glass { display: block; width: 100%; text-align: center; }

/* Offers hero */
.offers-hero { background: linear-gradient(135deg, rgba(0,255,255,0.08) 0%, rgba(41,121,255,0.08) 100%); border: 1px solid var(--glass-border); border-radius: 16px; padding: 48px 32px; margin: 0 0 32px; text-align: center; }
.offers-badge { display: inline-block; background: var(--accent-glow); border: 1px solid var(--glass-border); color: var(--accent-color); font-size: 0.75rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; padding: 6px 14px; border-radius: 4px; margin-bottom: 20px; }
.offers-hero-title { font-size: 2.4rem; margin: 0 0 16px; text-align: center; color: var(--text-color); }
.offers-hero-sub { color: var(--text-muted); font-size: 1.05rem; margin: 0 auto 28px; max-width: 560px; }

/* Service cards */
.offers-services { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; margin: 20px 0 40px; }
.offer-card { background: var(--glass-bg); border: 1px solid var(--glass-border); border-radius: 16px; padding: 24px; display: flex; flex-direction: column; }
.offer-card h3 { margin: 0 0 12px; font-size: 1.15rem; }
.offer-card p { font-size: 0.9rem; }
.offer-card .btn-glass { display: inline-block; margin-top: auto; align-self: flex-start; }

/* Next-offers note */
.offers-note { margin-top: 40px; padding: 28px; border: 1px solid var(--glass-border); border-radius: 16px; background: var(--glass-bg); }
.offers-note h2 { margin-top: 0; }
.offers-note .btn-glass { display: inline-block; }

@media (max-width: 900px) {
  .detail-container { grid-template-columns: 1fr; }
  .detail-sidebar { position: static; }
  .offers-hero-title { font-size: 1.8rem; }
  .offers-services { grid-template-columns: 1fr; }
}
</style>
