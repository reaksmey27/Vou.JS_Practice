<template>
  <Layout>
    <div class="text-center py-12">
      <h1 class="text-4xl font-bold text-gray-900">About Me</h1>
      <p class="mt-3 text-gray-600 max-w-md mx-auto">
        I am a frontend software developer focused on architecting decoupled codebases using modern component schemas, layout patterns, and programmatic routing matrices.
      </p>
      <router-link to="/" class="mt-6 inline-block text-sm font-semibold text-indigo-600 hover:text-indigo-500">
        ← Back to Home
      </router-link>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '@/components/Layout.vue'
</script>