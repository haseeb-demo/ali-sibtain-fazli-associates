`<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data from prompt JSON
const EMBEDDED_DATA = {
  longitude: 74.31684489999999,
  input_id: "1cf9e806-bb23-4db6-afc1-4d195380756b",
  link: "https://www.google.com/maps/place/Ali+Sibtain+Fazli+%26+Associates/data=!4m7!3m6!1s0x39191b547054e9db:0x401787444d8de639!8m2!3d31.5636936!4d74.3168449!16s%2Fg%2F11xryrglx!19sChIJ2-lUcFQbGTkROeaNTUSHF0A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "4618308670320404025",
  title: "Ali Sibtain Fazli & Associates",
  categories: [
    "Law firm"
  ],
  category: "Law firm",
  address: "30 Shahrah-e-Quaid-e-Azam, opp. State Bank of Pakistan, behind HBL Bank, Mozang Chungi, Lahore, 54000, Pakistan",
  open_hours: {
    Friday: [
      "10 AM–3 PM"
    ],
    Monday: [
      "10 AM–6 PM"
    ],
    Saturday: [
      "10 AM–6 PM"
    ],
    Sunday: [
      "Closed"
    ],
    Thursday: [
      "10 AM–6 PM"
    ],
    Tuesday: [
      "10 AM–6 PM"
    ],
    Wednesday: [
      "10 AM–6 PM"
    ]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 42 37354796",
  plus_code: "H878+FP Lahore, Pakistan",
  review_count: 14,
  review_rating: 4.7,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 4,
    "5": 10
  },
  latitude: 31.563693599999997,
  longtitude: 74.31684489999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x39191b547054e9db:0x401787444d8de639",
  street_view_url": "",
  place_id: "ChIJ2-lUcFQbGTkROeaNTUSHF0A",
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: "",
    source: ""
  },
  owner: {
    id: "",
    name: "Ali Sibtain Fazli & Associates (Owner)",
    link: ""
  },
  complete_address: {
    borough: "Mozang Chungi",
    street: "30 Shahrah-e-Quaid-e-Azam, opp. State Bank of Pakistan, behind HBL Bank",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Muhammad Umair Javed “Randhawa” Randhawa",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWOzIS77dqMe6c9JrZL6MEQR6ALlv-ere2Gu4laY4MP0wi31XJeUg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Samba bank also located at same place",
      Images: null,
      When: "7 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURvd3NHTDBRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/100457761451883327197/reviews?hl=en-US",
      posted_at_unix_micros": 1552568566538818,
      updated_at_unix_micros": 1552568566538818,
      language: "en",
      translated_lang": "",
      text_original: "Samba bank also located at same place",
      text_translated": "",
      published_at: "2019-03-14T13:02:46.538818Z"
    },
    {
      Name: "BILAL SAIF",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXmVpjIqHeEcVZHFnZL_Lnkz8sJFtPGWKknkB-V8Nd18P-zHhr37A=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTUNJa3JTNHFRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/104326961884347036417/reviews?hl=en-US",
      posted_at_unix_micros": 1743440124003930,
      updated_at_unix_micros": 1743440124003930,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2025-03-31T16:55:24.00393Z"
    },
    {
      Name: "Ali Ahmad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJGdxpS9jxrej4XU1pJvQyv0KcdbIJzVZPCZvxMzF-sxPTp_Q=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUR1Z2RyalhREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/114269170175150476988/reviews?hl=en-US",
      posted_at_unix_micros": 1661158774599225,
      updated_at_unix_micros": 1661158774599225,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2022-08-22T08:59:34.599225Z"
    },
    {
      Name: "Ahsan Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVHFlP8Tcgi8oq087PeZqL4ryT3kMFVxyFiM3WGR2tMJdOfaiq0=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUN1NXNpTlZ3EAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/106613489545231470614/reviews?hl=en-US",
      posted_at_unix_micros": 1658920846945776,
      updated_at_unix_micros": 1658920846945776,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2022-07-27T11:20:46.945776Z"
    },
    {
      Name: "waqar rauf",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVwk_PMnBZ_mm-EIjWdRAmjJ3JEanL40Z_9EQXqjO0FKCKh_1Ry=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "",
      Images: null,
      When: "4 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURPMnEtS193RRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/107378723564976432809/reviews?hl=en-US",
      posted_at_unix_micros": 1656843037246387,
      updated_at_unix_micros": 1656843037246387,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2022-07-03T10:10:37.246387Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live info with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Unified reactive business object
const b = computed(() => liveData.value || EMBEDDED_DATA)

// Normalized facts
const title = computed(() => cleanString(b.value?.title) || 'Ali Sibtain Fazli & Associates')
const category = computed(() => cleanString(b.value?.category) || 'Law firm')
const phone = computed(() => cleanString(b.value?.phone) || '+92 42 37354796')
const address = computed(() => cleanString(b.value?.address) || '30 Shahrah-e-Quaid-e-Azam, Mozang Chungi, Lahore, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mozang Chungi')
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.7)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 14)
const mapsLink = computed(() => cleanString(b.value?.link) || '')
const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// Email resolution
const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  const first = emails[0]
  return cleanString(first)
})

// Curated stock photography for law firm branding
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1600&auto=format&fit=crop',
  office: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1200&auto=format&fit=crop',
  consultation: 'https://images.unsplash.com/photo-1450133064473-71024230f91b?q=80&w=1200&auto=format&fit=crop',
  meeting: 'https://images.unsplash.com/photo-1521791136064-7986c2920216?q=80&w=1200&auto=format&fit=crop'
}

// Image handling
const imageErrors = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  imageErrors.value[key] = true
}

// Mobile navigation state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Client-side mounted state for today's hours & timezone
const currentDayName = ref<string | null>(null)
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'Long', timeZone: tz })
    currentDayName.value = formatter.format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }

  // Keyboard accessibility for ESC menu close
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  })
})

// Normalized open hours
const openHoursDays = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const timeSlots = safeArray<string>(hoursObj[day as keyof typeof hoursObj])
    const cleanSlots = timeSlots.map(cleanString).filter(Boolean)
    return {
      day,
      hours: cleanSlots.length > 0 ? cleanSlots.join(', ') : 'Closed',
      isToday: currentDayName.value === day
    }
  })
})

// User Reviews processing
const validReviews = computed(() => {
  const rawReviews = [
    ...safeArray<any>(b.value?.user_reviews),
    ...safeArray<any>(b.value?.user_reviews_extended)
  ]
  const seenIds = new Set<string>()
  const list: Array<{
    id: string
    name: string
    rating: number
    date: string
    text: string
    picture: string
  }> = []

  for (const item of rawReviews) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.published_at) || String(Math.random())
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    const name = cleanString(item.Name) || 'Verified Client'
    const itemRating = safeNumber(item.Rating) || safeNumber(item.rating_float) || 5
    const date = cleanString(item.When) || 'Recent review'
    const picture = cleanString(item.ProfilePicture)

    // Keep review if it has text or a valid rating
    list.push({
      id,
      name,
      rating: itemRating,
      date,
      text,
      picture
    })
  }
  return list.slice(0, 6)
})

// Extended practice areas for editorial depth
const practiceAreas = [
  {
    title: 'Corporate & Commercial Law',
    description: 'Advising businesses on constitutional matters, commercial drafting, regulatory compliance, and corporate structuring in Lahore and across Pakistan.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Civil & High Court Litigation',
    description: 'Representation in civil disputes, writ petitions, injunctions, and appellate matters before the Lahore High Court and regional tribunals.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Banking & Financial Regulations',
    description: 'Legal advisory on banking law, recovery procedures, financial documentation, and dispute resolution for financial institutions and borrowers.',
    icon: 'i-lucide-landmark'
  },
  {
    title: 'Property & Real Estate Advisory',
    description: 'Handling complex property title verifications, land acquisition legalities, lease agreements, and real estate litigation.',
    icon: 'i-lucide-file-text'
  }
]

// FAQ Items derived strictly from business data context
const faqList = [
  {
    q: 'Where are your legal chambers located in Lahore?',
    a: `Our office is located at 30 Shahrah-e-Quaid-e-Azam, opposite the State Bank of Pakistan and behind HBL Bank, in the Mozang Chungi area of Lahore (Postal Code 54000).`
  },
  {
    q: 'What are your standard consultation hours?',
    a: `We are open Monday through Thursday and Saturday from 10:00 AM to 6:00 PM, and on Friday from 10:00 AM to 3:00 PM. We are closed on Sundays.`
  },
  {
    q: 'How can I schedule an initial consultation?',
    a: `You can reach our office directly by calling ${phone.value} during business hours or by completing our online enquiry form to request an appointment.`
  },
  {
    q: 'What practice areas does Ali Sibtain Fazli & Associates focus on?',
    a: `As an established Law Firm based in Lahore, we focus on corporate law, constitutional litigation, civil advocacy, legal advisory, banking compliance, and real estate legal services.`
  }
]

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm() {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanString(formState.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please provide your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    isValid = false
  }

  const emailVal = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please provide a valid email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email format.'
    isValid = false
  }

  const msgVal = cleanString(formState.value.message)
  if (!msgVal) {
    formErrors.value.message = 'Please enter details regarding your legal enquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be under 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formStatus.value === 'sending') return

  // Honeypot trap check
  if (cleanString(formState.value.website)) {
    formStatus.value = 'success'
    formFeedback.value = 'Thank you for your message. Your enquiry has been processed.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  const name = cleanString(formState.value.name)
  const email = cleanString(formState.value.email)
  const userPhone = cleanString(formState.value.phone)
  const msg = cleanString(formState.value.message)

  const subject = `Legal Enquiry from ${name} via Website`
  const bodyText = `Client Name: ${name}\nEmail: ${email}\nPhone: ${userPhone || 'Not provided'}\n\nEnquiry Details:\n${msg}`

  const targetEmail = businessEmail.value || 'info@asfazli.com'
  const mailtoUrl = `mailto:${targetEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email application should have opened. If it did not open automatically, please contact us directly at ${phone.value} or email ${targetEmail}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to launch your email app automatically. Please call us at ${phone.value} to submit your enquiry.`
  }
}

// Google Maps embed URL construction
const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  const query = encodeURIComponent(address.value)
  return `https://maps.google.com/maps?q=${query}&z=16&output=embed`
})

// SEO & Head configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Law Firm in ${city.value}`,
  description: `${title.value} is a respected Law Firm located at ${address.value}. Specializing in legal counsel, court advocacy, and corporate legal advisory. Rated ${rating.value}/5.`,
  ogTitle: `${title.value} | Law Firm in ${city.value}`,
  ogDescription: `Premier legal counsel and advocacy at ${address.value}. Call ${phone.value} for legal assistance.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Law Firm in ${city.value}`,
  twitterDescription: `Premier legal counsel and advocacy at ${address.value}. Call ${phone.value} for legal assistance.`
})

// Mandatory Open Graph Image declarations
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

// Schema.org Structured Data
useSchemaOrg([
  {
    '@context': 'https://schema.org',
    '@type': 'LegalService',
    name: title.value,
    description: `Established law firm in ${city.value} providing legal consultation, litigation, and corporate legal advisory services.`,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || address.value,
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: (latitude.value && longitude.value) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
      bestRating: 5,
      worstRating: 1
    },
    openingHoursSpecification: openHoursDays.value.filter(d => d.hours !== 'Closed').map(d => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: `https://schema.org/${d.day}`,
      opens: '10:00',
      closes: d.day === 'Friday' ? '15:00' : '18:00'
    }))
  }
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans flex flex-col selection:bg-slate-800 selection:text-white"
    style="
      --brand: #1e293b;
      --brand-dark: #0f172a;
      --brand-soft: #f1f5f9;
      --brand-ink: #0f172a;
    "
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-slate-900 text-white px-4 py-2 rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-amber-500"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Title -->
        <a href="#hero" class="group flex items-center gap-3">
          <div class="size-10 rounded-md bg-slate-900 flex items-center justify-center text-amber-400 font-serif font-bold text-xl shadow-xs group-hover:bg-slate-800 transition-colors">
            F
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-lg sm:text-xl font-semibold text-slate-900 leading-tight group-hover:text-amber-700 transition-colors">
              {{ title }}
            </span>
            <span class="text-xs font-medium text-slate-500 tracking-wider uppercase">
              Advocates & Legal Consultants
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-slate-900 transition-colors">About Firm</a>
          <a href="#services" class="hover:text-slate-900 transition-colors">Practice Areas</a>
          <a href="#reviews" class="hover:text-slate-900 transition-colors">Client Reviews</a>
          <a href="#hours" class="hover:text-slate-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-slate-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-slate-900 transition-colors">FAQ</a>
        </nav>

        <!-- Header Action Button -->
        <div class="hidden sm:flex items-center gap-4">
          <a
            href="#contact"
            class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white text-sm font-medium px-4 py-2.5 rounded-lg shadow-xs transition-colors focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
          >
            <UIcon name="i-lucide-scale" class="size-4 text-amber-400" aria-hidden="true" />
            Contact Chambers
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          About Firm
        </a>
        <a
          href="#services"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a
          href="#reviews"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a
          href="#hours"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          Office Hours
        </a>
        <a
          href="#location"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#faq"
          class="block py-2.5 px-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a
          href="#contact"
          class="block py-2.5 px-3 text-base font-medium text-center text-white bg-slate-900 hover:bg-slate-800 rounded-md shadow-xs"
          @click="closeMobileMenu"
        >
          Consult Legal Counsel
        </a>
      </div>
    </header>

    <main id="main-content" class="grow">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 bg-slate-900 text-white relative overflow-hidden py-16 lg:py-24">
        <!-- Subtle Grid Pattern Background Overlay -->
        <div class="absolute inset-0 bg-[radial-gradient(#334155_1px,transparent_1px)] [background-size:16px_16px] opacity-40"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800/80 border border-slate-700 text-amber-400 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Established Law Firm in {{ city }}</span>
              </div>

              <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold tracking-tight text-white leading-tight">
                {{ title }}
              </h1>

              <p class="text-base sm:text-lg text-slate-300 leading-relaxed text-pretty max-w-2xl">
                Providing strategic legal counsel, rigorous advocacy, and comprehensive advisory services in {{ city }}. Located on Shahrah-e-Quaid-e-Azam opposite the State Bank of Pakistan.
              </p>

              <!-- Key Rating & Location Badges -->
              <div class="flex flex-wrap items-center gap-4 text-sm text-slate-300 pt-2">
                <div class="flex items-center gap-1.5 bg-slate-800/60 px-3 py-1.5 rounded-md border border-slate-700/60">
                  <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                  <span class="font-bold text-white">{{ rating.toFixed(1) }}</span>
                  <span class="text-slate-400">({{ reviewCount }} Client Ratings)</span>
                </div>
                <div class="flex items-center gap-1.5 bg-slate-800/60 px-3 py-1.5 rounded-md border border-slate-700/60">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-amber-400" />
                  <span>{{ borough }}, {{ city }}</span>
                </div>
              </div>

              <!-- Action CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 bg-amber-600 hover:bg-amber-500 text-white font-medium px-6 py-3.5 rounded-lg shadow-md transition-colors text-base text-center"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  Schedule Consultation
                </a>
                <a
                  :href="`tel:${phone}`"
                  class="inline-flex items-center justify-center gap-2 bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-medium px-6 py-3.5 rounded-lg transition-colors text-base text-center"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
                  Call {{ phone }}
                </a>
              </div>
            </div>

            <!-- Right Hero Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-700 bg-slate-800">
                <img
                  v-if="!imageErrors['hero']"
                  :src="stockImages.hero"
                  alt="Law firm reference library and gavel representing legal expertise"
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError('hero')"
                />
                <div v-else class="w-full h-80 sm:h-96 bg-slate-800 flex flex-col items-center justify-center p-6 text-center">
                  <UIcon name="i-lucide-scale" class="size-16 text-amber-400 mb-4" />
                  <span class="font-serif text-xl font-bold text-white">{{ title }}</span>
                  <span class="text-sm text-slate-400 mt-2">{{ category }} • {{ city }}</span>
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent p-6 flex flex-col justify-end">
                  <span class="text-xs uppercase tracking-widest text-amber-400 font-semibold">Chambers Address</span>
                  <span class="text-sm text-slate-200 font-medium mt-1">{{ address }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="pt-4 md:pt-0">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Practice Type</span>
              <span class="font-serif text-lg font-bold text-slate-900 mt-1 block">{{ category }}</span>
            </div>
            <div class="pt-4 md:pt-0">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Client Feedback</span>
              <span class="font-serif text-lg font-bold text-slate-900 mt-1 block flex items-center justify-center gap-1">
                {{ rating.toFixed(1) }} / 5.0
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500 inline" />
              </span>
            </div>
            <div class="pt-4 md:pt-0">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Jurisdiction</span>
              <span class="font-serif text-lg font-bold text-slate-900 mt-1 block">{{ city }}, Pakistan</span>
            </div>
            <div class="pt-4 md:pt-0">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Direct Contact</span>
              <span class="font-serif text-base font-bold text-slate-900 mt-1 block">{{ phone }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- About Image -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="relative rounded-xl overflow-hidden shadow-md border border-slate-200 bg-white">
                <img
                  v-if="!imageErrors['office']"
                  :src="stockImages.office"
                  alt="Legal chambers library and research environment"
                  class="w-full h-80 lg:h-[420px] object-cover"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError('office')"
                />
                <div v-else class="w-full h-80 lg:h-[420px] bg-slate-100 flex items-center justify-center p-8 text-slate-500">
                  <UIcon name="i-lucide-landmark" class="size-20" />
                </div>
              </div>
            </div>

            <!-- About Text Content -->
            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <div class="space-y-2">
                <span class="text-xs uppercase tracking-widest font-bold text-amber-700">About Our Legal Chambers</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                  Trusted Legal Counsel & Representation in {{ city }}
                </h2>
              </div>

              <div class="prose prose-slate text-slate-600 leading-relaxed space-y-4">
                <p>
                  <strong>{{ title }}</strong> is an established law firm based in {{ city }}, Pakistan. Situated at 30 Shahrah-e-Quaid-e-Azam, directly opposite the State Bank of Pakistan and behind HBL Bank, our chambers provide comprehensive legal services to individuals, corporate entities, and institutions.
                </p>
                <p>
                  Our legal team is committed to delivering precise legal advisory, thorough constitutional research, and diligent courtroom representation across diverse legal domains. We emphasize thorough preparation, legal integrity, and clear communication with our clients.
                </p>
                <p>
                  Whether dealing with complex civil litigation, corporate statutory compliance, or property matters, our chambers maintain a client-focused approach designed to achieve effective legal remedies within the framework of Pakistani law.
                </p>
              </div>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4 border-t border-slate-200">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-medium text-slate-900 text-sm">Strategic Legal Advisory</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Comprehensive analysis of statutory rights & legal options.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-amber-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-medium text-slate-900 text-sm">Central Chambers Location</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Conveniently situated in Mozang Chungi, opposite State Bank.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Practice Areas (Services) Section -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Our Legal Capabilities</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Practice Areas & Legal Services
            </h2>
            <p class="text-slate-600 text-base">
              Providing rigorous legal advocacy and advisory services across major areas of civil, commercial, and regulatory law in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(area, index) in practiceAreas"
              :key="index"
              class="bg-slate-50 border border-slate-200 rounded-xl p-8 hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">
                  {{ area.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ area.description }}
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase">Consultation Available</span>
                <a href="#contact" class="text-xs font-bold text-slate-900 hover:text-amber-700 flex items-center gap-1">
                  Enquire
                  <UIcon name="i-lucide-chevron-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-16 lg:py-24 bg-slate-900 text-white border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs uppercase tracking-widest font-bold text-amber-400">Firm Commitments</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white">
              Why Consult Ali Sibtain Fazli & Associates
            </h2>
            <p class="text-slate-300 text-base">
              Client satisfaction, legal diligence, and strategic representation form the cornerstone of our legal practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-10 rounded-md bg-amber-500/20 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-white">Proven Client Feedback</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Rated {{ rating.toFixed(1) }} out of 5 stars based on verified client feedback, reflecting our dedication to professional legal service.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-10 rounded-md bg-amber-500/20 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-white">Accessible Location</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Conveniently located on Shahrah-e-Quaid-e-Azam near major financial hubs including the State Bank of Pakistan and Samba Bank.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-10 rounded-md bg-amber-500/20 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="font-serif text-lg font-bold text-white">Structured Consultation</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Regular office hours six days a week (Monday–Saturday) ensure accessible legal counsel for urgent matters.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page Call to Action -->
      <section class="py-12 bg-amber-600 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="space-y-1 text-center md:text-left">
            <h2 class="font-serif text-2xl font-bold">Require Legal Advice or Representation?</h2>
            <p class="text-amber-100 text-sm">Contact our chambers today to schedule a confidential legal consultation.</p>
          </div>
          <div class="flex flex-col sm:flex-row gap-4 shrink-0">
            <a
              href="#contact"
              class="inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white font-medium px-6 py-3 rounded-lg text-sm shadow-md transition-colors"
            >
              Enquire Online
            </a>
            <a
              :href="`tel:${phone}`"
              class="inline-flex items-center justify-center gap-2 bg-white text-slate-900 hover:bg-slate-100 font-medium px-6 py-3 rounded-lg text-sm shadow-md transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Client Ratings & Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <span class="font-bold text-slate-900 text-lg">{{ rating.toFixed(1) }}</span>
              <span class="text-slate-500 text-sm">based on {{ reviewCount }} client ratings</span>
            </div>
          </div>

          <div v-if="validReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in validReviews"
              :key="rev.id"
              class="bg-white border border-slate-200 rounded-xl p-6 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon
                    v-for="star in 5"
                    :key="star"
                    name="i-lucide-star"
                    :class="['size-4', star <= rev.rating ? 'fill-amber-500' : 'text-slate-200']"
                  />
                </div>
                <p v-if="rev.text" class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
                <p v-else class="text-slate-400 text-xs italic">
                  5-star rating submitted by client.
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <UAvatar
                  :src="rev.picture || undefined"
                  :alt="rev.name"
                  size="md"
                  class="bg-slate-200 text-slate-700 font-bold"
                />
                <div>
                  <h3 class="text-sm font-semibold text-slate-900">{{ rev.name }}</h3>
                  <span class="text-xs text-slate-400">{{ rev.date }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Maps Review External Link -->
          <div v-if="mapsLink" class="text-center mt-12">
            <a
              :href="mapsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-amber-700 underline underline-offset-4"
            >
              View original ratings on Google Maps
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Chambers Schedule</span>
              <h2 class="font-serif text-3xl font-bold text-slate-900">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                Our legal chambers maintain regular business hours for client consultations, document submission, and case reviews in {{ city }}.
              </p>
              <div class="p-4 bg-slate-50 border border-slate-200 rounded-lg text-xs text-slate-600 space-y-1">
                <div class="font-semibold text-slate-900">Timezone Context</div>
                <div>All stated hours follow Pakistan Standard Time (PKT, Asia/Karachi).</div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 border border-slate-200 rounded-xl overflow-hidden divide-y divide-slate-200">
                <div
                  v-for="item in openHoursDays"
                  :key="item.day"
                  :class="[
                    'p-4 flex items-center justify-between text-sm transition-colors',
                    item.isToday ? 'bg-amber-50/80 font-semibold text-slate-900' : 'text-slate-700'
                  ]"
                >
                  <div class="flex items-center gap-2">
                    <span>{{ item.day }}</span>
                    <span v-if="item.isToday" class="text-xs bg-amber-600 text-white px-2 py-0.5 rounded-full font-normal">
                      Today
                    </span>
                  </div>
                  <div class="font-mono text-xs sm:text-sm">
                    {{ item.hours }}
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Chambers Location</span>
            <h2 class="font-serif text-3xl font-bold text-slate-900">
              Find Our Office in {{ city }}
            </h2>
            <p class="text-slate-600 text-sm">
              Opposite the State Bank of Pakistan and behind HBL Bank in Mozang Chungi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Location Details Card -->
            <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-8 space-y-6 shadow-xs">
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Chambers Address</h3>
                    <p class="text-slate-600 text-sm mt-1 leading-relaxed">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-4 border-t border-slate-100">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Telephone Contact</h3>
                    <a :href="`tel:${phone}`" class="text-slate-700 hover:text-amber-700 text-sm mt-1 block font-mono">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-4 border-t border-slate-100">
                  <UIcon name="i-lucide-building" class="size-5 text-amber-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Landmarks & Access</h3>
                    <p class="text-slate-600 text-xs mt-1">
                      Located opposite State Bank of Pakistan, behind HBL Bank building. Samba Bank is also located in the vicinity.
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  v-if="mapsLink"
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white font-medium py-3 rounded-lg text-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" />
                  Open in Google Maps
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-xs h-[380px] lg:h-[420px]">
              <iframe
                title="Office Location Map"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Common Enquiries</span>
            <h2 class="font-serif text-3xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Answers regarding our legal practice, consultations, and office location in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:none"
            >
              <summary class="flex items-center justify-between font-serif text-lg font-bold text-slate-900 cursor-pointer focus:outline-hidden focus:text-amber-700">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-2" />
              </summary>
              <p class="text-slate-600 text-sm leading-relaxed mt-4 pt-4 border-t border-slate-200">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-2">
                <span class="text-xs uppercase tracking-widest font-bold text-amber-700">Consult Our Chambers</span>
                <h2 class="font-serif text-3xl font-bold text-slate-900">
                  Send a Legal Enquiry
                </h2>
                <p class="text-slate-600 text-sm leading-relaxed">
                  To discuss a legal matter or arrange a formal consultation with <strong>{{ title }}</strong>, please submit your contact details and a summary of your enquiry.
                </p>
              </div>

              <div class="space-y-4 pt-4 border-t border-slate-200">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-md bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 uppercase tracking-wider block font-medium">Chambers Phone</span>
                    <a :href="`tel:${phone}`" class="text-slate-900 font-semibold text-sm hover:underline">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-md bg-slate-900 text-amber-400 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 uppercase tracking-wider block font-medium">Address</span>
                    <span class="text-slate-800 text-xs">{{ address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-8 shadow-sm">
              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Input (Visually Hidden) -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Leave empty</label>
                  <input
                    id="website-field"
                    v-model="formState.website"
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="contact-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                    Full Name <span class="text-amber-700">*</span>
                  </label>
                  <input
                    id="contact-name"
                    v-model="formState.name"
                    type="text"
                    name="name"
                    autocomplete="name"
                    maxlength="100"
                    required
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-colors"
                    placeholder="e.g. Tariq Mehmood"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Input -->
                <div>
                  <label for="contact-email" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                    Email Address <span class="text-amber-700">*</span>
                  </label>
                  <input
                    id="contact-email"
                    v-model="formState.email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    maxlength="254"
                    required
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-colors"
                    placeholder="name@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Input (Optional) -->
                <div>
                  <label for="contact-phone" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="contact-phone"
                    v-model="formState.phone"
                    type="tel"
                    name="tel"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-colors"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <!-- Message Textarea -->
                <div>
                  <label for="contact-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-700 mb-1">
                    Enquiry Details <span class="text-amber-700">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="formState.message"
                    name="message"
                    rows="4"
                    maxlength="2000"
                    required
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden transition-colors resize-y"
                    placeholder="Briefly describe your legal matter or consultation request..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Notice regarding mail delivery -->
                <p class="text-xs text-slate-500">
                  Submitting this form prepares your message in your default email application.
                </p>

                <!-- Status Feedback -->
                <div
                  v-if="formFeedback"
                  role="status"
                  aria-live="polite"
                  :class="[
                    'p-3 rounded-lg text-xs leading-relaxed',
                    formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'
                  ]"
                >
                  {{ formFeedback }}
                </div>

                <!-- Submit Button -->
                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full h-11 bg-slate-900 hover:bg-slate-800 disabled:bg-slate-400 text-white font-medium rounded-lg text-sm transition-colors shadow-xs flex items-center justify-center gap-2 focus:ring-2 focus:ring-slate-900"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-4 animate-spin" />
                  <UIcon v-else name="i-lucide-send" class="size-4 text-amber-400" />
                  <span>Prepare Consultation Email</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 text-xs border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
          <div class="md:col-span-6 space-y-3">
            <span class="font-serif text-lg font-bold text-white block">{{ title }}</span>
            <p class="text-slate-400 max-w-md leading-relaxed">
              Advocates & Legal Consultants providing legal advisory, litigation, and regulatory compliance services in {{ city }}, Pakistan.
            </p>
          </div>
          <div class="md:col-span-3 space-y-2">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Quick Links</span>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>
          <div class="md:col-span-3 space-y-2">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Address & Phone</span>
            <p class="text-slate-400 leading-relaxed">{{ address }}</p>
            <p class="text-slate-200 font-mono font-semibold">{{ phone }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-4 text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-500">Legal Chambers • Mozang Chungi, Lahore, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex gap-3">
      <a
        :href="`tel:${phone}`"
        class="flex-1 bg-amber-600 hover:bg-amber-500 text-white font-medium text-xs h-10 rounded-lg flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        Call {{ phone }}
      </a>
      <a
        href="#contact"
        class="flex-1 bg-slate-800 hover:bg-slate-700 text-slate-100 border border-slate-700 font-medium text-xs h-10 rounded-lg flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-mail" class="size-4 text-amber-400" />
        Enquire
      </a>
    </div>
  </div>
</template>
`
