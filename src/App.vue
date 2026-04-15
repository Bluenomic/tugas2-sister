<script setup>
import { ref, computed } from 'vue'
import SystemMetrics from './components/SystemMetrics.vue'
import RequestResponse from './components/RequestResponse.vue'
import PublishSubscribe from './components/PublishSubscribe.vue'

// --- Global Metrics State ---
const rrCompleted = ref(0)
const rrTotalLatency = ref(0)
const avgLatency = computed(() => rrCompleted.value === 0 ? 0 : rrTotalLatency.value / rrCompleted.value)

const psPublishedCount = ref(0)
const psDeliveredCount = ref(0)

// Event Handlers
const handleRRUpdate = (latency) => {
  rrTotalLatency.value += latency
  rrCompleted.value++
}

const handlePSUpdate = (published, delivered) => {
  psPublishedCount.value += published
  psDeliveredCount.value += delivered
}
</script>

<template>
  <div class="container mx-auto p-4 md:p-8 max-w-[1400px]">
    <header class="mb-8 text-center">
      <h1 class="text-3xl md:text-4xl font-bold text-slate-800 mb-2">
        <i class="fas fa-network-wired text-blue-600 mr-2"></i> Simulasi Sistem Terdistribusi
      </h1>
      <p class="text-slate-600">Model Komunikasi: Request-Response vs Publish-Subscribe</p>
    </header>

    <SystemMetrics 
      :avgLatency="avgLatency" 
      :rrCompleted="rrCompleted" 
      :psPublishedCount="psPublishedCount" 
      :psDeliveredCount="psDeliveredCount" 
    />

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <RequestResponse @update-metrics="handleRRUpdate" />
      <PublishSubscribe @update-metrics="handlePSUpdate" />
    </div>
  </div>
</template>