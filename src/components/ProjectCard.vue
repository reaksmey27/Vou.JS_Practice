<template>
  <div
    class="bg-white rounded-lg border border-gray-200 shadow-sm overflow-hidden flex flex-col justify-between"
  >
    <div>
      <img
        :src="image"
        :alt="title"
        class="w-full h-48 object-cover bg-gray-100 border-b border-gray-200"
      />

      <div class="p-6">
        <h2 class="text-xl font-semibold text-gray-900">
          {{ title }}
        </h2>

        <div class="mt-2 text-gray-600 text-sm">
          <slot />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from "vue";

defineProps({
  id: {
    type: Number,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  image: {
    type: String,
    required: true,
  },
});
</script>
