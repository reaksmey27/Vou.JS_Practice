<template>
  <div class="min-h-screen bg-gray-50 text-gray-800 flex flex-col">
    <TheNavbar />
    
    <main class="grow max-w-4xl w-full mx-auto p-6 flex flex-col justify-center">
      <slot></slot>
    </main>
    
    <footer class="p-4 bg-white border-t border-gray-200 text-center text-xs text-gray-400">
      &copy; 2026 Developer Portfolio SPA
    </footer>
  </div>
</template>

<script setup>
import TheNavbar from './TheNavbar.vue'
</script>