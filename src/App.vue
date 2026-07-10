<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-bookstore-key-123' // build variant 4
const html = ref('<b>Bookstore</b>')
const status = ref('')
</script>

<template>
  <main>
    <h1>Bookstore</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="status" placeholder="status" />
  </main>
</template>
