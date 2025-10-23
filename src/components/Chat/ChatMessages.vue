<script setup>
    const props = defineProps({
        comments:{
            type: Array,
            required: true
        }
    });
</script>

<template>
    <div>
        <div v-for="comment in comments" :key="comment.id" class="message">
            <h4>{{ comment.user }}</h4>
            <p>{{ comment.text }}</p>
        </div>
    </div>
</template>

<style scoped>
    h4{
        margin-bottom: 10px;
    }
    p{
        margin: 0 0 12px 0;
    }
</style>