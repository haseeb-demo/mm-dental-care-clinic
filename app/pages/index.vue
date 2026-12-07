<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => b.value?.title ? `${b.value.title} | Dental Clinic in Karachi` : 'Dental Clinic')
const description = computed(() => b.value?.description || 'Professional dental care services in Karachi. Experienced dentist, clean clinic, and comfortable procedures.')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

const businessName = computed(() => b.value?.title || 'MM Dental Care Clinic')
const phone = computed(() => b.value?.phone || '+92 300 3613227')

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@mmdental.pk'}?subject=${subject}&body=${body}`
  setTimeout(() => { status.value = 'success' }, 1000)
}
</script>

<template>
  <div class="bg-white text-slate-900 font-sans" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-(--brand)">{{ businessName }}</a>
        <div class="hidden md:flex gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main id="top">
      <section class="max-w-7xl mx-auto px-4 py-20 md:py-32">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6">Expert Dental Care <br />In <span class="text-(--brand)">Karachi</span></h1>
        <p class="text-xl text-slate-600 mb-10 max-w-2xl">Professional, clean, and comfortable dental services tailored to your needs. Highly recommended by patients.</p>
        <div class="flex gap-4">
          <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Book Appointment</UButton>
        </div>
      </section>

      <section id="about" class="bg-slate-50 py-20">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Why Patients Trust Us</h2>
            <p class="text-slate-600 mb-4">Our clinic provides comprehensive dental care in a professional environment. We focus on patient comfort and efficient, effective procedures.</p>
            <p class="text-slate-600">Rated 5 stars by our patients, we take pride in our clean facility and professional patient management.</p>
          </div>
          <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <h3 class="font-bold mb-4">Business Hours</h3>
            <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between py-2 border-b border-slate-100 last:border-0">
              <span class="font-medium" :class="day === today ? 'text-(--brand)' : ''">{{ day }}</span>
              <span class="text-slate-600">{{ hours[0] }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="rev in b?.user_reviews?.slice(0, 3)" :key="rev.review_id" class="p-6 bg-white border border-slate-200 rounded-xl shadow-xs">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="sm" />
                <span class="font-semibold text-sm">{{ rev.Name }}</span>
              </div>
              <p class="text-slate-600 text-sm line-clamp-4">{{ rev.Description || rev.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8">We are located in Sherabad Colony, Karachi. Reach out to schedule your visit.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)"/> {{ phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)"/> {{ b?.complete_address?.street }}, Karachi</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200">
            <div class="space-y-4">
              <input v-model="form.name" required placeholder="Your Name" class="w-full p-3 border rounded-md" />
              <input v-model="form.email" type="email" required placeholder="Your Email" class="w-full p-3 border rounded-md" />
              <textarea v-model="form.message" required placeholder="Your Message" class="w-full p-3 border rounded-md h-32"></textarea>
              <input v-model="form.website" type="text" tabindex="-1" aria-hidden="true" class="hidden" />
              <UButton type="submit" :disabled="status === 'sending'" class="w-full justify-center bg-(--brand)">Send Message</UButton>
              <p v-if="status === 'success'" class="text-sm text-(--brand-ink)">Your email app should have opened.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 text-center text-slate-500 text-sm border-t">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${phone}`" class="flex-1 justify-center bg-(--brand)">Call Now</UButton>
      <UButton href="#contact" class="flex-1 justify-center bg-slate-800">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
