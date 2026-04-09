<script setup lang="ts">
import { ref, watch } from 'vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import FeatureCards from './components/FeatureCards.vue'
import Footer from './components/Footer.vue'

const darkMode = ref(false)

function toggleDark() {
  darkMode.value = !darkMode.value
}

watch(darkMode, (val) => {
  document.documentElement.classList.toggle('dark', val)
}, { immediate: true })
</script>

<template>
  <div class="min-h-screen bg-white dark:bg-gray-950 text-gray-900 dark:text-gray-100 transition-colors duration-300">
    <NavBar :dark-mode="darkMode" @toggle-dark="toggleDark" />
    <main>
      <HeroSection />
      <FeatureCards />
    </main>
    <Footer />
  </div>
</template>
