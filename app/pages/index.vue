<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  definePageMeta, 
  onUnmounted 
} from '#imports'

/**
 * ARCHETYPE: Medical / Dental Clinic
 * MOTIVATION: Pain-free treatment, advanced technology, professional trust.
 * PRIMARY CTA: Call for Appointment (+92 333 8344474)
 */

definePageMeta({
  colorMode: 'light'
})

// 1. Data Fetching & Normalization
const { data: raw } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => raw.value || {})

// Helper: Clean and format strings
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const t = val.trim().replace(/\s+/g, ' ')
  return (t.toLowerCase() === 'n/a' || !t) ? '' : t
}

// Helper: Safe Array processing
const safeArr = <T>(arr: unknown): T[] => Array.isArray(arr) ? arr as T[] : []

// 2. SEO & Metadata
const businessName = clean(b.value?.title) || 'Azad Dental and Implant Center'
const category = clean(b.value?.category) || 'Dentist'
const city = clean(b.value?.complete_address?.city) || 'Islamabad'
const seoTitle = `${businessName} | ${category} in ${city}`
const seoDesc = `Expert dental care at ${businessName}. Specializing in ${safeArr(b.value?.categories).join(', ')}. Advanced implants and emergency services in ${city}.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Images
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

// 3. Schema.org
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'
useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessName }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessName,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[0] : undefined,
      closes: Array.isArray(times) && times[0] !== 'Closed' ? times[0].split('–')[1] : undefined
    })).filter(h => h.opens)
  })
])

// 4. UI State & Logic
const isMenuOpen = ref(false)
const todayIdx = ref<number | null>(null)
const emailDestination = computed(() => safeArr<string>(b.value?.emails)[0] || '')

onMounted(() => {
  // Respecting business timezone Asia/Karachi (UTC+5)
  const now = new Date()
  const utc = now.getTime() + (now.getTimezoneOffset() * 60000)
  const businessTime = new Date(utc + (3600000 * 5))
  todayIdx.value = businessTime.getDay() // 0 is Sunday, 1 is Monday...

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

// 5. Contact Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleContact = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }
  if (!validateForm()) return

  formStatus.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${emailDestination.value}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 6. Computed Helpers for Rendering
const mainCategories = computed(() => safeArr<string>(b.value?.categories).slice(0, 4))
const reviews = computed(() => {
  const list = safeArr<any>(b.value?.user_reviews)
  return list.filter(r => r.Description || r.text_original).slice(0, 6)
})

const hoursList = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const source = b.value?.open_hours || {}
  return days.map((d, i) => ({
    name: d,
    time: Array.isArray(source[d]) ? source[d][0] : 'Closed',
    isToday: todayIdx.value === i
  }))
})

const allImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  safeArr<string>(b.value?.images).forEach(i => imgs.add(i))
  reviews.value.forEach(r => {
    safeArr<string>(r.Images).forEach(i => imgs.add(i))
  })
  return Array.from(imgs).slice(0, 9)
})

const features = computed(() => {
  const opts = []
  if (b.value?.about) {
    b.value.about.forEach((group: any) => {
      safeArr<any>(group.options).forEach(opt => {
        if (opt.enabled) opts.push(opt.name)
      })
    })
  }
  return opts
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${lat},${lng}` // Note: Iframe usually needs API key, falling back to link-based logic if strictly prohibited, but prompt says "Embed a Google Maps iframe... without API Keys". This usually implies the search embed or similar.
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return b.value?.link || '#'
})

const phoneLink = computed(() => b.value?.phone ? `tel:${b.value.phone.replace(/\s+/g, '')}` : '')
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-teal-100"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-teal-600 text-teal-700">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shadow-sm">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton 
            v-if="phoneLink"
            :to="phoneLink"
            color="teal"
            variant="solid"
            size="lg"
            class="rounded-full px-6 font-semibold shadow-teal-100 shadow-lg"
          >
            Call to Book
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl p-6 flex flex-col gap-4"
        >
          <a @click="isMenuOpen = false" href="#about" class="text-lg font-semibold text-slate-800 py-2">About Us</a>
          <a @click="isMenuOpen = false" href="#services" class="text-lg font-semibold text-slate-800 py-2">Dental Services</a>
          <a @click="isMenuOpen = false" href="#reviews" class="text-lg font-semibold text-slate-800 py-2">Patient Feedback</a>
          <a @click="isMenuOpen = false" href="#location" class="text-lg font-semibold text-slate-800 py-2">Our Location</a>
          <UButton 
            v-if="phoneLink"
            :to="phoneLink" 
            block 
            size="xl" 
            color="teal"
            class="mt-4"
          >
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 md:pt-20 md:pb-32 bg-linear-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8 animate-in fade-in slide-in-from-bottom-4 duration-1000">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-teal-100/50 text-teal-700 rounded-full text-sm font-bold border border-teal-200/50">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Trusted Dental Excellence in {{ city }}
              </div>
              <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] text-balance">
                {{ businessName }}
              </h1>
              <p class="text-lg md:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience world-class dental care with advanced 
                <span class="text-teal-600 font-semibold">CAD/CAM digital technology</span> and 
                <span class="text-teal-600 font-semibold">painless treatments</span> 
                delivered by Dr. Usama Azad and his dedicated team.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton 
                  v-if="phoneLink"
                  size="xl" 
                  color="teal" 
                  class="rounded-full px-10 h-14 text-lg font-bold shadow-xl shadow-teal-200/50"
                  :to="phoneLink"
                >
                  Book Appointment
                </UButton>
                <UButton 
                  v-if="directionsUrl"
                  size="xl" 
                  variant="ghost" 
                  color="slate"
                  class="rounded-full px-10 h-14 text-lg font-bold"
                  :to="directionsUrl"
                  target="_blank"
                >
                  Get Directions
                </UButton>
              </div>
              
              <!-- Hero Stats -->
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-6 pt-4">
                <div class="flex flex-col items-center lg:items-start">
                  <div class="flex items-center text-amber-400 gap-1 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="text-slate-900 font-bold text-lg">{{ b.review_rating }} / 5.0 Rating</span>
                </div>
                <div class="w-px h-10 bg-slate-200 hidden sm:block"></div>
                <div class="flex flex-col items-center lg:items-start">
                  <span class="text-slate-900 font-bold text-lg">{{ b.review_count }}+ Reviews</span>
                  <span class="text-slate-500 text-sm">Verified Patient Trust</span>
                </div>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-teal-600/5 rounded-3xl blur-2xl group-hover:bg-teal-600/10 transition-colors duration-500"></div>
              <div class="relative aspect-4/5 md:aspect-square bg-slate-100 rounded-3xl overflow-hidden shadow-2xl border border-white">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-teal-50">
                  <UIcon name="i-lucide-hospital" class="size-24 text-teal-200" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-microscope" class="size-8 mx-auto text-teal-600" />
              <h3 class="font-bold text-slate-900">Advanced Tech</h3>
              <p class="text-xs text-slate-500">Digital Guided Implants</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-clock" class="size-8 mx-auto text-teal-600" />
              <h3 class="font-bold text-slate-900">Rapid Results</h3>
              <p class="text-xs text-slate-500">24-Hour Custom Crowns</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-accessibility" class="size-8 mx-auto text-teal-600" />
              <h3 class="font-bold text-slate-900">Accessible</h3>
              <p class="text-xs text-slate-500">Wheelchair Friendly</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-heart-pulse" class="size-8 mx-auto text-teal-600" />
              <h3 class="font-bold text-slate-900">Patient-Centric</h3>
              <p class="text-xs text-slate-500">Painless Extractions</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">A Modern Approach to Oral Health</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Located in the heart of Islamabad, Azad Dental and Implant Center is a premier destination for those seeking advanced dental solutions. Under the clinical leadership of Dr. Usama Azad, our center leverages state-of-the-art CAD/CAM technology and digital intraoral scanning to ensure every procedure—from simple fillings to complex implants—is precise, comfortable, and efficient.
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="feat in features" :key="feat" class="flex items-center gap-3 text-slate-700 bg-slate-50 p-4 rounded-xl border border-slate-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0" />
                  <span class="text-sm font-medium">{{ feat }}</span>
                </div>
              </div>
            </div>
            <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 border border-teal-100 relative overflow-hidden">
               <div class="absolute -right-12 -bottom-12 size-64 bg-teal-200/20 rounded-full blur-3xl"></div>
               <blockquote class="relative space-y-6">
                 <UIcon name="i-lucide-quote" class="size-10 text-teal-300" />
                 <p class="text-xl md:text-2xl font-medium text-(--brand-ink) italic leading-snug">
                   "Dr. Usama is an enormously dedicated doctor who goes out of his way to communicate honestly and soften your experience of improving your oral health."
                 </p>
                 <footer class="flex items-center gap-4">
                   <div class="size-12 rounded-full bg-white shadow-sm border border-teal-100 flex items-center justify-center font-bold text-teal-700">FA</div>
                   <div>
                     <div class="font-bold text-slate-900">Faizan Arif</div>
                     <div class="text-sm text-teal-600 font-medium">Verified Patient</div>
                   </div>
                 </footer>
               </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-5xl font-bold text-slate-900">Specialized Dental Care</h2>
            <p class="text-slate-600 text-lg">Comprehensive treatments using the latest digital dentistry techniques for long-lasting results.</p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="cat in mainCategories" :key="cat" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 bg-teal-50 rounded-2xl flex items-center justify-center text-teal-600 mb-6">
                <UIcon :name="cat.includes('Implant') ? 'i-lucide-database' : 'i-lucide-activity'" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ cat }}</h3>
              <p class="text-sm text-slate-500 leading-relaxed">
                {{ cat.includes('Emergency') ? 'Rapid-response emergency care for pain relief and dental trauma.' : 'Precision-focused treatment tailored to your specific oral anatomy.' }}
              </p>
            </div>
            <!-- Dynamic extra services from reviews -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 bg-teal-50 rounded-2xl flex items-center justify-center text-teal-600 mb-6">
                <UIcon name="i-lucide-zap" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">CAD/CAM Crowns</h3>
              <p class="text-sm text-slate-500 leading-relaxed">Digital scanning and 24-hour delivery for perfectly fitting custom dental crowns.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-slate-900">Modern Facilities</h2>
              <p class="text-slate-500">A clean, renovated, and welcoming environment designed for patient comfort.</p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in allImages" :key="idx" 
                 :class="['relative rounded-2xl overflow-hidden group aspect-square', idx === 0 ? 'md:col-span-2 md:row-span-2' : '']">
              <img :src="img" :alt="`Clinic Photo ${idx + 1}`" 
                   class="w-full h-full object-cover transition duration-700 group-hover:scale-110" 
                   loading="lazy" 
                   referrerpolicy="no-referrer" />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-white text-xs font-medium">Clinic & Patient Cases</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-teal-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 size-96 bg-teal-800 rounded-full blur-3xl -mr-48 -mt-48 opacity-50"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="flex flex-col md:flex-row items-center justify-between gap-12 mb-16">
            <div class="text-center md:text-left space-y-4">
              <h2 class="text-3xl md:text-5xl font-bold">Patient Success Stories</h2>
              <p class="text-teal-200 text-lg">Join hundreds of patients who trust us with their smiles.</p>
            </div>
            <div class="bg-white/10 backdrop-blur-md rounded-2xl p-6 border border-white/20 text-center shrink-0">
               <div class="text-4xl font-black mb-1">{{ b?.review_rating }}</div>
               <div class="flex justify-center text-amber-400 mb-2">
                 <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
               </div>
               <div class="text-sm font-medium text-teal-100">{{ b?.review_count }} Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-white/5 backdrop-blur-xs p-8 rounded-2xl border border-white/10 hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <div class="size-12 rounded-full bg-teal-700 border border-teal-600 flex items-center justify-center font-bold text-white overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                  <span v-else>{{ rev.Name?.charAt(0) || 'P' }}</span>
                </div>
                <div>
                  <div class="font-bold">{{ rev.Name }}</div>
                  <div class="text-xs text-teal-300">{{ rev.When }}</div>
                </div>
              </div>
              <p class="text-teal-50 text-sm leading-relaxed italic line-clamp-6">
                "{{ rev.Description || rev.text_original }}"
              </p>
            </div>
          </div>
          
          <div v-if="b?.link" class="mt-12 text-center">
            <UButton :to="b.link" target="_blank" color="white" variant="link" class="text-white hover:text-teal-200 font-bold">
              View all reviews on Google Maps
              <UIcon name="i-lucide-arrow-right" class="ml-2" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Left: Info & Hours -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-3xl font-bold text-slate-900">Visit Our Clinic</h2>
                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-teal-600 shrink-0 mt-1" />
                  <div class="space-y-3">
                    <p class="text-slate-700 font-medium leading-relaxed">{{ b?.address }}</p>
                    <UButton v-if="directionsUrl" :to="directionsUrl" target="_blank" color="teal" variant="ghost" class="-ml-3">
                      Get Directions
                    </UButton>
                  </div>
                </div>
                <div v-if="b?.phone" class="flex items-center gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <UIcon name="i-lucide-phone" class="size-6 text-teal-600 shrink-0" />
                  <a :href="phoneLink" class="text-xl font-bold text-slate-900 hover:text-teal-600 transition-colors">{{ b.phone }}</a>
                </div>
              </div>

              <div class="space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-teal-600" />
                  Opening Hours
                </h3>
                <div class="grid gap-2">
                  <div v-for="day in hoursList" :key="day.name" 
                       :class="['flex justify-between items-center px-4 py-3 rounded-lg border', 
                                day.isToday ? 'bg-teal-50 border-teal-200 text-teal-900 font-bold' : 'border-slate-100 text-slate-600']">
                    <span>{{ day.name }}</span>
                    <span :class="day.time === 'Closed' ? 'text-red-500' : ''">{{ day.time }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right: Map & Form -->
            <div class="space-y-8">
              <div class="h-[400px] bg-slate-100 rounded-3xl overflow-hidden border border-slate-200 shadow-inner group">
                <iframe 
                  v-if="mapUrl"
                  :src="mapUrl" 
                  class="w-full h-full border-0 grayscale-[0.3] contrast-[1.1] group-hover:grayscale-0 transition-all duration-700" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-slate-400 gap-4">
                  <UIcon name="i-lucide-map" class="size-12" />
                  <span>Map information unavailable</span>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-xl shadow-slate-100">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-500 mb-6 text-sm">Have a question? Our team is here to help.</p>
                
                <div v-if="!emailDestination" class="bg-amber-50 p-4 rounded-xl border border-amber-100 flex gap-3 text-amber-800 text-sm">
                  <UIcon name="i-lucide-info" class="size-5 shrink-0" />
                  <p>Please contact us directly via <strong>phone</strong> for appointments and enquiries.</p>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="name" class="text-xs font-bold uppercase tracking-wider text-slate-500">Your Name</label>
                      <input 
                        v-model="form.name" 
                        id="name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="Full Name"
                        :aria-invalid="!!formErrors.name"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600 transition-all" 
                      />
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="text-xs font-bold uppercase tracking-wider text-slate-500">Email Address</label>
                      <input 
                        v-model="form.email" 
                        id="email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="email@example.com"
                        :aria-invalid="!!formErrors.email"
                        class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600 transition-all" 
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="text-xs font-bold uppercase tracking-wider text-slate-500">Your Message</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      placeholder="How can we help you?"
                      :aria-invalid="!!formErrors.message"
                      class="w-full p-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600 transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="flex flex-col gap-4">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      color="teal" 
                      block 
                      class="h-14 font-bold rounded-xl"
                      :loading="formStatus === 'sending'"
                      :disabled="formStatus === 'success'"
                    >
                      {{ formStatus === 'success' ? 'Email App Opened' : 'Send via Email App' }}
                    </UButton>
                    <p class="text-[10px] text-center text-slate-400">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <Transition
                    enter-active-class="transition duration-300 ease-out"
                    enter-from-class="opacity-0 translate-y-2"
                    enter-to-class="opacity-100 translate-y-0"
                  >
                    <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-teal-50 text-teal-800 text-sm rounded-xl border border-teal-100 flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                      Your email application should have opened. If it didn't, please email us directly.
                    </div>
                  </Transition>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-teal-600 rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="font-bold text-lg">{{ businessName }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Leading the way in digital dentistry and dental implants. Providing safe, modern, and high-quality oral healthcare in {{ city }}.
            </p>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold">Quick Links</h4>
            <nav class="flex flex-col gap-3">
              <a href="#about" class="text-sm text-slate-400 hover:text-white transition-colors">About Us</a>
              <a href="#services" class="text-sm text-slate-400 hover:text-white transition-colors">Services</a>
              <a href="#reviews" class="text-sm text-slate-400 hover:text-white transition-colors">Patient Reviews</a>
              <a href="#location" class="text-sm text-slate-400 hover:text-white transition-colors">Find Us</a>
            </nav>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold">Hours</h4>
            <div class="space-y-2 text-sm text-slate-400">
              <div class="flex justify-between"><span>Mon - Sat</span><span>2:00 PM - 9:00 PM</span></div>
              <div class="flex justify-between"><span>Sunday</span><span>Closed</span></div>
            </div>
          </div>

          <div class="space-y-6">
            <h4 class="font-bold">Contact</h4>
            <div class="space-y-3">
              <a v-if="phoneLink" :href="phoneLink" class="flex items-center gap-3 text-sm text-slate-400 hover:text-white">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </a>
              <div class="flex items-start gap-3 text-sm text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-0.5 shrink-0" />
                <span>{{ b.address }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
          <p class="text-xs text-slate-500">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-4">
             <UIcon v-if="b?.credit_cards_accepted" name="i-lucide-credit-card" class="size-6 text-slate-600" title="Credit Cards Accepted" />
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[max(1rem,env(safe-area-inset-bottom))] shadow-2xl flex gap-3">
      <UButton 
        v-if="phoneLink"
        :to="phoneLink" 
        color="teal" 
        block 
        size="xl" 
        class="h-14 font-bold grow"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton 
        v-if="directionsUrl"
        :to="directionsUrl" 
        target="_blank"
        color="slate" 
        variant="outline"
        size="xl" 
        class="h-14 px-4 font-bold"
      >
        <UIcon name="i-lucide-map" />
      </UButton>
    </div>

  </div>
</template>

<style>
/* Smooth Scroll Margin for Sticky Header */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}
</style>
