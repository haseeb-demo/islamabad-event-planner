<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  name: "Islamabad event planner",
  category: "Event planner",
  address: "Office # 102 Posh Arcard Plaza, near Post Office, G-9 Markaz G 9/1 G-9, Islamabad, Pakistan",
  phone: "+92 344 4137424",
  latitude: 33.6859612,
  longitude: 73.0326582,
  rating: 4,
  reviewCount: 4,
  reviewsPerRating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 3 },
  reviews: [
    { name: "Sana Masood", rating: 1, text: "Bad Experience with Islamabad Event Planner\nI had a very bad experience with Islamabad Event Planner and would not recommend them to anyone. I’m extremely disappointed with their service. Please be careful before booking them for your special events. I wouldn’t want anyone else to go through the same experience. They didn’t properly cover the wall at all; the curtains were still visible in the background. The table wasn’t properly covered either, and you could see the table underneath. There were no candles, no flowers, nothing at all.i had clearly explained what i exactly i wanted but the final results were completely different from what i had requested The overall setup was extremely disappointing and looked completely unprofessional.the decor was poorly done. I tried calling them several times but they didn’t even respond to my calls or listen to my voice msgs", date: "October 2026" },
    { name: "Rozia Begum", rating: 5, text: "", date: "January 2026" },
    { name: "Moeez Ali", rating: 5, text: "", date: "May 2021" },
    { name: "M.abdullah Khan", rating: 5, text: "", date: "September 2020" }
  ],
  hours: {
    Friday: ["Open 24 hours"],
    Monday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["10 AM–10 PM"],
    Thursday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["10 AM–10 PM"]
  }
}

const theme = {
  brand: '#0ea5e9',
  brandDark: '#0284c7',
  brandSoft: '#f0f9ff',
  brandInk: '#0369a1'
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Professional event planning services in G-9 Markaz, Islamabad. Contact ${business.name} at ${business.phone} for your next special event.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const todayHighlight = ref<string | null>(null)

onMounted(() => {
  const day = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  todayHighlight.value = day
})

const sections = [
  { id: 'about', label: 'About' },
  { id: 'reviews', label: 'Reviews' },
  { id: 'hours', label: 'Hours' },
  { id: 'location', label: 'Location' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="{ '--brand': theme.brand, '--brand-dark': theme.brandDark, '--brand-soft': theme.brandSoft, '--brand-ink': theme.brandInk }">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-(--brand) text-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <span class="font-bold text-xl tracking-tight">{{ business.name }}</span>
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="sec in sections" :key="sec.id" :href="`#${sec.id}`" class="text-sm font-medium hover:text-(--brand-ink)">{{ sec.label }}</a>
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2 rounded-full text-sm font-semibold transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden absolute w-full bg-white border-b border-stone-200 p-6 flex flex-col gap-4">
        <a v-for="sec in sections" :key="sec.id" :href="`#${sec.id}`" @click="isMenuOpen = false">{{ sec.label }}</a>
      </div>
    </header>

    <main id="main" class="scroll-smooth">
      <section class="max-w-7xl mx-auto px-6 py-20">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tighter mb-6">{{ business.name }}</h1>
        <p class="text-xl text-stone-600 mb-10 max-w-2xl">Professional event planning services in G-9 Markaz, Islamabad. We help create memorable experiences for your special events.</p>
        <div class="flex gap-4">
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full font-semibold transition-colors">Call {{ business.phone }}</a>
          <a href="#location" class="bg-stone-100 hover:bg-stone-200 px-8 py-4 rounded-full font-semibold transition-colors">Get Directions</a>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Event Planning</h2>
            <p class="text-lg leading-relaxed text-stone-700">Islamabad Event Planner provides comprehensive event management solutions. Whether it's a corporate function or a private celebration, we handle the logistics so you can enjoy your event. Based in G-9 Markaz, we serve clients throughout Islamabad with professional decor and management.</p>
          </div>
          <div class="bg-white p-2 rounded-2xl shadow-sm border border-stone-100">
             <div class="aspect-video bg-stone-100 rounded-xl flex items-center justify-center text-stone-400">Image of event setup</div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-10">Client Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(rev, i) in business.reviews" :key="i" class="p-6 border border-stone-200 rounded-xl">
              <div class="flex items-center gap-2 mb-4">
                <div v-for="star in 5" :key="star" :class="star <= rev.rating ? 'text-amber-400' : 'text-stone-300'">★</div>
              </div>
              <p class="text-stone-700 mb-4 whitespace-pre-line line-clamp-4">{{ rev.text || 'Great service!' }}</p>
              <div class="text-sm font-semibold">{{ rev.name }}</div>
              <div class="text-xs text-stone-500">{{ rev.date }}</div>
            </div>
          </div>
        </div>
      </section>

      <section id="hours" class="py-20">
        <div class="max-w-3xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-10">Opening Hours</h2>
          <div class="border border-stone-200 rounded-xl overflow-hidden">
            <div v-for="(times, day) in business.hours" :key="day" 
                 :class="['flex justify-between p-4 border-b last:border-0', todayHighlight === day ? 'bg-(--brand-soft)' : '']">
              <span class="font-medium">{{ day }}</span>
              <span class="text-stone-600">{{ times.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-20">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold mb-10">Visit Us</h2>
          <div class="grid md:grid-cols-2 gap-12">
            <div>
              <p class="text-lg mb-2 font-medium">{{ business.address }}</p>
              <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-semibold flex items-center gap-2 mb-6">
                Get Directions <UIcon name="i-lucide-arrow-right" />
              </a>
              <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="flex items-center gap-3 text-lg mb-2">
                <UIcon name="i-lucide-phone" /> {{ business.phone }}
              </a>
            </div>
            <div class="h-80 w-full rounded-2xl overflow-hidden bg-stone-100">
              <iframe :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" width="100%" height="100%" frameborder="0" loading="lazy" referrerpolicy="no-referrer-when-downgrade" :title="`Map showing ${business.name}`"></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-stone-50 border-t border-stone-200 py-12 text-center text-sm text-stone-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.</p>
    </footer>
  </div>
</template>
<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
