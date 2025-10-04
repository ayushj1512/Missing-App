<template>
  <div class="bg-white shadow-lg rounded-xl p-6 max-w-4xl mx-auto">
    <h2 class="text-2xl md:text-3xl font-bold text-gray-800 text-center mb-6">
      📊 Vendor Missing Dashboard
    </h2>

    <!-- Filter Controls -->
    <div class="flex flex-wrap justify-between items-center mb-4 gap-3">
      <div class="flex gap-2 items-center">
        <span class="font-medium text-gray-700">View Last:</span>
        <select v-model="selectedRange" class="border border-gray-300 rounded-lg px-3 py-1 focus:ring-2 focus:ring-blue-500 focus:outline-none">
          <option v-for="r in ranges" :key="r" :value="r">{{ r }} Days</option>
        </select>
      </div>

      <div class="flex gap-2 items-center">
        <span class="font-medium text-gray-700">Day:</span>
        <select v-model="selectedDay" class="border border-gray-300 rounded-lg px-3 py-1 focus:ring-2 focus:ring-blue-500 focus:outline-none">
          <option v-for="d in dayOptions" :key="d" :value="d">Day {{ d }}</option>
        </select>
      </div>
    </div>

    <!-- Line Chart -->
    <LineChart
      :chart-data="chartData"
      :chart-options="chartOptions"
      class="rounded-xl"
    />

    <!-- Optional Info -->
    <div class="mt-4 text-gray-600 text-sm text-center">
      Showing last {{ selectedRange }} days for Day {{ selectedDay }} missing quantities
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  PointElement,
  LinearScale,
  CategoryScale,
} from 'chart.js'
import { Line as LineChart } from 'vue-chartjs'

// Register chart.js components
ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, LinearScale, CategoryScale)

// Props: initial data and day options
const props = defineProps({
  initialData: {
    type: Array,
    required: true
  },
  dayOptions: {
    type: Array,
    default: () => [10, 15, 21, 30]
  },
  vendorName: {
    type: String,
    default: 'Vendor'
  }
})

// Ranges
const ranges = [7, 15, 30, 60, 90]
const selectedRange = ref(7)
const selectedDay = ref(props.dayOptions[0])

// Compute filtered data
const filteredData = computed(() => {
  const sliced = props.initialData.slice(-selectedRange.value)
  return sliced.map(item => ({
    date: item.date,
    value: item[selectedDay.value] || 0
  }))
})

// Chart Data
const chartData = computed(() => ({
  labels: filteredData.value.map(d => d.date),
  datasets: [
    {
      label: `${props.vendorName} - Day ${selectedDay.value} Missing`,
      data: filteredData.value.map(d => d.value),
      fill: false,
      borderColor: '#2563EB', // Blue
      backgroundColor: '#2563EB',
      tension: 0.2,
      pointRadius: 5,
      pointHoverRadius: 7,
    }
  ]
}))

// Chart Options
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { position: 'top', labels: { font: { size: 14 } } },
    tooltip: { mode: 'index', intersect: false },
    title: { display: true, text: props.vendorName }
  },
  scales: {
    x: { title: { display: true, text: 'Date', font: { size: 14 } } },
    y: { title: { display: true, text: 'Missing Quantity', font: { size: 14 } }, beginAtZero: true }
  }
}

// Watch changes
watch([selectedRange, selectedDay], () => {
  // Re-computed automatically
})
</script>

<style scoped>
/* Optional: add shadow for chart */
.LineChart {
  min-height: 300px;
}
</style>
