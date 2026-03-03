<script setup>
import { ref } from 'vue'

const stones = ref(15)
const turn = ref(1)
const winner = ref(null)

function take(n) {
  if (winner.value || stones.value < n) return
  
  stones.value -= n

  if (stones.value === 0) {
    winner.value = turn.value
  } else {
    turn.value = turn.value === 1 ? 2 : 1
  }
}

function reset() {
  stones.value = 15
  turn.value = 1
  winner.value = null
}
</script>

<template>
  <div class="flex flex-col items-center p-6 bg-white dark:bg-gray-800 rounded-2xl shadow-xl border border-gray-200 dark:border-gray-700 w-full max-w-2xl mx-auto">
    
    <div class="grid grid-cols-2 gap-8 w-full mb-8">
      <!-- Piedras Restantes -->
      <div class="flex flex-col items-center justify-center space-y-4">
        <div class="text-6xl font-black text-amber-600 dark:text-amber-400 tabular-nums">
          {{ stones }}
        </div>
        <div class="text-gray-500 uppercase tracking-widest text-sm font-bold">Piedras Restantes</div>
      </div>

      <!-- Turno / Ganador -->
      <div class="flex flex-col items-center justify-center border-l border-gray-100 dark:border-gray-700">
        <template v-if="!winner">
          <div 
            class="px-4 py-2 rounded-full text-white font-bold transition-all duration-300"
            :class="turn === 1 ? 'bg-blue-500' : 'bg-red-500'"
          >
            Turno: Jugador {{ turn }}
          </div>
          <p class="text-xs text-gray-400 mt-2">Toma 1, 2 o 3 piedras</p>
        </template>
        <template v-else>
          <div class="text-2xl font-bold text-green-500 animate-bounce">
            🏆 ¡Gana Jugador {{ winner }}!
          </div>
          <button @click="reset" class="mt-2 text-sm text-blue-500 underline underline-offset-4">
            Reiniciar
          </button>
        </template>
      </div>
    </div>

    <!-- Controles -->
    <div class="flex gap-4 mb-8">
      <button 
        v-for="n in [1, 2, 3]"
        :key="n"
        @click="take(n)" 
        :disabled="!!winner || stones < n"
        class="px-8 py-3 bg-amber-600 text-white rounded-xl font-bold hover:bg-amber-700 active:scale-95 disabled:opacity-30 transition-all"
      >
        Talar {{ n }}
      </button>
    </div>

    <!-- Representación Visual -->
    <div class="w-full flex flex-wrap gap-2 justify-center p-4 bg-gray-50 dark:bg-gray-900 rounded-xl min-h-[100px]">
      <div 
        v-for="i in stones" 
        :key="i"
        class="w-6 h-6 bg-amber-200 border-2 border-amber-400 rounded-full shadow-sm"
      ></div>
      <div v-if="stones === 0" class="text-gray-300 italic">Pila vacía</div>
    </div>
  </div>
</template>
