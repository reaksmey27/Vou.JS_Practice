<template>
  <Layout>
    <div class="max-w-md w-full bg-white border border-gray-200 rounded-lg p-8 text-center shadow-sm mx-auto">
      <h1 class="text-6xl font-extrabold text-indigo-600 mb-2">404</h1>
      <h2 class="text-xl font-semibold text-gray-900 mb-2">Page Not Found</h2>
      <p class="text-gray-600 text-sm mb-6">
        The route link you followed might be broken, or the view layer has been structurally modified.
      </p>
      <router-link to="/" class="inline-flex text-sm font-medium text-gray-600 hover:text-indigo-600 bg-gray-100 px-4 py-2 rounded transition-colors w-full justify-center">
        ← Back to Home
      </router-link>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/Layout.vue'
</script>