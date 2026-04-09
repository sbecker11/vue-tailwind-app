<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

const codeSnippet = `<span class="text-violet-500 dark:text-violet-400">&lt;script</span> <span class="text-blue-500 dark:text-blue-400">setup lang</span><span class="text-gray-500">=</span><span class="text-green-500 dark:text-green-400">"ts"</span><span class="text-violet-500 dark:text-violet-400">&gt;</span>
<span class="text-blue-500 dark:text-blue-400">import</span> { ref } <span class="text-blue-500 dark:text-blue-400">from</span> <span class="text-green-500 dark:text-green-400">'vue'</span>
<span class="text-blue-500 dark:text-blue-400">const</span> <span class="text-yellow-600 dark:text-yellow-400">count</span> = ref(<span class="text-orange-500">0</span>)
<span class="text-violet-500 dark:text-violet-400">&lt;/script&gt;</span>

<span class="text-violet-500 dark:text-violet-400">&lt;template&gt;</span>
  <span class="text-violet-500 dark:text-violet-400">&lt;button</span> <span class="text-blue-500 dark:text-blue-400">@click</span><span class="text-gray-500">=</span><span class="text-green-500 dark:text-green-400">"count++"</span><span class="text-violet-500 dark:text-violet-400">&gt;</span>
    Count is &#123;&#123; count &#125;&#125;
  <span class="text-violet-500 dark:text-violet-400">&lt;/button&gt;</span>
<span class="text-violet-500 dark:text-violet-400">&lt;/template&gt;</span>`
</script>

<template>
  <section class="max-w-6xl mx-auto px-6 py-24 text-center">
    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-violet-100 dark:bg-violet-900/40 text-violet-700 dark:text-violet-300 text-sm font-medium mb-8">
      <span class="w-2 h-2 rounded-full bg-violet-500 animate-pulse"></span>
      Vue 3 + Tailwind CSS + TypeScript
    </div>

    <h1 class="text-5xl sm:text-6xl font-bold tracking-tight mb-6 bg-gradient-to-br from-gray-900 via-gray-700 to-gray-500 dark:from-white dark:via-gray-300 dark:to-gray-500 bg-clip-text text-transparent">
      Build beautiful apps<br class="hidden sm:block" /> at the speed of thought
    </h1>

    <p class="text-lg text-gray-500 dark:text-gray-400 max-w-2xl mx-auto mb-12 leading-relaxed">
      A minimal, modern starter template combining the power of Vue 3, the utility of Tailwind CSS,
      and the safety of TypeScript — ready to customize and ship.
    </p>

    <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-16">
      <button
        @click="count++"
        class="px-6 py-3 rounded-xl bg-violet-600 hover:bg-violet-500 text-white font-semibold text-sm shadow-lg shadow-violet-500/25 hover:shadow-violet-500/40 transition-all active:scale-95"
      >
        Count is {{ count }}
      </button>
      <a
        href="https://vuejs.org"
        target="_blank"
        class="px-6 py-3 rounded-xl border border-gray-200 dark:border-gray-700 hover:border-gray-300 dark:hover:border-gray-600 text-sm font-semibold hover:bg-gray-50 dark:hover:bg-gray-800/50 transition-all"
      >
        Read the docs →
      </a>
    </div>

    <div class="relative mx-auto max-w-3xl rounded-2xl overflow-hidden border border-gray-200 dark:border-gray-800 bg-gray-50 dark:bg-gray-900 shadow-2xl shadow-gray-200/50 dark:shadow-black/50">
      <div class="flex items-center gap-1.5 px-4 py-3 border-b border-gray-200 dark:border-gray-800">
        <span class="w-3 h-3 rounded-full bg-red-400"></span>
        <span class="w-3 h-3 rounded-full bg-yellow-400"></span>
        <span class="w-3 h-3 rounded-full bg-green-400"></span>
        <span class="ml-2 text-xs text-gray-400 font-mono">App.vue</span>
      </div>
      <pre class="text-left p-6 text-sm font-mono text-gray-700 dark:text-gray-300 overflow-x-auto leading-relaxed"><code v-html="codeSnippet"></code></pre>
    </div>
  </section>
</template>
