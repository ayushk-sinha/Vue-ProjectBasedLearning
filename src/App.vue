<template>
 <div id="counter">
  <h1>Counter : {{ counter }}</h1>
  <div id="button">
  <button @click="increment">Increment +1</button>
  <button @click="decrement">Decrement -1</button>
  </div>
  <div>
    <button @click="reset">Reset counter</button>
    <button @click="doublebtn">Double count</button>
  </div>
 
  <div>
    <h2>double value : {{ double }}</h2>
  </div>
  <div>
    <h2>{{ value }}</h2>
  </div>
 </div>
</template>

<script setup>
import { ref, computed } from 'vue'
const counter = ref(0)

const double = computed(()=> counter.value*2)

const value = computed(()=> `computed value : ${counter.value}`)

const increment = () => { counter.value++}
const decrement = () => { counter.value--}
const doublebtn = () => { counter.value *= 2}
const reset = () => { counter.value = 0}

</script>
<style scoped>
/* Center the entire app on the screen */
#counter {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  text-align: center;
  max-width: 400px;
  margin: 50px auto;
  padding: 30px;
  background: #121d2962;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

h1 {
  display: flex;
  color: #111827;
  font-size: 2rem;
  margin-bottom: 10px;
}

h2 {
  display: flex;
  color: #074acf;
  font-size: 1.25rem;
  font-weight: 1000;
  margin-top: 20px;
}

/* Layout for button groups */
#button, div {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: 15px;
}

/* Base button styling */
button {
  cursor: pointer;
  padding: 10px 20px;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  transition: all 0.2s ease;
  background-color: #dad8d8;
  color: #1654b8;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid #d1d5db;
}

/* Hover effect for all buttons */
button:hover {
  background-color: #f3f4f6;
  transform: translateY(-1px);
}

/* Specific styles for different actions */
button:active {
  transform: translateY(0);
}

/* Primary increment style */
button:nth-child(1) {
  background-color: #2563eb;
  color: white;
  border: none;
}
button:nth-child(1):hover {
  background-color: #1d4ed8;
}

/* Reset button style */
button[onClick="reset"] {
  background-color: #ef4444;
  color: white;
}
</style>
