<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care services at ${b.value?.title || 'our clinic'} in Karachi. Expert dental treatments for your oral health.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care services at ${b.value?.title || 'our clinic'} in Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  twitterDescription: `Professional dental care services at ${b.value?.title || 'our clinic'} in Karachi.`
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const navOpen = ref(false)
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const formatPhone = (phone: string) => phone ? phone.replace(/\s+/g, '') : ''

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // Honeypot
  
  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-8 items-center font-medium text-sm">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#hours" class="hover:text-(--brand)">Hours</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${formatPhone(b?.phone || '')}`" color="cyan" variant="solid" size="sm">Call Now</UButton>
        </div>

        <button @click="navOpen = !navOpen" class="md:hidden p-2" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="navOpen" class="md:hidden border-t p-4 flex flex-col gap-4">
        <a href="#about" @click="navOpen = false">About</a>
        <a href="#hours" @click="navOpen = false">Hours</a>
        <a href="#contact" @click="navOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <section class="mb-24 text-center">
        <h1 class="text-4xl sm:text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-slate-950">{{ b?.title }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional dental care and oral health solutions in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${formatPhone(b?.phone || '')}`" size="lg" variant="solid" color="cyan">Call for Appointment</UButton>
        </div>
      </section>

      <section id="about" class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <h2 class="text-3xl font-bold mb-4">About Our Practice</h2>
          <p class="text-slate-600 leading-relaxed">Dr Sami Dental Surgery provides comprehensive dental care in the Garden West area of Karachi. We are committed to maintaining your oral health through professional and compassionate treatment.</p>
        </div>
        <div v-if="b?.thumbnail" class="rounded-2xl overflow-hidden shadow-lg">
          <img :src="b.thumbnail" :alt="b.title" class="w-full h-auto" loading="eager" referrerpolicy="no-referrer" />
        </div>
      </section>

      <section id="hours" class="mb-24 bg-(--brand-soft) p-8 rounded-2xl">
        <h2 class="text-3xl font-bold mb-8 text-center">Opening Hours</h2>
        <div class="max-w-md mx-auto grid grid-cols-2 gap-4 text-center">
          <div v-for="(times, day) in b?.open_hours" :key="day" :class="{'font-bold text-(--brand-ink)': day === today}">
            <span class="block text-sm font-semibold uppercase tracking-wider">{{ day }}</span>
            <span class="text-lg">{{ times.join(', ') }}</span>
          </div>
        </div>
      </section>

      <section id="contact" class="grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
          <div class="space-y-4">
            <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> <span>{{ b?.complete_address?.city }}, {{ b?.complete_address?.postal_code }}</span></div>
            <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> <a :href="`tel:${formatPhone(b?.phone || '')}`">{{ b?.phone }}</a></div>
          </div>
        </div>
        
        <form @submit.prevent="submitForm" class="bg-white p-6 rounded-2xl border shadow-sm">
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="contactForm.name" required class="w-full border rounded-md p-2" />
          </div>
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="contactForm.email" type="email" required class="w-full border rounded-md p-2" />
          </div>
          <div class="mb-4">
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="contactForm.message" required class="w-full border rounded-md p-2 h-24" />
          </div>
          <input v-model="contactForm.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
          <p class="text-xs text-slate-500 mb-4">This form opens your email app with your message ready to send.</p>
          <UButton type="submit" :disabled="formStatus === 'sending'" color="cyan">Send Enquiry</UButton>
        </form>
      </section>
    </main>

    <footer class="border-t py-12 mt-12 bg-slate-50 text-center">
      <p class="text-slate-600">&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${formatPhone(b?.phone || '')}`" class="flex-1 justify-center" color="cyan">Call</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" target="_blank" class="flex-1 justify-center" variant="outline" color="cyan">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
