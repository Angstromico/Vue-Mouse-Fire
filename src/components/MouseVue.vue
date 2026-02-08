<script setup lang="ts">
import { ref } from 'vue'

const mouseX = ref(0)
const mouseY = ref(0)

const updateMousePosition = (event: MouseEvent) => {
  mouseX.value = event.clientX
  mouseY.value = event.clientY
}
</script>

<template>
  <div class="mouse-container">
    <h2>Mouse Position</h2>
    <p>X: {{ mouseX }}</p>
    <p>Y: {{ mouseY }}</p>

    <div
      class="mouse-area"
      @mousemove="(e) => updateMousePosition(e)"
      style="
        width: 100%;
        height: 200px;
        background-color: #f0f0f0;
        margin-top: 20px;
      "
    >
      Move your mouse here!
    </div>
  </div>
</template>

<style scope>
.mouse-container {
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  margin: auto;
}

.mouse-container h2 {
  margin-bottom: 10px;
}

.mouse-container p {
  margin: 5px 0;
}

.mouse-area {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2em;
  color: #333;
}
</style>
