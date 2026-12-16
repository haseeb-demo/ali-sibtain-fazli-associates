<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

interface BusinessInfo {
  title?: string | null
  category?: string | null
  categories?: string[] | null
  description?: string | null
  address?: string | null
  complete_address?: {
    street?: string | null
    city?: string | null
    state?: string | null
    postal_code?: string | null
    country?: string | null
    borough?: string | null
  } | null
  latitude?: number | null
  longitude?: number | null
  longtitude?: number | null
  phone?: string | null
  web_site?: string | null
  emails?: string[] | null
  open_hours?: Record<string, string[]> | null
  timezone?: string | null
  review_count?: number | null
  review_rating?: number | null
  reviews_per_rating?: Record<string, number> | null
  user_reviews?: Array<{
    review_id?: string | null
    Name?: string | null
    ProfilePicture?: string | null
    Rating?: number | null
    rating_float?: number | null
    Description?: string | null
    text_original?: string | null
    text_translated?: string | null
    When?: string | null
    published_at?: string | null
    author_url?: string | null
  }> | null
  user_reviews_extended?: unknown[] | null
  link?: string | null
  plus_code?: string | null
  images?: string[] | null
  thumbnail?: string | null
  about?: Array<{
    name?: string | null
    options?: Array<{ name?: string | null; enabled?: boolean | null }> | null
  }> | null
}

const fallbackData: BusinessInfo = {
  title: 'Ali Sibtain Fazli & Associates',
  category: 'Law firm',
  categories: ['Law firm'],
  address: '30 Shahrah-e-Quaid-e-Azam, opp. State Bank of Pakistan, behind HBL Bank, Mozang Chungi, Lahore, 54000, Pakistan',
  complete_address: {
    street: '30 Shahrah-e-Quaid-e-Azam, opp. State Bank of Pakistan, behind HBL Bank',
    borough: 'Mozang Chungi',
    city: 'Lahore',
    postal_code: '54000',
    state: '',
    country: 'PK'
  },
  latitude: 31.563693599999997,
  longitude: 74.31684489999999,
  longtitude: 74.31684489999999,
  phone: '+92 42 37354796',
  open_hours: {
    Monday: ['10 AM–6 PM'],
    Tuesday: ['10 AM–6 PM'],
    Wednesday: ['10 AM–6 PM'],
    Thursday: ['10 AM–6 PM'],
    Friday: ['10 AM–3 PM'],
    Saturday: ['10 AM–6 PM'],
    Sunday: ['Closed']
  },
  timezone: 'Asia/Karachi',
  review_count: 14,
  review_rating: 4.7,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 4,
    '5': 10
  },
  link: 'https://www.google.com/maps/place/Ali+Sibtain+Fazli+%26+Associates/data=!4m7!3m6!1s0x39191b547054e9db:0x401787444d8de639!8m2!3d31.5636936!4d74.3168449!16s%2Fg%2F11xryrglx!19sChIJ2-lUcFQbGTkROeaNTUSHF0A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  user_reviews: [
    {
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURvd3NHTDBRRRAB',
      Name: 'Muhammad Umair Javed “Randhawa” Randhawa',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWOzIS77dqMe6c9JrZL6MEQR6ALlv-ere2Gu4laY4MP0wi31XJeUg=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      rating_float: 5,
      Description: 'Samba bank also located at same place',
      text_original: 'Samba bank also located at same place',
      When: '7 years ago',
      published_at: '2019-03-14T13:02:46.538818Z',
      author_url: 'https://www.google.com/maps/contrib/100457761451883327197/reviews?hl=en-US'
    },
    {
      review_id: 'ChdDSUhNMG9nS0VJQ0FnTUNJa3JTNHFRRRAB',
      Name: 'BILAL SAIF',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXmVpjIqHeEcVZHFnZL_Lnkz8sJFtPGWKknkB-V8Nd18P-zHhr37A=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      rating_float: 5,
      Description: '',
      text_original: '',
      published_at: '2025-03-31T16:55:24.00393Z',
      author_url: 'https://www.google.com/maps/contrib/104326961884347036417/reviews?hl=en-US'
    },
    {
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUR1Z2RyalhREAE',
      Name: 'Ali Ahmad',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJGdxpS9jxrej4XU1pJvQyv0KcdbIJzVZPCZvxMzF-sxPTp_Q=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      rating_float: 4,
      Description: '',
      text_original: '',
      published_at: '2022-08-22T08:59:34.599225Z',
      author_url: 'https://www.google.com/maps/contrib/114269170175150476988/reviews?hl=en-US'
    },
    {
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUN1NXNpTlZ3EAE',
      Name: 'Ahsan Khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVHFlP8Tcgi8oq087PeZqL4ryT3kMFVxyFiM3WGR2tMJdOfaiq0=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      rating_float: 4,
      Description: '',
      text_original: '',
      published_at: '2022-07-27T11:20:46.945776Z',
      author_url: 'https://www.google.com/maps/contrib/106613489545231470614/reviews?hl=en-US'
    },
    {
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURPMnEtS193RRAB',
      Name: 'waqar rauf',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVwk_PMnBZ_mm-EIjWdRAmjJ3JEanL40Z_9EQXqjO0FKCKh_1Ry=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      rating_float: 4,
      Description: '',
      text_original: '',
      published_at: '2022-07-03T10:10:37.246387Z',
      author_url: 'https://www.google.com/maps/contrib/107378723564976432809/reviews?hl=en-US'
    }
  ]
}

const { data: live } = await useFetch<BusinessInfo>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessInfo>(() => {
  const src = live.value || fallbackData
  return {
    title: cleanString(src?.title) || 'Ali Sibtain Fazli & Associates',
    category: cleanString(src?.category) || 'Law firm',
    categories: safeArray<string>(src?.categories).map(cleanString).filter(Boolean),
    description: cleanString(src?.description),
    address: cleanString(src?.address) || fallbackData.address,
    complete_address: src?.complete_address || fallbackData.complete_address,
    latitude: safeNumber(src?.latitude) ?? fallbackData.latitude,
    longitude: safeNumber(src?.longitude) ?? safeNumber(src?.longtitude) ?? fallbackData.longitude,
    longtitude: safeNumber(src?.longtitude) ?? safeNumber(src?.longitude) ?? fallbackData.longtitude,
    phone: cleanString(src?.phone) || fallbackData.phone,
    web_site: cleanUrl(src?.web_site),
    emails: safeArray<string>(src?.emails).map(cleanString).filter(Boolean),
    open_hours: src?.open_hours && typeof src.open_hours === 'object' ? src.open_hours : fallbackData.open_hours,
    timezone: cleanString(src?.timezone) || 'Asia/Karachi',
    review_count: safeNumber(src?.review_count) ?? 14,
    review_rating: safeNumber(src?.review_rating) ?? 4.7,
    reviews_per_rating: src?.reviews_per_rating && typeof src.reviews_per_rating === 'object' ? src.reviews_per_rating : fallbackData.reviews_per_rating,
    user_reviews: safeArray(src?.user_reviews).length > 0 ? safeArray(src?.user_reviews) : fallbackData.user_reviews,
    user_reviews_extended: safeArray(src?.user_reviews_extended),
    link: cleanUrl(src?.link) || fallbackData.link,
    plus_code: cleanString(src?.plus_code),
    images: safeArray<string>(src?.images).map(cleanUrl).filter(Boolean),
    thumbnail: cleanUrl(src?.thumbnail),
    about: safeArray(src?.about)
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a' || trimmed.toLowerCase() === 'null') {
    return ''
  }
  return trimmed
}

function cleanUrl(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim()
  if (/^https?:\/\//i.test(trimmed)) {
    return trimmed
  }
  return ''
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const firmName = computed(() => b.value?.title || 'Ali Sibtain Fazli & Associates')
const firmCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const firmAddress = computed(() => cleanString(b.value?.address) || '30 Shahrah-e-Quaid-e-Azam, Lahore, Pakistan')
const firmPhone = computed(() => cleanString(b.value?.phone) || '+92 42 37354796')
const telHref = computed(() => {
  const p = firmPhone.value.replace(/[^+\d]/g, '')
  return p ? `tel:${p}` : ''
})

const firmRating = computed(() => b.value?.review_rating ?? 4.7)
const firmReviewCount = computed(() => b.value?.review_count ?? 14)

const mapCoordinates = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return { lat, lng }
  }
  return null
})

const mapIframeUrl = computed(() => {
  if (mapCoordinates.value) {
    return `https://maps.google.com/maps?q=${mapCoordinates.value.lat},${mapCoordinates.value.lng}&hl=en&z=16&output=embed`
  }
  if (firmAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(firmAddress.value)}&hl=en&z=16&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const mapsLink = cleanUrl(b.value?.link)
  if (mapsLink) return mapsLink
  if (mapCoordinates.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${mapCoordinates.value.lat},${mapCoordinates.value.lng}`
  }
  if (firmAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(firmAddress.value)}`
  }
  return 'https://maps.google.com'
})

const metaTitle = computed(() => `${firmName.value} | Law Firm in ${firmCity.value}`)
const metaDescription = computed(() => {
  return `${firmName.value} is a distinguished legal practice based on Shahrah-e-Quaid-e-Azam, Lahore. Rated ${firmRating.value} stars across ${firmReviewCount.value} client evaluations.`
})

useSeoMeta({
  title: metaTitle.value,
  description: metaDescription.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDescription.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const faqItems = [
  {
    q: 'Where are Ali Sibtain Fazli & Associates offices located in Lahore?',
    a: 'The firm is situated at 30 Shahrah-e-Quaid-e-Azam, opposite the State Bank of Pakistan and behind HBL Bank, in the Mozang Chungi district of Lahore (Postal Code 54000). Clients and visitors may also note that Samba Bank is situated at the same premises.'
  },
  {
    q: 'What are the consultation and business hours of the firm?',
    a: 'The chambers are open Monday through Thursday and Saturday from 10:00 AM to 6:00 PM. On Friday, working hours are from 10:00 AM to 3:00 PM. The chambers remain closed on Sundays.'
  },
  {
    q: 'How can I schedule a consultation or get in touch with the office?',
    a: 'You can reach the chambers directly by telephone at +92 42 37354796 during regular business hours, or use the online enquiry form on this page to prepare your consultation request.'
  },
  {
    q: 'What landmark should I look for when visiting the chambers?',
    a: 'Our offices are located along Shahrah-e-Quaid-e-Azam, directly opposite the State Bank of Pakistan building, behind HBL Bank, at the same location as Samba Bank.'
  },
  {
    q: 'What is the firm’s track record with clients in Lahore?',
    a: 'Ali Sibtain Fazli & Associates holds a 4.7 out of 5-star rating on Google client reviews based on 14 public evaluations, reflecting consistently high ratings from clients and legal visitors.'
  }
]

useSchemaOrg([
  defineLocalBusiness({
    name: firmName.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || '30 Shahrah-e-Quaid-e-Azam',
      addressLocality: firmCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: mapCoordinates.value ? {
      latitude: mapCoordinates.value.lat,
      longitude: mapCoordinates.value.lng
    } : undefined,
    telephone: firmPhone.value || undefined,
    aggregateRating: {
      ratingValue: firmRating.value,
      reviewCount: firmReviewCount.value
    }
  })
])

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: tz
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = null
  }
})

const scheduleList = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  return daysOrder.map((day) => {
    const rawTimes = hoursObj[day]
    let formatted = 'Closed'
    let isClosed = true

    if (Array.isArray(rawTimes) && rawTimes.length > 0) {
      const joined = rawTimes.map(t => cleanString(t)).filter(Boolean).join(', ')
      if (joined && joined.toLowerCase() !== 'closed') {
        formatted = joined
        isClosed = false
      }
    }

    return {
      day,
      time: formatted,
      isClosed,
      isToday: currentDayName.value === day
    }
  })
})

const reviewsList = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw
    .filter(r => cleanString(r?.text_original) || cleanString(r?.Description))
    .map(r => ({
      id: r?.review_id || Math.random().toString(),
      name: cleanString(r?.Name) || 'Verified Client',
      rating: safeNumber(r?.Rating) ?? safeNumber(r?.rating_float) ?? 5,
      text: cleanString(r?.text_original) || cleanString(r?.Description),
      date: cleanString(r?.published_at) ? new Date(r.published_at!).toLocaleDateString('en-GB', { month: 'short', year: 'numeric' }) : cleanString(r?.When) || '',
      avatar: cleanUrl(r?.ProfilePicture)
    }))
})

const practiceAreas = [
  {
    title: 'Constitutional & Public Law',
    description: 'Advisory and advocacy addressing fundamental constitutional rights, administrative law, judicial review petitions, and regulatory compliance before superior courts.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Corporate & Commercial Advisory',
    description: 'Structuring commercial transactions, regulatory governance, business contracts, corporate disputes, and advisory tailored to Pakistani statutory frameworks.',
    icon: 'i-lucide-briefcase'
  },
  {
    title: 'Civil & Appellate Litigation',
    description: 'Representation in complex civil controversies, property disputes, high-stakes contractual disagreements, and appellate advocacy before high courts and tribunals.',
    icon: 'i-lucide-landmark'
  },
  {
    title: 'Banking & Financial Regulations',
    description: 'Legal counsel navigating banking regulations, institutional recovery, financial transactions, and statutory compliance within Pakistan’s banking sector.',
    icon: 'i-lucide-building-2'
  }
]

const whyChoosePoints = [
  {
    title: 'Prestigious Downtown Location',
    description: 'Situated on historic Shahrah-e-Quaid-e-Azam directly opposite the State Bank of Pakistan, offering seamless accessibility to superior courts and legal institutions in Lahore.',
    icon: 'i-lucide-map-pin'
  },
  {
    title: '4.7-Star Verified Reputation',
    description: 'Backed by a 4.7-star rating across 14 public client and peer reviews, reflecting consistent high standing and professional respect in the legal community.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Dedicated Consultation Chambers',
    description: 'Operating six days a week from Monday through Saturday, providing disciplined case management, rigorous research, and direct access for clients.',
    icon: 'i-lucide-clock'
  }
]

const galleryImages = [
  {
    url: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80',
    alt: 'Legal law books and consultation desk in chamber',
    caption: 'Chamber research library'
  },
  {
    url: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=800&q=80',
    alt: 'Classical legal pillars and architecture',
    caption: 'Historic judicial avenue'
  },
  {
    url: 'https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=800&q=80',
    alt: 'Executive meeting room and boardroom table',
    caption: 'Client conference facilities'
  },
  {
    url: 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80',
    alt: 'Legal document review and fountain pen',
    caption: 'Diligent brief preparation'
  }
]

const mobileMenuOpen = ref(false)

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formErrors = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formStatusMessage = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', phone: '', message: '' }

  const trimmedName = form.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please provide your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name cannot exceed 100 characters.'
    valid = false
  }

  const trimmedEmail = form.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please provide your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please provide a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedPhone = form.value.phone.trim()
  if (trimmedPhone && trimmedPhone.length > 30) {
    formErrors.value.phone = 'Phone number is too long (maximum 30 characters).'
    valid = false
  }

  const trimmedMessage = form.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please provide details regarding your legal enquiry.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Enquiry message cannot exceed 2000 characters.'
    valid = false
  }

  return valid
}

function handleSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    formStatusMessage.value = 'Your message preparation is complete.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formStatusMessage.value = 'Please correct the highlighted fields before proceeding.'
    return
  }

  formStatus.value = 'sending'

  const recipient = (b.value?.emails && b.value.emails[0]) ? b.value.emails[0] : 'info@fazliassociates.example'
  const subject = `Enquiry from ${form.value.name.trim()} via website`
  
  let body = `Full Name: ${form.value.name.trim()}\n`
  body += `Email: ${form.value.email.trim()}\n`
  if (form.value.phone.trim()) {
    body += `Phone: ${form.value.phone.trim()}\n`
  }
  body += `\nEnquiry Details:\n${form.value.message.trim()}\n`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formStatusMessage.value = `Your email client has been opened with your enquiry pre-filled. If it did not launch automatically, you may also reach our office directly at ${firmPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formStatusMessage.value = `Could not automatically launch email software. Please contact our chambers directly at ${firmPhone.value}.`
  }
}

function handleImageError(event: Event) {
  const target = event.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-[#1B365D] selection:text-white"
    style="--brand: #1B365D; --brand-dark: #10233F; --brand-soft: #F0F4F8; --brand-ink: #1B365D;"
  >
    <!-- Skip to content for Accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md focus:shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Brand Mark / Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-sm">
            <div class="size-11 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif text-xl font-bold tracking-wider shadow-xs">
              AF
            </div>
            <div class="flex flex-col">
              <span class="font-serif text-lg font-bold text-slate-900 tracking-tight leading-tight group-hover:text-(--brand) transition-colors">
                {{ firmName }}
              </span>
              <span class="text-xs uppercase tracking-widest text-slate-500 font-medium">
                Advocates & Legal Consultants
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
            <a href="#about" class="hover:text-(--brand) transition-colors py-2 focus:outline-hidden focus:text-(--brand)">
              About the Firm
            </a>
            <a href="#practice-areas" class="hover:text-(--brand) transition-colors py-2 focus:outline-hidden focus:text-(--brand)">
              Practice Areas
            </a>
            <a href="#why-choose" class="hover:text-(--brand) transition-colors py-2 focus:outline-hidden focus:text-(--brand)">
              Credentials
            </a>
            <a href="#location" class="hover:text-(--brand) transition-colors py-2 focus:outline-hidden focus:text-(--brand)">
              Location & Hours
            </a>
            <a href="#faq" class="hover:text-(--brand) transition-colors py-2 focus:outline-hidden focus:text-(--brand)">
              FAQ
            </a>
          </nav>

          <!-- Primary CTA Header -->
          <div class="hidden md:flex items-center gap-4">
            <a
              v-if="telHref"
              :href="telHref"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-md bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call Chambers</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-md border border-slate-300 bg-white text-slate-700 text-sm font-medium hover:bg-slate-50 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
            >
              <span>Enquire</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <button
            type="button"
            class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-slate-700 hover:text-(--brand) hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-nav"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-show="mobileMenuOpen"
        id="mobile-nav"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          About the Firm
        </a>
        <a
          href="#practice-areas"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a
          href="#why-choose"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Credentials
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Location & Hours
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <div class="pt-4 border-t border-slate-200 flex flex-col gap-2">
          <a
            v-if="telHref"
            :href="telHref"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-md bg-(--brand) text-white font-medium text-center shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call {{ firmPhone }}</span>
          </a>
          <a
            href="#contact"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-md border border-slate-300 bg-white text-slate-800 font-medium text-center"
            @click="closeMobileMenu"
          >
            <span>Consultation Enquiry</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white border-b border-slate-200 overflow-hidden py-16 sm:py-24 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <!-- Category Badge -->
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase mb-6">
                <UIcon name="i-lucide-scale" class="size-4" aria-hidden="true" />
                <span>{{ b?.category || 'Law Firm' }} &bull; {{ firmCity }}</span>
              </div>

              <!-- Primary H1 Heading -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-tight mb-6">
                Legal counsel anchored in integrity and experience.
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl mb-8">
                {{ firmName }} provides strategic advisory and rigorous courtroom representation for corporations, institutions, and private clients across {{ firmCity }} and superior courts in Pakistan.
              </p>

              <!-- Action CTAs -->
              <div class="flex flex-wrap items-center gap-4 w-full sm:w-auto mb-10">
                <a
                  v-if="telHref"
                  :href="telHref"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-lg bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Chambers ({{ firmPhone }})</span>
                </a>
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg border border-slate-300 bg-white text-slate-800 font-medium hover:bg-slate-50 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <span>Request Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" aria-hidden="true" />
                </a>
              </div>

              <!-- Trust Metrics Bar -->
              <div class="pt-8 border-t border-slate-200 grid grid-cols-2 sm:grid-cols-3 gap-6 w-full">
                <div>
                  <div class="flex items-center gap-1.5 text-amber-500 mb-1">
                    <span class="font-bold text-slate-900 text-xl font-serif">{{ firmRating }}</span>
                    <div class="flex items-center" aria-label="Rating 4.7 of 5 stars">
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                      <UIcon name="i-lucide-star-half" class="size-4 fill-amber-400 text-amber-400" />
                    </div>
                  </div>
                  <div class="text-xs text-slate-500 font-medium">
                    Google Client Rating
                  </div>
                </div>

                <div>
                  <div class="font-bold text-slate-900 text-xl font-serif mb-1">
                    {{ firmReviewCount }} Reviews
                  </div>
                  <div class="text-xs text-slate-500 font-medium">
                    Verified Public Evaluations
                  </div>
                </div>

                <div class="col-span-2 sm:col-span-1">
                  <div class="font-bold text-slate-900 text-xl font-serif mb-1 truncate">
                    Shahrah-e-Quaid
                  </div>
                  <div class="text-xs text-slate-500 font-medium">
                    Central Legal District, Lahore
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Hero Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-slate-100">
                <img
                  src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1000&q=80"
                  alt="Chambers research library and legal references"
                  width="1000"
                  height="1250"
                  decoding="async"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  class="w-full h-auto aspect-4/5 object-cover"
                  @error="handleImageError"
                >
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-slate-950/20 to-transparent pointer-events-none" />
                <div class="absolute bottom-0 inset-x-0 p-6 text-white pointer-events-none">
                  <p class="font-serif text-lg font-bold text-white mb-1">
                    Chambers at Mozang Chungi
                  </p>
                  <p class="text-xs text-slate-300 leading-relaxed">
                    Opposite State Bank of Pakistan, 30 Shahrah-e-Quaid-e-Azam, Lahore.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Key Business Highlights Section -->
      <section class="py-12 bg-(--brand-soft) border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="flex items-start gap-4">
              <div class="p-3 rounded-lg bg-white text-(--brand) shadow-xs shrink-0">
                <UIcon name="i-lucide-landmark" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base mb-1">
                  Prime Lahore Location
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Located along Shahrah-e-Quaid-e-Azam, situated opposite the State Bank of Pakistan and behind HBL Bank.
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4">
              <div class="p-3 rounded-lg bg-white text-(--brand) shadow-xs shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base mb-1">
                  6-Day Legal Office Hours
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Open Monday to Saturday starting at 10:00 AM, with dedicated Friday hours to accommodate client schedules.
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4">
              <div class="p-3 rounded-lg bg-white text-(--brand) shadow-xs shrink-0">
                <UIcon name="i-lucide-check-circle" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base mb-1">
                  Client-Endorsed Trust
                </h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Consistently rated 4.7 out of 5 stars on verified Google evaluations by clients and local business associates.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6">
              <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
                <UIcon name="i-lucide-shield-check" class="size-4" aria-hidden="true" />
                <span>About Ali Sibtain Fazli & Associates</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-6">
                A steadfast legal practice dedicated to procedural thoroughness and client advocacy.
              </h2>
              <div class="space-y-4 text-slate-600 text-base leading-relaxed text-pretty">
                <p>
                  {{ firmName }} is an established law firm in Lahore providing dedicated legal counsel, statutory advisory, and litigation representation. Located at the commercial and judicial heart of Punjab on Shahrah-e-Quaid-e-Azam, the practice assists corporations, family enterprises, and individual clients navigating complex legal requirements.
                </p>
                <p>
                  The firm focuses on procedural discipline, structured brief formulation, and comprehensive advisory across constitutional matters, corporate statutes, civil disputes, and regulatory compliance. Every case is treated with rigorous attention to precedent and thorough statutory analysis.
                </p>
                <p>
                  With prominent chambers situated in the Mozang Chungi area opposite the State Bank of Pakistan, the firm maintains immediate proximity to regional banking headquarters, corporate centers, and key judicial forums in Lahore.
                </p>
              </div>

              <div class="mt-8 pt-6 border-t border-slate-200 flex flex-wrap gap-6 text-sm text-slate-700">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Licensed Law Firm Practice</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Advocates & Legal Advisers</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand)" aria-hidden="true" />
                  <span>Lahore, Pakistan</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="rounded-xl overflow-hidden shadow-sm border border-slate-200 bg-slate-100">
                <img
                  src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=600&q=80"
                  alt="Judicial columns and classical architecture"
                  width="600"
                  height="750"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-auto aspect-3/4 object-cover"
                  @error="handleImageError"
                >
              </div>
              <div class="rounded-xl overflow-hidden shadow-sm border border-slate-200 bg-slate-100 mt-8">
                <img
                  src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=600&q=80"
                  alt="Consultation desk and conference room"
                  width="600"
                  height="750"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-auto aspect-3/4 object-cover"
                  @error="handleImageError"
                >
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas & Services Section -->
      <section id="practice-areas" class="py-20 bg-slate-50 scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
              <UIcon name="i-lucide-book-open" class="size-4" aria-hidden="true" />
              <span>Legal Practice Spectrum</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Disciplined legal representation and strategic counsel.
            </h2>
            <p class="text-slate-600 text-base sm:text-lg leading-relaxed text-pretty">
              Representing corporate entities, commercial concerns, and private clients across essential legal disciplines in Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(area, idx) in practiceAreas"
              :key="idx"
              class="bg-white p-8 rounded-xl border border-slate-200 shadow-xs hover:border-slate-300 transition-colors flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon :name="area.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900 mb-3">
                  {{ area.title }}
                </h3>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed mb-6">
                  {{ area.description }}
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs uppercase tracking-wider font-semibold text-slate-400">Legal Consultation</span>
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  <span>Enquire for matter</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Credentials -->
      <section id="why-choose" class="py-20 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
              <UIcon name="i-lucide-award" class="size-4" aria-hidden="true" />
              <span>Firm Credentials</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Why clients and organizations consult our practice.
            </h2>
            <p class="text-slate-600 text-base sm:text-lg leading-relaxed text-pretty">
              Grounded in verifiable facts, central judicial positioning, and consistent professional delivery.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(point, idx) in whyChoosePoints"
              :key="idx"
              class="p-8 rounded-xl bg-slate-50 border border-slate-200/80 flex flex-col items-start"
            >
              <div class="size-12 rounded-lg bg-(--brand) text-white flex items-center justify-center mb-6 shadow-xs">
                <UIcon :name="point.icon" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="font-serif text-lg font-bold text-slate-900 mb-2">
                {{ point.title }}
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                {{ point.description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action Band -->
      <section class="py-16 bg-(--brand) text-white border-y border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center justify-between gap-8">
            <div class="max-w-2xl text-center lg:text-left">
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mb-3">
                Discuss your matter with our Lahore chambers.
              </h2>
              <p class="text-slate-300 text-base leading-relaxed">
                Our legal team is available Monday through Saturday from 10:00 AM on Shahrah-e-Quaid-e-Azam. Contact our office to coordinate an in-person or telephone briefing.
              </p>
            </div>
            <div class="flex flex-wrap items-center justify-center gap-4 shrink-0">
              <a
                v-if="telHref"
                :href="telHref"
                class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-lg bg-white text-(--brand) font-semibold hover:bg-slate-100 transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-white"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call {{ firmPhone }}</span>
              </a>
              <a
                href="#contact"
                class="inline-flex items-center gap-2 px-6 py-3.5 rounded-lg border border-white/30 text-white font-medium hover:bg-white/10 transition-colors focus:outline-hidden focus:ring-2 focus:ring-white"
              >
                <span>Submit Case Details</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Chamber Visuals Gallery Section -->
      <section class="py-20 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-12 gap-4">
            <div>
              <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-2">
                <UIcon name="i-lucide-camera" class="size-4" aria-hidden="true" />
                <span>Chamber Environment</span>
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900 tracking-tight">
                Chamber facilities and research environment
              </h2>
            </div>
            <p class="text-sm text-slate-500 max-w-md">
              A professional and focused atmosphere for case preparation, legal research, and confidential client consultations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="600"
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full aspect-square object-cover transition-transform duration-300 group-hover:scale-103"
                @error="handleImageError"
              >
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/70 via-transparent to-transparent opacity-90 transition-opacity" />
              <div class="absolute bottom-0 inset-x-0 p-4 text-white">
                <span class="text-xs font-medium tracking-wide text-slate-200">
                  {{ img.caption }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
              <UIcon name="i-lucide-message-square" class="size-4" aria-hidden="true" />
              <span>Public Feedback</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Client & visitor feedback
            </h2>
            <p class="text-slate-600 text-base sm:text-lg leading-relaxed text-pretty">
              Selected public Google reviews and evaluations for Ali Sibtain Fazli & Associates in Lahore.
            </p>

            <!-- Overall rating badge -->
            <div class="inline-flex items-center gap-4 mt-6 px-6 py-3 rounded-full bg-white border border-slate-200 shadow-xs">
              <div class="flex items-center gap-1">
                <span class="font-serif font-bold text-slate-900 text-xl">{{ firmRating }}</span>
                <span class="text-xs text-slate-500 font-medium">/ 5.0</span>
              </div>
              <div class="h-4 w-px bg-slate-200" />
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <UIcon name="i-lucide-star-half" class="size-4 fill-amber-400 text-amber-400" />
              </div>
              <div class="h-4 w-px bg-slate-200" />
              <span class="text-xs font-semibold text-slate-600">{{ firmReviewCount }} Google Reviews</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="p-6 rounded-xl bg-white border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon
                    v-for="s in 5"
                    :key="s"
                    name="i-lucide-star"
                    class="size-4"
                    :class="s <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'"
                  />
                </div>
                <blockquote class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                  &ldquo;{{ rev.text }}&rdquo;
                </blockquote>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <img
                  v-if="rev.avatar"
                  :src="rev.avatar"
                  :alt="rev.name"
                  width="40"
                  height="40"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover border border-slate-200 shrink-0"
                  @error="handleImageError"
                >
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ rev.name.charAt(0) }}
                </div>
                <div class="min-w-0">
                  <p class="text-xs font-bold text-slate-900 truncate">
                    {{ rev.name }}
                  </p>
                  <p class="text-xs text-slate-400">
                    Google Review &bull; {{ rev.date }}
                  </p>
                </div>
              </div>
            </div>
          </div>

          <!-- Rating breakdown info note -->
          <div class="mt-8 text-center text-xs text-slate-500">
            Based on 14 public client reviews on Google Maps with a 4.7 average score.
          </div>
        </div>
      </section>

      <!-- Location, Map & Opening Hours Section -->
      <section id="location" class="py-20 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Chambers Access</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Location & consultation hours
            </h2>
            <p class="text-slate-600 text-base sm:text-lg leading-relaxed text-pretty">
              Conveniently situated opposite the State Bank of Pakistan on Shahrah-e-Quaid-e-Azam, Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Opening Hours Column -->
            <div class="lg:col-span-5 bg-slate-50 p-6 sm:p-8 rounded-xl border border-slate-200">
              <div class="flex items-center justify-between mb-6">
                <h3 class="font-serif text-xl font-bold text-slate-900">
                  Weekly Chambers Schedule
                </h3>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-md bg-(--brand-soft) text-(--brand)">
                  PKT (UTC+5)
                </span>
              </div>

              <p class="text-xs text-slate-500 mb-6">
                Office consultations are scheduled during regular working hours. Urgent briefings may be coordinated by telephone.
              </p>

              <ul class="space-y-3" role="list">
                <li
                  v-for="item in scheduleList"
                  :key="item.day"
                  class="flex items-center justify-between py-2.5 px-3 rounded-lg text-sm transition-colors"
                  :class="item.isToday ? 'bg-white border border-(--brand) font-semibold text-slate-900 shadow-xs' : 'text-slate-700'"
                >
                  <div class="flex items-center gap-2">
                    <span>{{ item.day }}</span>
                    <span v-if="item.isToday" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">
                      Today
                    </span>
                  </div>
                  <span :class="item.isClosed ? 'text-rose-600 font-medium' : 'text-slate-800'">
                    {{ item.time }}
                  </span>
                </li>
              </ul>

              <div class="mt-8 pt-6 border-t border-slate-200 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div class="text-xs text-slate-600 leading-relaxed">
                    <strong class="text-slate-800 block mb-0.5">Address:</strong>
                    {{ firmAddress }}
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <div class="text-xs text-slate-600 leading-relaxed">
                    <strong class="text-slate-800 block mb-0.5">Direct Line:</strong>
                    <a v-if="telHref" :href="telHref" class="text-(--brand) hover:underline font-semibold">
                      {{ firmPhone }}
                    </a>
                    <span v-else>{{ firmPhone }}</span>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-2 w-full py-2.5 rounded-lg bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Google Maps Iframe Column -->
            <div class="lg:col-span-7 rounded-xl overflow-hidden border border-slate-200 shadow-xs bg-slate-100 min-h-[420px] flex flex-col">
              <div class="bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Chambers Map View</span>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-medium text-(--brand) hover:underline inline-flex items-center gap-1"
                >
                  <span>Open Full Map</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
              <div class="relative grow w-full min-h-[380px]">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  title="Google Map showing Ali Sibtain Fazli & Associates in Lahore"
                  class="absolute inset-0 size-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  allowfullscreen
                />
                <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin" class="size-10 mb-2 text-slate-400" />
                  <p class="text-sm font-medium">30 Shahrah-e-Quaid-e-Azam, Lahore</p>
                  <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 text-xs text-(--brand) font-semibold underline">
                    View on Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Frequently Asked Questions -->
      <section id="faq" class="py-20 bg-slate-50 scroll-mt-24 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
              <UIcon name="i-lucide-help-circle" class="size-4" aria-hidden="true" />
              <span>Common Inquiries</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-4">
              Frequently asked questions
            </h2>
            <p class="text-slate-600 text-base sm:text-lg leading-relaxed text-pretty">
              Essential information regarding consultations, scheduling, and chamber appointments in Lahore.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden focus:text-(--brand) list-none">
                <span class="font-serif text-lg font-bold text-slate-900 group-hover:text-(--brand) transition-colors pr-4">
                  {{ item.q }}
                </span>
                <span class="size-7 rounded-full bg-slate-100 flex items-center justify-center text-slate-600 group-open:rotate-180 transition-transform shrink-0">
                  <UIcon name="i-lucide-chevron-down" class="size-4" aria-hidden="true" />
                </span>
              </summary>
              <div class="mt-4 pt-4 border-t border-slate-100 text-slate-600 text-base leading-relaxed">
                {{ item.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5">
              <div class="inline-flex items-center gap-2 text-(--brand-ink) font-semibold text-xs tracking-wider uppercase mb-3">
                <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
                <span>Direct Contact</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-6">
                Initiate a legal consultation or briefing.
              </h2>
              <p class="text-slate-600 text-base leading-relaxed mb-8">
                Please provide an overview of your matter or legal inquiry. Our chambers will review the correspondence and assist with coordination for an initial meeting or advisory session.
              </p>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 mb-0.5">Telephone Inquiries</h3>
                    <p class="text-xs text-slate-500 mb-1">Monday – Saturday, from 10:00 AM</p>
                    <a v-if="telHref" :href="telHref" class="text-base font-semibold text-(--brand) hover:underline">
                      {{ firmPhone }}
                    </a>
                    <span v-else class="text-base font-semibold text-slate-800">{{ firmPhone }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 mb-0.5">Chambers Address</h3>
                    <p class="text-xs text-slate-500 mb-1">Mozang Chungi, Lahore, 54000</p>
                    <p class="text-sm text-slate-700 leading-relaxed">
                      {{ firmAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-compass" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 mb-0.5">Key Landmarks</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">
                      Directly opposite State Bank of Pakistan, behind HBL Bank, at the same location as Samba Bank.
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">
                Send Consultation Details
              </h3>
              <p class="text-sm text-slate-600 mb-8 leading-relaxed">
                Complete this form to prepare a formal inquiry message directly in your default email application.
              </p>

              <form @submit.prevent="handleSubmit" novalidate class="space-y-6">
                <!-- Honeypot anti-spam field -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Leave this empty</label>
                  <input
                    id="website-field"
                    v-model="form.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  >
                </div>

                <div>
                  <label for="client-name" class="block text-sm font-semibold text-slate-900 mb-1.5">
                    Your Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="client-name"
                    v-model="form.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    required
                    maxlength="100"
                    placeholder="e.g. Tariq Mehmood"
                    class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm transition-colors"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                  >
                  <p v-if="formErrors.name" id="name-error" class="mt-1.5 text-xs text-rose-600">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="client-email" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="client-email"
                      v-model="form.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm transition-colors"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    >
                    <p v-if="formErrors.email" id="email-error" class="mt-1.5 text-xs text-rose-600">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="client-phone" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Phone Number (Optional)
                    </label>
                    <input
                      id="client-phone"
                      v-model="form.phone"
                      type="tel"
                      name="phone"
                      autocomplete="tel"
                      maxlength="30"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm transition-colors"
                      :class="formErrors.phone ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                    >
                    <p v-if="formErrors.phone" id="phone-error" class="mt-1.5 text-xs text-rose-600">
                      {{ formErrors.phone }}
                    </p>
                  </div>
                </div>

                <div>
                  <label for="client-message" class="block text-sm font-semibold text-slate-900 mb-1.5">
                    Case Summary or Legal Inquiry <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="client-message"
                    v-model="form.message"
                    rows="4"
                    name="message"
                    required
                    maxlength="2000"
                    placeholder="Briefly state the nature of your legal matter or the advisory service you require..."
                    class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm transition-colors"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  />
                  <p v-if="formErrors.message" id="message-error" class="mt-1.5 text-xs text-rose-600">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="text-xs text-slate-500 leading-relaxed">
                  This form opens your email app with your message ready to send.
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full min-h-[48px] py-3.5 px-6 rounded-lg bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs flex items-center justify-center gap-2 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                  >
                    <UIcon name="i-lucide-send" class="size-4 shrink-0" aria-hidden="true" />
                    <span>Open Email Client & Send</span>
                  </button>
                </div>

                <div
                  v-if="formStatusMessage"
                  class="p-4 rounded-lg text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                  aria-live="polite"
                >
                  {{ formStatusMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          <!-- Col 1: Overview -->
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-md bg-white text-(--brand) flex items-center justify-center font-serif text-lg font-bold">
                AF
              </div>
              <span class="font-serif text-lg font-bold text-white tracking-tight">
                {{ firmName }}
              </span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Advocates & Legal Consultants providing counsel and litigation representation across Lahore and superior forums in Pakistan.
            </p>
            <div class="text-xs text-slate-500 pt-1">
              Google Rating: {{ firmRating }} / 5.0 ({{ firmReviewCount }} reviews)
            </div>
          </div>

          <!-- Col 2: In-Page Navigation -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">
              Quick Navigation
            </h4>
            <ul class="space-y-2.5 text-xs text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About the Firm</a></li>
              <li><a href="#practice-areas" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#why-choose" class="hover:text-white transition-colors">Firm Credentials</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Chambers Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">Frequently Asked Questions</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact & Enquiries</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">
              Office Hours
            </h4>
            <ul class="space-y-2 text-xs text-slate-400">
              <li class="flex justify-between">
                <span>Mon – Thu:</span>
                <span class="text-slate-300">10:00 AM – 6:00 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Friday:</span>
                <span class="text-slate-300">10:00 AM – 3:00 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Saturday:</span>
                <span class="text-slate-300">10:00 AM – 6:00 PM</span>
              </li>
              <li class="flex justify-between">
                <span>Sunday:</span>
                <span class="text-rose-400">Closed</span>
              </li>
            </ul>
          </div>

          <!-- Col 4: Address & Contact -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-4">
              Chambers Address
            </h4>
            <p class="text-xs text-slate-400 leading-relaxed mb-3">
              {{ firmAddress }}
            </p>
            <p class="text-xs text-slate-300 font-semibold mb-3">
              Direct: {{ firmPhone }}
            </p>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 text-xs text-(--brand-soft) hover:underline"
            >
              <span>View Location on Map</span>
              <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
            </a>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ currentYear }} {{ firmName }}. All rights reserved.</p>
          <p class="text-slate-400">
            Legal practice located at Mozang Chungi, Lahore, Pakistan.
          </p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <aside
      class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-lg"
      aria-label="Quick Action Bar"
    >
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          v-if="telHref"
          :href="telHref"
          class="flex items-center justify-center gap-2 py-3 rounded-lg bg-(--brand) text-white font-medium text-sm text-center shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
          <span>Call Office</span>
        </a>
        <a
          v-else
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 rounded-lg bg-(--brand) text-white font-medium text-sm text-center shadow-xs"
        >
          <UIcon name="i-lucide-mail" class="size-4 shrink-0" aria-hidden="true" />
          <span>Contact Us</span>
        </a>

        <a
          :href="directionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 rounded-lg border border-slate-300 bg-white text-slate-800 font-medium text-sm text-center hover:bg-slate-50"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </aside>
  </div>
</template>

<style scoped>
/* Page specific styling enhancements */
:deep(summary) {
  user-select: none;
}
</style>
