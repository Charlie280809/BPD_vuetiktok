<script setup>
    import { defineProps } from 'vue'; //staat er blijkbaar standaard in
    const props = defineProps({
        title:{
            type: String,
            required: true
        }
    });
</script>

<template>
    <div>
        <h1>{{ props.title }}</h1>
    </div>
</template>

<style scoped>

</style>