<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const embeddedData = {
  longitude: 73.1489416,
  input_id: 'c52975e6-772c-4e25-a4c1-7c6fdf9a80c3',
  link: 'https://www.google.com/maps/place/Safwan+marquee/data=!4m7!3m6!1s0x38dfea35f02daddf:0x95208ea9e7bda83c!8m2!3d33.6577316!4d73.1489416!16s%2Fg%2F11bxjdg26w!19sChIJ360t8DXq3zgRPKi956mOIJU?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  cid: '10745745571294586940',
  title: 'Safwan marquee',
  categories: [
    'Banquet hall',
    'Event planner',
    'Event venue',
    'Live music venue',
    'Wedding venue'
  ],
  category: 'Banquet hall',
  address: 'Park Rd, opposite Hostel city, Chak Shahzad, Islamabad, 44000, Pakistan',
  open_hours: {
    Friday: ['10 AM–10 PM'],
    Monday: ['10 AM–10 PM'],
    Saturday: ['9 AM–10 PM'],
    Sunday: ['10 AM–10:30 PM'],
    Thursday: ['10 AM–10 PM'],
    Tuesday: ['9 AM–10 PM'],
    Wednesday: ['10 AM–10 PM']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 331 0491234',
  plus_code: 'M45X+3H Islamabad, Pakistan',
  review_count: 1747,
  review_rating: 4.3,
  reviews_per_rating: {
    '1': 64,
    '2': 45,
    '3': 198,
    '4': 371,
    '5': 1069
  },
  latitude: 33.6577316,
  longtitude: 73.1489416,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLd19UT4_XQYU4dLPtd837tTNer0FFTxPfuUgkzTtqVhSZ1h44GVrLtm2iuC-0sFue0a2pbWpLiGS4pv2k4dRRVO282YiX-hhp7lb92ZyzLu9RY_nacO1tE426Mm9II75o9IuwGX=w426-h240-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x38dfea35f02daddf:0x95208ea9e7bda83c',
  street_view_url: '',
  place_id: 'ChIJ360t8DXq3zgRPKi956mOIJU',
  images: [],
  reservations: null,
  order_online: null,
  menu: {
    link: '',
    source: ''
  },
  complete_address: {
    borough: 'Chak Shahzad',
    street: 'Park Rd, opposite Hostel city',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  credit_cards_accepted: null,
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true },
        { name: 'Wheelchair accessible seating', enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'ADEEL MURTAZA',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocITazinvs3pKG8cOlVElbKeM_wcl_N45b90K_0lJ4YxmS1h8g=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Atmosphere is good and clean staff also we\'ll trained and cooperative',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdvC_z7-DhDJU9R5EEi6VbENZN5HfUjDlDEthV9KaKEBjc8y5KoeDV4yaOIqJ7SFnNGyYHucEqUBNyU8V2_qAspCG-_hxzZw8DQmLe6tEInsKp9zPOjmuHR39eodIEDQi5on3L0D1KijQTd=k-no'
      ],
      When: '3 weeks ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2kxalMwOXNXRUptVnpSamJXUm9TMFYxTFhOWWNYYxAB',
      rating_float: 5,
      text_original: 'Atmosphere is good and clean staff also we\'ll trained and cooperative',
      published_at: '2026-11-13T15:01:21.7951Z'
    },
    {
      Name: 'Engr Malik Faisal Abbas Awan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjV-OL039uNZk73MK3EGyLuNcta7AqHhzfaYo1dFk5cElDhgzTFF=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'I have attended my friends reception. Nice Experience.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfpkCRwzviEuYdk95x4Tf53IAD8U2EaC25Prb8fKV0DklsnTP1KqgAYgBtxObADCgtfYe6ykOeXvbfBvYprAN4hp2Ms1nBrd4qzmGXg-NaNk26VGGG2tJ0gVttvlf5qRzWUi0jwqnbjMvfh=k-no'
      ],
      When: 'a month ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pKMFVqWjNiamQ0ZGpab0xVeGtWbU0yV0U5R2EzYxAB',
      rating_float: 5,
      text_original: 'I have attended my friends reception. Nice Experience.',
      published_at: '2026-10-09T17:48:16.723255Z'
    },
    {
      Name: 'Nabeel',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIShJ2FItkZ0WfzZ_-HVIT92lB-L6AgiefgLkkeakEcLSNXdA=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'I recently attended an event at Safwan Marquee and was thoroughly impressed by the experience. The ambiance was elegant and welcoming, creating a perfect environment for any gathering. The spacious halls and tasteful decor added to the overall charm, making it a great venue for weddings, receptions, or corporate events.\n\nThe highlight of the event was undoubtedly the food. The variety of dishes was impressive, and each item was prepared to perfection. From appetizers to the main course, everything was flavorful and presented beautifully. The service was also excellent, with staff ensuring that guests were well taken care of.\n\nOverall, Safwan Marquee offers a wonderful combination of a great environment, delicious food, and top-notch service. Highly recommended for anyone looking to host a memorable event!',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLejGjD7YGX0fPWe66LSOE_qz30nF58e2AKSZ6LvQrIJRRXD9EAJ_a0bilCAZY_ei4aavCfr9UhddldfvLS2N4d1yTDRIpBjDf3SPYburzVMdj8sxfym2fBTd9hfS6JZf4tY07R4=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLepw1X81eussRWr3k1O2dsO_wMCfjOQK09k2o0COJWMZQ_ZlVJHRl4zUpU74zVUs08fjDa04kSYJheeUVZhCl6qSSVczKeSMhb4W2xkGmiIQIsmDZPUR917r9WX7YKFnwPQjmdl=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcr6-Chl8IRVsPFCl7m8fFxf2gPxjblYIjK8CazOdxCpYEFdiNVbclZG2n44Yn5i5d1mH1dl-sDkx3LD9v-PB-UM1u2vRi9ACYxx8ih9_i6TiactY3wA-gXosmzQUPEtjK-cVH6=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLd19UT4_XQYU4dLPtd837tTNer0FFTxPfuUgkzTtqVhSZ1h44GVrLtm2iuC-0sFue0a2pbWpLiGS4pv2k4dRRVO282YiX-hhp7lb92ZyzLu9RY_nacO1tE426Mm9II75o9IuwGX=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcX_t8DMfJP3_ctqPkSEN4AzpIc8-hN4pg7Wu-3F-kjsqM6VaSzhETJ5JhagBzFl9m4FLO4UkfLtcyJw8xvAWxj0w1VwOAvdJ5kFol5PRA3x2ILv3_x4QkDuFgYnCq-Aq6HxrSdFA=k-no'
      ],
      When: '2 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNuMWVXelJ3EAE',
      rating_float: 5,
      text_original: 'I recently attended an event at Safwan Marquee and was thoroughly impressed by the experience. The ambiance was elegant and welcoming, creating a perfect environment for any gathering. The spacious halls and tasteful decor added to the overall charm, making it a great venue for weddings, receptions, or corporate events.\n\nThe highlight of the event was undoubtedly the food. The variety of dishes was impressive, and each item was prepared to perfection. From appetizers to the main course, everything was flavorful and presented beautifully. The service was also excellent, with staff ensuring that guests were well taken care of.\n\nOverall, Safwan Marquee offers a wonderful combination of a great environment, delicious food, and top-notch service. Highly recommended for anyone looking to host a memorable event!',
      published_at: '2024-09-28T06:43:16.921898Z'
    },
    {
      Name: 'Murtaza Malik',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjX_RgHixDX3jMLr6zYecX1wFBvbS9d7KXEQWbpK007HigFbrvnW=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'What a beautiful place to enjoy the wedding and events at Saffron Marquee Event Lawns. The Saffron Marquee is opposite to COMSATS Uni. 13 Kms away from G-7/1. Spacious and well designed parking slots nearby the Wedding Halls gives you a mental peace. The halls were sparkling with chandeliers. Parking area, fountain and halls were well decorated with lights. The food was of excellent quality and well presented. It was memorable visit to Saffron Marquee. The staff serving food was efficient and cooperative. Of course, credit goes to the management.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcqlivnYx6b3aAZVXkzURH6qWxOmC55XSeXcUtMtdOicDgT8n-G_GxAV9wgq_Vm6Xj-skWLd6vAyXDJ6md8-rAIxS7wwn16Obyzqoj3G_kjtOzVksQMlk9gSUQff9a__sF9i0pk=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLeUAIU6mCHEZ1PszqYS9rI3GeYyKi8kk4TD_92MSg0QiImL6Y1ZPuLcSvIL4VTzGdPZT-8FYPPIDGUornQHnY7TWcM5XqWFFv0c_1s6bhNkZdAf0ocF-HgQwfsT8KRdV9UvnLNw=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfUMTfW9vE-i8ooS6UJy6lRIC9L0qmFKhxqGD1AiXn6kPol_210_qIQgXgHEk8CLL42XA60N6OtV_zLNSDedP_OrtJpduJJAd9RQmS3u2_4QWPVUcWR4jFzYYBFZaN-dOUzy0rR=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfOI5h41GJpJ3uJBE8Yg8XEOxoRc94KlwOzi8s5nAGOfhgu7OZXTv8d9xsHqDpBxdTi6k2tjwbiNqVA-h1OoK2Z_akxN577O8-chgBD-6tOb_BJ1eq1sKtNQlNxJMG2SCM_w9V7Zg=k-no'
      ],
      When: '5 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNLeEx1TjBnRRAB',
      rating_float: 5,
      text_original: 'What a beautiful place to enjoy the wedding and events at Saffron Marquee Event Lawns. The Saffron Marquee is opposite to COMSATS Uni. 13 Kms away from G-7/1. Spacious and well designed parking slots nearby the Wedding Halls gives you a mental peace. The halls were sparkling with chandeliers. Parking area, fountain and halls were well decorated with lights. The food was of excellent quality and well presented. It was memorable visit to Saffron Marquee. The staff serving food was efficient and cooperative. Of course, credit goes to the management.',
      published_at: '2021-03-28T18:05:23.120923Z'
    },
    {
      Name: 'RHK',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXy7PQ_vno5Qt64bZpbgFmEIeooZcHUUoz56pX5CB5LeQHGWWt1=s120-c-rp-mo-ba12-br100',
      Rating: 2,
      Description: 'Food was good. Services was OK. Hall was small, couldn\'t accommodate all guests. No Cleanliness & bad Management in Wash Rooms & Kitchen.\nIts good, if U\'ve a low budget & less number of guests.\nNot Recommended for High & Elite Class.',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLetgWreLFZ_oh7Z_f7xT8C2YCmMn0OIFX5LtnKiPWpkBfPETQlwKYaVdconPIgaPvp6b26peVYPW4vG0IvJc67QGUOmGIKPWhl14dY0sZ4XNDEcsMEQtkxhk8tde7FtovaNXdtE-w=k-no'
      ],
      When: '3 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUNodGN2MExBEAE',
      rating_float: 2,
      text_original: 'Food was good. Services was OK. Hall was small, couldn\'t accommodate all guests. No Cleanliness & bad Management in Wash Rooms & Kitchen.\nIts good, if U\'ve a low budget & less number of guests.\nNot Recommended for High & Elite Class.',
      published_at: '2023-02-18T18:47:57.980397Z'
    }
  ]
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || embeddedData
})

// Defensive string helpers
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

const title = computed(() => cleanStr(b.value?.title) || 'Safwan Marquee')
const category = computed(() => cleanStr(b.value?.category) || 'Banquet hall')
const address = computed(() => cleanStr(b.value?.address))
const phone = computed(() => cleanStr(b.value?.phone))
const rating = computed(() => {
  const r = Number(b.value?.review_rating)
  return Number.isFinite(r) && r > 0 ? r : 4.3
})
const reviewCount = computed(() => {
  const c = Number(b.value?.review_count)
  return Number.isFinite(c) && c > 0 ? c : 0
})

const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanStr(b.value?.complete_address?.borough) || 'Chak Shahzad')

// SEO Metadata setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Premier ${category.value} in ${city.value}`,
  description: `${title.value} is a top-rated wedding venue & banquet hall on Park Road, Chak Shahzad, Islamabad. Elegant halls, spacious parking, and event planning services.`,
  ogTitle: `${title.value} | Event Venue & Banquet Hall in ${city.value}`,
  ogDescription: `Host unforgettable weddings, receptions, and corporate gatherings at ${title.value} in Islamabad. Featuring elegant halls, delicious cuisine, and wheelchair access.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Banquet Hall in ${city.value}`,
  twitterDescription: `Premier event venue on Park Road, Islamabad. Elegant decor, delicious catering, and spacious parking.`
})

// Mandatory OG Image calls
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    category: category.value,
    address: {
      streetAddress: cleanStr(b.value?.complete_address?.street) || 'Park Rd, opposite Hostel city',
      addressLocality: city.value,
      postalCode: cleanStr(b.value?.complete_address?.postal_code) || '44000',
      addressCountry: cleanStr(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phone.value,
    geo: {
      latitude: b.value?.latitude || 33.6577316,
      longitude: b.value?.longitude || b.value?.longtitude || 73.1489416
    },
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile Menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Active day determination (mounted)
const todayDayName = ref<string>('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    todayDayName.value = days[d.getDay()] || ''
  } catch {}
})

// Enabled About options
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = Array.isArray(b.value?.about) ? b.value.about : []
  for (const group of aboutGroups) {
    if (Array.isArray(group?.options)) {
      for (const opt of group.options) {
        if (opt?.enabled && typeof opt?.name === 'string') {
          result.push(opt.name)
        }
      }
    }
  }
  return result
})

// Gallery images collection (deduplicated)
const galleryImages = computed(() => {
  const set = new Set<string>()
  if (cleanStr(b.value?.thumbnail)) {
    set.add(cleanStr(b.value.thumbnail))
  }
  const userRev = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  for (const r of userRev) {
    if (Array.isArray(r?.Images)) {
      for (const imgUrl of r.Images) {
        const cleaned = cleanStr(imgUrl)
        if (cleaned) {
          set.add(cleaned)
        }
      }
    }
  }
  return Array.from(set).slice(0, 8)
})

// Form state & Mailto action
const formState = ref({
  name: '',
  email: '',
  phone: '',
  eventDate: '',
  guestCount: '',
  message: '',
  website: '' // honeypot
})

const formErrors = ref<Record<string, string>>({})
const formSubmitted = ref(false)
const formStatusMsg = ref('')

function handleFormSubmit() {
  formErrors.value = {}
  formSubmitted.value = false

  // Honeypot check
  if (formState.value.website.trim() !== '') {
    formSubmitted.value = true
    formStatusMsg.value = 'Thank you! Your message has been prepared.'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const msgVal = formState.value.message.trim()

  if (!nameVal) {
    formErrors.value.name = 'Please enter your name.'
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
  }

  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
  }

  if (!msgVal) {
    formErrors.value.message = 'Please enter details about your event.'
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
  }

  if (Object.keys(formErrors.value).length > 0) {
    return
  }

  // Construct mailto URL safely
  const recipient = 'info@safwanmarquee.com'
  const subject = `Event Enquiry from ${nameVal} via Safwan Marquee Website`
  let body = `Name: ${nameVal}\nEmail: ${emailVal}\n`
  if (formState.value.phone.trim()) {
    body += `Phone: ${formState.value.phone.trim()}\n`
  }
  if (formState.value.eventDate.trim()) {
    body += `Target Date: ${formState.value.eventDate.trim()}\n`
  }
  if (formState.value.guestCount.trim()) {
    body += `Estimated Guests: ${formState.value.guestCount.trim()}\n`
  }
  body += `\nMessage:\n${msgVal}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  
  try {
    window.location.href = mailtoUrl
    formSubmitted.value = true
    formStatusMsg.value = 'Your email application should have opened with your enquiry details. If it did not open, please call us directly or email us at info@safwanmarquee.com.'
  } catch (err) {
    formSubmitted.value = true
    formStatusMsg.value = 'Please contact us directly by phone or email as your browser prevented opening your email app.'
  }
}

// Maps Directions URL
const googleMapsUrl = computed(() => {
  if (cleanStr(b.value?.link)) return b.value.link
  const lat = b.value?.latitude || 33.6577316
  const lng = b.value?.longitude || b.value?.longtitude || 73.1489416
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(revId: string) {
  expandedReviews.value[revId] = !expandedReviews.value[revId]
}
</script>

<template>
  <div 
    class="min-h-dvh bg-stone-50 text-stone-800 antialiased font-sans selection:bg-amber-100 selection:text-amber-900"
    style="--brand: #8B1E3F; --brand-dark: #6B142F; --brand-soft: #FDF2F4; --brand-ink: #5C1028;"
  >
    <!-- Skip to Content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:shadow-lg focus:rounded-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif text-xl font-bold shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            S
          </div>
          <div>
            <span class="block font-serif text-xl font-bold tracking-tight text-stone-900 group-hover:text-(--brand) transition-colors">
              {{ title }}
            </span>
            <span class="block text-xs font-medium text-stone-500 uppercase tracking-widest">
              Islamabad &bull; {{ category }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">FAQ</a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)"
          >
            Check Availability
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-600 hover:text-stone-900 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-xl"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a 
          href="#gallery" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          Gallery
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-(--brand) border-b border-stone-100"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block w-full text-center py-3 mt-4 rounded-xl text-base font-semibold text-white bg-(--brand) shadow-sm hover:bg-(--brand-dark)"
          @click="closeMobileMenu"
        >
          Enquire Now
        </a>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-20 lg:py-32">
        <!-- Background Overlay Visual -->
        <div class="absolute inset-0 z-0">
          <img 
            v-if="galleryImages[0]"
            :src="galleryImages[0]"
            alt="Safwan Marquee Event Atmosphere" 
            class="w-full h-full object-cover opacity-30 mix-blend-luminosity scale-105"
            decoding="async"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-stone-950 via-stone-900/80 to-stone-900/60"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center lg:text-left">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-xs sm:text-sm font-medium text-amber-300">
                <span class="flex items-center gap-1 font-bold">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  {{ rating }}
                </span>
                <span class="text-stone-300">&bull;</span>
                <span class="text-stone-200">{{ reviewCount.toLocaleString() }} Verified Customer Reviews</span>
              </div>

              <!-- Main H1 Title -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-normal tracking-tight text-balance leading-tight">
                Crafting Extraordinary Celebrations at <span class="italic font-light text-amber-200 block sm:inline">{{ title }}</span>
              </h1>

              <p class="text-lg sm:text-xl text-stone-300 max-w-2xl font-light leading-relaxed text-pretty">
                Islamabad's premier event marquee &amp; banquet hall on Park Road, Chak Shahzad. Elegant ambiance, spacious decor, delicious dining, and dedicated event management for your memorable occasions.
              </p>

              <!-- Attributes list -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-y-2 gap-x-4 text-xs sm:text-sm text-stone-300 pt-2">
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-amber-400 shrink-0" />
                  Chak Shahzad, Islamabad
                </span>
                <span class="hidden sm:inline text-stone-600">&bull;</span>
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-amber-400 shrink-0" />
                  Wheelchair Accessible
                </span>
                <span class="hidden sm:inline text-stone-600">&bull;</span>
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-car" class="size-4 text-amber-400 shrink-0" />
                  Spacious Dedicated Parking
                </span>
              </div>

              <!-- Hero Call To Actions -->
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-lg hover:shadow-xl transition-all focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-amber-400"
                >
                  Book Your Event Date
                  <UIcon name="i-lucide-calendar" class="ml-2 size-5" />
                </a>

                <a 
                  v-if="phone"
                  :href="`tel:${phone.replace(/\s+/g, '')}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-4 rounded-full text-base font-medium text-stone-200 bg-white/10 hover:bg-white/20 border border-white/20 backdrop-blur-sm transition-all"
                >
                  <UIcon name="i-lucide-phone" class="mr-2 size-5 text-amber-400" />
                  Call: {{ phone }}
                </a>
              </div>
            </div>

            <!-- Hero Feature Cards Overlay -->
            <div class="lg:col-span-5 grid grid-cols-2 gap-4">
              <div class="bg-white/10 backdrop-blur-md border border-white/10 p-6 rounded-2xl text-left space-y-2">
                <div class="size-10 rounded-xl bg-amber-400/20 flex items-center justify-center text-amber-300">
                  <UIcon name="i-lucide-utensils" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-white">Delicious Cuisine</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Highly praised food variety prepared fresh from appetizers to grand dinner courses.
                </p>
              </div>

              <div class="bg-white/10 backdrop-blur-md border border-white/10 p-6 rounded-2xl text-left space-y-2">
                <div class="size-10 rounded-xl bg-amber-400/20 flex items-center justify-center text-amber-300">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-white">Grand Chandeliers</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Sparkling chandeliers, tasteful decor, and glowing fountains for memorable receptions.
                </p>
              </div>

              <div class="bg-white/10 backdrop-blur-md border border-white/10 p-6 rounded-2xl text-left space-y-2">
                <div class="size-10 rounded-xl bg-amber-400/20 flex items-center justify-center text-amber-300">
                  <UIcon name="i-lucide-car-front" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-white">Easy Parking</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Spacious, well-designed parking slots nearby the hall providing complete peace of mind.
                </p>
              </div>

              <div class="bg-white/10 backdrop-blur-md border border-white/10 p-6 rounded-2xl text-left space-y-2">
                <div class="size-10 rounded-xl bg-amber-400/20 flex items-center justify-center text-amber-300">
                  <UIcon name="i-lucide-users" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-semibold text-white">Cooperative Staff</h3>
                <p class="text-xs text-stone-300 leading-relaxed">
                  Trained, cooperative management team ensuring every guest is served attentively.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Highlights Bar -->
      <section class="bg-white border-b border-stone-200 py-6 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-stone-200">
            <div class="p-2">
              <span class="block text-3xl font-serif font-bold text-(--brand-ink)">{{ rating }} / 5.0</span>
              <span class="text-xs text-stone-500 uppercase font-semibold tracking-wider">Average Rating</span>
            </div>
            <div class="p-2">
              <span class="block text-3xl font-serif font-bold text-stone-900">{{ reviewCount.toLocaleString() }}</span>
              <span class="text-xs text-stone-500 uppercase font-semibold tracking-wider">Google Reviews</span>
            </div>
            <div class="p-2">
              <span class="block text-3xl font-serif font-bold text-stone-900">Park Rd</span>
              <span class="text-xs text-stone-500 uppercase font-semibold tracking-wider">Opposite Hostel City</span>
            </div>
            <div class="p-2">
              <span class="block text-3xl font-serif font-bold text-stone-900">100%</span>
              <span class="text-xs text-stone-500 uppercase font-semibold tracking-wider">Wheelchair Accessible</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-widest text-(--brand-ink)">
                <span class="size-2 rounded-full bg-(--brand)"></span>
                Welcome to Safwan Marquee
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 leading-tight">
                Where Memorable Moments Turn Into Lifelong Memories
              </h2>

              <p class="text-base sm:text-lg text-stone-600 leading-relaxed">
                Situated on Park Road in Chak Shahzad, Islamabad—conveniently located opposite Hostel City and COMSATS University—<strong>Safwan Marquee</strong> offers an ideal venue for wedding receptions, corporate functions, live music, and family gatherings.
              </p>

              <p class="text-base text-stone-600 leading-relaxed">
                Known for its sparkling chandelier lighting, decorative fountains, and spacious halls, Safwan Marquee provides guests with an elegant event atmosphere combined with attentive, well-trained service staff and excellent culinary offerings.
              </p>

              <!-- Verified Attributes Badges -->
              <div class="pt-4 border-t border-stone-200">
                <h3 class="text-xs font-semibold text-stone-500 uppercase tracking-wider mb-3">Venue Features &amp; Accessibility</h3>
                <div class="flex flex-wrap gap-2">
                  <span 
                    v-for="attr in enabledAttributes" 
                    :key="attr"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-stone-200 text-xs font-medium text-stone-700 shadow-2xs"
                  >
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                    {{ attr }}
                  </span>
                  <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-stone-200 text-xs font-medium text-stone-700 shadow-2xs">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                    COMSATS University Proximity
                  </span>
                  <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-stone-200 text-xs font-medium text-stone-700 shadow-2xs">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600" />
                    Full Event Lighting &amp; Decor
                  </span>
                </div>
              </div>
            </div>

            <!-- Right Image Stack -->
            <div class="lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white bg-stone-200 aspect-4/3">
                <img 
                  v-if="galleryImages[1] || galleryImages[0]"
                  :src="galleryImages[1] || galleryImages[0]" 
                  alt="Safwan Marquee Event Setup"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-stone-100 hidden sm:block max-w-xs">
                <div class="flex items-center gap-3">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-sm font-bold text-stone-900">Trusted Venue</span>
                    <span class="block text-xs text-stone-500">Over 1,700+ Google Reviews</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="scroll-mt-24 py-20 bg-white border-t border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900">
              Tailored Event Solutions for Every Occasion
            </h2>
            <p class="text-stone-600 text-base">
              Whether planning a grand wedding reception, an intimate family gathering, or a corporate function, Safwan Marquee provides comprehensive event support.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:shadow-lg transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-semibold text-stone-900">Wedding &amp; Reception Hosting</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Beautifully illuminated halls, grand stage arrangements, and chandelier decor designed to create an unforgettable setting for your special wedding day.
                </p>
              </div>
              <ul class="text-xs text-stone-500 space-y-1.5 pt-4 border-t border-stone-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Spacious wedding hall setup
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Decorative lighting &amp; fountain ambiance
                </li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:shadow-lg transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-chef-hat" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-semibold text-stone-900">Event Catering &amp; Dining</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Full-service catering featuring a rich selection of delicious savory items, appetizers, and traditional main courses prepared to high standards.
                </p>
              </div>
              <ul class="text-xs text-stone-500 space-y-1.5 pt-4 border-t border-stone-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Flavorful, beautifully presented dishes
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Attentive table serving staff
                </li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:shadow-lg transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-briefcase" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-semibold text-stone-900">Corporate &amp; Live Music Events</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Versatile hall arrangements suitable for corporate banquets, official dinners, university celebrations, and live musical performances.
                </p>
              </div>
              <ul class="text-xs text-stone-500 space-y-1.5 pt-4 border-t border-stone-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Convenient parking for large gatherings
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  Flexible venue space
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Photo Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="scroll-mt-24 py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
            <div>
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Gallery</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 mt-2">
                A Glimpse Inside Safwan Marquee
              </h2>
            </div>
            <p class="text-stone-500 text-sm mt-4 md:mt-0">
              Photos provided by recent event guests and visitors
            </p>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative aspect-4/3 rounded-xl overflow-hidden bg-stone-200 shadow-2xs hover:shadow-lg transition-all"
            >
              <img 
                :src="img" 
                :alt="`Safwan Marquee Event View ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Banner -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-normal leading-tight text-balance">
            Planning an Event in Islamabad? Reserve Your Date Today
          </h2>
          <p class="text-stone-200 max-w-2xl mx-auto text-base sm:text-lg font-light">
            Host your wedding, reception, or corporate function with complete peace of mind on Park Road, Chak Shahzad.
          </p>
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-8 py-3.5 rounded-full bg-white text-(--brand-ink) font-semibold hover:bg-stone-100 shadow-md transition-all"
            >
              Send Event Enquiry
            </a>
            <a 
              v-if="phone"
              :href="`tel:${phone.replace(/\s+/g, '')}`" 
              class="w-full sm:w-auto px-6 py-3.5 rounded-full bg-black/20 hover:bg-black/30 text-white font-medium border border-white/20 transition-all"
            >
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Summary Rating Box -->
            <div class="lg:col-span-4 bg-stone-50 p-8 rounded-2xl border border-stone-200 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Customer Feedback</span>
              <h2 class="font-serif text-3xl font-normal text-stone-900">Selected Reviews</h2>

              <div class="flex items-baseline gap-3">
                <span class="text-5xl font-serif font-bold text-stone-900">{{ rating }}</span>
                <div class="space-y-1">
                  <div class="flex text-amber-400 text-lg">
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                    <UIcon name="i-lucide-star-half" class="size-5 fill-amber-400" />
                  </div>
                  <span class="text-xs text-stone-500 block">Based on {{ reviewCount.toLocaleString() }} Google Reviews</span>
                </div>
              </div>

              <!-- Rating Distribution Bar -->
              <div class="space-y-2 pt-4 border-t border-stone-200 text-xs text-stone-600">
                <div class="flex items-center gap-2">
                  <span>5 stars</span>
                  <div class="grow h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 61%"></div>
                  </div>
                  <span class="w-8 text-right font-mono">1,069</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>4 stars</span>
                  <div class="grow h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 21%"></div>
                  </div>
                  <span class="w-8 text-right font-mono">371</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>3 stars</span>
                  <div class="grow h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400" style="width: 11%"></div>
                  </div>
                  <span class="w-8 text-right font-mono">198</span>
                </div>
              </div>

              <div class="pt-4 border-t border-stone-200 text-xs text-stone-500 leading-relaxed">
                Reviews are genuine customer experiences published on Google Maps by event attendees and hosts.
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 space-y-6">
              <div 
                v-for="rev in b?.user_reviews || []" 
                :key="rev.review_id"
                class="bg-stone-50 p-6 rounded-2xl border border-stone-200/80 space-y-4 hover:shadow-xs transition-shadow"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      class="size-10 rounded-full object-cover bg-stone-300"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                    />
                    <div 
                      v-else 
                      class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm"
                    >
                      {{ rev.Name ? rev.Name.charAt(0) : 'G' }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-stone-900">{{ rev.Name || 'Guest' }}</h3>
                      <span class="text-xs text-stone-500">{{ rev.When || 'Recent' }}</span>
                    </div>
                  </div>

                  <!-- Star Rating -->
                  <div class="flex text-amber-400">
                    <UIcon 
                      v-for="s in (rev.Rating || 5)" 
                      :key="s" 
                      name="i-lucide-star" 
                      class="size-4 fill-amber-400" 
                    />
                  </div>
                </div>

                <p class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <template v-if="(rev.Description?.length || 0) > 280 && !expandedReviews[rev.review_id]">
                    {{ rev.Description.slice(0, 280) }}...
                    <button 
                      type="button"
                      class="text-(--brand-ink) font-semibold ml-1 hover:underline focus:outline-hidden"
                      @click="toggleReviewExpand(rev.review_id)"
                    >
                      Read more
                    </button>
                  </template>
                  <template v-else>
                    {{ rev.Description }}
                    <button 
                      v-if="(rev.Description?.length || 0) > 280"
                      type="button"
                      class="text-(--brand-ink) font-semibold ml-1 hover:underline focus:outline-hidden block mt-1"
                      @click="toggleReviewExpand(rev.review_id)"
                    >
                      Show less
                    </button>
                  </template>
                </p>

                <!-- Attached Review Images -->
                <div v-if="rev.Images?.length" class="flex flex-wrap gap-2 pt-2">
                  <img 
                    v-for="(rImg, rIdx) in rev.Images.slice(0, 4)" 
                    :key="rIdx"
                    :src="rImg" 
                    :alt="`Review photo by ${rev.Name || 'guest'}`" 
                    class="size-16 object-cover rounded-lg bg-stone-200 border border-stone-200"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <div>
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Opening Hours</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900 mt-2">
              Weekly Hall Operating Schedule
            </h2>
            <p class="text-stone-600 text-sm mt-2">
              Timezone: Asia/Karachi. Please contact our office to schedule event viewings.
            </p>
          </div>

          <div class="bg-white p-6 sm:p-8 rounded-2xl border border-stone-200 shadow-xs max-w-xl mx-auto divide-y divide-stone-100">
            <div 
              v-for="(times, day) in b?.open_hours || {}" 
              :key="day"
              class="py-3 flex items-center justify-between text-sm sm:text-base"
              :class="{'font-bold text-(--brand-ink) bg-(--brand-soft)/50 -mx-4 px-4 rounded-lg': day === todayDayName}"
            >
              <span class="flex items-center gap-2">
                {{ day }}
                <span v-if="day === todayDayName" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
              </span>
              <span class="text-stone-700 font-mono text-sm">
                {{ Array.isArray(times) ? times.join(', ') : times }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Location</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900">
                Convenient Location in Chak Shahzad
              </h2>
              
              <div class="space-y-4 text-stone-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-stone-900">Address</strong>
                    <p class="text-sm text-stone-600 leading-relaxed">{{ address }}</p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-stone-900">Phone</strong>
                    <p class="text-sm text-stone-600">{{ phone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-stone-900">Landmarks</strong>
                    <p class="text-sm text-stone-600">Opposite Hostel City, near COMSATS University Islamabad.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-stone-900 hover:bg-stone-800 text-white font-medium text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  Get Google Maps Directions
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden shadow-lg border border-stone-200 bg-stone-100 aspect-16/10">
              <iframe
                title="Safwan Marquee Location Map"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                src="https://maps.google.com/maps?q=33.6577316,73.1489416&hl=en&z=15&output=embed"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-3">
            <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Got Questions?</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl border border-stone-200 shadow-2xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-serif text-lg font-semibold text-stone-900 cursor-pointer focus:outline-hidden">
                Where is Safwan Marquee located in Islamabad?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                Safwan Marquee is located on Park Road, opposite Hostel City, Chak Shahzad, Islamabad (Postal Code 44000), approximately 13 km from sector G-7/1 and right opposite COMSATS University.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200 shadow-2xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-serif text-lg font-semibold text-stone-900 cursor-pointer focus:outline-hidden">
                What types of events can be hosted at Safwan Marquee?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                We accommodate wedding ceremonies, receptions (valima/barat), corporate banquets, live music performances, university functions, and family gatherings.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200 shadow-2xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-serif text-lg font-semibold text-stone-900 cursor-pointer focus:outline-hidden">
                Is parking available on site?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                Yes, Safwan Marquee features spacious and well-designed parking slots nearby the wedding halls for the convenience and peace of mind of your guests.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200 shadow-2xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-serif text-lg font-semibold text-stone-900 cursor-pointer focus:outline-hidden">
                Is the marquee wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                Yes, our venue provides wheelchair accessible entrance, parking lot, restrooms, and hall seating.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl border border-stone-200 shadow-2xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-serif text-lg font-semibold text-stone-900 cursor-pointer focus:outline-hidden">
                What are your daily operating hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                We are open daily: Monday, Wednesday, Thursday &amp; Friday from 10:00 AM to 10:00 PM; Tuesday &amp; Saturday from 9:00 AM to 10:00 PM; and Sunday from 10:00 AM to 10:30 PM.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-widest text-(--brand-ink)">Contact Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal text-stone-900">
                Plan Your Event With Us
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                Get in touch with our event management team to check venue availability, schedule a viewing, or discuss catering menus.
              </p>

              <div class="space-y-4 pt-4 border-t border-stone-200 text-sm">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-stone-500 uppercase">Direct Phone</span>
                    <a :href="`tel:${phone.replace(/\s+/g, '')}`" class="text-stone-900 font-bold hover:text-(--brand)">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-stone-500 uppercase">Venue Address</span>
                    <span class="text-stone-800">Park Road, Chak Shahzad, Islamabad</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-stone-500 uppercase">Viewing Hours</span>
                    <span class="text-stone-800">Daily: 10:00 AM – 10:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-stone-50 p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-xs">
              <h3 class="font-serif text-2xl font-semibold text-stone-900 mb-2">Send an Event Inquiry</h3>
              <p class="text-xs text-stone-500 mb-6">Fill out the form below. Submitting will open your local email app with your message prepared.</p>

              <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                <!-- Honeypot -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="formState.website" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                  class="sr-only"
                />

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <!-- Name -->
                  <div>
                    <label for="contact-name" class="block text-xs font-semibold text-stone-700 uppercase mb-1">
                      Full Name <span class="text-red-600">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      autocomplete="name"
                      maxlength="100"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-2.5 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      placeholder="e.g. Adeel Ahmed"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">{{ formErrors.name }}</p>
                  </div>

                  <!-- Email -->
                  <div>
                    <label for="contact-email" class="block text-xs font-semibold text-stone-700 uppercase mb-1">
                      Email Address <span class="text-red-600">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      v-model="formState.email"
                      type="email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-2.5 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <!-- Phone -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-semibold text-stone-700 uppercase mb-1">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="contact-phone"
                      v-model="formState.phone"
                      type="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-2.5 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <!-- Date -->
                  <div>
                    <label for="contact-date" class="block text-xs font-semibold text-stone-700 uppercase mb-1">
                      Target Event Date (Optional)
                    </label>
                    <input 
                      id="contact-date"
                      v-model="formState.eventDate"
                      type="text"
                      class="w-full px-4 py-2.5 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                      placeholder="e.g. Dec 2026"
                    />
                  </div>
                </div>

                <!-- Message -->
                <div>
                  <label for="contact-message" class="block text-xs font-semibold text-stone-700 uppercase mb-1">
                    Event Details &amp; Guests <span class="text-red-600">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    v-model="formState.message"
                    rows="4"
                    maxlength="2000"
                    required
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'msg-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    placeholder="Tell us about your event type, estimated guest count, catering requirements..."
                  ></textarea>
                  <p v-if="formErrors.message" id="msg-error" class="text-xs text-red-600 mt-1">{{ formErrors.message }}</p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit"
                    class="w-full py-3.5 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)"
                  >
                    Open Email App to Send Inquiry
                  </button>
                  <p class="text-2xs text-stone-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div 
                  v-if="formSubmitted" 
                  aria-live="polite" 
                  class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs leading-relaxed"
                >
                  {{ formStatusMsg }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-12 border-t border-stone-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6 pb-8 border-b border-stone-800">
          <div>
            <span class="font-serif text-xl font-bold text-white block">{{ title }}</span>
            <span class="text-xs text-stone-400">{{ category }} &bull; Park Road, Islamabad</span>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-6 text-xs text-stone-300">
            <a href="#about" class="hover:text-white transition-colors">About</a>
            <a href="#services" class="hover:text-white transition-colors">Services</a>
            <a href="#gallery" class="hover:text-white transition-colors">Gallery</a>
            <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-white transition-colors">Hours</a>
            <a href="#location" class="hover:text-white transition-colors">Location</a>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-stone-400 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Park Rd, opposite Hostel city, Chak Shahzad, Islamabad, 44000, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Fixed Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center justify-around gap-2">
      <a 
        v-if="phone"
        :href="`tel:${phone.replace(/\s+/g, '')}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 rounded-xl bg-stone-900 text-white font-semibold text-xs shadow-2xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
        Call Now
      </a>

      <a 
        :href="googleMapsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 rounded-xl bg-stone-100 text-stone-800 font-semibold text-xs border border-stone-200"
      >
        <UIcon name="i-lucide-map-pin" class="size-4 text-stone-600" />
        Directions
      </a>

      <a 
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-xs shadow-2xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        Enquire
      </a>
    </div>
  </div>
</template>
