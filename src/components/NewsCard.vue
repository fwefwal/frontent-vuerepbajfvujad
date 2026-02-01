<script setup lang="ts">
import { RouterLink } from 'vue-router'
import type { NewsOverview } from '@/types'

defineProps<NewsOverview>()

function formatDate(dateString: string) {
  return new Date(dateString).toLocaleDateString('ru', {
    day: '2-digit',
    month: 'long',
    year: 'numeric'
  })
}
</script>

<template>
  <article class="news-card">
    <div class="image-wrapper">
      <img
        v-if="image"
        :src="image"
        alt="Изображение новости"
        class="news-image"
      />
      <img
        v-else
        src="/image-1.png"
        alt="Изображение по умолчанию"
        class="news-image"
      />
    </div>

    <div class="content">
      <span class="date">{{ formatDate(datePublish) }}</span>
      <h3 class="title">
        <RouterLink :to="`/${slug}`">{{ title }}</RouterLink>
      </h3>
      <div v-html="shortText" class="short-text"></div>
    </div>
  </article>
</template>

<style scoped>
.news-card {
  display: flex;
  flex-direction: row;
  gap: 30px;
  background: #fff;
  border: 1px solid #f5f5f5;
  border-radius: 12px;
  overflow: hidden;
  transition: all 1s ease;
  box-shadow: 0 2px 8px rgba(0,0,0,0.02);
}

.news-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
}

.image-wrapper {
  flex: 0 0 250px;
  height: -200px;
  overflow: hidden;
  border-top-left-radius: 12px;
  border-bottom-left-radius: 12px;
}

.news-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 1s ease;
}

.news-card:hover .news-image {
  transform: scale(1.01); 
}

.content {
  flex: 1;
  padding: 25px 35px 25px 0;
  display: flex;
  flex-direction: column;
  justify-content: center;

}

.date {
  font-size: 14px;
  color: #A5A5A5;
  margin-bottom: 12px;
}

.title {
  margin: 0 0 16px 0;
  font-size: 22px;
  line-height: 1.28;
  font-weight: 600;
  max-width: -1px;
}

.title a {
  color: #1a1a1a;
  text-decoration: none;
}

.title a:hover {
  color: #00BFFF;
  text-decoration: underline;
}

.short-text {
  font-size: 16px;
  line-height: 1.5;
  color: #B8B799;
}

@media (max-width: 992px) {
  .news-card {
    flex-direction: column;
  }

  .image-wrapper {
    flex: 0 0 auto;
    height: 220px;
    width: 100%;
    border-radius: 12px 12px 0 0;
    border-bottom-left-radius: 0;
  }

  .content {
    padding: 20px 24px;
  }
}
</style>