<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single source of truth Business Data
const business = {
  longitude: -111.90307729999999,
  input_id: "2f87f2bb-9a00-4ba4-b7bb-54916b97c36d",
  link: "https://www.google.com/maps/place/WSRP/data=!4m7!3m6!1s0x8752f5050655a8db:0xe6f57462151caee0!8m2!3d40.7720855!4d-111.9030773!16s%2Fg%2F1xcbq2vs!19sChIJ26hVBgX1UocR4K4cFWJ09eY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "16642335962627354336",
  title: "WSRP",
  categories: [
    "Accounting",
    "Certified public accountant",
    "Tax preparation service"
  ],
  category: "Accounting",
  address: "155 N 400 W Ste 400, Salt Lake City, UT 84103",
  open_hours: {
    Friday: ["8 AM–5 PM"],
    Monday: ["8 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["8 AM–5 PM"],
    Tuesday: ["8 AM–5 PM"],
    Wednesday: ["8 AM–5 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "(801) 328-2011",
  plus_code: "Q3CW+RQ Salt Lake City, Utah",
  review_count: 12,
  review_rating: 3.3,
  reviews_per_rating: {
    "1": 4,
    "2": 1,
    "3": 1,
    "4": 0,
    "5": 6
  },
  latitude: 40.772085499999996,
  longtitude: -111.90307729999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcTQW0J_lwL5tABnW2wFxdwVyv3HGtl1grvhm34qQtVNc6Y0OJva1U5rbV5PW8RqW5lNKHZckgDYIC3lZpgWsnZDskQKS80XBJYABqtmyblVdwIRMmN12EFksdeuNnVMhLPMgg=w408-h302-k-no",
  timezone: "America/Denver",
  price_range: "",
  data_id: "0x8752f5050655a8db:0xe6f57462151caee0",
  street_view_url": "",
  place_id: "ChIJ26hVBgX1UocR4K4cFWJ09eY",
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: "",
    source: ""
  },
  complete_address: {
    borough: "Capitol Hill",
    street: "155 N 400 W Ste 400",
    city: "Salt Lake City",
    postal_code: "84103",
    state: "Utah",
    country: "US"
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Dallin Atkinson",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVqF9p181mCej1zMgF6pjooyTkp2Q-TabjYFQLA_KFfSeTo_Zlf=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have been working with WSRP for several years now, handling both my personal and our corporate taxes. I couldn't be happier. They make complex things seem simple. We just moved our corporate accounting over to them as well, and they quickly sorted out our issues and got us moving forward with full confidence.",
      Images: null,
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURnb1lUaW1BRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117970136296237030774/reviews?hl=en-US",
      posted_at_unix_micros: 1519150997007000,
      updated_at_unix_micros: 1519150997007000,
      language: "en",
      translated_lang: "",
      text_original: "I have been working with WSRP for several years now, handling both my personal and our corporate taxes. I couldn't be happier. They make complex things seem simple. We just moved our corporate accounting over to them as well, and they quickly sorted out our issues and got us moving forward with full confidence.",
      text_translated: "",
      published_at: "2018-02-20T18:23:17.007Z"
    },
    {
      Name: "Christopher Colling",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX4Sy1T00q3cbnubS5NOcHEE-kgV4TpnGhgCJVY0M9ZpYUH2TH6=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "WSRP has been filing taxes for my LLC for many years now and they are excellent! Highly organized, on-top of things and very kind. Peter Overson is one of their CPA's that I have worked with and I would highly recommend him, and this firm in general.",
      Images: null,
      When: "7 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNvdzQ2cVlnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103342051661803493374/reviews?hl=en-US",
      posted_at_unix_micros: 1551127330908976,
      updated_at_unix_micros: 1551127330908976,
      language: "en",
      translated_lang: "",
      text_original: "WSRP has been filing taxes for my LLC for many years now and they are excellent! Highly organized, on-top of things and very kind. Peter Overson is one of their CPA's that I have worked with and I would highly recommend him, and this firm in general.",
      text_translated: "",
      published_at: "2019-02-25T20:42:10.908976Z"
    },
    {
      Name: "Steve Ripken",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIECM-3ysX5qi9grjsADxGzXNRPIuOTZGeymcYolBfW6-vYRA=s120-c-rp-mo-ba12-br100",
      Rating: 2,
      Description: "Steve, my CPA, didn't show up at our meeting. They scrambled to find an associate. I was told Steve would call me that day. He didn't. I paid my bill and wrote a note describing what happened. No one contacted me about my experience.",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURHMzZhQkdnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 2,
      author_url: "https://www.google.com/maps/contrib/107829596704458761342/reviews?hl=en-US",
      posted_at_unix_micros: 1639456649951300,
      updated_at_unix_micros: 1639456649951300,
      language: "en",
      translated_lang: "",
      text_original: "Steve, my CPA, didn't show up at our meeting. They scrambled to find an associate. I was told Steve would call me that day. He didn't. I paid my bill and wrote a note describing what happened. No one contacted me about my experience.",
      text_translated: "",
      published_at: "2021-12-14T04:37:29.9513Z"
    },
    {
      Name: "Maya Murphy",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX3C-lbAiKxvuT8PcObTSZCSuPhVezBx8rqCO_BvHJ78gPxbQU=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Unfortunately we did not have a favorable experience with WSRP. We provided the information they needed by the dates they requested and then followed up to ask about the status. They gave vague answers and then missed the federal deadline to get 1099s out to our investors.",
      Images: null,
      When: "4 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURPcWRYQVB3EAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 1,
      author_url: "https://www.google.com/maps/contrib/108539855751330110376/reviews?hl=en-US",
      posted_at_unix_micros: 1657308661841578,
      updated_at_unix_micros: 1657308702640700,
      language: "en",
      translated_lang: "",
      text_original: "Unfortunately we did not have a favorable experience with WSRP. We provided the information they needed by the dates they requested and then followed up to ask about the status. They gave vague answers and then missed the federal deadline to get 1099s out to our investors. The tax returns for our 2 partnerships were completed well and on time but at 3-5 times the cost of our previous CPA (it was in the thousands instead of hundreds for the same service). When we asked the status of our personal return a few days before the federal deadline, they said they wouldn't get it done in time and filed an extension. They said they would have a draft copy to us by the end of the week and didn't. When I emailed asking about it, they gave another deadline and missed it again. This is my first time leaving a negative review online. Hopefully others are receiving better service than we did, but it was not a good experience for us.",
      text_translated: "",
      published_at: "2022-07-08T19:31:01.841578Z"
    },
    {
      Name: "Michael “Bo” Roberts",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVE5neW8sd60USFAvW-_FjIdmenEZEuOA8ZYC5loAPTMlelkV2C-Q=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "my experience with this group has been very sub par. as a non finance person, I'm catching multiple mistakes with our 990 as i learn more on what a good 990 looks like.",
      Images: null,
      When: "a year ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25kTFZrUnBhazFuU2s5VVZqUk1kR1JSU21kcGRrRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 1,
      author_url: "https://www.google.com/maps/contrib/112861353634863676906/reviews?hl=en-US",
      posted_at_unix_micros: 1755664600845755,
      updated_at_unix_micros: 1755664600845755,
      language: "en",
      translated_lang: "",
      text_original: "my experience with this group has been very sub par. as a non finance person, I'm catching multiple mistakes with our 990 as i learn more on what a good 990 looks like.",
      text_translated": "",
      published_at: "2025-08-20T04:36:40.845755Z"
    }
  ]
}

// SEO Meta configuration
useSeoMeta({
  title: 'WSRP | Accounting & CPA Firm in Salt Lake City',
  description: 'WSRP provides professional accounting, CPA, and tax preparation services located in Salt Lake City, Utah.',
  ogTitle: 'WSRP | Accounting & CPA Firm in Salt Lake City',
  ogDescription: 'WSRP provides professional accounting, CPA, and tax preparation services located in Salt Lake City, Utah.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'WSRP | Accounting & CPA Firm in Salt Lake City',
  twitterDescription: 'WSRP provides professional accounting, CPA, and tax preparation services located in Salt Lake City, Utah.'
})

// Unconditional mandatory OG Image declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Nuxt SEO Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Brand dynamic color variables
const brandStyle = {
  '--brand': '#1e40af',      // Tailwind blue-800
  '--brand-dark': '#1e3a8a', // Tailwind blue-900
  '--brand-soft': '#eff6ff', // Tailwind blue-50
  '--brand-ink': '#1e3a8a'   // Text accent
}

// Mobile navigation state
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Client-side timezone / date computation to avoid SSR hydration mismatches
const todayWeekday = ref<string | null>(null)
onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'Long',
      timeZone: business.timezone || 'America/Denver'
    })
    todayWeekday.value = formatter.format(new Date())
  } catch {
    todayWeekday.value = null
  }

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
})

// Formatting helpers and computed fields
const phoneDigits = computed(() => {
  if (!business.phone) return ''
  return 'tel:' + business.phone.replace(/[^0-9+]/g, '')
})

const fullAddress = computed(() => {
  if (business.complete_address) {
    const parts = [
      business.complete_address.street,
      business.complete_address.city,
      `${business.complete_address.state} ${business.complete_address.postal_code}`
    ].filter(Boolean)
    return parts.join(', ')
  }
  return business.address.replace(/\|/g, '').trim()
})

const googleMapsDirectionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const googleMapsEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

const enabledAttributes = computed(() => {
  const result: string[] = []
  if (business.about && Array.isArray(business.about)) {
    for (const group of business.about) {
      if (group.options && Array.isArray(group.options)) {
        for (const opt of group.options) {
          if (opt.enabled && opt.name) {
            result.push(opt.name)
          }
        }
      }
    }
  }
  return result
})

// Days of week in logical order
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const

const hoursList = computed(() => {
  if (!business.open_hours) return []
  return daysOfWeek.map(day => {
    const ranges = (business.open_hours as Record<string, string[]>)[day] || ['Closed']
    return {
      day,
      hours: ranges.join(', ')
    }
  })
})

const todayHours = computed(() => {
  if (!todayWeekday.value || !business.open_hours) return null
  const dayKey = todayWeekday.value.charAt(0).toUpperCase() + todayWeekday.value.slice(1).toLowerCase()
  const ranges = (business.open_hours as Record<string, string[]>)[dayKey]
  if (!ranges) return null
  return {
    day: dayKey,
    text: ranges.join(', ')
  }
})

// Review statistics calculation
const ratingDistribution = computed(() => {
  const total = business.review_count || 12
  const counts = business.reviews_per_rating || { "5": 6, "4": 0, "3": 1, "2": 1, "1": 4 }
  return [5, 4, 3, 2, 1].map(stars => {
    const count = Number(counts[String(stars) as keyof typeof counts] || 0)
    const percentage = Math.round((count / total) * 100)
    return { stars, count, percentage }
  })
})

// Expanded state for long review text
const expandedReviews = ref<Record<string, boolean>>({})
const toggleReviewExpand = (reviewId: string) => {
  expandedReviews.value[reviewId] = !expandedReviews.value[reviewId]
}

const formatDate = (isoString?: string) => {
  if (!isoString) return ''
  try {
    const d = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

// Error state for image loading
const heroImageBroken = ref(false)
const onImageError = (e: Event) => {
  const target = e.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased">
    <!-- Skip to main content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="flex items-center gap-3 group focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-sm p-1">
          <div class="size-10 rounded-sm bg-(--brand) text-white font-bold text-xl flex items-center justify-center shadow-xs group-hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none">
            W
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-xl text-slate-900 tracking-tight leading-none">WSRP</span>
            <span class="text-xs text-slate-500 font-medium mt-1">CPAs & Advisors</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs px-1">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs px-1">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs px-1">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs px-1">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs px-1">Location</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="phoneDigits" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-sm bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>(801) 328-2011</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-sm text-slate-700 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)" 
          @click="closeMobileMenu"
        >
          About Us
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)" 
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)" 
          @click="closeMobileMenu"
        >
          Client Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)" 
          @click="closeMobileMenu"
        >
          Office Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-ink)" 
          @click="closeMobileMenu"
        >
          Location & Contact
        </a>
        <div class="pt-2">
          <a 
            :href="phoneDigits" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-sm bg-(--brand) text-white font-semibold text-base shadow-xs hover:bg-(--brand-dark)"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
            <span>Call (801) 328-2011</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="relative py-16 md:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Copy -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-building-2" class="size-3.5" aria-hidden="true" />
                <span>Capitol Hill, Salt Lake City</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight">
                WSRP
              </h1>

              <p class="text-xl sm:text-2xl text-slate-600 font-normal leading-relaxed text-pretty">
                Certified Public Accountants and Tax Preparation Services based in Salt Lake City, Utah.
              </p>

              <!-- Hero Rating Summary -->
              <div class="flex flex-wrap items-center gap-3 text-sm text-slate-600 pt-1">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
                  <span class="font-bold text-slate-900 text-base">3.3</span>
                </div>
                <span class="text-slate-300">|</span>
                <span>12 Google Reviews</span>
                <span class="text-slate-300">|</span>
                <span class="text-slate-700 font-medium">Accounting & CPA Services</span>
              </div>

              <!-- Hero Call-To-Actions -->
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a 
                  :href="phoneDigits" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-sm bg-(--brand) text-white font-semibold text-base shadow-sm hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call (801) 328-2011</span>
                </a>
                <a 
                  :href="googleMapsDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-sm bg-slate-100 text-slate-800 font-semibold text-base border border-slate-300 hover:bg-slate-200 transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-500"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600 shrink-0" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Today's hours highlight (client-hydrated) -->
              <div v-if="todayHours" class="pt-2 text-sm text-slate-600 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                <span><strong>Today ({{ todayHours.day }}):</strong> {{ todayHours.text }}</span>
              </div>
            </div>

            <!-- Hero Image / Card -->
            <div class="lg:col-span-5">
              <div class="relative bg-slate-100 rounded-sm overflow-hidden border border-slate-200 shadow-sm p-2">
                <img 
                  v-if="business.thumbnail && !heroImageBroken" 
                  :src="business.thumbnail" 
                  alt="WSRP Accounting Office" 
                  width="408" 
                  height="302" 
                  decoding="async" 
                  loading="eager" 
                  fetchpriority="high"
                  class="w-full h-auto object-cover rounded-xs aspect-4/3" 
                  @error="heroImageBroken = true"
                />
                <div v-else class="p-8 bg-slate-50 rounded-xs flex flex-col items-center justify-center text-center space-y-4 aspect-4/3">
                  <div class="size-16 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-calculator" class="size-8" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg">WSRP CPAs</h3>
                    <p class="text-xs text-slate-500 mt-1">155 N 400 W Ste 400<br>Salt Lake City, UT 84103</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-slate-900 text-white py-6 border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-slate-800/60">
            <div class="px-2">
              <div class="text-xs font-medium text-slate-400 uppercase tracking-wider">Primary Practice</div>
              <div class="text-lg font-bold text-white mt-1">Accounting</div>
            </div>
            <div class="px-2">
              <div class="text-xs font-medium text-slate-400 uppercase tracking-wider">Rating</div>
              <div class="text-lg font-bold text-amber-400 mt-1 flex items-center justify-center gap-1">
                <span>3.3 / 5.0</span>
              </div>
            </div>
            <div class="px-2">
              <div class="text-xs font-medium text-slate-400 uppercase tracking-wider">Location</div>
              <div class="text-lg font-bold text-white mt-1 truncate">Capitol Hill</div>
            </div>
            <div class="px-2">
              <div class="text-xs font-medium text-slate-400 uppercase tracking-wider">Accessibility</div>
              <div class="text-lg font-bold text-white mt-1">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">About The Firm</h2>
                <h3 class="text-3xl font-extrabold text-slate-900">Accounting & Tax Professionals in Salt Lake City</h3>
              </div>

              <div class="prose prose-slate text-slate-600 space-y-4">
                <p class="leading-relaxed">
                  WSRP is an accounting firm located at 155 N 400 W Suite 400 in the Capitol Hill area of Salt Lake City, Utah. The practice offers certified public accountant services and tax preparation for individuals, partnerships, and corporate clients.
                </p>
                <p class="leading-relaxed">
                  Clients utilize WSRP for a variety of financial matters ranging from personal tax returns and corporate tax filings to ongoing corporate accounting and compliance.
                </p>
              </div>

              <!-- Accessibility Attributes from Data -->
              <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-slate-100">
                <h4 class="text-sm font-bold text-slate-900 mb-3">Facility Features</h4>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <li v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center gap-2.5 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" aria-hidden="true" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Quick Info Box -->
            <div class="lg:col-span-5 bg-slate-50 p-6 rounded-sm border border-slate-200 space-y-6">
              <h3 class="text-lg font-bold text-slate-900 border-b border-slate-200 pb-3">Firm Summary</h3>
              
              <dl class="space-y-4 text-sm">
                <div>
                  <dt class="text-xs font-medium text-slate-500 uppercase">Address</dt>
                  <dd class="text-slate-900 font-medium mt-1">{{ fullAddress }}</dd>
                </div>
                <div>
                  <dt class="text-xs font-medium text-slate-500 uppercase">Phone</dt>
                  <dd class="mt-1">
                    <a :href="phoneDigits" class="text-(--brand-ink) font-semibold hover:underline">
                      {{ business.phone }}
                    </a>
                  </dd>
                </div>
                <div>
                  <dt class="text-xs font-medium text-slate-500 uppercase">Specialties</dt>
                  <dd class="flex flex-wrap gap-1.5 mt-2">
                    <span v-for="cat in business.categories" :key="cat" class="px-2.5 py-1 rounded-xs bg-white border border-slate-200 text-xs font-medium text-slate-700">
                      {{ cat }}
                    </span>
                  </dd>
                </div>
              </dl>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Practice Areas</h2>
            <h3 class="text-3xl font-extrabold text-slate-900">Services Offered</h3>
            <p class="text-slate-600 text-base">
              Services based on official practice categories and confirmed client filings.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-sm border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-calculator" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-bold text-slate-900">Accounting Services</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                General accounting assistance for individual professionals, small businesses, and corporations requiring structured financial oversight.
              </p>
            </div>

            <div class="bg-white p-8 rounded-sm border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-file-text" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-bold text-slate-900">Tax Preparation</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                Preparation and filing of tax returns for individual taxpayers, LLCs, general partnerships, and corporate entities.
              </p>
            </div>

            <div class="bg-white p-8 rounded-sm border border-slate-200 shadow-xs space-y-4">
              <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-briefcase" class="size-6" aria-hidden="true" />
              </div>
              <h4 class="text-xl font-bold text-slate-900">Certified Public Accountant</h4>
              <p class="text-sm text-slate-600 leading-relaxed">
                CPA consultations regarding corporate accounting setups, complex tax handling, extensions, and organizational financial reporting.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US / CLIENT INSIGHTS -->
      <section class="py-16 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-12">
            <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Client Perspectives</h2>
            <h3 class="text-3xl font-extrabold text-slate-900 mt-2">What Clients Experience at WSRP</h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div class="p-6 bg-slate-50 border border-slate-200 rounded-sm space-y-3">
              <div class="flex items-center gap-2 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" v-for="n in 5" :key="n" aria-hidden="true" />
              </div>
              <h4 class="font-bold text-slate-900 text-base">Long-Term Corporate & Personal Tax Handling</h4>
              <p class="text-sm text-slate-600 italic">
                "I have been working with WSRP for several years now, handling both my personal and our corporate taxes... We just moved our corporate accounting over to them as well."
              </p>
              <div class="text-xs text-slate-500 font-medium">— Dallin Atkinson (Google Reviewer)</div>
            </div>

            <div class="p-6 bg-slate-50 border border-slate-200 rounded-sm space-y-3">
              <div class="flex items-center gap-2 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" v-for="n in 5" :key="n" aria-hidden="true" />
              </div>
              <h4 class="font-bold text-slate-900 text-base">LLC Tax Filing & CPA Communication</h4>
              <p class="text-sm text-slate-600 italic">
                "WSRP has been filing taxes for my LLC for many years now... Highly organized, on-top of things and very kind."
              </p>
              <div class="text-xs text-slate-500 font-medium">— Christopher Colling (Google Reviewer)</div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Public Ratings</h2>
              <h3 class="text-3xl font-extrabold text-slate-900 mt-1">Selected Google Reviews</h3>
              <p class="text-slate-600 text-sm mt-1">
                Showing authentic public reviews submitted to Google for WSRP.
              </p>
            </div>
            
            <a 
              :href="business.link" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline self-start md:self-auto"
            >
              <span>View Google Maps Listing</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>

          <!-- Overall Rating Breakdown Grid -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 mb-12">
            <!-- Overall Score Card -->
            <div class="lg:col-span-4 bg-white p-6 rounded-sm border border-slate-200 flex flex-col items-center justify-center text-center">
              <div class="text-5xl font-extrabold text-slate-900">3.3</div>
              <div class="flex items-center gap-1 text-amber-400 my-2">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star-half" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 text-slate-300" aria-hidden="true" />
              </div>
              <div class="text-sm font-medium text-slate-600">Based on 12 Google Reviews</div>
            </div>

            <!-- Breakdown Bar Chart -->
            <div class="lg:col-span-8 bg-white p-6 rounded-sm border border-slate-200 space-y-3">
              <h4 class="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Rating Distribution</h4>
              <div v-for="row in ratingDistribution" :key="row.stars" class="flex items-center gap-4 text-xs font-medium text-slate-600">
                <span class="w-12 flex items-center gap-1 shrink-0">
                  <span>{{ row.stars }}</span>
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" aria-hidden="true" />
                </span>
                <div class="grow h-3 bg-slate-100 rounded-full overflow-hidden">
                  <div 
                    class="h-full bg-amber-400 transition-all duration-300 motion-reduce:transition-none" 
                    :style="{ width: `${row.percentage}%` }"
                  ></div>
                </div>
                <span class="w-8 text-right shrink-0 text-slate-400">{{ row.count }}</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in business.user_reviews" 
              :key="rev.review_id"
              class="bg-white p-6 rounded-sm border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- User Profile & Rating -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="`${rev.Name}'s profile photo`" 
                      width="40" 
                      height="40" 
                      decoding="async"
                      loading="lazy"
                      class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200" 
                      @error="onImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-slate-200 text-slate-700 font-bold flex items-center justify-center text-sm">
                      {{ rev.Name.charAt(0) }}
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-900 line-clamp-1">{{ rev.Name }}</div>
                      <div class="text-xs text-slate-400">{{ formatDate(rev.published_at) }}</div>
                    </div>
                  </div>
                  
                  <div class="flex items-center text-amber-400">
                    <UIcon 
                      v-for="n in 5" 
                      :key="n" 
                      name="i-lucide-star" 
                      class="size-3.5" 
                      :class="n <= rev.Rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'" 
                      aria-hidden="true" 
                    />
                  </div>
                </div>

                <!-- Review Text -->
                <div class="text-sm text-slate-600 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[rev.review_id] }">
                    {{ rev.text_original || rev.Description }}
                  </p>
                  
                  <button 
                    v-if="(rev.text_original || rev.Description).length > 180" 
                    type="button" 
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden focus-visible:ring-1 focus-visible:ring-(--brand)"
                    @click="toggleReviewExpand(rev.review_id)"
                  >
                    {{ expandedReviews[rev.review_id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <div class="pt-2 text-xs text-slate-400 flex items-center justify-between border-t border-slate-100">
                <span>Source: Google</span>
                <a 
                  v-if="rev.author_url" 
                  :href="rev.author_url" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="hover:text-slate-600"
                >
                  Profile
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-2 mb-10">
            <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Schedule</h2>
            <h3 class="text-3xl font-extrabold text-slate-900">Office Hours</h3>
            <p class="text-slate-600 text-sm">Regular business hours for WSRP in Salt Lake City.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-sm overflow-hidden shadow-xs">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="border-b border-slate-200 bg-slate-100 text-xs font-bold text-slate-500 uppercase tracking-wider">
                  <th scope="col" class="py-3.5 px-6">Day</th>
                  <th scope="col" class="py-3.5 px-6">Hours</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-sm">
                <tr 
                  v-for="row in hoursList" 
                  :key="row.day" 
                  :class="[
                    todayWeekday === row.day ? 'bg-(--brand-soft) font-semibold text-(--brand-ink)' : 'text-slate-700',
                    row.hours === 'Closed' ? 'text-slate-400' : ''
                  ]"
                >
                  <td class="py-3.5 px-6 flex items-center gap-2">
                    <span>{{ row.day }}</span>
                    <span v-if="todayWeekday === row.day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                  </td>
                  <td class="py-3.5 px-6">{{ row.hours }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-bold text-(--brand-ink) uppercase tracking-wider">Location</h2>
                <h3 class="text-3xl font-extrabold text-slate-900 mt-1">Visit Our Office</h3>
              </div>

              <div class="space-y-4 text-sm text-slate-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900 text-base">Address</div>
                    <div class="mt-0.5">{{ fullAddress }}</div>
                    <div class="text-slate-400 text-xs mt-1">Capitol Hill Neighborhood</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <div class="font-bold text-slate-900 text-base">Telephone</div>
                    <a :href="phoneDigits" class="text-(--brand-ink) font-semibold hover:underline mt-0.5 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="googleMapsDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-sm bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Container -->
            <div class="lg:col-span-7">
              <div class="bg-white p-2 rounded-sm border border-slate-200 shadow-xs">
                <iframe 
                  v-if="googleMapsEmbedUrl" 
                  :src="googleMapsEmbedUrl" 
                  width="100%" 
                  height="380" 
                  style="border:0;" 
                  loading="lazy" 
                  title="Map showing location of WSRP in Salt Lake City"
                  referrerpolicy="no-referrer-when-downgrade" 
                  class="rounded-xs w-full"
                ></iframe>
                <div v-else class="p-8 text-center text-slate-500">
                  Map coordinates unavailable.
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- CONTACT CTA BANNER -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-extrabold tracking-tight sm:text-4xl">
            Get in Touch with WSRP
          </h2>
          <p class="text-slate-300 text-base max-w-xl mx-auto">
            Contact the Salt Lake City office directly by phone for tax preparation inquiries and accounting services.
          </p>
          <div class="pt-2">
            <a 
              :href="phoneDigits" 
              class="inline-flex items-center justify-center gap-2.5 px-8 py-4 rounded-sm bg-white text-slate-900 font-bold text-lg shadow-sm hover:bg-slate-100 transition-colors motion-reduce:transition-none focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-white"
            >
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0" aria-hidden="true" />
              <span>Call (801) 328-2011</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand -->
          <div class="space-y-3 md:col-span-1">
            <div class="font-bold text-white text-xl">WSRP</div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Certified Public Accountant and Tax Preparation Services in Salt Lake City, Utah.
            </p>
          </div>

          <!-- Column 2: Navigation -->
          <div class="space-y-3">
            <div class="font-bold text-slate-200 text-xs uppercase tracking-wider">Navigation</div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Google Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Office Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="space-y-3">
            <div class="font-bold text-slate-200 text-xs uppercase tracking-wider">Contact</div>
            <ul class="space-y-2 text-xs">
              <li>
                <a :href="phoneDigits" class="hover:text-white transition-colors">
                  Phone: (801) 328-2011
                </a>
              </li>
              <li>Address: {{ fullAddress }}</li>
            </ul>
          </div>

          <!-- Column 4: Hours Summary -->
          <div class="space-y-3">
            <div class="font-bold text-slate-200 text-xs uppercase tracking-wider">Office Hours</div>
            <div class="text-xs text-slate-400 leading-relaxed">
              Monday – Friday: 8 AM – 5 PM<br>
              Saturday – Sunday: Closed
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800/80 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} WSRP. All rights reserved.
          </div>
          <div>
            <a 
              :href="business.link" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="hover:text-slate-400 transition-colors"
            >
              Google Maps Listing
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
