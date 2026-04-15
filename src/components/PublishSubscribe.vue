<script setup>
import { ref, reactive, computed } from 'vue'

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
    if(psSubscribers.value.length >= 4 || !newSubTopic.value) return
    psSubscribers.value.push({
        id: subIdCounter++,
        topic: newSubTopic.value,
        status: 'idle',
        messages: 0
    })
    // Otomatis muncul di baris Publish Pesan
    psInputTopic.value = newSubTopic.value
}

const removeSubscriber = (id) => {
    psSubscribers.value = psSubscribers.value.filter(s => s.id !== id)
}

const availableTopics = computed(() => {
    const topics = psSubscribers.value.map(s => s.topic)
    return [...new Set(topics)]
})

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
  <section class="bg-slate-900 rounded-xl shadow-lg border border-slate-800 overflow-hidden flex flex-col">
      <div class="bg-red-950/40 text-white p-4 border-b border-red-900/30">
          <h2 class="text-lg font-bold"><i class="fas fa-broadcast-tower mr-2 text-red-500"></i> Model Publish-Subscribe</h2>
      </div>
      
      <div class="p-6 flex-grow flex flex-col">
          <!-- Visualisasi -->
          <div class="flex items-center justify-between mb-8 bg-slate-950 p-4 rounded-lg border border-slate-800 relative overflow-x-auto min-h-[160px]">
              
              <div :class="psStatus.publisher === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-3 border-2 rounded-xl bg-slate-900 min-w-[80px] z-10">
                  <i class="fas fa-bullhorn text-2xl text-red-500 mb-1"></i>
                  <span class="font-bold text-[10px] text-slate-300">Publisher</span>
              </div>

              <div class="flex-grow h-1 bg-slate-800 mx-2 relative z-0">
                   <div v-if="psStatus.publisher !== 'idle'" class="absolute h-full bg-red-500 w-full animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.5)]"></div>
              </div>

              <div :class="psStatus.broker === 'idle' ? 'node-idle border-slate-700' : 'node-active border-red-500 bg-red-950/30'" 
                   class="flex flex-col items-center p-4 border-2 rounded-xl bg-slate-900 min-w-[90px] z-10">
                  <i class="fas fa-satellite-dish text-3xl text-red-400 mb-1"></i>
                  <span class="font-bold text-[10px] text-slate-300">Broker</span>
                  <span class="text-[9px] bg-slate-800 text-red-400 px-2 rounded mt-1 border border-red-900/30">Topic Manager</span>
              </div>

              <div class="flex-grow mx-2 relative z-0 h-full flex flex-col justify-center">
                   <div v-if="psStatus.broker !== 'idle'" class="h-1 bg-red-400 w-full animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.5)]"></div>
                   <div v-else class="h-1 bg-slate-800 w-full"></div>
              </div>

              <div class="flex flex-col gap-2 z-10">
                  <div v-for="sub in psSubscribers" :key="sub.id" 
                       :class="sub.status === 'idle' ? 'border-slate-700' : 'border-red-500 bg-red-950/30 node-active'"
                       class="flex flex-col items-center p-2 border-2 rounded-lg bg-slate-900 w-24 relative group">
                      <button @click="removeSubscriber(sub.id)" class="absolute -top-2 -right-2 bg-red-600 text-white rounded-full w-5 h-5 flex items-center justify-center text-[10px] opacity-0 group-hover:opacity-100 transition-opacity">
                          <i class="fas fa-times"></i>
                      </button>
                      <i class="fas fa-laptop-code text-red-400 mb-1"></i>
                      <span class="font-bold text-[10px] text-slate-300">Sub #{{ sub.id }}</span>
                      <span class="text-[9px] bg-slate-950 text-slate-400 px-1 border border-slate-800 rounded truncate max-w-full">{{ sub.topic }}</span>
                  </div>
              </div>
          </div>

          <!-- Kontrol -->
          <div class="mb-4 bg-slate-950 p-3 rounded-lg border border-slate-800">
              <div class="flex justify-between items-center mb-2">
                  <label class="block text-sm font-semibold text-slate-400">Manajemen Subscriber</label>
                  <span class="text-xs text-slate-500">{{ psSubscribers.length }} Subs Aktif</span>
              </div>
              <div class="flex gap-2 mb-4">
                  <input v-model="newSubTopic" type="text" placeholder="Nama Topik..." class="px-3 py-1 text-sm border border-slate-700 rounded bg-slate-900 text-white focus:ring-1 focus:ring-red-500 outline-none w-40">
                  <button @click="addSubscriber" :disabled="psSubscribers.length >= 4 || !newSubTopic" class="bg-red-900/50 hover:bg-red-800/50 text-red-200 border border-red-800/50 px-3 py-1 text-sm rounded transition-colors disabled:opacity-30">
                      <i class="fas fa-plus mr-1"></i> Add Sub
                  </button>
              </div>
              
              <label class="block text-sm font-semibold text-slate-400 mb-2">Publish Pesan</label>
              <div class="flex flex-col sm:flex-row gap-2">
                  <select v-model="psInputTopic" class="flex-shrink-0 w-full sm:w-40 px-3 py-2 border border-slate-700 rounded-lg bg-slate-900 text-white outline-none focus:ring-2 focus:ring-red-500">
                      <option v-for="topic in availableTopics" :key="topic" :value="topic">{{ topic }}</option>
                      <option v-if="availableTopics.length === 0" disabled value="">Tidak ada topik</option>
                  </select>
                  <input v-model="psInputMsg" @keyup.enter="publishMessage" :disabled="psIsBusy" type="text" placeholder="Isi pesan..." class="flex-grow min-w-0 px-4 py-2 border border-slate-700 rounded-lg focus:ring-2 focus:ring-red-500 outline-none bg-slate-950 text-white disabled:bg-slate-900">
                  <button @click="publishMessage" :disabled="psIsBusy || !psInputMsg" class="flex-shrink-0 bg-red-600 hover:bg-red-700 text-white px-5 py-2 rounded-lg font-semibold transition-colors disabled:opacity-50 disabled:cursor-not-allowed shadow-lg shadow-red-900/20">
                      Publish
                  </button>
              </div>
          </div>

          <!-- Log -->
          <div class="flex-grow flex flex-col">
              <h3 class="text-sm font-semibold text-slate-400 mb-2 uppercase tracking-tight">Broker & Subs Logs</h3>
              <div class="bg-black text-red-400 font-mono text-[11px] p-3 rounded-lg h-32 overflow-y-auto log-container border border-slate-800">
                  <div v-if="psLogs.length === 0" class="text-slate-700 italic">Menunggu publikasi...</div>
                  <div v-for="(log, idx) in psLogs" :key="idx" class="mb-1 flex gap-2">
                      <span class="text-slate-600 shrink-0 w-[85px]">[{{ log.time }}]</span> 
                      <span :class="log.source === 'Publisher' ? 'text-red-500' : (log.source === 'Broker' ? 'text-red-400' : 'text-red-300 font-bold')" class="shrink-0 w-[85px]">[{{ log.source }}]</span> 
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
    transition: all 0.3s ease;
}
.node-idle {
    transition: all 0.3s ease;
}
.log-container::-webkit-scrollbar { width: 6px; }
.log-container::-webkit-scrollbar-track { background: #0f172a; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
.log-container::-webkit-scrollbar-thumb:hover { background: #ef4444; }
</style>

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