<template>
  <div>
    <!-- Faint page-wide star field behind all content, persists on every route -->
    <ClientOnly>
      <PageStarField />
    </ClientOnly>
    <a href="#main" class="skip-link">Skip to content</a>
    <AppHeader />
    <!-- Promo banner disabled: Spring Special expired 30 Nov 2026.
         Re-enable <PromoBanner /> here for a future offer. -->
    <main id="main">
      <slot />
    </main>
    <AppFooter />
    <ClientOnly>
      <ChatWidget />
    </ClientOnly>
  </div>
</template>

<script setup>
import AppHeader from '~/components/AppHeader.vue'
import AppFooter from '~/components/AppFooter.vue'
import ChatWidget from '~/components/ChatWidget.vue'

const config = useRuntimeConfig()
useHead({
  meta: [
    ...(config.public.noIndex ? [{ name: 'robots', content: 'noindex, nofollow' }] : []),
    { name: 'twitter:site', content: '@NemesisGuy' }
  ]
})
</script>
