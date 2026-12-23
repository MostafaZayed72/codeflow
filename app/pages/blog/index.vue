<script setup lang="ts">
import { ArrowLeft, ArrowRight, Calendar, Clock, BookOpen, ChevronLeft, ChevronRight } from 'lucide-vue-next'
import { blogPosts } from '~~/shared/blogPosts'

const route = useRoute()
const router = useRouter()
const { locale } = useI18n()
const localePath = useLocalePath()

const isAr = computed(() => locale.value === 'ar')
const siteUrl = 'https://codeflowweb.com'
const pageSize = 9

const localizedPosts = computed(() =>
  blogPosts.map((post) => ({
    slug: post.slug,
    date: post.date,
    image: post.image,
    ...(isAr.value ? post.ar : post.en),
  }))
)

const totalPosts = computed(() => localizedPosts.value.length)
const totalPages = computed(() => Math.max(1, Math.ceil(totalPosts.value / pageSize)))

const currentPage = computed(() => {
  const raw = Number(route.query.page)
  if (!Number.isFinite(raw) || raw < 1) return 1
  return Math.min(Math.floor(raw), totalPages.value)
})

const paginatedPosts = computed(() => {
  const start = (currentPage.value - 1) * pageSize
  return localizedPosts.value.slice(start, start + pageSize)
})

const rangeStart = computed(() => (totalPosts.value === 0 ? 0 : (currentPage.value - 1) * pageSize + 1))
const rangeEnd = computed(() => Math.min(currentPage.value * pageSize, totalPosts.value))

const visiblePages = computed<Array<number | '...'>>(() => {
  const total = totalPages.value
  const current = currentPage.value
  if (total <= 7) {
    return Array.from({ length: total }, (_, i) => i + 1)
  }
  const pages: Array<number | '...'> = [1]
  if (current > 3) pages.push('...')
  const start = Math.max(2, current - 1)
  const end = Math.min(total - 1, current + 1)
  for (let p = start; p <= end; p++) pages.push(p)
  if (current < total - 2) pages.push('...')
  pages.push(total)
  return pages
})

const goToPage = async (page: number) => {
  const target = Math.min(Math.max(1, page), totalPages.value)
  if (target === currentPage.value) return
  const query = { ...route.query }
  if (target === 1) {
    delete query.page
  } else {
    query.page = String(target)
  }
  await router.push({ path: route.path, query })
  if (import.meta.client) {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

const pageUrl = computed(() =>
  currentPage.value > 1
    ? `${siteUrl}${localePath('/blog')}?page=${currentPage.value}`
    : `${siteUrl}${localePath('/blog')}`
)

useSeoMeta({
  title: () =>
    currentPage.value > 1
      ? isAr.value
        ? `المدونة والمقالات التقنية - صفحة ${currentPage.value}`
        : `Blog & Technical Insights - Page ${currentPage.value}`
      : isAr.value
        ? 'المدونة والمقالات التقنية'
        : 'Blog & Technical Insights',
  ogTitle: () => (isAr.value ? 'مدونة كود فلو | مقالات تطوير الويب والسيو وزيادة المبيعات' : 'CodeFlow Blog | Web Development, SEO & CRO Insights'),
  description: () =>
    isAr.value
      ? 'مقالات عملية حول تسريع المواقع، تحسين محركات البحث، وأتمتة الأعمال لزيادة مبيعاتك عبر الإنترنت.'
      : 'Actionable articles on web performance, technical SEO, and business automation to grow your online revenue.',
  ogDescription: () =>
    isAr.value
      ? 'مقالات عملية حول تسريع المواقع، تحسين محركات البحث، وأتمتة الأعمال لزيادة مبيعاتك عبر الإنترنت.'
      : 'Actionable articles on web performance, technical SEO, and business automation to grow your online revenue.',
  ogUrl: () => pageUrl.value,
  twitterCard: 'summary_large_image',
  twitterTitle: () => (isAr.value ? 'مدونة كود فلو | مقالات تطوير الويب والسيو' : 'CodeFlow Blog | Web Development & SEO Insights'),
  twitterDescription: () =>
    isAr.value
      ? 'مقالات عملية حول تسريع المواقع، تحسين محركات البحث، وأتمتة الأعمال لزيادة مبيعاتك عبر الإنترنت.'
      : 'Actionable articles on web performance, technical SEO, and business automation to grow your online revenue.',
})

const blogSchema = computed(() => ({
  '@context': 'https://schema.org',
  '@type': 'Blog',
  name: isAr.value ? 'مدونة كود فلو' : 'CodeFlow Blog',
  description: isAr.value
    ? 'مقالات عملية حول تسريع المواقع، تحسين محركات البحث، وأتمتة الأعمال لزيادة مبيعاتك عبر الإنترنت.'
    : 'Actionable articles on web performance, technical SEO, and business automation to grow your online revenue.',
  url: `${siteUrl}${localePath('/blog')}`,
  inLanguage: isAr.value ? 'ar' : 'en',
  blogPost: localizedPosts.value.map((post) => ({
    '@type': 'BlogPosting',
    headline: post.title,
    description: post.excerpt,
    image: post.image,
    datePublished: post.date,
    keywords: post.keywords.join(', '),
    url: `${siteUrl}${localePath(`/blog/${post.slug}`)}`,
    author: {
      '@type': 'Organization',
      name: post.author
    }
  }))
}))

const breadcrumbSchema = computed(() => ({
  '@context': 'https://schema.org',
  '@type': 'BreadcrumbList',
  itemListElement: [
    {
      '@type': 'ListItem',
      position: 1,
      name: isAr.value ? 'الرئيسية' : 'Home',
      item: `${siteUrl}${localePath('/')}`
    },
    {
      '@type': 'ListItem',
      position: 2,
      name: isAr.value ? 'المدونة' : 'Blog',
      item: `${siteUrl}${localePath('/blog')}`
    }
  ]
}))

useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: () => JSON.stringify(blogSchema.value)
    },
    {
      type: 'application/ld+json',
      innerHTML: () => JSON.stringify(breadcrumbSchema.value)
    }
  ]
})
</script>

<template>
  <div :dir="isAr ? 'rtl' : 'ltr'" class="min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100 font-sans pt-32 pb-24">
    <div class="max-w-7xl mx-auto px-4">
      <!-- Header -->
      <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
        <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary-50 dark:bg-primary-900/30 text-primary-600 dark:text-primary-400 text-sm font-bold">
          <BookOpen class="w-4 h-4" />
          <span>{{ isAr ? 'مدونة كود فلو' : 'CodeFlow Blog' }}</span>
        </div>
        <h1 class="text-3xl sm:text-5xl font-black tracking-tight text-slate-900 dark:text-white leading-tight">
          {{ isAr ? 'مقالات وأدلة عملية لنمو مشروعك الرقمي' : 'Practical Guides to Grow Your Digital Business' }}
        </h1>
        <p class="text-base sm:text-xl text-slate-600 dark:text-slate-400 leading-relaxed">
          {{
            isAr
              ? 'نشاركك خلاصة خبرتنا في تسريع المواقع، تصدر نتائج البحث، وتحويل الزوار إلى عملاء دائمين.'
              : 'Insights from our engineering team on sub-second performance, technical SEO, and conversion optimization.'
          }}
        </p>
      </div>

      <!-- Articles Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <article
          v-for="post in paginatedPosts"
          :key="post.slug"
          class="group bg-white dark:bg-slate-900/60 rounded-3xl overflow-hidden border border-slate-200 dark:border-slate-800 hover:border-primary-500/50 transition-all duration-300 hover:-translate-y-1.5 shadow-sm hover:shadow-2xl flex flex-col"
        >
          <NuxtLink
            :to="localePath(`/blog/${post.slug}`)"
            class="block aspect-[16/10] bg-slate-100 dark:bg-slate-900/90 overflow-hidden relative flex items-center justify-center p-2"
          >
            <img
              :src="post.image"
              :alt="post.title"
              loading="lazy"
              class="w-full h-full object-contain rounded-2xl transition-transform duration-700 group-hover:scale-105"
            />
            <span class="absolute top-4 start-4 px-3 py-1 rounded-full text-xs font-bold bg-white/95 dark:bg-slate-900/95 text-primary-600 dark:text-primary-400 backdrop-blur-sm shadow-sm">
              {{ post.category }}
            </span>
          </NuxtLink>

          <div class="p-7 flex flex-col flex-1">
            <div class="flex items-center gap-4 text-xs text-slate-500 dark:text-slate-400 mb-3">
              <span class="inline-flex items-center gap-1.5">
                <Calendar class="w-3.5 h-3.5" />
                {{ post.date }}
              </span>
              <span class="inline-flex items-center gap-1.5">
                <Clock class="w-3.5 h-3.5" />
                {{ post.readTime }}
              </span>
            </div>

            <h2 class="text-xl font-bold mb-3 text-slate-900 dark:text-white group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors leading-snug">
              <NuxtLink :to="localePath(`/blog/${post.slug}`)">
                {{ post.title }}
              </NuxtLink>
            </h2>

            <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed mb-6 flex-1">
              {{ post.excerpt }}
            </p>

            <NuxtLink
              :to="localePath(`/blog/${post.slug}`)"
              class="inline-flex items-center gap-2 text-sm font-bold text-primary-600 dark:text-primary-400 hover:gap-3 transition-all"
            >
              <span>{{ isAr ? 'اقرأ المقال كاملاً' : 'Read Full Article' }}</span>
              <ArrowLeft v-if="isAr" class="w-4 h-4" />
              <ArrowRight v-else class="w-4 h-4" />
            </NuxtLink>
          </div>
        </article>
      </div>

      <!-- Pagination Controls -->
      <nav
        v-if="totalPosts > 0"
        aria-label="Blog pagination"
        class="mt-14 flex flex-col sm:flex-row items-center justify-between gap-4 pt-8 border-t border-slate-200 dark:border-slate-800"
      >
        <p class="text-sm text-slate-600 dark:text-slate-400 font-medium">
          {{
            isAr
              ? `عرض ${rangeStart}–${rangeEnd} من أصل ${totalPosts} مقالاً (صفحة ${currentPage} من ${totalPages})`
              : `Showing ${rangeStart}–${rangeEnd} of ${totalPosts} articles (Page ${currentPage} of ${totalPages})`
          }}
        </p>

        <div v-if="totalPages > 1" class="flex items-center gap-2">
          <button
            type="button"
            :disabled="currentPage <= 1"
            @click="goToPage(currentPage - 1)"
            class="inline-flex items-center gap-1 px-3.5 py-2 rounded-xl text-sm font-bold border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 hover:border-primary-500 disabled:opacity-40 disabled:pointer-events-none transition-colors"
          >
            <ChevronRight v-if="isAr" class="w-4 h-4" />
            <ChevronLeft v-else class="w-4 h-4" />
            <span>{{ isAr ? 'السابق' : 'Previous' }}</span>
          </button>

          <template v-for="(item, idx) in visiblePages" :key="`${item}-${idx}`">
            <span v-if="item === '...'" class="px-2 text-slate-400 font-bold select-none">...</span>
            <button
              v-else
              type="button"
              @click="goToPage(item)"
              :aria-current="item === currentPage ? 'page' : undefined"
              class="min-w-[40px] h-10 px-3 rounded-xl text-sm font-bold transition-all border"
              :class="
                item === currentPage
                  ? 'bg-primary-600 text-white border-gold/60 shadow-md'
                  : 'bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 border-slate-200 dark:border-slate-800 hover:border-primary-500'
              "
            >
              {{ item }}
            </button>
          </template>

          <button
            type="button"
            :disabled="currentPage >= totalPages"
            @click="goToPage(currentPage + 1)"
            class="inline-flex items-center gap-1 px-3.5 py-2 rounded-xl text-sm font-bold border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 text-slate-700 dark:text-slate-200 hover:border-primary-500 disabled:opacity-40 disabled:pointer-events-none transition-colors"
          >
            <span>{{ isAr ? 'التالي' : 'Next' }}</span>
            <ChevronLeft v-if="isAr" class="w-4 h-4" />
            <ChevronRight v-else class="w-4 h-4" />
          </button>
        </div>
      </nav>
    </div>
  </div>
</template>
