<script setup>
import { RouterView } from 'vue-router'
import { StagewiseToolbar } from '@stagewise/toolbar-vue'

const config = {
  plugins: []
}
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <StagewiseToolbar :config="config" />
    <RouterView />
  </div>
</template>