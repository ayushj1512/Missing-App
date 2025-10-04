<template>
  <div class="max-w-2xl mx-auto p-6 bg-white rounded-2xl shadow-xl border border-gray-100">
    <!-- Title -->
    <h1 class="text-2xl md:text-3xl font-bold text-center text-gray-800 mb-6">
      Add Vendor
    </h1>

    <form @submit.prevent="submitForm" class="space-y-6">

      <!-- Vendor Name -->
      <div>
        <label class="block text-gray-700 font-medium mb-2">Vendor Name</label>
        <input
          v-model="form.name"
          type="text"
          placeholder="Enter vendor name"
          required
          class="w-full border border-gray-300 rounded-lg px-4 py-2 text-gray-800 focus:ring-2 focus:ring-blue-500 focus:outline-none hover:border-gray-400 transition duration-150"
        />
      </div>

      <!-- Category Selection -->
      <div>
        <label class="block text-gray-700 font-medium mb-2">Select Category</label>
        <select
          v-model="form.category"
          required
          class="w-full border border-gray-300 rounded-lg px-4 py-2 text-gray-800 focus:ring-2 focus:ring-blue-500 focus:outline-none hover:border-gray-400 transition duration-150"
        >
          <option value="" disabled>Select category</option>
          <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <!-- Submit Button -->
      <div class="text-center">
        <button
          type="submit"
          class="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-8 py-2.5 rounded-lg shadow-md transition duration-200 transform hover:-translate-y-0.5"
        >
          Add Vendor
        </button>
      </div>
    </form>

    <!-- Success Message -->
    <transition name="fade">
      <div
        v-if="submitted"
        class="mt-6 p-4 bg-green-50 border-l-4 border-green-500 rounded-md"
      >
        <h2 class="font-semibold text-green-700 mb-1">Vendor Added Successfully ✅</h2>
        <p class="text-gray-700 text-sm">
          {{ form.name }} — <span class="italic">{{ form.category }}</span>
        </p>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

// Categories — you can modify or fetch dynamically later
const categories = [
  'Electronics',
  'Grocery',
  'Clothing',
  'Pharmaceutical',
  'Hardware',
  'Automobile',
  'Other'
]

const form = reactive({
  name: '',
  category: ''
})

const submitted = ref(false)

function submitForm() {
  if (!form.name || !form.category) {
    alert('Please fill all required fields.')
    return
  }

  console.log('Vendor Added:', { ...form })
  submitted.value = true

  // Optional reset after submission
  // form.name = ''
  // form.category = ''
}
</script>

<style scoped>
/* Fade-in animation for success message */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Responsive padding for small screens */
@media (max-width: 640px) {
  .max-w-2xl {
    padding: 1rem;
  }
}
</style>
