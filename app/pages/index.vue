<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebSite, 
  defineWebPage,
  defineOgImage 
} from '#imports'

/**
 * Technical Requirements & Page Meta
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * Data Fetching & Normalization
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with defensive normalization
const b = computed(() => {
  const data = live.value || {}
  
  const cleanStr = (val: unknown) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
  const isNotEmpty = (val: string) => val && val.toLowerCase() !== 'n/a'
  
  return {
    title: cleanStr(data.title) || 'Ali Sibtain Fazli & Associates',
    category: cleanStr(data.category) || 'Law firm',
    categories: Array.isArray(data.categories) ? data.categories : ['Law firm'],
    phone: cleanStr(data.phone),
    address: cleanStr(data.address),
    complete_address: data.complete_address || {},
    latitude: Number.isFinite(Number(data.latitude)) ? Number(data.latitude) : null,
    longitude: Number.isFinite(Number(data.longitude || data.longtitude)) ? Number(data.longitude || data.longtitude) : null,
    review_count: Number(data.review_count) || 0,
    review_rating: Number(data.review_rating) || 0,
    reviews_per_rating: data.reviews_per_rating || {},
    open_hours: data.open_hours || {},
    timezone: cleanStr(data.timezone) || 'Asia/Karachi',
    images: Array.isArray(data.images) ? data.images.filter(i => typeof i === 'string' && i.length > 0) : [],
    thumbnail: cleanStr(data.thumbnail),
    user_reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    website: cleanStr(data.web_site),
    email: Array.isArray(data.emails) && data.emails[0] ? cleanStr(data.emails[0]) : '',
    link: cleanStr(data.link)
  }
})

/**
 * Logic & State
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(now)
  } catch (e) {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form Submission
const handleContact = () => {
  formErrors.value = {}
  
  if (form.value.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.value.name.trim()) formErrors.value.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) formErrors.value.email = 'Valid email is required'
  if (!form.value.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  contactStatus.value = 'sending'
  
  const recipient = b.value.email || 'info@alisibtainfazli.com' // Fallback if no email provided
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

/**
 * SEO & Meta
 */
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.complete_address?.city || 'Lahore'}`
const pageDesc = `Ali Sibtain Fazli & Associates is a leading ${b.value.category} based in ${b.value.complete_address?.city || 'Lahore'}. Professional legal advice and representation. Rated ${b.value.review_rating}/5 by ${b.value.review_count} clients.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street || b.value.address,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: b.value.latitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    aggregateRating: b.value.review_count > 0 ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

/**
 * OG Image Declarations
 */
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

// Computed Assets
const heroImage = computed(() => {
  if (b.value.images?.[0]) return b.value.images[0]
  return 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200' // High quality legal stock
})

const galleryImages = computed(() => {
  const images = [...b.value.images]
  // Fill with professional stock if empty
  if (images.length < 3) {
    images.push('https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800')
    images.push('https://images.unsplash.com/photo-1453945619913-79ec89a82c51?auto=format&fit=crop&q=80&w=800')
    images.push('https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=800')
  }
  return images.slice(0, 6)
})

const mapUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${b.value.latitude},${b.value.longitude}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.value.address)}`
  }
  return null
})

const directionsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  }
  return null
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 selection:bg-blue-100" style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <nav class="flex items-center justify-between h-16 lg:h-20" aria-label="Global">
          <div class="flex shrink-0">
            <a href="#" class="text-xl font-bold tracking-tight text-(--brand-ink) uppercase">
              {{ b.title }}
            </a>
          </div>
          
          <!-- Desktop Nav -->
          <div class="hidden lg:flex lg:gap-x-8">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Hours', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-semibold text-gray-600 hover:text-(--brand-ink) transition-colors">
              {{ item }}
            </a>
          </div>

          <div class="hidden lg:flex lg:items-center lg:gap-4">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="ghost" class="font-semibold">
              {{ b.phone }}
            </UButton>
            <UButton :to="'#contact'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-6 shadow-sm">
              Consult Now
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="lg:hidden">
            <button @click="toggleMenu" type="button" class="p-2 text-gray-700 outline-hidden" :aria-expanded="isMenuOpen">
              <span class="sr-only">Open main menu</span>
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </nav>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-150 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-100 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" class="lg:hidden bg-white border-b border-gray-100 overflow-hidden shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Hours', 'Contact']" :key="item" @click="closeMenu" :href="`#${item.toLowerCase()}`" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50 last:border-0">
              {{ item }}
            </a>
            <div class="pt-4 grid grid-cols-2 gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" block variant="outline" class="border-gray-200">
                Call
              </UButton>
              <UButton @click="closeMenu" :to="'#contact'" block class="bg-(--brand) hover:bg-(--brand-dark) text-white">
                Contact
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-white pt-12 lg:pt-20 pb-16 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-6 z-10">
              <UBadge v-if="b.category" color="neutral" variant="subtle" class="mb-4 text-(--brand-ink) font-semibold uppercase tracking-widest text-xs py-1 px-3">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 leading-tight text-balance mb-6">
                Professional Legal Advocacy in {{ b.complete_address?.city || 'Lahore' }}
              </h1>
              <p class="text-lg lg:text-xl text-gray-600 mb-10 text-pretty leading-relaxed">
                Expert representation and counsel at Ali Sibtain Fazli & Associates. We provide comprehensive legal services tailored to your specific needs with a commitment to integrity and excellence.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-8">
                <UButton :to="'#contact'" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 font-bold shadow-md">
                  Book a Consultation
                </UButton>
                <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" variant="outline" class="border-gray-200 text-gray-900 px-8 py-4 font-bold">
                  Call {{ b.phone }}
                </UButton>
              </div>

              <div v-if="b.review_count > 0" class="flex items-center gap-3">
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.review_rating) ? 'fill-current' : 'text-gray-200'" class="size-5" />
                </div>
                <span class="text-sm font-bold text-gray-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-sm text-gray-500">Based on {{ b.review_count }} client reviews</span>
              </div>
            </div>

            <div class="mt-12 lg:mt-0 lg:col-span-6 relative">
              <div class="relative aspect-4/3 rounded-2xl overflow-hidden shadow-2xl ring-1 ring-gray-200/50">
                <img 
                  :src="heroImage" 
                  :alt="b.title" 
                  class="w-full h-full object-cover" 
                  fetchpriority="high" 
                  loading="eager"
                  referrerpolicy="no-referrer"
                  decoding="async"
                >
              </div>
              <!-- Decorative element -->
              <div class="absolute -bottom-6 -left-6 w-32 h-32 bg-(--brand-soft) rounded-full -z-10 blur-3xl opacity-50"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-(--brand-soft) py-10 border-y border-blue-100/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <p class="text-3xl font-black text-(--brand-ink) mb-1">{{ b.review_rating }}</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Rating</p>
            </div>
            <div>
              <p class="text-3xl font-black text-(--brand-ink) mb-1">{{ b.review_count }}+</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Clients</p>
            </div>
            <div>
              <p class="text-3xl font-black text-(--brand-ink) mb-1">Lahore</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Location</p>
            </div>
            <div>
              <p class="text-3xl font-black text-(--brand-ink) mb-1">Established</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Legacy</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2 mb-12 lg:mb-0">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(img, idx) in galleryImages.slice(1, 3)" :key="idx" class="aspect-square rounded-xl overflow-hidden shadow-md">
                  <img :src="img" alt="Office detail" class="w-full h-full object-cover">
                </div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold text-gray-900 mb-6">About Ali Sibtain Fazli & Associates</h2>
              <p class="text-gray-600 leading-relaxed mb-6">
                Located in the heart of Lahore, near the State Bank of Pakistan, our firm has built a reputation for providing high-quality legal services. We understand the complexities of the Pakistani legal system and offer strategic solutions for both individual and corporate clients.
              </p>
              <p class="text-gray-600 leading-relaxed mb-8">
                Our approach is rooted in integrity, thoroughness, and a deep understanding of our clients' objectives. Whether you are seeking advice on corporate matters, civil litigation, or personal legal affairs, our team of dedicated associates is here to protect your interests.
              </p>
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="bg-(--brand-soft) p-2 rounded-lg shrink-0">
                    <UIcon name="i-lucide-check" class="text-(--brand-ink) size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Strategic Counsel</h4>
                    <p class="text-sm text-gray-500">Bespoke legal strategies designed for optimal outcomes.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="bg-(--brand-soft) p-2 rounded-lg shrink-0">
                    <UIcon name="i-lucide-check" class="text-(--brand-ink) size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Proven Experience</h4>
                    <p class="text-sm text-gray-500">Significant track record in complex legal proceedings.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-gray-900 mb-4">Our Legal Expertise</h2>
            <p class="text-gray-600">We offer comprehensive legal support across various practice areas, ensuring our clients receive the expert guidance they need.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'Civil Litigation', desc: 'Expert handling of disputes, property matters, and contract enforcement.', icon: 'i-lucide-gavel' },
              { title: 'Corporate Law', desc: 'Legal support for businesses, including formation, compliance, and drafting.', icon: 'i-lucide-briefcase' },
              { title: 'Banking & Finance', desc: 'Specialized counsel for financial institutions and regulatory matters.', icon: 'i-lucide-banknote' },
              { title: 'Family Law', desc: 'Compassionate representation for domestic relations and inheritance cases.', icon: 'i-lucide-users' },
              { title: 'Property Law', desc: 'Guidance on real estate transactions, documentation, and litigation.', icon: 'i-lucide-home' },
              { title: 'Legal Consultation', desc: 'Strategic advisory services for complex legal issues and risk management.', icon: 'i-lucide-message-square' }
            ]" :key="idx" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
              <div class="bg-gray-50 group-hover:bg-(--brand-soft) transition-colors size-14 rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-7 text-gray-400 group-hover:text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h3>
              <p class="text-gray-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end md:justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-gray-900 mb-4">Client Feedback</h2>
              <p class="text-gray-600">Hear from those we have represented and advised.</p>
            </div>
            <div class="bg-(--brand-soft) px-6 py-4 rounded-2xl flex items-center gap-6">
              <div class="text-center border-r border-blue-200 pr-6">
                <p class="text-3xl font-black text-(--brand-ink)">{{ b.review_rating }}</p>
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.review_rating) ? 'fill-current' : 'text-gray-200'" class="size-4" />
                </div>
              </div>
              <div>
                <p class="text-sm font-bold text-gray-900">{{ b.review_count }} Reviews</p>
                <p class="text-xs text-gray-500 uppercase tracking-wider">Average Rating</p>
              </div>
            </div>
          </div>

          <div v-if="b.user_reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.user_reviews.slice(0, 6)" :key="review.review_id" class="bg-gray-50 p-6 rounded-2xl border border-gray-100 flex flex-col h-full">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" :text="review.Name?.charAt(0)" />
                <div>
                  <p class="text-sm font-bold text-gray-900">{{ review.Name || 'Client' }}</p>
                  <p class="text-xs text-gray-500">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex gap-0.5 text-amber-400 mb-3">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'text-gray-200'" class="size-3.5" />
              </div>
              <p class="text-gray-600 text-sm italic leading-relaxed grow">
                "{{ review.text_original || review.Description || 'Professional legal service provided.' }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-5 mb-12 lg:mb-0">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 h-full">
                <h3 class="text-2xl font-bold text-gray-900 mb-8 flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                  Operating Hours
                </h3>
                <div class="space-y-4">
                  <div v-for="(hours, day) in b.open_hours" :key="day" 
                    class="flex justify-between items-center py-3 border-b border-gray-50 last:border-0"
                    :class="{ 'bg-blue-50/50 -mx-4 px-4 rounded-lg': todayDay === day }"
                  >
                    <span class="font-medium" :class="todayDay === day ? 'text-(--brand-ink) font-bold' : 'text-gray-700'">{{ day }}</span>
                    <span class="text-sm" :class="todayDay === day ? 'text-(--brand-ink) font-bold' : 'text-gray-500'">
                      {{ Array.isArray(hours) ? hours[0] : (hours || 'Closed') }}
                    </span>
                  </div>
                </div>
                <div class="mt-8 p-4 bg-gray-50 rounded-xl text-xs text-gray-500 italic">
                  * Note: Friday hours may vary for prayer breaks. It is recommended to call before visiting.
                </div>
              </div>
            </div>

            <!-- Location -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 h-full">
                <h3 class="text-2xl font-bold text-gray-900 mb-6 flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                  Our Location
                </h3>
                <div class="mb-6">
                  <p class="text-gray-900 font-bold mb-1">{{ b.address }}</p>
                  <p class="text-sm text-gray-500">Located behind HBL Bank, opposite State Bank of Pakistan.</p>
                </div>

                <div class="relative w-full aspect-video rounded-xl overflow-hidden bg-gray-100 border border-gray-200 mb-6">
                  <iframe 
                    v-if="mapUrl" 
                    :src="mapUrl" 
                    width="100%" 
                    height="100%" 
                    style="border:0;" 
                    allowfullscreen="" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                  <div v-else class="absolute inset-0 flex items-center justify-center text-gray-400 p-8 text-center">
                    <p>Map view unavailable. Please use the directions link below.</p>
                  </div>
                </div>

                <UButton v-if="directionsUrl" :to="directionsUrl" target="_blank" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold">
                  <UIcon name="i-lucide-navigation" class="mr-2" />
                  Get Directions
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand-dark) rounded-3xl overflow-hidden shadow-2xl">
            <div class="lg:flex">
              <!-- Contact Info -->
              <div class="lg:w-2/5 p-8 lg:p-12 text-white bg-(--brand)">
                <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
                <p class="text-blue-100 mb-10 leading-relaxed">
                  Start your legal journey with a confidential consultation. Our team is available to discuss your case and provide the strategic direction you need.
                </p>

                <div class="space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="bg-white/10 p-3 rounded-xl shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs text-blue-200 uppercase tracking-widest mb-1">Call Us</p>
                      <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-blue-200 transition-colors">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="bg-white/10 p-3 rounded-xl shrink-0">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs text-blue-200 uppercase tracking-widest mb-1">Email Us</p>
                      <p class="text-lg font-bold">{{ b.email || 'info@alisibtainfazli.com' }}</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="bg-white/10 p-3 rounded-xl shrink-0">
                      <UIcon name="i-lucide-map" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs text-blue-200 uppercase tracking-widest mb-1">Visit Us</p>
                      <p class="text-sm font-medium leading-relaxed">{{ b.address }}</p>
                    </div>
                  </div>
                </div>

                <div class="mt-16 pt-8 border-t border-white/10">
                  <p class="text-sm text-blue-200 italic">Established law firm providing expert legal services in Lahore, Pakistan.</p>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="lg:w-3/5 p-8 lg:p-12 bg-white">
                <form @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <label for="website">Website</label>
                    <input v-model="form.website" type="text" id="website" name="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-gray-900">Your Full Name *</label>
                      <input 
                        v-model="form.name" 
                        type="text" 
                        id="name" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                        placeholder="John Doe"
                        :aria-invalid="!!formErrors.name"
                      >
                      <p v-if="formErrors.name" class="text-xs text-red-600 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-gray-900">Email Address *</label>
                      <input 
                        v-model="form.email" 
                        type="email" 
                        id="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                        placeholder="john@example.com"
                        :aria-invalid="!!formErrors.email"
                      >
                      <p v-if="formErrors.email" class="text-xs text-red-600 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-gray-900">Phone Number (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      type="tel" 
                      id="phone" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="+92 000 0000000"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-gray-900">Your Message *</label>
                    <textarea 
                      v-model="form.message" 
                      id="message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                      placeholder="How can we help you?"
                      :aria-invalid="!!formErrors.message"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-xs text-red-600 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      :loading="contactStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl"
                    >
                      {{ contactStatus === 'idle' ? 'Prepare Email Enquiry' : contactStatus === 'sending' ? 'Opening...' : 'Message Ready' }}
                    </UButton>
                    <p class="mt-4 text-xs text-gray-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <Transition name="fade">
                    <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm font-medium text-center" aria-live="polite">
                      Your email application should have opened. If it did not, contact us directly at {{ b.email || 'info@alisibtainfazli.com' }}.
                    </div>
                  </Transition>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-gray-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-gray-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-gray-600">Answers to common enquiries about our firm and services.</p>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white rounded-xl border border-gray-200 overflow-hidden" open>
              <summary class="flex items-center justify-between p-5 cursor-pointer font-bold text-gray-900 list-none outline-hidden">
                Where is the firm located?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-5 pb-5 text-gray-600 leading-relaxed text-sm">
                Ali Sibtain Fazli & Associates is located at {{ b.address }}. We are situated behind HBL Bank and opposite the State Bank of Pakistan in the Mozang Chungi area of Lahore.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-gray-200 overflow-hidden">
              <summary class="flex items-center justify-between p-5 cursor-pointer font-bold text-gray-900 list-none outline-hidden">
                What are your operating hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-5 pb-5 text-gray-600 leading-relaxed text-sm">
                Our standard hours are Monday to Thursday and Saturday from 10:00 AM to 6:00 PM. On Friday, we operate from 10:00 AM to 3:00 PM. We are closed on Sundays.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-gray-200 overflow-hidden">
              <summary class="flex items-center justify-between p-5 cursor-pointer font-bold text-gray-900 list-none outline-hidden">
                How can I book a consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-5 pb-5 text-gray-600 leading-relaxed text-sm">
                You can book a consultation by calling us directly at {{ b.phone }} or by using our contact form to send an enquiry. We recommend scheduling an appointment in advance.
              </div>
            </details>
            <details class="group bg-white rounded-xl border border-gray-200 overflow-hidden">
              <summary class="flex items-center justify-between p-5 cursor-pointer font-bold text-gray-900 list-none outline-hidden">
                What areas of law do you specialize in?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-gray-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-5 pb-5 text-gray-600 leading-relaxed text-sm">
                We provide a wide range of legal services including Civil Litigation, Corporate Law, Banking, Family Law, and Property Law. Our team is equipped to handle complex legal matters with expert advocacy.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2">
            <p class="text-white text-xl font-bold mb-6 tracking-tight uppercase">{{ b.title }}</p>
            <p class="max-w-md mb-8 leading-relaxed">
              Professional legal representation and consultancy services based in Lahore. Committed to justice, advocacy, and strategic solutions for our clients since establishment.
            </p>
            <div class="flex gap-4">
              <a v-if="b.link" :href="b.link" target="_blank" class="bg-white/10 p-2 rounded-lg hover:bg-white/20 transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="bg-white/10 p-2 rounded-lg hover:bg-white/20 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <p class="text-white font-bold mb-6">Quick Links</p>
            <ul class="space-y-4 text-sm">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Hours', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="hover:text-white transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>
          <div>
            <p class="text-white font-bold mb-6">Contact Detail</p>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 mt-0.5" />
                <span>{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium uppercase tracking-widest">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All Rights Reserved.</p>
          <p>Law Firm in Lahore, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="lg:hidden fixed bottom-4 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white shadow-2xl rounded-2xl p-2 flex gap-2 border border-gray-100 ring-1 ring-black/5">
        <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="lg" class="bg-gray-900 text-white font-bold basis-1/2">
          <UIcon name="i-lucide-phone" />
          Call
        </UButton>
        <UButton v-if="directionsUrl" :to="directionsUrl" target="_blank" block size="lg" class="bg-(--brand) text-white font-bold basis-1/2">
          <UIcon name="i-lucide-navigation" />
          Map
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* Custom scroll padding for anchors */
:root {
  scroll-behavior: smooth;
}
</style>
