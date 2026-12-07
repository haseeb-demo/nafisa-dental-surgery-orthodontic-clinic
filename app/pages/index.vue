<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Nafisa Dental Surgery & Orthodontic Clinic',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'Block 2 P.E.C.H.S., Karachi, Pakistan',
  complete_address: { borough: 'Block 2 P.E.C.H.S.', city: 'Karachi', country: 'PK' },
  phone: '+92 21 34551440',
  review_count: 6,
  review_rating: 4.8,
  latitude: 24.8656875,
  longitude: 67.0524375,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdgbFEcD1Koa5NVKOJt-IITwfOYGieAdaQY9-e0Dw_GOaYsgcZXwowdE6QzlOT4NtJQsVu4SPYoIRNs2d_J6eYJIyxZB8uc_A4POXVLGkdz9Uopq8EhhhZep86k4yx4HtHDtvw=w408-h306-k-no',
  open_hours: {
    Monday: ['5–10:30 PM'],
    Tuesday: ['5–10:30 PM'],
    Wednesday: ['5–10:30 PM'],
    Thursday: ['5–10:30 PM'],
    Friday: ['5–10:30 PM'],
    Saturday: ['5–10:30 PM'],
    Sunday: ['Closed']
  },
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental surgery and orthodontic clinic in Block 2 P.E.C.H.S., Karachi. Expert care including dental implants, root canals, and orthodontics.',
  ogTitle: `${b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic'}`,
  ogDescription: 'Professional dental surgery and orthodontic clinic in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic'}`,
  twitterDescription: 'Professional dental surgery and orthodontic clinic in Karachi.'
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

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic'
  }),
  defineWebSite({
    name: b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic'
  }),
  defineLocalBusiness({
    name: b.value?.title || 'Nafisa Dental Surgery & Orthodontic Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.borough || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[0]?.trim() : undefined,
      closes: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[1]?.trim() : undefined
    })).filter(h => h.opens) : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    todayName.value = days[todayIndex] || ''
  } catch {
    todayName.value = ''
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const safeTitle = computed(() => cleanString(b.value?.title) || 'Nafisa Dental Surgery & Orthodontic Clinic')
const safeCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const safeAddress = computed(() => cleanString(b.value?.address) || 'Block 2 P.E.C.H.S., Karachi, Pakistan')
const safePhone = computed(() => cleanString(b.value?.phone) || '+92 21 34551440')
const safeRating = computed(() => Number(b.value?.review_rating) || 4.8)
const safeReviewCount = computed(() => Number(b.value?.review_count) || 6)

const reviewsList = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r && typeof r === 'object')
})

const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail && typeof b.value.thumbnail === 'string') {
    imgs.push(b.value.thumbnail)
  }
  if (Array.isArray(b.value?.images)) {
    for (const img of b.value.images) {
      if (typeof img === 'string' && img) imgs.push(img)
    }
  }
  for (const rev of reviewsList.value) {
    if (Array.isArray(rev?.Images)) {
      for (const img of rev.Images) {
        if (typeof img === 'string' && img) imgs.push(img)
      }
    }
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    return
  }

  if (message.length === 0 || message.length > 2000) {
    formError.value = 'Please enter a message between 1 and 2000 characters.'
    return
  }

  const recipient = 'info@nafisadental.com' // fallback email if needed, or construct mailto
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } catch {
    formError.value = 'Unable to open email client automatically. Please contact us directly by phone.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:p-3 focus:shadow-md focus:rounded-md focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <a href="#" class="flex items-center gap-3 text-neutral-900 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shrink-0 group-hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-activity" class="size-5" />
          </div>
          <div>
            <span class="font-bold text-lg leading-snug block line-clamp-1">{{ safeTitle }}</span>
            <span class="text-xs text-neutral-500 font-medium block">{{ safeCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Treatments</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors" v-if="allImages.length > 0">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors" v-if="true">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${safePhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ safePhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl transition-colors shadow-xs">
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-xl text-neutral-700 hover:bg-neutral-100 transition-colors"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>

      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >About</a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Treatments</a>
        <a 
          href="#gallery" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
          v-if="allImages.length > 0"
        >Gallery</a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Hours</a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >Location</a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >FAQ</a>
        <div class="pt-3 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="`tel:${safePhone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-neutral-800 bg-neutral-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ safePhone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) py-3 rounded-xl shadow-xs" @click="mobileMenuOpen = false">
            <span>Book Consultation</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-32 overflow-hidden bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <div class="inline-flex items-center gap-2 bg-white/80 backdrop-blur-sm border border-teal-200/60 px-3.5 py-1.5 rounded-full text-xs font-semibold text-(--brand-ink) shadow-xs">
                <UIcon name="i-lucide-award" class="size-4 text-(--brand)" />
                <span>{{ safeCategory }} in Karachi</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance">
                Advanced Dental Care & <span class="text-(--brand)">Orthodontics</span>
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal">
                Providing expert dental implants, root canal treatments, and comprehensive orthodontic solutions with compassionate care for patients of all ages in {{ safeAddress }}.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-4 rounded-2xl shadow-md transition-all">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a :href="`tel:${safePhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 text-base font-semibold text-neutral-800 bg-white hover:bg-neutral-50 border border-neutral-200 px-8 py-4 rounded-2xl shadow-xs transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ safePhone }}</span>
                </a>
              </div>

              <!-- Rating Badge -->
              <div class="pt-4 flex items-center justify-center lg:justify-start gap-3 text-sm text-neutral-600">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <span class="font-bold text-neutral-900">{{ safeRating }} / 5.0</span>
                <span class="text-neutral-400">•</span>
                <span>Based on {{ safeReviewCount }} verified reviews</span>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-teal-500/20 to-teal-100 rounded-3xl blur-xl -z-10"></div>
                <div class="bg-white p-3 rounded-3xl shadow-xl border border-neutral-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="safeTitle" 
                    class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                    fetchpriority="high"
                    loading="eager"
                  />
                  <div v-else class="w-full h-80 sm:h-96 bg-neutral-100 rounded-2xl flex flex-col items-center justify-center text-neutral-400 gap-3">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-600" />
                    <span class="text-sm font-medium">Professional Dental Care</span>
                  </div>

                  <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-neutral-100 hidden sm:flex items-center gap-3">
                    <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center font-bold">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs text-neutral-500 font-medium">Expert Care</p>
                      <p class="text-sm font-bold text-neutral-900">Highly Recommended</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <p class="text-2xl font-bold text-neutral-900">{{ safeRating }} <span class="text-sm text-neutral-400 font-normal">/5</span></p>
              <p class="text-xs text-neutral-500 mt-1">Patient Rating</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <p class="text-2xl font-bold text-neutral-900">{{ safeReviewCount }}+</p>
              <p class="text-xs text-neutral-500 mt-1">Verified Reviews</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <p class="text-2xl font-bold text-neutral-900 truncate">Karachi</p>
              <p class="text-xs text-neutral-500 mt-1">{{ b?.complete_address?.borough || 'Block 2 PECHS' }}</p>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <p class="text-2xl font-bold text-neutral-900">Evening</p>
              <p class="text-xs text-neutral-500 mt-1">Open 5:00 PM onwards</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
                <span>About Our Practice</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Dedicated to Your Oral Health and Confident Smile
              </h2>

              <p class="text-base text-neutral-600 leading-relaxed">
                {{ b?.description || 'Nafisa Dental Surgery & Orthodontic Clinic is a trusted dental care provider located in Block 2 P.E.C.H.S., Karachi. Led by experienced professionals, we specialize in comprehensive dental treatments, advanced implants, root canals, and orthodontics tailored to each patient’s individual needs.' }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-neutral-800">Specialized orthodontic treatments and complex dental implants performed with precision.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-neutral-800">Friendly, patient-centered environment ensuring comfort for all age groups.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm font-medium text-neutral-800">Professional hygiene standards and modern clinical equipment.</p>
                </div>
              </div>

              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3 rounded-xl transition-colors">
                  <span>Schedule an Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200/80 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Information</h3>
                <div class="space-y-4 text-sm text-neutral-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-neutral-900">Address</p>
                      <p>{{ safeAddress }}</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-neutral-900">Phone</p>
                      <a :href="`tel:${safePhone}`" class="text-(--brand) hover:underline">{{ safePhone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-neutral-900">Working Hours</p>
                      <p>Monday – Saturday: 5:00 PM – 10:30 PM</p>
                      <p>Sunday: Closed</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Treatments Section -->
      <section id="services" class="py-20 md:py-32 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Our Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Comprehensive Dental & Orthodontic Treatments
            </h2>
            <p class="text-base text-neutral-600">
              From routine care to advanced restorative procedures, we deliver exceptional dental solutions with proven clinical expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Implants</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Permanent, natural-looking tooth replacement solutions designed to restore function and aesthetics, even in complex cases.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Root Canal Treatments</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Advanced endodontic therapy performed with high precision to relieve pain and preserve natural tooth structure safely.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Orthodontics & Braces</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Customized orthodontic care and alignment solutions to correct bite issues and create a beautifully aligned smile.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 md:py-32 bg-white scroll-mt-24" v-if="allImages.length > 0">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Clinic Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              A Glimpse of Our Practice
            </h2>
            <p class="text-base text-neutral-600">
              Explore our clinical environment and patient care highlights.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allImages" 
              :key="idx" 
              class="overflow-hidden rounded-2xl border border-neutral-200 bg-neutral-100 aspect-video group"
            >
              <img 
                :src="img" 
                :alt="`${safeTitle} photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 md:py-32 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Why Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Trusted by Patients for Over a Decade
            </h2>
            <p class="text-base text-neutral-600">
              Here is why our patients consistently recommend our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Highly Professional Care</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Patients frequently highlight our professional expertise, with specialized successful treatments even in challenging cases.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Friendly & Supportive Staff</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Our clinic staff is consistently praised for being caring, supportive, and exceptionally welcoming to every patient.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Long-Lasting Results</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Patients report trouble-free results and lasting satisfaction many years after receiving treatments like implants and root canals.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Patient Testimonials</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-base text-neutral-600">
              Read verified experiences shared by our valued patients.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in reviewsList.slice(0, 6)" 
              :key="rev.review_id || idx"
              class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      class="size-10 rounded-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (rev.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h4 class="font-bold text-neutral-900 text-sm">{{ rev.Name || 'Patient' }}</h4>
                      <p class="text-xs text-neutral-500">{{ rev.When || 'Verified patient' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-amber-500" />
                    <span class="text-xs font-bold text-neutral-900 ml-1">{{ rev.Rating || 5 }}</span>
                  </div>
                </div>

                <p class="text-sm text-neutral-700 leading-relaxed italic">
                  "{{ rev.text_original || rev.Description || '' }}"
                </p>
              </div>

              <div v-if="Array.isArray(rev.Images) && rev.Images.length > 0" class="pt-2 flex gap-2 overflow-x-auto">
                <img 
                  v-for="(img, iIdx) in rev.Images" 
                  :key="iIdx" 
                  :src="img" 
                  alt="Review image" 
                  class="size-16 rounded-xl object-cover border border-neutral-200"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-32 bg-neutral-50 border-y border-neutral-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-base text-neutral-600">
              Plan your visit according to our weekly availability.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="(hours, day) in (b?.open_hours || {})" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-teal-50/50 font-semibold text-(--brand-ink)': todayName === day }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <span :class="hours[0] === 'Closed' ? 'text-neutral-400 font-medium' : 'text-neutral-900 font-medium'">
                  {{ Array.isArray(hours) ? hours.join(', ') : hours }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-32 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>Location & Contact</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Visit Our Clinic
            </h2>
            <p class="text-base text-neutral-600">
              Conveniently located in {{ safeAddress }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-6 bg-neutral-50 p-8 rounded-3xl border border-neutral-200">
              <div class="space-y-4 text-sm text-neutral-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-neutral-900">Address</p>
                    <p>{{ safeAddress }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-neutral-900">Phone</p>
                    <a :href="`tel:${safePhone}`" class="text-(--brand) hover:underline">{{ safePhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(safeAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 py-3.5 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-96 rounded-3xl overflow-hidden border border-neutral-200 bg-neutral-100">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center text-neutral-400 gap-2">
                <UIcon name="i-lucide-map-pin" class="size-12 text-teal-600" />
                <span class="text-sm font-medium">Map coordinates unavailable</span>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-32 bg-neutral-50 border-t border-neutral-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
              <span>FAQ</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-neutral-600">
              Find answers to common questions about our clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>What are your clinic working hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-sm text-neutral-600 mt-4 leading-relaxed">
                We are open from Monday through Saturday between 5:00 PM and 10:30 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-sm text-neutral-600 mt-4 leading-relaxed">
                Our clinic is located at {{ safeAddress }}. You can easily find directions using our interactive map or by calling us directly.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-sm text-neutral-600 mt-4 leading-relaxed">
                You can schedule a consultation by calling us directly at {{ safePhone }} or by filling out the contact form below.
              </p>
            </details>

            <details class="bg-white rounded-2xl border border-neutral-200 p-6 group shadow-xs">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                <span>What specialized treatments do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="text-sm text-neutral-600 mt-4 leading-relaxed">
                We specialize in dental implants, root canal treatments, and comprehensive orthodontic procedures tailored for patients of all ages.
              </p>
            </details>

          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 bg-white border-t border-neutral-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) px-3 py-1 rounded-full text-xs font-semibold text-(--brand-ink)">
                <span>Get in Touch</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Book Your Consultation Today
              </h2>
              <p class="text-base text-neutral-600 leading-relaxed">
                Have questions about our treatments or want to schedule an appointment? Reach out to us directly by phone or send us a message.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-500 font-medium">Call Us</p>
                    <a :href="`tel:${safePhone}`" class="text-base font-bold text-neutral-900 hover:text-(--brand)">{{ safePhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-500 font-medium">Location</p>
                    <p class="text-sm font-bold text-neutral-900">{{ safeAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-xs">
              
              <h3 class="text-xl font-bold text-neutral-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below and we will help you get in touch.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-xs font-bold text-neutral-700 uppercase tracking-wider mb-1">Your Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    placeholder="Enter your full name"
                  />
                </div>

                <div>
                  <label for="email" class="block text-xs font-bold text-neutral-700 uppercase tracking-wider mb-1">Email Address *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    placeholder="name@example.com"
                  />
                </div>

                <div>
                  <label for="phone" class="block text-xs font-bold text-neutral-700 uppercase tracking-wider mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    placeholder="+92..."
                  />
                </div>

                <div>
                  <label for="message" class="block text-xs font-bold text-neutral-700 uppercase tracking-wider mb-1">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formError" class="p-3 rounded-xl bg-red-50 text-red-700 text-xs font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-xs font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Your email app should have opened with your message ready.</p>
                  <p>If it did not, please contact us directly at <a :href="`tel:${safePhone}`" class="underline font-bold">{{ safePhone }}</a>.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full h-12 inline-flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-6 rounded-xl transition-colors shadow-xs cursor-pointer"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-center text-xs text-neutral-400 mt-3">This form opens your email app with your message ready to send.</p>
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3 text-white">
              <div class="size-10 rounded-xl bg-teal-900 text-teal-300 flex items-center justify-center font-bold text-lg shrink-0">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="font-bold text-lg leading-snug">{{ safeTitle }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental surgery and orthodontic clinic providing advanced clinical care and lasting smiles in Karachi.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white text-sm font-bold tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white text-sm font-bold tracking-wider uppercase">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li>{{ safeAddress }}</li>
              <li><a :href="`tel:${safePhone}`" class="hover:text-white transition-colors">{{ safePhone }}</a></li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 text-xs text-neutral-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ safeTitle }}. All rights reserved.</p>
          <p>{{ safeCategory }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a 
        :href="`tel:${safePhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-semibold text-neutral-800 bg-neutral-100 hover:bg-neutral-200 py-3 rounded-xl transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3 rounded-xl transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
