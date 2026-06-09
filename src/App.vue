<!-- <script setup lang="ts">
import HomePage from '@modules/landing/pages/HomePage.vue'
import PricingPage from '@modules/landing/pages/PricingPage.vue'
import FeuturesPage from '@modules/landing/pages/FeuturesPage.vue'
import ContactPage from '@modules/landing/pages/ContactPage.vue'

</script> -->
<!-- 
<template>
    <nav>

        <RouterLink to="/">Home</RouterLink>

        <RouterLink to="/Feutures">Feutures</RouterLink>

        <RouterLink to="/pricing">Pricing</RouterLink>

        <RouterLink to="/contact">Contact</RouterLink>

    </nav>
    <main class="bg-slate-100">
        <RouterView />
    </main>
</template>
 -->

 <template>
  <div class="flex flex-col h-screen">
    <!-- Header -->
    <header class="flex items-center h-14 px-4 border-b border-gray-300 sm:h-16 md:px-6 lg:px-8">
      <div>
        <a class="flex items-center gap-2 font-semibold" href="#">
          <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="40" height="40" />
        </a>
      </div>
      <nav class="ml-auto space-x-4 flex items-center h-10 sm:space-x-6">
        
        <RouterLink :to="{ name: 'home'}"> Home </RouterLink>
        <RouterLink to="/Feutures">Feutures </RouterLink>

        <RouterLink :to="'/Pricing'"> Pricing </RouterLink>

        <RouterLink to="/Contact">Contact  </RouterLink>
        <RouterLink to="/auth">  ddd</RouterLink>
      </nav>
    </header>
    <!-- Fin Header -->

    <!-- Main -->
    <main class="flex-1 flex items-center justify-center">
      <RouterView />
    </main>
    <!-- Fin Main -->

    <!-- Footer -->
    <footer class="flex items-center h-14 px-4 border-t border-gray-300 sm:h-16 md:px-6 lg:px-8">
      <p class="flex-1 text-sm text-gray-500 text-center">
        © {{ new Date().getFullYear() }} Acme Corporation. Derechos reservados
      </p>
    </footer>
    <!-- Fin Footer -->
  </div>
</template>