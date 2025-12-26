<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'

const envValue = import.meta.env.VUE_APP_ENV || 'Not Set'

// Log all environment variables
console.log('All environment variables:', import.meta.env)
</script>

<template>
  <main>
    <div class="env-display">
      <h2>Environment: {{ envValue }}</h2>
    </div>
    <TheWelcome />
  </main>
</template>

<style scoped>
.env-display {
  text-align: center;
  margin: 2rem 0;
  padding: 1rem;
  background-color: #f5f5f5;
  border-radius: 8px;
  border: 1px solid #ddd;
}
</style>
