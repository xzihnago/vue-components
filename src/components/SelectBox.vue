<template>
  <select
    v-model="model"
    class="w-full rounded border border-gray-300 px-3 py-1.5 transition duration-150 select-none
      focus:border-blue-300 focus:ring-4 focus:ring-blue-600/25 focus:outline-none
      enabled:cursor-pointer disabled:cursor-not-allowed disabled:bg-neutral-200"
    @input="($event.target as HTMLSelectElement).setCustomValidity('')"
  >
    <slot></slot>
  </select>
</template>

<script setup lang="ts">
const model = defineModel<string>();
</script>
