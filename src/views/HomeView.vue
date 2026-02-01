<script setup lang="ts">
import { ref, onMounted } from 'vue'
import NewsCard from '../components/NewsCard.vue'
import type { NewsOverview } from '@/types'

const allNews = ref<NewsOverview[]>([])
const displayedSlugs = ref<Set<string>>(new Set())
const displayedNews = ref<NewsOverview[]>([])
const chunkSize = 6
const isLoading = ref(true)
const error = ref<string | null>(null)

function shuffle<T>(array: T[]): T[] {
  const copy = [...array]
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copy[i], copy[j]] = [copy[j], copy[i]]
  }
  return copy
}

const loadAllAndShowFirst = async () => {
  try {
    const url = 'http://localhost:9182/news'
    const res = await fetch(url)

    if (!res.ok) throw new Error(`HTTP ${res.status}`)

    let items: NewsOverview[] = await res.json()

    if (items.length === 0) {
      error.value = 'Новостей нет'
      return
    }

    allNews.value = shuffle(items)

    const firstChunk = allNews.value.slice(0, chunkSize)
    displayedNews.value = firstChunk

    firstChunk.forEach(item => displayedSlugs.value.add(item.slug))

  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Ошибка загрузки'
    console.error(err)
  } finally {
    isLoading.value = false
  }
}

const showMore = () => {
  if (allNews.value.length === 0) return

  const available = allNews.value.filter(
    item => !displayedSlugs.value.has(item.slug)
  )

  let nextChunk: NewsOverview[] = []

  if (available.length >= chunkSize) {

    nextChunk = shuffle(available).slice(0, chunkSize)
  } else if (available.length > 0) {

    nextChunk = shuffle(available).slice(0, available.length)

    const needed = chunkSize - nextChunk.length
    const alreadyShown = allNews.value.filter(
      item => displayedSlugs.value.has(item.slug)
    )
    const extra = shuffle(alreadyShown).slice(0, needed)
    nextChunk = [...nextChunk, ...extra]
  } else {
    nextChunk = shuffle(allNews.value).slice(0, chunkSize)
  }

  displayedNews.value = [...displayedNews.value, ...nextChunk]

  nextChunk.forEach(item => displayedSlugs.value.add(item.slug))
}

onMounted(loadAllAndShowFirst)
</script>

<template>
  <main>
    <div v-if="isLoading" class="loading">Загрузка всех новостей...</div>

    <div v-else-if="error" class="error">{{ error }}</div>

    <section v-else class="news-grid">
      <NewsCard
        v-for="item in displayedNews"
        :key="`${item.slug}-${Math.random().toString(36).slice(2)}`"
        v-bind="item"
      />
    </section>

    <div class="load-more-area">
      <button
        v-if="allNews.length > 0"
        @click="showMore"
        class="show-more-btn"
      >
      Показать ещё
      </button>
    </div>
  </main>
</template>

<style scoped>
.news-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  margin-bottom: 40px;
}

.load-more-area {
  text-align: center;
  margin: 40px 0 80px;
}

.show-more-btn {
  background: #6495ED;
  color: white;
  border: none;
  padding: 17px 60px;
  font-size: 20px;
  font-weight: 500;
  border-radius: 5px;
  cursor: crosshair;
  transition: all 1s;
}

.show-more-btn:hover {
  background: #1164B4;
  transform: translateY(-2px);
}

.all-shown {
  font-size: 15px;
  color: #C6C3B5;
  font-style: italic;
}

.loading, .error {
  text-align: center;
  padding: 100px 20px;
  font-size: 1.3rem;
}

.error {
  color: #ff0000;
}

@media (max-width: 980px) {
  .news-grid {
    grid-template-columns: 2, 1fr;
  }
  .photo-wrapper {
    aspect-ratio: 16 / 9;
  }

  .detail-title {
    font-size: 2.1rem;
  }
}
</style>