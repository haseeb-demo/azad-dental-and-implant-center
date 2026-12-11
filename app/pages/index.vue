<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  definePageMeta, 
  onUnmounted 
} from '#imports'
import { 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  useSchemaOrg 
} from '#imports'

/**
 * UTILITIES & NORMALIZATION
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

/**
 * DATA FETCHING
 */
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value)

/**
 * BRANDING & COLORS
 */
const brandStyles = {
  '--brand': '#0d9488', // teal-600
  '--brand-dark': '#0f766e', // teal-700
  '--brand-soft': '#f0fdfa', // teal-50
  '--brand-ink': '#134e4a', // teal-900
}

/**
 * SEO & METADATA
 */
const businessTitle = cleanString(b.value?.title) || 'Azad Dental and Implant Center'
const businessCategory = cleanString(b.value?.category) || 'Dentist'
const city = cleanString(b.value?.complete_address?.city) || 'Islamabad'

useSeoMeta({
  title: `${businessTitle} | ${businessCategory} in ${city}`,
  description: `Experience advanced dental care at ${businessTitle}. Specialized in dental implants, CAD/CAM crowns, and emergency services in ${city}. Trusted by families for pain-free treatments.`,
  ogTitle: `${businessTitle} | Expert Dental Care in ${city}`,
  ogDescription: `High-quality dental implants, digital scanning, and restorative procedures at ${businessTitle}. Located opposite DHA Phase-2, Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

/**
 * STRUCTURED DATA
 */
useSchemaOrg([
  defineWebSite({
    name: businessTitle,
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude),
    },
    telephone: b.value?.phone || '',
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: safeArray(times)[0]?.split('–')[0]?.trim() || '',
      closes: safeArray(times)[0]?.split('–')[1]?.trim() || '',
    })),
    image: b.value?.thumbnail || '',
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
  })
])

/**
 * COMPONENT STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

/**
 * CONTACT FORM LOGIC
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || ''
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * COMPUTED DATA
 */
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
]

const services = [
  { 
    title: 'Dental Implants', 
    desc: 'Expertly placed implants using advanced guided surgery for natural-looking results.',
    icon: 'i-lucide-award'
  },
  { 
    title: 'Digital Scanning & CAD/CAM', 
    desc: 'Precision digital impressions and custom Zirconia crowns crafted within 24 hours.',
    icon: 'i-lucide-scan'
  },
  { 
    title: 'Emergency Dentistry', 
    desc: 'Prompt and professional emergency dental services for immediate relief.',
    icon: 'i-lucide-stethoscopes'
  },
  { 
    title: 'Endodontics', 
    desc: 'Technically demanding root repair and treatments using latest MTA technology.',
    icon: 'i-lucide-activity'
  }
]

const reviews = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push({ url: b.value.thumbnail, type: 'Official' })
  
  safeArray(b.value?.user_reviews).forEach(r => {
    safeArray(r.Images).forEach(img => {
      imgs.push({ url: img, type: 'Customer Photo' })
    })
  })
  
  // Deduplicate and limit
  const unique = Array.from(new Set(imgs.map(i => i.url))).map(url => imgs.find(i => i.url === url))
  return unique.slice(0, 9)
})

const mapUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_NO_KEY_RESTRICTION&q=${lat},${lng}`
  }
  const addr = b.value?.address
  if (addr) {
    return `https://www.google.com/maps?q=${encodeURIComponent(addr)}&output=embed`
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  if (b.value?.address) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  return null
})

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans antialiased">
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex-shrink-0">
            <span class="text-xl md:text-2xl font-bold text-gray-900 tracking-tight">
              Azad<span class="text-(--brand-ink)">Dental</span>
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
          </nav>

          <div class="hidden md:flex items-center space-x-4">
            <UButton 
              v-if="b?.phone" 
              :to="`tel:${b.phone}`" 
              color="teal" 
              variant="solid" 
              class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6 shadow-sm"
            >
              Call Now
            </UButton>
          </div>

          <!-- Mobile Toggle -->
          <div class="md:hidden">
            <button 
              @click="toggleMenu" 
              class="p-2 text-gray-600 hover:text-gray-900 focus:outline-hidden"
              aria-label="Toggle menu"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 absolute w-full shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href" 
              @click="closeMenu"
              class="block px-3 py-3 text-base font-medium text-gray-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-md"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton 
                v-if="b?.phone" 
                :to="`tel:${b.phone}`" 
                block 
                color="teal" 
                class="bg-(--brand) py-3 rounded-xl"
              >
                Call Clinic
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative bg-white pt-10 pb-16 md:pt-20 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge variant="soft" color="teal" class="mb-4 bg-(--brand-soft) text-(--brand-ink) border-teal-100/50">
                {{ b?.category || 'Expert Dentist' }} in {{ city }}
              </UBadge>
              <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight md:leading-[1.1] text-balance">
                {{ businessTitle }}
              </h1>
              <p class="mt-6 text-lg md:text-xl text-gray-600 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
                Advanced dental solutions including guided implants, digital CAD/CAM technology, and restorative endodontics. Committed to providing a gentle, stress-free experience for your entire family.
              </p>
              
              <div class="mt-8 flex flex-col sm:flex-row justify-center lg:justify-start gap-4">
                <UButton 
                  v-if="b?.phone"
                  size="xl" 
                  :to="`tel:${b.phone}`" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all active:scale-95"
                >
                  Book an Appointment
                </UButton>
                <UButton 
                  v-if="directionsUrl"
                  size="xl" 
                  variant="outline" 
                  :to="directionsUrl" 
                  target="_blank"
                  class="border-gray-200 text-gray-700 hover:bg-gray-50 px-8 py-4 rounded-xl transition-all"
                >
                  Get Directions
                </UButton>
              </div>

              <div v-if="b?.review_rating" class="mt-10 flex items-center justify-center lg:justify-start space-x-4">
                <div class="flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= Math.round(b.review_rating) ? 'text-yellow-400 fill-yellow-400' : 'text-gray-200'" />
                </div>
                <span class="text-sm font-medium text-gray-600">
                  <span class="text-gray-900 font-bold">{{ b.review_rating }} / 5</span> rating from {{ b.review_count }} patients
                </span>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-4/5 md:aspect-square rounded-3xl overflow-hidden shadow-2xl bg-gray-100 border-4 border-white">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessTitle" 
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                >
                <div v-else class="w-full h-full flex items-center justify-center bg-teal-50">
                   <UIcon name="i-lucide-hospital" class="size-32 text-teal-200" />
                </div>
              </div>
              <!-- Decorative Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block border border-gray-100 max-w-[240px]">
                <div class="flex items-center space-x-3 mb-2">
                  <div class="p-2 bg-green-50 rounded-lg">
                    <UIcon name="i-lucide-clock" class="size-5 text-green-600" />
                  </div>
                  <span class="text-xs font-bold text-gray-500 uppercase tracking-wider">Fast Turnaround</span>
                </div>
                <p class="text-sm font-semibold text-gray-800">Custom crowns delivered within 24 hours using digital tech.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-gray-50 py-12 md:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || '50+' }}</div>
              <div class="text-sm text-gray-500 mt-1 uppercase tracking-widest font-semibold">Happy Patients</div>
            </div>
            <div class="text-center border-l border-gray-200">
              <div class="text-3xl font-bold text-(--brand-ink)">24h</div>
              <div class="text-sm text-gray-500 mt-1 uppercase tracking-widest font-semibold">Crown Delivery</div>
            </div>
            <div class="text-center border-l border-gray-200">
              <div class="text-3xl font-bold text-(--brand-ink)">Digital</div>
              <div class="text-sm text-gray-500 mt-1 uppercase tracking-widest font-semibold">CAD/CAM Tech</div>
            </div>
            <div class="text-center border-l border-gray-200">
              <div class="text-3xl font-bold text-(--brand-ink)">99%</div>
              <div class="text-sm text-gray-500 mt-1 uppercase tracking-widest font-semibold">Satisfaction</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="order-2 md:order-1">
              <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 tracking-tight">Expert Care by Dr. Usama Azad</h2>
              <p class="mt-6 text-lg text-gray-600 leading-relaxed">
                At Azad Dental and Implant Center, we combine years of expertise with the latest technological advancements in dentistry. Our clinic is recognized for its dedication to quality treatment, honest communication, and patient comfort.
              </p>
              <p class="mt-4 text-lg text-gray-600 leading-relaxed">
                Whether you're visiting for a routine checkup or a complex guided implant surgery, our team—led by Dr. Usama Azad—is focused on delivering phenomenal results every single time. Our patients travel from across the region specifically to trust us with their oral health.
              </p>
              <ul class="mt-8 space-y-4">
                <li v-for="feat in ['Modern, clean & renovated clinic', 'Digital intraoral scanners', 'Precision guided surgery', 'Zirconia & premium materials']" :key="feat" class="flex items-center space-x-3">
                  <div class="flex-shrink-0 size-5 rounded-full bg-teal-100 flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-3 text-teal-700" />
                  </div>
                  <span class="text-gray-700 font-medium">{{ feat }}</span>
                </li>
              </ul>
            </div>
            <div class="order-1 md:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square bg-gray-100 rounded-2xl overflow-hidden shadow-lg">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLfGHcxPUPWlfvqgs0Qbeh_Mb8aDSWJafvHSG4uz59Z1BfzU98wEa8H-pr-5OuWMH7i0ybahuYL_T_10UOxMxpVy5M4JQBpVv8V2dSIG-D5un12z8-lFR3kU1muDQog3uqv1-LKdofxuRkSL=k-no" alt="Dental Office" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-500" referrerpolicy="no-referrer">
                </div>
                <div class="aspect-square bg-(--brand-soft) rounded-2xl flex items-center justify-center p-8 text-center">
                  <p class="text-(--brand-ink) font-bold text-sm">Renovated DHA Branch Clinic</p>
                </div>
              </div>
              <div class="space-y-4">
                 <div class="aspect-square bg-gray-100 rounded-2xl overflow-hidden shadow-lg">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLd5Q6SOk1XGlg4iLbT6sfFu966NZXafEhAkKUwSVt_yv31mkx-nLV0CYigOXdyOA_LKRKKo20h3EkgaXIXX8lxKT9bx3AOtZI3m-DpeUMTpjEX9a_e205PCyWtv62C1WcCg_ng39xqbZ9Vm=k-no" alt="Advanced Equipment" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-500" referrerpolicy="no-referrer">
                </div>
                <div class="aspect-square bg-gray-900 rounded-2xl flex items-center justify-center p-6 text-white">
                  <div>
                    <div class="text-3xl font-bold mb-1">4.8</div>
                    <p class="text-xs text-gray-400 uppercase tracking-wider font-bold">Google Rating</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900">Advanced Dental Solutions</h2>
            <p class="mt-4 text-lg text-gray-600">Utilizing modern technology to ensure precise, pain-free, and high-quality results for all patients.</p>
          </div>

          <div class="mt-16 grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-xl transition-all duration-300 group border border-gray-100">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-7 text-(--brand-ink) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
              <p class="text-gray-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div v-if="b?.categories?.length" class="mt-12 flex flex-wrap justify-center gap-2">
            <UBadge v-for="cat in safeArray(b.categories)" :key="cat" variant="outline" class="rounded-full px-4 py-1.5 border-gray-200 text-gray-600 bg-white shadow-xs">
              {{ cat }}
            </UBadge>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900">Clinic Gallery</h2>
              <p class="mt-4 text-lg text-gray-600">A look inside our modern facility and the results we achieve for our community.</p>
            </div>
            <div v-if="b?.link" class="shrink-0">
               <UButton :to="b.link" target="_blank" variant="link" color="teal" class="font-bold text-(--brand-ink)">
                 View on Google Maps <UIcon name="i-lucide-external-link" class="ml-2" />
               </UButton>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="img.url" 
              class="relative overflow-hidden rounded-2xl aspect-square bg-gray-100 group shadow-sm"
              :class="idx === 0 ? 'col-span-2 md:col-span-1 md:row-span-2' : ''"
            >
              <img 
                :src="img.url" 
                :alt="`Azad Dental Gallery ${idx + 1}`" 
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              >
              <div v-if="img.type === 'Customer Photo'" class="absolute top-3 right-3 bg-white/90 backdrop-blur-xs px-2 py-1 rounded-md text-[10px] font-bold uppercase tracking-widest text-gray-600 shadow-xs">
                Patient Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section v-if="reviews.length > 0" id="reviews" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900">What Our Patients Say</h2>
            <div class="mt-4 flex items-center justify-center space-x-2">
              <span class="text-2xl font-black text-gray-900">{{ b?.review_rating || '4.8' }}</span>
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-gray-500 font-medium">({{ b?.review_count || '57' }} Google Reviews)</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 flex flex-col">
              <div class="flex items-center mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-white shadow-md" />
                <div class="ml-4">
                  <div class="text-base font-bold text-gray-900">{{ review.Name }}</div>
                  <div class="text-xs text-gray-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= review.Rating ? 'text-yellow-400 fill-yellow-400' : 'text-gray-200'" />
              </div>
              <p class="text-gray-700 leading-relaxed italic line-clamp-6 text-sm">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
          
          <div v-if="b?.reviews_link" class="mt-12 text-center">
            <UButton :to="b.reviews_link" target="_blank" color="gray" variant="ghost" class="font-bold">
              Read all Google Reviews <UIcon name="i-lucide-chevron-right" class="ml-1" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1">
              <h2 class="text-3xl font-extrabold text-gray-900 mb-8">Visit Our Clinic</h2>
              
              <div class="space-y-8">
                <div>
                  <h3 class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-4">Opening Hours</h3>
                  <div class="space-y-3">
                    <div 
                      v-for="(hours, day) in b?.open_hours" 
                      :key="day" 
                      class="flex justify-between text-sm py-1 border-b border-gray-50"
                      :class="todayDay === day ? 'font-bold text-(--brand-ink)' : 'text-gray-600'"
                    >
                      <span class="w-24">{{ day }}</span>
                      <span class="text-right">{{ safeArray(hours)[0] || 'Closed' }}</span>
                    </div>
                  </div>
                </div>

                <div>
                  <h3 class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-4">Contact Info</h3>
                  <div class="space-y-4">
                    <div v-if="b?.address" class="flex items-start space-x-4">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                      <span class="text-sm text-gray-600 leading-snug">{{ b.address }}</span>
                    </div>
                    <div v-if="b?.phone" class="flex items-center space-x-4">
                      <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0" />
                      <a :href="`tel:${b.phone}`" class="text-sm text-gray-900 font-bold hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div class="w-full h-[400px] md:h-[500px] rounded-3xl overflow-hidden bg-gray-100 shadow-inner relative">
                <iframe
                  v-if="mapUrl"
                  :src="mapUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  allowfullscreen
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-gray-400">
                  <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                  <p>Map view unavailable</p>
                </div>
                
                <div v-if="directionsUrl" class="absolute bottom-6 right-6">
                  <UButton :to="directionsUrl" target="_blank" size="lg" color="white" class="shadow-xl rounded-full font-bold px-6 border-none text-gray-900">
                    <UIcon name="i-lucide-navigation" class="mr-2 text-blue-600" /> Get Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-20 bg-gray-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900">Frequently Asked Questions</h2>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl shadow-sm border border-gray-100 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer list-none focus:outline-hidden">
                <h3 class="text-lg font-bold text-gray-900">Do you offer 24-hour dental service?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-gray-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="mt-4 text-gray-600 leading-relaxed border-t border-gray-50 pt-4">
                Our standard hours are 2 PM to 9 PM, Monday through Saturday. For specific emergencies during our operating hours, we prioritize immediate care. We are closed on Sundays.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-gray-100 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer list-none focus:outline-hidden">
                <h3 class="text-lg font-bold text-gray-900">How quickly can I get a custom dental crown?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-gray-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="mt-4 text-gray-600 leading-relaxed border-t border-gray-50 pt-4">
                Using our advanced digital scanning and modern CAD/CAM technology, we are often able to provide beautifully crafted custom dental crowns within just 24 hours.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-gray-100 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer list-none focus:outline-hidden">
                <h3 class="text-lg font-bold text-gray-900">Where is the clinic located?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-gray-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="mt-4 text-gray-600 leading-relaxed border-t border-gray-50 pt-4">
                We are located in the Ideal International Hospital, Opposite Chenone, Opposite DHA Phase-2 on Main GT Road, Islamabad.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-gray-100 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer list-none focus:outline-hidden">
                <h3 class="text-lg font-bold text-gray-900">Is the clinic wheelchair accessible?</h3>
                <UIcon name="i-lucide-plus" class="size-5 text-gray-400 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="mt-4 text-gray-600 leading-relaxed border-t border-gray-50 pt-4">
                Yes, our clinic offers wheelchair accessible seating and is located in a modern hospital facility to ensure comfortable access for all patients.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-gray-900 rounded-[3rem] overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-5">
              <div class="lg:col-span-2 p-12 md:p-16 bg-teal-900 text-white">
                <h2 class="text-3xl font-bold mb-6">Let's Connect</h2>
                <p class="text-teal-100/80 mb-12 text-lg">We're here to help with your dental needs. Reach out to us via phone or visit our clinic for a consultation.</p>
                
                <div class="space-y-8">
                  <div class="flex items-center space-x-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-teal-300 uppercase tracking-widest mb-1">Call Us Directly</div>
                      <div class="text-lg font-bold">{{ b?.phone || '+92 333 8344474' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center space-x-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center">
                      <UIcon name="i-lucide-hospital" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs font-bold text-teal-300 uppercase tracking-widest mb-1">Our Location</div>
                      <div class="text-sm font-medium text-teal-50">Islamabad, Near DHA Phase-2</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-3 p-12 md:p-16">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12" aria-live="polite">
                  <div class="size-20 bg-green-100 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10 text-green-600" />
                  </div>
                  <h3 class="text-2xl font-bold text-white mb-4">Request Initiated</h3>
                  <p class="text-gray-400 max-w-sm">Your email application should have opened with your message. If it did not, please contact us directly at {{ b?.phone }}.</p>
                  <UButton @click="formStatus = 'idle'" variant="link" color="white" class="mt-8">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Your Name</label>
                      <input 
                        v-model="form.name" 
                        type="text" 
                        id="name" 
                        required 
                        maxlength="100"
                        placeholder="John Doe" 
                        class="w-full bg-gray-800 border-none rounded-xl py-4 px-6 text-white focus:ring-2 focus:ring-teal-500 transition-all outline-hidden"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-xs font-bold text-gray-400 uppercase tracking-widest">Email Address</label>
                      <input 
                        v-model="form.email" 
                        type="email" 
                        id="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com" 
                        class="w-full bg-gray-800 border-none rounded-xl py-4 px-6 text-white focus:ring-2 focus:ring-teal-500 transition-all outline-hidden"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-xs font-bold text-gray-400 uppercase tracking-widest">How can we help?</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Tell us about your dental concerns..." 
                      class="w-full bg-gray-800 border-none rounded-xl py-4 px-6 text-white focus:ring-2 focus:ring-teal-500 transition-all outline-hidden resize-none"
                    ></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="sr-only" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="pt-4">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full bg-white hover:bg-gray-100 text-gray-900 font-bold py-4 rounded-xl shadow-lg transition-all active:scale-[0.98] disabled:opacity-50 flex items-center justify-center space-x-2"
                    >
                      <span>{{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}</span>
                      <UIcon v-if="formStatus === 'idle'" name="i-lucide-send" class="size-5" />
                    </button>
                    <p class="text-center text-[10px] text-gray-500 mt-4 uppercase tracking-widest">
                      Opens your email app with your message ready to send
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2">
            <span class="text-2xl font-bold text-gray-900">Azad<span class="text-teal-600">Dental</span></span>
            <p class="mt-6 text-gray-500 max-w-sm leading-relaxed">
              Premium dental and implant services in Islamabad. Specialized in digital dentistry and restorative care with a focus on precision and patient comfort.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-sm text-gray-500 hover:text-teal-600 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-gray-900 mb-6">Contact</h4>
            <ul class="space-y-4 text-sm text-gray-500">
              <li v-if="b?.phone">{{ b.phone }}</li>
              <li v-if="city">{{ city }}, Pakistan</li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-gray-50 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-gray-400">© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div v-if="b?.review_count" class="flex items-center space-x-4">
            <div class="flex items-center text-yellow-400">
              <UIcon name="i-lucide-star" class="size-3 fill-current" />
              <span class="ml-1 text-xs font-bold text-gray-900">{{ b.review_rating }} / 5</span>
            </div>
            <span class="text-xs text-gray-400">Trusted by {{ b.review_count }} patients</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-gray-200 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_20px_rgba(0,0,0,0.05)]">
      <div class="flex items-center justify-between p-4 gap-4">
        <UButton 
          v-if="directionsUrl"
          :to="directionsUrl" 
          target="_blank"
          variant="outline" 
          class="grow justify-center py-3 rounded-xl border-gray-200 text-gray-700 font-bold"
        >
          <UIcon name="i-lucide-navigation" class="mr-2" /> Directions
        </UButton>
        <UButton 
          v-if="b?.phone"
          :to="`tel:${b.phone}`" 
          class="grow justify-center py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold"
        >
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom overrides for smooth experience */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure brand color utilities work in Tailwind v4 style */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}
</style>
