<script setup lang="ts">
interface Feature {
  icon: string
  title: string
  description: string
  link: string
  linkText: string
}

const features: Feature[] = [
  {
    icon: '💚',
    title: 'Vue 3 Composition API',
    description: 'Build reactive UIs with <script setup>, composables, and the full power of the Options or Composition API.',
    link: 'https://vuejs.org/guide/introduction.html',
    linkText: 'Vue docs',
  },
  {
    icon: '🎨',
    title: 'Tailwind CSS v4',
    description: 'Utility-first CSS with zero configuration. Style anything directly in your templates with instant hot reload.',
    link: 'https://tailwindcss.com/docs',
    linkText: 'Tailwind docs',
  },
  {
    icon: '⚡',
    title: 'Vite Build Tool',
    description: 'Lightning-fast HMR and optimized production builds powered by Vite — the next generation frontend tooling.',
    link: 'https://vite.dev',
    linkText: 'Vite docs',
  },
  {
    icon: '🔷',
    title: 'TypeScript',
    description: 'Full TypeScript support out of the box. Catch errors early and enjoy excellent IDE autocompletion.',
    link: 'https://www.typescriptlang.org/docs/',
    linkText: 'TS docs',
  },
  {
    icon: '📦',
    title: 'Node.js Backend Ready',
    description: 'Easily extend this template with an Express or Fastify backend. The project structure is backend-friendly.',
    link: 'https://nodejs.org/en/docs',
    linkText: 'Node docs',
  },
  {
    icon: '🚀',
    title: 'Deploy Anywhere',
    description: 'Static output deployable to Vercel, Netlify, Cloudflare Pages, or any static host in seconds.',
    link: 'https://vite.dev/guide/static-deploy.html',
    linkText: 'Deploy guide',
  },
]
</script>

<template>
  <section id="features" class="max-w-6xl mx-auto px-6 pb-24">
    <div class="text-center mb-16">
      <h2 class="text-3xl font-bold tracking-tight mb-4">Everything you need to ship fast</h2>
      <p class="text-gray-500 dark:text-gray-400 max-w-xl mx-auto">
        This template bundles the best modern tools so you can focus on building features, not configuring tooling.
      </p>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <div
        v-for="feature in features"
        :key="feature.title"
        class="group p-6 rounded-2xl border border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900 hover:border-violet-300 dark:hover:border-violet-700 hover:shadow-lg hover:shadow-violet-500/5 transition-all duration-200"
      >
        <div class="text-3xl mb-4">{{ feature.icon }}</div>
        <h3 class="font-semibold text-base mb-2">{{ feature.title }}</h3>
        <p class="text-sm text-gray-500 dark:text-gray-400 leading-relaxed mb-4">{{ feature.description }}</p>
        <a
          :href="feature.link"
          target="_blank"
          class="text-sm font-medium text-violet-600 dark:text-violet-400 hover:text-violet-500 dark:hover:text-violet-300 transition-colors"
        >
          {{ feature.linkText }} →
        </a>
      </div>
    </div>
  </section>
</template>
