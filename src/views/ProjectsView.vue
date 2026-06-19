<template>
  <Layout>
    <div class="w-full">
      <div class="mb-6">
        <h1 class="text-3xl font-bold text-gray-900">My Projects</h1>
      </div>

      <div class="grid md:grid-cols-2 gap-6 w-full">
        <ProjectCard
          v-for="project in projects"
          :key="project.id"
          :id="project.id"
          :title="project.title"
          :image="project.image">
          <p>{{ project.description }}</p>
        </ProjectCard>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from "@/components/Layout.vue";
import ProjectCard from "@/components/ProjectCard.vue";
import projects from "@/data/projects.js";
</script>
