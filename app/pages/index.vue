<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Meta
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Care in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: 'Professional and comfortable dental care services in Karachi. Experience expert treatment in a clean, professional environment.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Care`,
  ogDescription: 'Expert dental services in Karachi. Clean clinic, professional care, and comfortable procedures.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional dental care services in Karachi.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// CSS Variables for Brand
const brandColor = '#0891b2' // Cyan-600
const brandDark = '#0e7490'
const brandSoft = '#ecfeff'
const brandInk = '#155e75'

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => b.value?.title || 'MM Dental Care Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const address = computed(() => [
  b.value?.complete_address?.street,
  b.value?.complete_address?.borough,
  b.value?.complete_address?.city
].filter(Boolean).join(', '))

// Mobile Menu
const isMobileMenuOpen = ref(false)

// Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@mmdental.example'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900"
    :style="{ '--brand': brandColor, '--brand-dark': brandDark, '--brand-soft': brandSoft, '--brand-ink': brandInk }"
  >
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 bg-(--brand) text-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-xs border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-(--brand-ink)">{{ businessName }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" variant="solid" color="cyan" class="hidden md:flex">Call Now</UButton>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <!-- Mobile Menu -->
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-slate-100 p-4 bg-white space-y-4">
        <a href="#about" class="block py-2" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" class="block py-2" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" class="block py-2" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-16 lg:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge variant="subtle" color="cyan" class="mb-4">Dental Clinic</UBadge>
          <h1 class="text-4xl lg:text-6xl font-extrabold tracking-tight mb-6">Quality Dental Care in {{ city }}</h1>
          <p class="text-lg text-slate-600 mb-8 leading-relaxed">Professional, comfortable, and personalized dental services. Join our satisfied patients who trust us with their smile.</p>
          <div class="flex flex-wrap gap-4">
            <UButton size="lg" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark)">Request Appointment</UButton>
            <UButton size="lg" variant="outline" to="#contact">View Directions</UButton>
          </div>
        </div>
        <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-100 aspect-video">
          <img :src="b?.thumbnail" alt="Dental Clinic" class="object-cover size-full" fetchpriority="high" />
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <p class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || 5 }}.0</p>
            <p class="text-sm text-slate-600">Rating</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || 0 }}+</p>
            <p class="text-sm text-slate-600">Happy Patients</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold text-(--brand-ink)">Professional</p>
            <p class="text-sm text-slate-600">Quality Care</p>
          </div>
          <div class="text-center">
            <p class="text-3xl font-bold text-(--brand-ink)">{{ city }}</p>
            <p class="text-sm text-slate-600">Location</p>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-8">About {{ businessName }}</h2>
        <div class="grid md:grid-cols-2 gap-12 text-slate-600 leading-relaxed">
          <p>We are a dedicated team providing high-quality dental care services. Our clinic in {{ city }} is focused on patient comfort and professional procedures. Whether you need routine care or specialized dental treatment, our experienced staff is here to help.</p>
          <p>We maintain a clean and professional environment where your oral health is our top priority. We believe in efficient, effective patient management and care.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-slate-50 py-20">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12">Selected reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in b?.user_reviews?.slice(0, 3)" :key="rev.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
                <div>
                  <p class="font-semibold text-sm">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed italic line-clamp-4">"{{ rev.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="max-w-7xl mx-auto px-4 py-20 grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
          <p class="mb-8 text-slate-600">Have questions or ready to book your visit? Contact us directly or use the form.</p>
          <div class="space-y-4">
            <div class="flex gap-4 items-center">
              <UIcon name="i-lucide-phone" class="text-(--brand)" />
              <span>{{ b?.phone }}</span>
            </div>
            <div class="flex gap-4 items-center">
              <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
              <span>{{ address }}</span>
            </div>
          </div>
        </div>
        <form @submit.prevent="handleSubmit" class="space-y-4 bg-slate-50 p-6 rounded-xl border border-slate-100">
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" v-model="form.website">
          <div>
            <label class="block text-sm font-medium mb-1" for="name">Name</label>
            <input id="name" required v-model="form.name" class="w-full p-2 border border-slate-200 rounded-md focus:ring-2 focus:ring-(--brand)">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1" for="email">Email</label>
            <input id="email" type="email" required v-model="form.email" class="w-full p-2 border border-slate-200 rounded-md">
          </div>
          <div>
            <label class="block text-sm font-medium mb-1" for="message">Message</label>
            <textarea id="message" required v-model="form.message" class="w-full p-2 border border-slate-200 rounded-md h-32"></textarea>
          </div>
          <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark) transition">Send message</button>
          <p class="text-xs text-slate-500 mt-4 text-center">This form opens your email app with your message ready to send. If it doesn't open, email us at {{ b?.emails?.[0] || 'info@mmdental.example' }}</p>
        </form>
      </section>
    </main>

    <footer class="bg-slate-900 text-slate-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ businessName }}</p>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-slate-200 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton :to="`https://maps.google.com/?q=${b?.latitude},${b?.longitude}`" variant="outline" class="flex-1 justify-center border-(--brand) text-(--brand)">Directions</UButton>
    </div>
  </div>
</template>

<style>
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
.border-\(--brand\) { border-color: var(--brand); }
.text-\(--brand\) { color: var(--brand); }
</style>
