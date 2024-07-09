<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<template>
  <h1 class="text-9xl font-bold w-72 leading-8 break-words">
    {{ msg }}
  </h1>

  <button type="button" @click="count++">count is {{ count }}</button>
</template>
