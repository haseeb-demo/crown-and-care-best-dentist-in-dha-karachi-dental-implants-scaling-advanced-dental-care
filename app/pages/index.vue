<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Crown and Care Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessCategories = computed(() => safeArray<string>(b.value?.categories))
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  return cleanString(emails[0])
})
const businessWebsite = computed(() => cleanString(b.value?.web_site))
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 26)

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddressStr = computed(() => {
  const addr = addressObj.value
  const parts = [addr.street, addr.borough, addr.city, addr.postal_code, addr.country].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return cleanString(b.value?.address) || 'Karachi, Pakistan'
})

const latitude = computed(() => safeNumber(b.value?.latitude) || 24.8363787)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.0815179)

const mapEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh as Record<string, string[]>
})

const userReviews = computed(() => safeArray<any>(b.value?.user_reviews))

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

const mobileMenuOpen = ref(false)
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  formStatus.value = 'idle'
  formErrorMessage.value = ''

  if (formState.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()
  const phone = formState.value.phone.trim()

  if (!name) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide your name.'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please provide a valid email address.'
    return
  }
  if (!message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter your message or enquiry.'
    return
  }

  formStatus.value = 'sending'

  const recipient = businessEmail.value || 'info@crownandcare.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

useSeoMeta({
  title: `${businessTitle.value} | Dental Clinic in Karachi`,
  description: 'Professional dental care, dental implants, scaling, and advanced dental treatments in DHA Karachi. Experienced specialists dedicated to your smile.',
  ogTitle: `${businessTitle.value} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental care, dental implants, scaling, and advanced dental treatments in DHA Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Dental Clinic in Karachi`,
  twitterDescription: 'Professional dental care, dental implants, scaling, and advanced dental treatments in DHA Karachi.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-800 antialiased selection:bg-teal-100 selection:text-teal-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            C
          </span>
          <div class="flex flex-col">
            <span class="font-semibold text-stone-900 tracking-tight leading-snug">Crown & Care</span>
            <span class="text-xs text-stone-500">Advanced Dental Clinic</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <template v-if="businessPhone">
            <UButton :to="`tel:${businessPhone}`" color="neutral" variant="outline" size="sm" icon="i-lucide-phone">
              {{ businessPhone }}
            </UButton>
          </template>
          <UButton to="#contact" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white" size="sm">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <nav class="flex flex-col space-y-2 text-base font-medium text-stone-700">
          <a href="#about" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">FAQ</a>
          <a href="#contact" class="px-3 py-2 rounded-lg hover:bg-stone-100" @click="closeMobileMenu">Contact</a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <template v-if="businessPhone">
            <UButton :to="`tel:${businessPhone}`" color="neutral" variant="outline" block icon="i-lucide-phone">
              Call {{ businessPhone }}
            </UButton>
          </template>
          <UButton to="#contact" color="primary" block class="bg-(--brand) hover:bg-(--brand-dark) text-white" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-stone-900 text-white">
        <div class="absolute inset-0 opacity-20 bg-[radial-gradient(#14b8a6_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-950/80 border border-teal-800 text-teal-300 text-xs font-medium">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional & Gentle Dental Care</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-balance">
                Advanced Dental Care in DHA Karachi
              </h1>
              <p class="text-lg text-stone-300 text-pretty max-w-2xl">
                Experience meticulous treatments, painless procedures, and compassionate care at Crown and Care Dental Clinic. Your smile is in expert hands.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton to="#contact" size="xl" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8">
                  Book Your Visit
                </UButton>
                <template v-if="businessPhone">
                  <UButton :to="`tel:${businessPhone}`" size="xl" color="neutral" variant="ghost" class="text-white hover:bg-white/10">
                    <template #leading>
                      <UIcon name="i-lucide-phone" class="size-5 text-teal-400" />
                    </template>
                    {{ businessPhone }}
                  </UButton>
                </template>
              </div>
              <div class="pt-6 border-t border-stone-800 flex items-center gap-6 text-sm text-stone-400">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-semibold text-white">{{ reviewRating.toFixed(1) }}</span>
                  <span>({{ reviewCount }} verified reviews)</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400" />
                  <span>DHA Phase 1, Karachi</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div class="bg-stone-800/80 backdrop-blur-sm border border-stone-700/80 p-6 rounded-2xl shadow-xl space-y-6">
                <div class="flex items-center justify-between pb-4 border-b border-stone-700">
                  <h2 class="font-semibold text-white text-lg">Clinic Highlights</h2>
                  <UBadge color="success" variant="subtle" class="bg-teal-950 text-teal-300 border border-teal-800">
                    Open Today
                  </UBadge>
                </div>
                <ul class="space-y-4 text-sm text-stone-300">
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-teal-950 text-teal-400 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="text-white block">Specialized Treatments</strong>
                      Dental Implants, Scale & Polish, and Comprehensive Oral Care.
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-teal-950 text-teal-400 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="text-white block">Patient Comfort First</strong>
                      Calm, clean, and well-maintained clinical environment with gentle care.
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="size-6 rounded-full bg-teal-950 text-teal-400 flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="size-4" />
                    </div>
                    <div>
                      <strong class="text-white block">Convenient Location</strong>
                      Shop no #16, Commercial Area 4, Defence View Phase 1, Karachi.
                    </div>
                  </li>
                </ul>
                <div class="pt-2">
                  <UButton to="#hours" color="neutral" variant="outline" block class="text-white border-stone-600 hover:bg-stone-700">
                    View Complete Opening Hours
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">About Crown & Care</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Dedicated to your comfort and radiant oral health
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Located in the heart of Defence View Phase 1, Karachi, Crown and Care Dental Clinic provides top-tier dental services tailored to your individual needs. Reviewers frequently highlight our welcoming team, clear explanations before any procedure, and our commitment to making every patient feel at ease.
              </p>
              <div class="grid grid-cols-2 gap-6 pt-4">
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="text-3xl font-bold text-(--brand)">25+</div>
                  <div class="text-sm text-stone-600 mt-1">5-Star Reviews</div>
                </div>
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="text-3xl font-bold text-(--brand)">100%</div>
                  <div class="text-sm text-stone-600 mt-1">Patient Focused</div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-stone-100 p-8 rounded-2xl border border-stone-200 space-y-6">
                <h3 class="text-xl font-semibold text-stone-900">What Our Patients Value</h3>
                <ul class="space-y-4">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <strong class="text-stone-900 block">Painless Procedures</strong>
                      <span class="text-sm text-stone-600">Gentle techniques designed to keep anxiety away and ensure complete physical comfort.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-message-square" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <strong class="text-stone-900 block">Clear Consultations</strong>
                      <span class="text-sm text-stone-600">The dental team meticulously explains each procedure before starting any treatment.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-shield-check" class="size-5 text-(--brand) shrink-0 mt-1" />
                    <div>
                      <strong class="text-stone-900 block">Immaculate Cleanliness</strong>
                      <span class="text-sm text-stone-600">A pristine, well-maintained clinical environment meeting strict hygiene standards.</span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-stone-100 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Advanced Dental Care Services
            </h2>
            <p class="text-stone-600">
              From restorative treatments to routine preventive care, we offer professional solutions tailored for healthy smiles.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Dental Implants</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                State-of-the-art restorative dental implants designed to restore natural function, appearance, and confidence.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Scaling & Polishing</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional teeth cleaning to remove stubborn plaque, prevent gum disease, and brighten your natural smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-stone-900">Advanced Dental Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Comprehensive diagnostics and treatments performed with meticulous attention to detail by experienced dental specialists.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Why Patients Trust Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Committed to Exceptional Patient Experience
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <h3 class="font-semibold text-stone-900">Cooperative Staff</h3>
              <p class="text-sm text-stone-600">Friendly, helpful team members who ensure you feel supported throughout your visit.</p>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-5" />
              </div>
              <h3 class="font-semibold text-stone-900">Nerves at Ease</h3>
              <p class="text-sm text-stone-600">Special attention to nervous patients with reassuring checks during procedures.</p>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-check-circle-2" class="size-5" />
              </div>
              <h3 class="font-semibold text-stone-900">Thorough Explanations</h3>
              <p class="text-sm text-stone-600">Every treatment step is clearly explained so you understand your care plan fully.</p>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-3">
              <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-building-2" class="size-5" />
              </div>
              <h3 class="font-semibold text-stone-900">Clean Facility</h3>
              <p class="text-sm text-stone-600">A spotless, hygienic, and well-maintained clinic environment in DHA Karachi.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready for a healthier, brighter smile?</h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-lg">
            Book your consultation today and experience compassionate dental care in DHA Karachi.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <UButton to="#contact" size="xl" color="neutral" class="bg-white text-stone-900 hover:bg-stone-100 font-medium px-8">
              Book Appointment Now
            </UButton>
            <template v-if="businessPhone">
              <UButton :to="`tel:${businessPhone}`" size="xl" color="neutral" variant="ghost" class="text-white hover:bg-white/10">
                <template #leading>
                  <UIcon name="i-lucide-phone" class="size-5" />
                </template>
                {{ businessPhone }}
              </UButton>
            </template>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <span class="font-bold text-stone-900">{{ reviewRating.toFixed(1) }}</span>
              <span class="text-stone-500">({{ reviewCount }} Google Reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-for="(review, index) in userReviews" :key="review.review_id || index">
              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between space-y-4">
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <template v-if="review.ProfilePicture">
                        <img
                          :src="review.ProfilePicture"
                          :alt="review.Name || 'Reviewer'"
                          class="size-10 rounded-full object-cover"
                          loading="lazy"
                          referrerpolicy="no-referrer"
                        />
                      </template>
                      <template v-else>
                        <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm">
                          {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                        </div>
                      </template>
                      <div>
                        <div class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Valued Patient' }}</div>
                        <div class="text-xs text-stone-500">{{ review.When || 'Recent review' }}</div>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                    </div>
                  </div>
                  <p class="text-stone-600 text-sm leading-relaxed italic">
                    "{{ review.text_original || review.Description || '' }}"
                  </p>
                </div>
                <div class="pt-2 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                  <span>Verified Google Review</span>
                  <template v-if="review.author_url">
                    <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="hover:text-(--brand) underline">
                      View original
                    </a>
                  </template>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Opening Hours
              </h2>
              <p class="text-stone-600">
                Plan your visit accordingly. We are open six days a week to accommodate your schedule, with dedicated evening and afternoon slots.
              </p>
              <div class="p-4 rounded-xl bg-(--brand-soft) border border-teal-100 text-(--brand-ink) text-sm flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0" />
                <span>Appointments are recommended for timely consultation and personalized care.</span>
              </div>
            </div>
            <div class="lg:col-span-7">
              <div class="bg-stone-50 border border-stone-200 rounded-2xl overflow-hidden shadow-xs">
                <div class="px-6 py-4 bg-stone-100 border-b border-stone-200 font-semibold text-stone-900 flex justify-between items-center">
                  <span>Day of the Week</span>
                  <span>Timing</span>
                </div>
                <div class="divide-y divide-stone-200">
                  <template v-for="(times, day) in openHours" :key="day">
                    <div
                      class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                      :class="{'bg-teal-50/60 font-semibold text-teal-950': currentDayName === day, 'text-stone-700': currentDayName !== day}"
                    >
                      <div class="flex items-center gap-2">
                        <span>{{ day }}</span>
                        <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                      </div>
                      <div class="font-medium">
                        <template v-if="Array.isArray(times)">
                          {{ times.join(', ') }}
                        </template>
                        <template v-else>
                          {{ times }}
                        </template>
                      </div>
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Visit Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Clinic Location
            </h2>
            <p class="text-stone-600">
              Conveniently located in Defence View Phase 1, Karachi. Easily accessible from main commercial avenues.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-stone-200 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <div>
                  <h3 class="font-semibold text-stone-900">Address</h3>
                  <p class="text-sm text-stone-600 mt-1 leading-relaxed">{{ fullAddressStr }}</p>
                </div>
              </div>

              <template v-if="businessPhone">
                <div class="flex items-start gap-4 pt-4 border-t border-stone-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <p class="text-sm text-stone-600 mt-1">
                      <a :href="`tel:${businessPhone}`" class="hover:text-(--brand) underline">{{ businessPhone }}</a>
                    </p>
                  </div>
                </div>
              </template>

              <div class="pt-4">
                <UButton :to="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" color="primary" block class="bg-(--brand) hover:bg-(--brand-dark) text-white" icon="i-lucide-navigation">
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 h-96 rounded-2xl overflow-hidden border border-stone-200 shadow-xs bg-stone-200">
              <iframe
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200 rounded-xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ businessPhone || 'our clinic number' }} or by filling out the contact form below on this page.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your clinic opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 4:30 PM to 10:00 PM, and on Sundays from 2:00 PM to 6:00 PM. We are closed on Fridays.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is Crown and Care Dental Clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ fullAddressStr }}. You can easily find directions using our interactive map in the location section.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-xl p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What treatments do you specialize in?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We specialize in dental implants, scaling and polishing, and comprehensive advanced dental care tailored to ensure your comfort and oral health.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us & Book Appointment
            </h2>
            <p class="text-stone-600">
              Have questions or want to schedule a visit? Reach out via phone or send us a message below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs space-y-6">
                <h3 class="text-xl font-semibold text-stone-900">Clinic Information</h3>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-stone-900 block">Address</strong>
                      {{ fullAddressStr }}
                    </div>
                  </div>
                  <template v-if="businessPhone">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                      <div>
                        <strong class="text-stone-900 block">Phone</strong>
                        <a :href="`tel:${businessPhone}`" class="hover:text-(--brand) underline">{{ businessPhone }}</a>
                      </div>
                    </div>
                  </template>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-stone-900 block">Timing Summary</strong>
                      Mon–Sat: 4:30–10 PM | Sun: 2–6 PM
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input type="text" id="website-hp" v-model="formState.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-medium text-stone-900">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-name"
                        type="text"
                        v-model="formState.name"
                        maxlength="100"
                        autocomplete="name"
                        required
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        placeholder="e.g. Ali Khan"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-medium text-stone-900">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        type="email"
                        v-model="formState.email"
                        maxlength="254"
                        autocomplete="email"
                        required
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        placeholder="e.g. ali@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-medium text-stone-900">
                      Phone Number (Optional)
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      placeholder="e.g. +92 300 1234567"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-medium text-stone-900">
                      Message or Enquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm resize-y"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm space-y-1" aria-live="polite">
                    <strong>Email app prepared successfully.</strong>
                    <p>Your email application should have opened with your message ready to send. If it did not open automatically, you can call us directly at {{ businessPhone }}.</p>
                  </div>

                  <div class="space-y-3 pt-2">
                    <button
                      type="submit"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-base shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-(--brand)"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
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
    <footer class="bg-stone-900 text-stone-300 pt-16 pb-24 md:pb-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-4">
            <div class="flex items-center gap-2">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                C
              </span>
              <span class="font-semibold text-white text-lg">Crown & Care</span>
            </div>
            <p class="text-sm text-stone-400 leading-relaxed">
              Advanced dental care, dental implants, scaling, and professional treatments in DHA Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-semibold text-white text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm text-stone-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-semibold text-white text-sm uppercase tracking-wider">Contact Info</h3>
            <ul class="space-y-2 text-sm text-stone-400">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-1" />
                <span>{{ fullAddressStr }}</span>
              </li>
              <template v-if="businessPhone">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" />
                  <a :href="`tel:${businessPhone}`" class="hover:text-white underline">{{ businessPhone }}</a>
                </li>
              </template>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-semibold text-white text-sm uppercase tracking-wider">Opening Hours</h3>
            <p class="text-sm text-stone-400 leading-relaxed">
              Mon–Sat: 4:30 PM – 10:00 PM<br />
              Sun: 2:00 PM – 6:00 PM<br />
              Friday: Closed
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} Crown and Care Dental Clinic. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <a href="#main-content" class="hover:text-stone-300">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <template v-if="businessPhone">
        <UButton :to="`tel:${businessPhone}`" color="neutral" variant="outline" class="flex-1 justify-center" icon="i-lucide-phone" size="md">
          Call Now
        </UButton>
      </template>
      <UButton to="#contact" color="primary" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white" size="md">
        Book Visit
      </UButton>
    </div>
  </div>
</template>
