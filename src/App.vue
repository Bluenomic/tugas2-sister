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
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-2">
        <i class="fas fa-network-wired text-red-500 mr-2"></i> Simulasi Sistem Terdistribusi
      </h1>
      <p class="text-slate-400 max-w-2xl mx-auto">
        Membandingkan Model Komunikasi <strong>Request-Response</strong> (Steam Game Search) 
        vs <strong>Publish-Subscribe</strong> (Notifikasi YouTube) dalam skenario dunia nyata.
      </p>
    </header>

    <SystemMetrics 
      :avgLatency="avgLatency" 
      :rrCompleted="rrCompleted" 
      :psPublishedCount="psPublishedCount" 
      :psDeliveredCount="psDeliveredCount" 
    />

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-8">
      <RequestResponse @update-metrics="handleRRUpdate" />
      <PublishSubscribe @update-metrics="handlePSUpdate" />
    </div>

    <!-- Analisis Perbandingan Section -->
    <section class="bg-slate-900 rounded-xl shadow-lg border border-slate-800 p-6">
      <h2 class="text-xl font-bold text-white mb-4 flex items-center">
        <i class="fas fa-chart-line text-red-500 mr-2"></i> Analisis Perbandingan
      </h2>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-sm">
        <div class="bg-slate-950 p-4 rounded-lg border border-slate-800">
          <h3 class="font-bold text-red-400 mb-2">Karakteristik Request-Response</h3>
          <ul class="list-disc list-inside text-slate-400 space-y-1">
            <li><strong>Tightly Coupled:</strong> Steam Client harus mengetahui endpoint API Server Steam untuk mencari data.</li>
            <li><strong>Synchronous/Blocking:</strong> User harus menunggu server merespon sebelum hasil pencarian ditampilkan.</li>
            <li><strong>Reliability:</strong> Sangat baik untuk mendapatkan data spesifik secara instan dari database pusat.</li>
          </ul>
        </div>
        <div class="bg-slate-950 p-4 rounded-lg border border-slate-800">
          <h3 class="font-bold text-red-400 mb-2">Karakteristik Publish-Subscribe</h3>
          <ul class="list-disc list-inside text-slate-400 space-y-1">
            <li><strong>Decoupled:</strong> Content Creator tidak perlu tahu siapa saja yang sedang online untuk menerima notifikasi.</li>
            <li><strong>Asynchronous:</strong> Creator mengunggah video sekali, sistem YouTube menangani distribusi pesan secara mandiri.</li>
            <li><strong>Scalability:</strong> Sangat efisien untuk mengirimkan notifikasi video ke jutaan subscriber sekaligus.</li>
          </ul>
        </div>
      </div>
      <div class="mt-4 p-3 bg-red-950/20 border border-red-900/30 rounded text-slate-300 text-sm italic">
        <strong>Kesimpulan:</strong> Model Request-Response lebih cocok untuk alur kerja yang membutuhkan konfirmasi instan, 
        sedangkan Publish-Subscribe unggul dalam penyebaran informasi ke banyak entitas secara efisien.
      </div>
    </section>
  </div>
</template>