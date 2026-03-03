<script setup>
import { ref, watch } from 'vue'

const initialStones = ref(15)
const stones = ref(15)
const turn = ref(1)
const winner = ref(null)
const isPlaying = ref(false)

function take(n) {
  if (winner.value || stones.value < n) return
  isPlaying.value = true
  stones.value -= n

  if (stones.value === 0) {
    winner.value = turn.value
  } else {
    turn.value = turn.value === 1 ? 2 : 1
  }
}

function reset() {
  stones.value = parseInt(initialStones.value) || 0
  turn.value = 1
  winner.value = null
  isPlaying.value = false
}

// Actualizar piedras cuando cambias el número inicial si no se está jugando
watch(initialStones, (val) => {
  if (!isPlaying.value || winner.value) {
    const num = parseInt(val)
    stones.value = isNaN(num) ? 0 : num
  }
})
</script>

<template>
  <div class="flex flex-col items-center p-6 bg-white dark:bg-gray-800 rounded-2xl shadow-xl border border-gray-200 dark:border-gray-700 w-full max-w-2xl mx-auto">
    
    <div class="grid grid-cols-2 gap-8 w-full mb-8">
      <div class="flex flex-col items-center justify-center space-y-4">
        <div class="text-6xl font-black text-amber-600 dark:text-amber-400 tabular-nums">
          {{ stones }}
        </div>
        
        <!-- Input de texto simple para evitar problemas de "congelado" -->
        <div class="flex items-center gap-2 bg-gray-50 dark:bg-gray-900 px-3 py-1 rounded-lg border border-gray-200 dark:border-gray-700">
          <span class="text-[10px] text-gray-400 uppercase font-bold tracking-tighter">Piedras Iniciales:</span>
          <input 
            type="text" 
            v-model="initialStones"
            placeholder="15"
            class="w-10 bg-transparent text-center text-xs font-bold focus:outline-none text-amber-600"
            :disabled="isPlaying && !winner"
          />
        </div>
      </div>

      <div class="flex flex-col items-center justify-center border-l border-gray-100 dark:border-gray-700">
        <template v-if="!winner">
          <div 
            class="px-4 py-2 rounded-full text-white font-bold transition-all duration-300 shadow-lg"
            :class="turn === 1 ? 'bg-blue-500 shadow-blue-100' : 'bg-red-500 shadow-red-100'"
          >
            Turno: Jugador {{ turn }}
          </div>
          <p class="text-[10px] text-gray-400 mt-2 uppercase font-bold">Toma 1, 2 o 3</p>
        </template>
        <template v-else>
          <div class="text-2xl font-bold text-green-500 animate-bounce">
            🏆 ¡Gana Jugador {{ winner }}!
          </div>
          <button @click="reset" class="mt-2 text-xs text-blue-500 hover:text-blue-600 font-black uppercase tracking-widest border-b-2 border-blue-500">
            Reiniciar
          </button>
        </template>
      </div>
    </div>

    <div class="flex gap-4 mb-8">
      <button 
        v-for="n in [1, 2, 3]"
        :key="n"
        @click="take(n)" 
        :disabled="!!winner || stones < n"
        class="px-8 py-3 bg-amber-600 text-white rounded-xl font-bold hover:bg-amber-700 active:scale-95 disabled:opacity-30 transition-all shadow-md"
      >
        - {{ n }}
      </button>
    </div>

    <div class="w-full flex flex-wrap gap-2 justify-center p-4 bg-gray-50 dark:bg-gray-900 rounded-xl min-h-[120px] max-h-[220px] overflow-y-auto border border-inner border-gray-100 dark:border-gray-800">
      <div 
        v-for="i in stones" 
        :key="i"
        class="w-4 h-4 bg-amber-300 border-2 border-amber-500 rounded-full shadow-sm"
      ></div>
      <div v-if="stones === 0" class="flex items-center text-gray-400 text-xs italic uppercase font-bold">
        Pila vacía
      </div>
    </div>
  </div>
</template>
