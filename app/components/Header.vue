<template>
  <header class="bg-white shadow-md w-full sticky top-0 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center h-16">

      <!-- Hamburger button -->
      <button @click="drawerOpen = true" class="text-black focus:outline-none p-2">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none"
             viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"/>
        </svg>
      </button>

      <!-- Center Title -->
      <div class="flex-1 flex justify-center">
        <span class="text-black font-bold text-xl sm:text-2xl md:text-3xl truncate">
          SSS Missing App
        </span>
      </div>

      <!-- Right Spacer -->
      <div class="w-6"></div>
    </div>

    <!-- Drawer -->
    <transition name="slide">
      <div v-if="drawerOpen" class="fixed inset-y-0 left-0 z-50 flex">
        <!-- Drawer Panel -->
        <div class="relative bg-white w-64 max-w-xs h-full shadow-2xl p-6 border-r border-gray-200">
          <div class="flex justify-between items-center mb-6">
            <h2 class="text-xl font-bold">Menu</h2>
            <button @click="drawerOpen = false" class="text-black focus:outline-none p-1">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none"
                   viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M6 18L18 6M6 6l12 12"/>
              </svg>
            </button>
          </div>

          <!-- Drawer Buttons -->
          <ul class="space-y-4">
            <li>
              <button class="w-full text-left font-medium text-gray-800 hover:text-blue-600 hover:bg-gray-100 rounded-lg px-3 py-2 transition"
                      @click="drawerOpen = false">Dashboard</button>
            </li>
            <li>
              <button class="w-full text-left font-medium text-gray-800 hover:text-blue-600 hover:bg-gray-100 rounded-lg px-3 py-2 transition"
                      @click="drawerOpen = false">Add Missing</button>
            </li>
            <li>
              <button class="w-full text-left font-medium text-gray-800 hover:text-blue-600 hover:bg-gray-100 rounded-lg px-3 py-2 transition"
                      @click="drawerOpen = false">Settings</button>
            </li>
          </ul>
        </div>

        <!-- Overlay to close drawer -->
        <div class="flex-1" @click="drawerOpen = false"></div>
      </div>
    </transition>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const drawerOpen = ref(false)
</script>

<style scoped>
.slide-enter-active, .slide-leave-active {
  transition: transform 0.3s ease;
}
.slide-enter-from { transform: translateX(-100%); }
.slide-enter-to { transform: translateX(0); }
.slide-leave-from { transform: translateX(0); }
.slide-leave-to { transform: translateX(-100%); }

header {
  position: sticky;
  top: 0;
  z-index: 50;
}
</style>
