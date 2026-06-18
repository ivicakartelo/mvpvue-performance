<script setup>
import { ref } from "vue";
const name = ref("");
console.log("Component created");
</script>

<template>
  <div style="max-width:700px;margin:auto;padding:20px">
    <h2>Vue</h2>
    <p>Name: <input v-model="name"></p>
    <p>Preview: {{ name }}</p>
  </div>
</template>