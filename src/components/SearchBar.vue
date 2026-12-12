<script setup>
const search = defineModel();
</script>

<template>
    <input v-model="search" type="search" class="search-bar" placeholder="Rechercher un contact">
</template>

<style scoped>
.search-bar {
    margin: 1rem 0;
}
</style>
