<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['update-metrics'])

const rrInput = ref("Elden Ring")
const rrIsBusy = ref(false)
const rrLogs = ref([])
const rrStatus = reactive({ client: 'idle', server: 'idle', packet: 'none' })

const getTime = () => new Date().toLocaleTimeString('id-ID', { hour12: false, hour: '2-digit', minute:'2-digit', second:'2-digit', fractionalSecondDigits: 2 })
const delay = (ms) => new Promise(res => setTimeout(res, ms))

const addRRLog = (source, message) => {
    rrLogs.value.unshift({ time: getTime(), source, message })
}

const sendRequest = async () => {
    if(!rrInput.value || rrIsBusy.value) return
    rrIsBusy.value = true
    
    const msg = rrInput.value
    const startTime = performance.now()
    
    // 1. Client Mengirim Query
    rrStatus.client = 'Searching...'
    addRRLog('Steam Client', `Mencari game: "${msg}"`)
    await delay(400)
    
    // Animasi Paket Query ke Server
    rrStatus.client = 'Sending Query...'
    rrStatus.packet = 'to-server'
    await delay(800)
    rrStatus.packet = 'none'
    
    // 2. Server Menerima & Mencari di DB
    rrStatus.server = 'Querying DB...'
    addRRLog('Steam Server', `Menerima request pencarian "${msg}". Mencari di database...`)
    await delay(1000 + Math.random() * 600)
    
    // 3. Server Mengirim Daftar Game
    const responseData = `Ditemukan 3 game cocok dengan "${msg}"`
    rrStatus.server = 'Sending Results...'
    addRRLog('Steam Server', `Mengirim hasil pencarian ke client`)
    
    // Animasi Hasil ke Client
    rrStatus.packet = 'to-client'
    await delay(800)
    rrStatus.packet = 'none'
    
    const endTime = performance.now()
    const latency = Math.round(endTime - startTime)
    
    // Kirim metrik ke App.vue
    emit('update-metrics', latency)
    
    rrStatus.server = 'idle'
    rrStatus.client = 'Displayed'
    addRRLog('Steam Client', `Hasil Diterima (${latency}ms): ${responseData}`)
    
    await delay(1000)
    rrStatus.client = 'idle'
    rrIsBusy.value = false
}
</script>

<template>
  <section class="bg-slate-900 rounded-xl shadow-lg border border-slate-800 overflow-hidden flex flex-col">
      <div class="bg-red-950/40 text-white p-4 border-b border-red-900/30">
          <h2 class="text-lg font-bold"><i class="fab fa-steam mr-2 text-red-500"></i> Request-Response: Skenario Steam Search</h2>
          <p class="text-[11px] text-slate-400 mt-1 italic">Interaksi sinkron: Aplikasi Steam harus menunggu data dari database pusat sebelum bisa menampilkan hasil ke user.</p>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-950 p-6 rounded-lg border border-slate-800 relative min-h-[140px]">
              <!-- Entitas Client -->
              <div :class="rrStatus.client === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 w-28 z-10">
                  <i class="fas fa-laptop text-3xl text-red-500 mb-2"></i>
                  <span class="font-bold text-xs text-slate-200">Steam Client</span>
                  <span class="text-[10px] text-red-400 font-semibold mt-1 truncate w-full text-center">{{ rrStatus.client }}</span>
              </div>

              <!-- Jaringan & Paket -->
              <div class="flex flex-col items-center flex-grow relative px-4 mx-2">
                  <div class="w-full h-1 bg-slate-800 rounded relative overflow-hidden"></div>
                  
                  <!-- Animasi Paket Data -->
                  <div v-if="rrStatus.packet === 'to-server'" class="packet-to-server absolute top-[-10px]">
                      <i class="fas fa-search text-red-500 drop-shadow-[0_0_5px_rgba(239,68,68,0.8)]"></i>
                  </div>
                  <div v-if="rrStatus.packet === 'to-client'" class="packet-to-client absolute top-[-10px]">
                      <i class="fas fa-list text-green-500 drop-shadow-[0_0_5px_rgba(34,197,94,0.8)]"></i>
                  </div>

                  <span class="text-[10px] text-slate-500 mt-4 font-mono uppercase tracking-widest">
                      Global Network
                  </span>
              </div>

              <!-- Entitas Server -->
              <div :class="rrStatus.server === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 w-28 z-10">
                  <i class="fas fa-database text-3xl text-red-500 mb-2"></i>
                  <span class="font-bold text-xs text-slate-200">Steam DB</span>
                  <span class="text-[10px] text-red-400 font-semibold mt-1 truncate w-full text-center">{{ rrStatus.server }}</span>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-6">
              <label class="block text-sm font-semibold text-slate-400 mb-2 italic">Cari Game di Toko</label>
              <div class="flex gap-2">
                  <input v-model="rrInput" @keyup.enter="sendRequest" :disabled="rrIsBusy" type="text" placeholder="Masukkan nama game..." class="flex-grow px-4 py-2 border border-slate-700 rounded-lg focus:ring-2 focus:ring-red-500 outline-none bg-slate-950 text-white disabled:bg-slate-900">
                  <button @click="sendRequest" :disabled="rrIsBusy" class="bg-red-600 hover:bg-red-700 text-white px-6 py-2 rounded-lg font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed shadow-lg shadow-red-900/20">
                      Search
                  </button>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-xs font-semibold text-slate-400 mb-2 uppercase tracking-tight">Steam Network Logs</h3>
              <div class="bg-black text-red-400 font-mono text-[11px] p-3 rounded-lg h-40 overflow-y-auto log-container border border-slate-800">
                  <div v-if="rrLogs.length === 0" class="text-slate-700 italic">Menunggu input pencarian...</div>
                  <div v-for="(log, idx) in rrLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-600 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Steam Client' ? 'text-red-500' : 'text-blue-400 font-bold'" class="shrink-0 w-[95px]">[{{ log.source }}]</span> 
                      <span class="text-slate-300 break-all">{{ log.message }}</span>
                  </div>
              </div>
          </div>
      </div>
  </section>
</template>

<style scoped>
.node-active {
    box-shadow: 0 0 20px rgba(239, 68, 68, 0.3);
    transform: scale(1.02);
}
.packet-to-server {
    animation: moveRight 0.8s linear forwards;
}
.packet-to-client {
    animation: moveLeft 0.8s linear forwards;
}

@keyframes moveRight {
    0% { left: 0; opacity: 0; }
    20% { opacity: 1; }
    80% { opacity: 1; }
    100% { left: 100%; opacity: 0; }
}
@keyframes moveLeft {
    0% { right: 0; opacity: 0; }
    20% { opacity: 1; }
    80% { opacity: 1; }
    100% { right: 100%; opacity: 0; }
}

.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #0f172a; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #ef4444; }
</style>