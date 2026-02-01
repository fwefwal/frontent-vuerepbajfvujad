<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import type { NewsOverview } from '@/types'

const router = useRouter()
const newsData = ref<NewsOverview | null>(null)
const newsError = ref<string | null>(null)
const slug = router.currentRoute.value.params.slug as string
const isLoading = ref(true)

const getData = async () => {
  try {
    const url = `http://localhost:9182/news?slug=${slug}`
    const response = await fetch(url)
    if (!response.ok) throw new Error('ошибка загрузки новости')
    const data: NewsOverview[] = await response.json()
    if (data.length === 0) throw new Error('новость не найдена')
    newsData.value = data[0]
  } catch (error: unknown) {
    newsError.value = error instanceof Error ? error.message : 'неизвестная ошибка'
  } finally {
    isLoading.value = false
  }
}

onMounted(getData)

function formatDate(dateString: string) {
  return new Date(dateString).toLocaleDateString('ru', {
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })
}
</script>

<template>
  <main class="detail-page">
    <div v-if="isLoading" class="loading">Загрузка...</div>
    <div v-else-if="newsError" class="error">{{ newsError }}</div>

    <article v-else class="news-detail">
      <h1 class="detail-title">{{ newsData.title }}</h1>

      <div class="detail-layout">
        <div class="detail-image">
          <img
            :src="newsData.image || '/placeholder-action.jpg'"
            alt="фото акции"
            class="action-photo"
          />
        </div>
        <div class="detail-text">
          <div class="detail-date">
            {{ formatDate(newsData.datePublish) }} г.
          </div>

          <div class="detail-content" v-html="newsData.text || newsData.shortText"></div>
        </div>
      </div>

      <button class="back-button" @click="router.back()">
        くそ Вернуться к списку 
      </button>
    </article>
  </main>
</template>

<style scoped>
.detail-page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 40px 20px;
}

.detail-title {
  font-size: 2.5rem;
  font-weight: 700;
  margin: 0 0 24px;
  color: #000;
}

.detail-layout {
  display: flex;
  gap: 40px;
  align-items: flex-start;
}

.detail-image {
  flex: 0 0 45%;
}

.action-photo {
  width: 100%;
  height: auto;
  border-radius: 5px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.1);
  object-fit: cover;
}

.detail-text {
  flex: 1;
}

.detail-date {
  font-size: 1.1rem;
  color: #555;
  margin-bottom: 24px;
  font-weight: 500;
}

.detail-content {
  font-size: 1.125rem;
  line-height: 1.7;
  color: #646B63;
}

.detail-content :deep(p) {
  margin: 0 0 1.4em;
}

.detail-content :deep(strong) {
  color: #E1CC4F;
  font-weight: 600;
}

.detail-content :deep(ul),
.detail-content :deep(ol) {
  margin: 1em 0;
  padding-left: 1.8em;
}

.back-button {
  background: #6495ED;
  color: white;
  border: none;
  padding: 10px 60px;
  font-size: 20px;
  font-weight: 500;
  border-radius: 5px;
  cursor: pointer;
  transition: all 1s;
}

.back-button:hover {
  background: #1164B4;
  transform: translateY(-2px);
}

.loading, .error {
  text-align: center;
  padding: 120px 20px;
  font-size: 1.4rem;
}

.error {
  color: #ff0000;
}

@media (max-width: 900px) {
  .detail-layout {
    flex-direction: column;
    gap: 32px;
  }

  .detail-image {
    flex: none;
  }

  .detail-title {
    font-size: 2rem;
  }
}
</style>