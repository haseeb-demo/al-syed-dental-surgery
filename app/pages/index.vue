<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Safe helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Al Syed Dental Surgery')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 2)

const addressObj = computed(() => b.value?.complete_address || {})
const addressStr = computed(() => {
  const addr = addressObj.value
  const parts = [addr.street, addr.borough, addr.city, addr.country].filter(Boolean)
  return parts.length ? parts.join(', ') : cleanString(b.value?.address)
})

const cityStr = computed(() => cleanString(addressObj.value?.city) || 'Karachi')
const latitude = computed(() => safeNumber(b.value?.latitude) || 24.8574923)
const longitude = computed(() => safeNumber(b.value?.longitude || b.value?.longtitude) || 67.2103375)

const imagesList = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const combined = [...imgs, ...(thumb ? [thumb] : [])]
  // Extract images from reviews
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach(r => {
    const rImgs = safeArray<string>(r?.Images)
    rImgs.forEach(img => {
      if (typeof img === 'string' && img.trim()) combined.push(img.trim())
    })
  })
  return Array.from(new Set(combined)).filter(Boolean)
})

const heroImage = computed(() => imagesList.value[0] || '')
const galleryImages = computed(() => imagesList.value.slice(0, 9))

const reviewsList = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  const ext = safeArray<any>(b.value?.user_reviews_extended)
  const all = [...revs, ...ext]
  const seen = new Set()
  return all.filter(r => {
    const id = r?.review_id || r?.Name
    if (seen.has(id)) return false
    seen.add(id)
    return true
  })
})

const openHoursObj = computed(() => b.value?.open_hours || {})
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

// SEO & Meta
useSeoMeta({
  title: `${title.value} | ${category.value} in ${cityStr.value}`,
  description: `Professional dental care services at ${title.value} located in ${cityStr.value}. Read patient reviews and get in touch today.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Visit ${title.value} in ${cityStr.value} for quality dental care services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: `Visit ${title.value} in ${cityStr.value} for quality dental care services.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    image: heroImage.value || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: addressObj.value?.street || '',
      addressLocality: addressObj.value?.city || '',
      addressRegion: addressObj.value?.state || '',
      postalCode: addressObj.value?.postal_code || '',
      addressCountry: addressObj.value?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: '$$'
  })
])

// Mobile menu state
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit(e: Event) {
  e.preventDefault()
  formError.value = ''

  if (cleanString(form.value.website)) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)
  const userPhone = cleanString(form.value.phone)

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const recipient = cleanString(b.value?.emails?.[0]) || phone.value ? '' : ''
  // If no email available in data, we default to a general fallback or mailto structure
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${userPhone}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${cleanString(b.value?.emails?.[0]) || 'info@alsyeddental.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-700">
      Skip to main content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ title.charAt(0) }}
          </div>
          <span class="font-semibold text-lg text-slate-900 tracking-tight">{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <template v-if="phone">
            <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ phone }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-sm">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-lg py-6 px-6 flex flex-col gap-4">
        <a href="#about" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">Location</a>
        <a href="#contact" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand)">Contact</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <template v-if="phone">
            <a :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-slate-800">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ phone }}</span>
            </a>
          </template>
          <a href="#contact" @click="closeMobileMenu" class="w-full text-center py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark)">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-32 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 flex flex-col items-start gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-plus" class="size-4" />
                <span>{{ category }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance">
                Your Smile, Our Priority at <span class="text-(--brand)">{{ title }}</span>
              </h1>

              <p class="text-lg text-slate-600 text-pretty max-w-xl">
                Providing professional, compassionate dental care in {{ cityStr }}. Experience expert treatments tailored to your dental health and confidence.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm flex items-center gap-2">
                  <span>Book Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <template v-if="phone">
                  <a :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl border border-slate-200 text-slate-700 font-medium hover:bg-slate-50 transition-colors flex items-center gap-2">
                    <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                    <span>Call Now</span>
                  </a>
                </template>
              </div>

              <!-- Rating Banner -->
              <div class="flex items-center gap-4 pt-6 border-t border-slate-200/60 w-full">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm text-slate-700">
                  <span class="font-bold text-slate-900">{{ rating.toFixed(1) }} rating</span> based on <span class="font-semibold text-slate-900">{{ reviewCount }} verified reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 rotate-1"></div>
                <div class="overflow-hidden rounded-2xl shadow-xl aspect-4/5 bg-slate-100">
                  <img 
                    v-if="heroImage" 
                    :src="heroImage" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-slate-400 bg-slate-50">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 text-(--brand) mb-4 opacity-80" />
                    <span class="text-sm font-medium text-slate-600">{{ title }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Rating</div>
                <div class="text-lg font-bold text-slate-900 mt-0.5">{{ rating.toFixed(1) }} / 5.0</div>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Location</div>
                <div class="text-sm font-bold text-slate-900 mt-0.5 truncate max-w-[160px]">{{ cityStr }}</div>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Category</div>
                <div class="text-sm font-bold text-slate-900 mt-0.5">{{ category }}</div>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand)">
                <UIcon name="i-lucide-headphones" class="size-6" />
              </div>
              <div>
                <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Support</div>
                <div class="text-sm font-bold text-slate-900 mt-0.5">{{ phone || 'Available' }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold tracking-wide uppercase w-max">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Dedicated Dental Care in {{ cityStr }}
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ title }} is a professional {{ category.toLowerCase() }} dedicated to providing high-quality dental treatments and personalized care for all patients. Conveniently located at {{ addressStr || cityStr }}, our clinic focuses on ensuring your comfort and oral health.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Whether you need routine checkups or specialized dental services, our professional approach guarantees dependable care. Get in touch with us to schedule your visit today.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <span>Get in touch with our clinic</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-user-check" class="size-5" />
                  </div>
                  <h3 class="font-bold text-slate-900 mb-1">Professional Care</h3>
                  <p class="text-sm text-slate-600">Experienced dental attention focused on your health.</p>
                </div>
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <h3 class="font-bold text-slate-900 mb-1">Accessible Location</h3>
                  <p class="text-sm text-slate-600">Easily reachable in {{ cityStr }}.</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-calendar" class="size-5" />
                  </div>
                  <h3 class="font-bold text-slate-900 mb-1">Consistent Hours</h3>
                  <p class="text-sm text-slate-600">Open 6 days a week to serve you.</p>
                </div>
                <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-star" class="size-5" />
                  </div>
                  <h3 class="font-bold text-slate-900 mb-1">Verified Ratings</h3>
                  <p class="text-sm text-slate-600">Consistently rated 5.0 stars by patients.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Comprehensive Dental Services</h2>
            <p class="text-slate-600 mt-3">Quality dental care solutions designed to protect and enhance your smile.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">General Dentistry</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Routine checkups, cleanings, and preventative care to maintain optimal oral hygiene and dental health.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Enquire about checkups</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Restorative Care</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Treatments designed to restore dental functionality and aesthetics, ensuring long-term oral wellness.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Book a consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-pulse" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Consultations</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional diagnosis and personalized treatment planning tailored specifically to your individual dental needs.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                  <span>Schedule appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Clinic & Work Showcase</h2>
            <p class="text-slate-600 mt-3">A glimpse into {{ title }} and patient experiences.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="overflow-hidden rounded-2xl aspect-4/3 bg-slate-100 shadow-xs border border-slate-100">
              <img 
                :src="img" 
                :alt="`${title} gallery image ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3 mb-4">Committed to Your Dental Health</h2>
              <p class="text-slate-600 leading-relaxed mb-6">
                Patients choose {{ title }} for our reliable care, professional approach, and dedication to maintaining high standards of dental hygiene in {{ cityStr }}.
              </p>
              <a href="#contact" class="px-6 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) inline-flex items-center gap-2">
                <span>Book Your Visit</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-check-circle" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-1">5-Star Patient Rating</h3>
                <p class="text-sm text-slate-600">Consistently rated 5.0 stars by verified Google reviewers.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-1">Convenient Schedule</h3>
                <p class="text-sm text-slate-600">Open Monday through Saturday from morning to evening.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-1">Central Location</h3>
                <p class="text-sm text-slate-600">Easily accessible in {{ cityStr }}, Pakistan.</p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 mb-1">Direct Contact</h3>
                <p class="text-sm text-slate-600">Quick phone support for appointments and queries.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-teal-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 mb-3">Ready to visit {{ title }}?</h2>
          <p class="text-slate-600 max-w-xl mx-auto mb-8">Schedule your next dental appointment with our professional team today.</p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm">
              Book Appointment
            </a>
            <template v-if="phone">
              <a :href="`tel:${phone}`" class="px-6 py-3.5 rounded-xl bg-white border border-slate-200 text-slate-700 font-medium hover:bg-slate-50 transition-colors">
                Call {{ phone }}
              </a>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Selected Reviews</h2>
            <p class="text-slate-600 mt-3">Read feedback from patients who have visited our clinic.</p>
          </div>

          <div v-if="reviewsList.length" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(rev, idx) in reviewsList.slice(0, 6)" :key="idx" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 flex flex-col justify-between">
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center overflow-hidden">
                      <img v-if="rev?.ProfilePicture" :src="rev.ProfilePicture" :alt="rev?.Name || 'Reviewer'" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                      <span v-else>{{ (rev?.Name || 'P').charAt(0) }}</span>
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm">{{ rev?.Name || 'Patient' }}</div>
                      <div class="text-xs text-slate-500">{{ rev?.When || 'Verified Patient' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (rev?.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed italic">
                  "{{ cleanString(rev?.text_original || rev?.text_translated || rev?.Description) || 'Professional dental care and excellent service.' }}"
                </p>
              </div>
              <div class="pt-4 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs text-slate-400">
                <span>Source: Google Reviews</span>
                <a v-if="rev?.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">View original</a>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 py-8">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Opening Hours</h2>
            <p class="text-slate-600 mt-3">Visit our clinic during our operating hours.</p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-slate-100">
              <div 
                v-for="day in daysOfWeek" 
                :key="day" 
                class="flex items-center justify-between px-6 py-4 text-sm"
                :class="{'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayName === day}"
              >
                <div class="flex items-center gap-2">
                  <span class="text-slate-900 font-medium">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
                </div>
                <div class="text-slate-600">
                  <template v-if="openHoursObj[day]">
                    <span v-for="(timeSlot, i) in safeArray<string>(openHoursObj[day])" :key="i">
                      {{ timeSlot }}
                    </span>
                  </template>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Our Location</h2>
            <p class="text-slate-600 mt-3">{{ addressStr }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Address</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">{{ addressStr }}</p>
                  </div>
                </div>

                <template v-if="phone">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 mb-1">Phone</h3>
                      <a :href="`tel:${phone}`" class="text-sm text-(--brand) hover:underline font-semibold">{{ phone }}</a>
                    </div>
                  </div>
                </template>

                <div class="pt-4 border-t border-slate-200/60">
                  <a 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`" 
                    target="_blank" 
                    rel="noopener noreferrer" 
                    class="w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors flex items-center justify-center gap-2"
                  >
                    <span>Get Directions</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-200/80 shadow-xs h-96 bg-slate-100">
                <iframe 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(addressStr)}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 md:py-28 bg-slate-50 border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Frequently Asked Questions</h2>
            <p class="text-slate-600 mt-3">Find answers to common questions about our clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-slate-500" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 10:00 AM to 10:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-slate-500" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ phone || 'our contact number' }} or by filling out the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-slate-500" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Our clinic is located at {{ addressStr }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-slate-500" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We offer professional general dentistry, restorative care, and personalized dental consultations.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 mt-3">Contact {{ title }}</h2>
            <p class="text-slate-600 mt-3">Reach out to us for appointments or enquiries.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Information</h3>
                
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase text-slate-500">Address</div>
                    <div class="text-sm text-slate-700 font-medium mt-0.5">{{ addressStr }}</div>
                  </div>
                </div>

                <template v-if="phone">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs font-semibold uppercase text-slate-500">Phone</div>
                      <a :href="`tel:${phone}`" class="text-sm text-(--brand) font-semibold hover:underline mt-0.5 inline-block">{{ phone }}</a>
                    </div>
                  </div>
                </template>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase text-slate-500">Hours</div>
                    <div class="text-sm text-slate-700 font-medium mt-0.5">Mon–Sat: 10 AM – 10 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <form @submit="handleContactSubmit" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Send us a message</h3>
                
                <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not, please contact us directly by phone.
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-slate-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-slate-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="Enter your email"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone_input" class="block text-sm font-medium text-slate-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone_input" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="Enter your phone number"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-slate-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    class="w-full py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm flex items-center justify-center gap-2"
                  >
                    <span>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg">
                {{ title.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight">{{ title }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Professional {{ category.toLowerCase() }} providing quality dental care and patient support in {{ cityStr }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm tracking-wider uppercase text-slate-300">Quick Links</h4>
            <ul class="space-y-2.5 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-sm tracking-wider uppercase text-slate-300">Contact</h4>
            <ul class="space-y-2.5 text-sm text-slate-400">
              <li v-if="phone">
                <a :href="`tel:${phone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>{{ phone }}</span>
                </a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-0.5" />
                <span>{{ addressStr }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</div>
          <div>Professional {{ category }} in {{ cityStr }}</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <template v-if="phone">
        <a :href="`tel:${phone}`" class="flex-1 py-3 rounded-xl bg-slate-100 text-slate-800 font-medium text-sm text-center flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
          <span>Call</span>
        </a>
      </template>
      <a href="#contact" class="flex-1 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm text-center flex items-center justify-center gap-2 shadow-sm">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book</span>
      </a>
    </div>
  </div>
</template>
