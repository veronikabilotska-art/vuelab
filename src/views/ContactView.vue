<script setup lang="ts">
// 1. Імпортуємо наш новий компонент
import UserCard from '@/components/UserCard.vue'
</script>

<template>
  <div class="contact-page">
    <h1>Сторінка контактів</h1>
    <p>Це наша нова сторінка контактів!</p>

    <!-- Використовуємо компонент 2 рази з різними даними -->
    <UserCard username="Student_1" :isActive="true" />
    <UserCard username="Student_2" :isActive="false" />

    <!-- Розкоментуйте для тесту помилки TypeScript: -->
   
  </div>
</template>

<style scoped>
.contact-page {
  padding: 20px;
}
</style>