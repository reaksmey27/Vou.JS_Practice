<template>
  <header class="flex items-center justify-between p-4 md:p-6 bg-white border-b border-gray-200 shadow-sm">
    <div class="text-xl font-bold text-indigo-600">
      Portfolio
    </div>
    
    <nav class="flex space-x-4 font-medium text-gray-600">
      <router-link to="/" exact-active-class="text-indigo-600 font-bold" class="hover:text-indigo-500">
        Home
      </router-link>
      <router-link to="/about" exact-active-class="text-indigo-600 font-bold" class="hover:text-indigo-500">
        About
      </router-link>
      <router-link to="/projects" active-class="text-indigo-600 font-bold" class="hover:text-indigo-500">
        Projects
      </router-link>
    </nav>
    
  </header>
</template>