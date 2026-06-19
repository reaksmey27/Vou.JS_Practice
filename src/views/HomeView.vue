<template>
  <Layout>
    <div class="text-center py-12 border-b border-gray-200">
      <h1 class="text-4xl font-bold text-gray-900">Welcome to My Portfolio</h1>
      <p class="mt-3 text-gray-600 max-w-md mx-auto">
        This is a clean single-page application engineered with Vue 3
        composition style, modern layout slots, and explicit custom components.
      </p>
      <router-link
        to="/projects"
        class="mt-6 inline-block px-5 py-2.5 bg-indigo-600 text-white font-medium rounded shadow hover:bg-indigo-700 transition-colors"
      >
        View All Projects
      </router-link>
    </div>

    <div class="mt-12">
      <h2 class="text-2xl font-bold text-gray-900 mb-6 text-center">
        Featured Work
      </h2>

      <div class="grid md:grid-cols-2 gap-6 max-w-3xl mx-auto">
        <div
          v-for="project in projects"
          :key="project.id"
          class="bg-white border border-gray-200 rounded-lg p-5 shadow-sm"
        >
          <img
            :src="project.image"
            :alt="project.title"
            class="w-full h-32 object-cover rounded mb-4"
          />
          <h3 class="font-bold text-lg text-gray-900">{{ project.title }}</h3>
          <p class="text-sm text-gray-600 mt-1 line-clamp-2">
            {{ project.description }}
          </p>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from "@/components/Layout.vue";
import projects from "@/data/projects.js";
</script>
