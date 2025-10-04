<template>
  <div class="flex flex-col min-h-screen bg-gray-50 text-gray-900 font-sans">

    <!-- Header -->
    <Header />

    <!-- Page Content -->
    <NuxtPage/>

    <!-- Footer -->
    <Footer />

  </div>
</template>

<script setup>
import Header from '@/components/Header.vue'
import Footer from '@/components/Footer.vue'
</script>

<style scoped>
/* Ensure full height for flex container */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
}
</style>
