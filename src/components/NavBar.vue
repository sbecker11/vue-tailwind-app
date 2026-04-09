<script setup lang="ts">
defineProps<{ darkMode: boolean }>()
defineEmits<{ (e: 'toggle-dark'): void }>()
</script>

<template>
  <header class="sticky top-0 z-50 border-b border-gray-200 dark:border-gray-800 bg-white/80 dark:bg-gray-950/80 backdrop-blur-md">
    <div class="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-2xl">⚡</span>
        <span class="font-semibold text-lg tracking-tight">VueTail</span>
      </div>

      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600 dark:text-gray-400">
        <a href="#features" class="hover:text-gray-900 dark:hover:text-white transition-colors">Features</a>
        <a href="#" class="hover:text-gray-900 dark:hover:text-white transition-colors">Docs</a>
        <a href="#" class="hover:text-gray-900 dark:hover:text-white transition-colors">About</a>
      </nav>

      <div class="flex items-center gap-3">
        <button
          @click="$emit('toggle-dark')"
          class="p-2 rounded-lg text-gray-500 hover:text-gray-900 dark:text-gray-400 dark:hover:text-white hover:bg-gray-100 dark:hover:bg-gray-800 transition-all"
          :aria-label="darkMode ? 'Switch to light mode' : 'Switch to dark mode'"
        >
          <span v-if="darkMode" class="text-lg">☀️</span>
          <span v-else class="text-lg">🌙</span>
        </button>
        <a
          href="https://github.com"
          target="_blank"
          class="hidden sm:inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-gray-900 dark:bg-white text-white dark:text-gray-900 text-sm font-medium hover:bg-gray-700 dark:hover:bg-gray-200 transition-colors"
        >
          GitHub
        </a>
      </div>
    </div>
  </header>
</template>
