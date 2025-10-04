<template>
  <div class="max-w-3xl mx-auto p-6 bg-white rounded-xl shadow-xl border border-gray-200">
    <!-- Title -->
    <h1 class="text-2xl md:text-3xl font-bold text-center text-gray-800 mb-6">
      Add Missing Entry
    </h1>

    <form @submit.prevent="submitForm" class="space-y-6">

      <!-- Vendor Selection -->
      <div class="flex flex-col">
        <label class="text-gray-700 font-medium mb-2">Select Vendor</label>
        <select
          v-model="form.vendor"
          required
          class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none transition duration-150 hover:border-gray-400"
        >
          <option value="" disabled>Select a vendor</option>
          <option v-for="v in vendors" :key="v.id" :value="v.name">{{ v.name }}</option>
        </select>
      </div>

      <!-- Date Picker -->
      <div class="flex flex-col">
        <label class="text-gray-700 font-medium mb-2">Select Date</label>
        <input 
          type="date" 
          v-model="form.date"
          :max="today"
          required
          class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none transition duration-150 hover:border-gray-400"
        />
      </div>

      <!-- Missing Days Checkboxes -->
      <div class="flex flex-col">
        <span class="text-gray-700 font-medium mb-2">Select Missing Days</span>
        <div class="flex flex-wrap gap-4">
          <label v-for="day in days" :key="day" class="inline-flex items-center space-x-2 cursor-pointer">
            <input
              type="checkbox"
              :value="day"
              v-model="form.selectedDays"
              class="text-blue-600 focus:ring-2 focus:ring-blue-500 h-5 w-5"
            />
            <span class="text-gray-700 font-medium">Day {{ day }}</span>
          </label>
        </div>
      </div>

      <!-- Input Fields for Selected Days -->
      <div v-if="form.selectedDays.length" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div v-for="day in form.selectedDays" :key="day" class="flex flex-col">
          <label class="text-gray-700 font-medium mb-1">Missing Quantity for Day {{ day }}</label>
          <input
            type="number"
            min="0"
            v-model.number="form.quantities[day]"
            placeholder="Enter missing quantity"
            required
            class="border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none transition duration-150 hover:border-gray-400"
          />
        </div>
      </div>

      <!-- Submit Button -->
      <div class="text-center">
        <button
          type="submit"
          class="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-6 py-2 rounded-lg shadow-lg transition duration-200 transform hover:-translate-y-0.5"
        >
          Submit
        </button>
      </div>

    </form>

    <!-- Submitted Data Preview -->
    <div v-if="submitted" class="mt-6 p-4 bg-green-50 border-l-4 border-green-400 rounded-md">
      <h2 class="font-semibold text-green-700 mb-2">Submitted Data</h2>
      <pre class="text-gray-700 overflow-x-auto">{{ JSON.stringify(form, null, 2) }}</pre>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

// Vendors
const vendors = [
  { id: 1, name: 'Vendor A' },
  { id: 2, name: 'Vendor B' },
  { id: 3, name: 'Vendor C' }
]

// Missing day options
const days = [10, 15, 21, 30]

// Today's date for default and max date
const today = new Date().toISOString().split('T')[0]

// Reactive form state
const form = reactive({
  vendor: '',
  date: today,
  selectedDays: [],
  quantities: {
    10: 0,
    15: 0,
    21: 0,
    30: 0
  }
})

const submitted = ref(false)

// Submit handler
function submitForm() {
  if (!form.vendor || !form.date || !form.selectedDays.length) {
    alert('Please fill all required fields.')
    return
  }

  const invalid = form.selectedDays.some(day => form.quantities[day] < 0)
  if (invalid) {
    alert('Quantities cannot be negative.')
    return
  }

  console.log('Form submitted:', JSON.parse(JSON.stringify(form)))
  submitted.value = true
}
</script>

<style scoped>
/* Smooth shadows for cards and hover transitions are handled via Tailwind classes */

/* Mobile optimization tweaks */
@media (max-width: 640px) {
  form {
    padding: 0 1rem;
  }
}
</style>
