<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['update-metrics'])

const psInputTopic = ref("Berita")
const psInputMsg = ref("Pembaruan sistem v2.0 rilis")
const psIsBusy = ref(false)
const psLogs = ref([])
const psStatus = reactive({ publisher: 'idle', broker: 'idle' })

let subIdCounter = 1
const newSubTopic = ref("Berita")
const psSubscribers = ref([
    { id: subIdCounter++, topic: 'Berita', status: 'idle', messages: 0 },
    { id: subIdCounter++, topic: 'Sistem', status: 'idle', messages: 0 }
])

const getTime = () => new Date().toLocaleTimeString('id-ID', { hour12: false, hour: '2-digit', minute:'2-digit', second:'2-digit', fractionalSecondDigits: 2 })
const delay = (ms) => new Promise(res => setTimeout(res, ms))

const addPSLog = (source, message) => {
    psLogs.value.unshift({ time: getTime(), source, message })
}

const addSubscriber = () => {
    if(psSubscribers.value.length >= 4) return
    psSubscribers.value.push({
        id: subIdCounter++,
        topic: newSubTopic.value,
        status: 'idle',
        messages: 0
    })
}

const removeSubscriber = (id) => {
    psSubscribers.value = psSubscribers.value.filter(s => s.id !== id)
}

const publishMessage = async () => {
    if(!psInputMsg.value || psIsBusy.value) return
    psIsBusy.value = true

    const topic = psInputTopic.value
    const msg = psInputMsg.value

    psStatus.publisher = 'publishing'
    addPSLog('Publisher', `Publishing ke [${topic}]: "${msg}"`)
    
    emit('update-metrics', 1, 0)
    await delay(400)
    psStatus.publisher = 'idle'

    psStatus.broker = 'routing'
    addPSLog('Broker', `Menerima pesan, routing topologi [${topic}]...`)
    await delay(500)
    psStatus.broker = 'idle'

    let matchesFound = 0
    psSubscribers.value.forEach(sub => {
        if (sub.topic === topic) {
            matchesFound++
            setTimeout(() => {
                sub.status = 'receiving'
                addPSLog(`Sub #${sub.id}`, `Diterima: "${msg}"`)
                sub.messages++
                
                // Emit +1 Delivered secara asinkron
                emit('update-metrics', 0, 1)
                
                setTimeout(() => { sub.status = 'idle' }, 600)
            }, 200 + Math.random() * 400) 
        }
    })

    if(matchesFound === 0) {
        addPSLog('Broker', `Warning: Tidak ada subscriber aktif untuk topik [${topic}]`)
    }

    psIsBusy.value = false
}
</script>

<template>
  <section class="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">
      <div class="bg-slate-800 text-white p-4 border-b">
          <h2 class="text-lg font-bold"><i class="fas fa-broadcast-tower mr-2"></i> Model Publish-Subscribe</h2>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-50 p-4 rounded-lg border relative overflow-x-auto min-h-[160px]">
              
              <div :class="psStatus.publisher === 'idle' ? 'node-idle border-purple-300' : 'node-active border-purple-500 bg-purple-100'" 
                   class="flex flex-col items-center p-3 border-2 rounded-xl bg-white min-w-[80px] z-10">
                  <i class="fas fa-bullhorn text-2xl text-purple-600 mb-1"></i>
                  <span class="font-bold text-xs">Publisher</span>
              </div>

              <div class="flex-grow h-1 bg-slate-300 mx-2 relative z-0">
                   <div v-if="psStatus.publisher !== 'idle'" class="absolute h-full bg-purple-500 w-full animate-pulse"></div>
              </div>

              <div :class="psStatus.broker === 'idle' ? 'node-idle border-orange-300' : 'node-active border-orange-500 bg-orange-100'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-white min-w-[90px] z-10">
                  <i class="fas fa-satellite-dish text-3xl text-orange-500 mb-1"></i>
                  <span class="font-bold text-xs">Broker</span>
                  <span class="text-[10px] bg-slate-200 px-2 rounded mt-1">Topic Manager</span>
              </div>

              <div class="flex-grow mx-2 relative z-0 h-full flex flex-col justify-center">
                   <div v-if="psStatus.broker !== 'idle'" class="h-1 bg-orange-500 w-full animate-pulse"></div>
                   <div v-else class="h-1 bg-slate-300 w-full"></div>
              </div>

              <div class="flex flex-col gap-2 z-10">
                  <div v-for="sub in psSubscribers" :key="sub.id" 
                       :class="sub.status === 'idle' ? 'border-teal-300' : 'border-teal-500 bg-teal-100 node-active'"
                       class="flex flex-col items-center p-2 border-2 rounded-lg bg-white w-24 relative group">
                      <button @click="removeSubscriber(sub.id)" class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-5 h-5 flex items-center justify-center text-[10px] opacity-0 group-hover:opacity-100 transition-opacity">
                          <i class="fas fa-times"></i>
                      </button>
                      <i class="fas fa-laptop-code text-teal-600 mb-1"></i>
                      <span class="font-bold text-[10px]">Sub #{{ sub.id }}</span>
                      <span class="text-[9px] bg-teal-50 text-teal-800 px-1 border border-teal-200 rounded truncate max-w-full">Topik: {{ sub.topic }}</span>
                  </div>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-4 bg-slate-50 p-3 rounded-lg border">
              <div class="flex justify-between items-center mb-2">
                  <label class="block text-sm font-semibold text-slate-700">Manajemen Subscriber</label>
                  <span class="text-xs text-slate-500">{{ psSubscribers.length }} Subs Aktif</span>
              </div>
              <div class="flex gap-2 mb-4">
                  <select v-model="newSubTopic" class="px-2 py-1 text-sm border rounded bg-white text-slate-900">
                      <option value="Berita">Topik: Berita</option>
                      <option value="Sistem">Topik: Sistem</option>
                      <option value="Peringatan">Topik: Peringatan</option>
                  </select>
                  <button @click="addSubscriber" :disabled="psSubscribers.length >= 4" class="bg-teal-600 hover:bg-teal-700 text-white px-3 py-1 text-sm rounded transition-colors disabled:opacity-50">
                      <i class="fas fa-plus mr-1"></i> Add Sub
                  </button>
              </div>
              
              <label class="block text-sm font-semibold text-slate-700 mb-2">Publish Pesan</label>
              <div class="flex flex-col sm:flex-row gap-2">
                  <select v-model="psInputTopic" class="flex-shrink-0 px-3 py-2 border rounded-lg bg-white text-slate-900 outline-none focus:ring-2 focus:ring-purple-500">
                      <option value="Berita">Berita</option>
                      <option value="Sistem">Sistem</option>
                      <option value="Peringatan">Peringatan</option>
                  </select>
                  <input v-model="psInputMsg" @keyup.enter="publishMessage" :disabled="psIsBusy" type="text" placeholder="Isi pesan..." class="flex-grow min-w-0 px-4 py-2 border rounded-lg focus:ring-2 focus:ring-purple-500 outline-none bg-white text-slate-900 disabled:bg-slate-100">
                  <button @click="publishMessage" :disabled="psIsBusy || !psInputMsg" class="flex-shrink-0 bg-purple-600 hover:bg-purple-700 text-white px-5 py-2 rounded-lg font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed">
                      Publish
                  </button>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-sm font-semibold text-slate-700 mb-2">Broker & Subs Logs</h3>
              <div class="bg-slate-900 text-orange-400 font-mono text-[11px] p-3 rounded-lg h-32 overflow-y-auto log-container">
                  <div v-if="psLogs.length === 0" class="text-slate-500 italic">Menunggu publikasi...</div>
                  <div v-for="(log, idx) in psLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-500 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Publisher' ? 'text-purple-400' : (log.source === 'Broker' ? 'text-orange-400' : 'text-teal-400 font-bold')" class="shrink-0 w-[85px]">[{{ log.source }}]</span> 
                      <span class="text-white break-all">{{ log.message }}</span>
                  </div>
              </div>
          </div>
      </div>
  </section>
</template>

<style scoped>
.node-active {
    box-shadow: 0 0 15px rgba(168, 85, 247, 0.5);
    transform: scale(1.02);
    transition: all 0.3s ease;
}
.node-idle {
    transition: all 0.3s ease;
}
.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
</style>