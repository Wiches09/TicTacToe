<script setup>
import { ref } from 'vue'

useHead({
  htmlAttrs: {
    class: 'h-full bg-gray-900'
  },
  bodyAttrs: {
    class: 'h-full'
  },
})

const winPattern = [
  [0,1,2],  // --- top row
  [3,4,5],  // --- middle row
  [6,7,8],  // --- bottom row
  [0,3,6],  // | left column
  [1,4,7],  // | middle column
  [2,5,8],  // | right column
  [0,4,8],  // \
  [2,4,6]   // /
]

const turnCount = ref(Math.floor(Math.random() * 2))
const currentPlayer = ref('')
const board = ref(Array(9).fill('')) // board array
const winner = ref('')

const makeMove = (index) => {
  if (board.value[index] !== '' || winner.value !== '') return

    board.value[index] = turnCount.value % 2 === 0 ? 'X' : 'O'
    currentPlayer.value = turnCount.value % 2 === 0 ? 'X' : 'O'
    turnCount.value++

  if (winnerCheck(currentPlayer.value)){
    winner.value = currentPlayer.value
    console.log("winner is " + currentPlayer.value)
    alert("winner is " + currentPlayer.value)
  }
}

const winnerCheck = (player) => {
  return winPattern.some(pattern => {
    return pattern.every(index => board.value[index] == player)
  })
}

// เหลือจบเกมแล้ว lock ไม่ให้เล่นต่อ
</script>

<template>
  <div class="flex self-center justify-center mt-20">
    <div class="grid-cols-1 grid-rows-3">
      <div class="flex w-full items-center justify-center mb-8">
        <h1 class="text-white text-4xl">Tic Tac Toe</h1>
      </div>
      <div class="grid grid-cols-3 grid-rows-3 w-full">
        <div 
          v-for="(cell, index) in board" 
          :key="index"
          @click="makeMove(index)"
          class="bg-teal-900 h-32 w-32 rounded-lg border-4 border-green-500 hover:bg-teal-800 transition-colors cursor-pointer flex items-center justify-center text-white text-4xl font-black select-none m-1"
        >
          {{ cell }}
        </div>
      </div>
      <div>
        <p class="text-white" v-if="winner !== ''">Winner is {{ winner }}</p>
        <p class="text-white" v-else-if="turnCount % 2 == 1">O turn</p>
        <p class="text-white" v-else-if="turnCount % 2 == 0">X turn</p>
      </div>
    </div>
  </div>
</template>

