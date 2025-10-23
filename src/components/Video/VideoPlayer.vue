<script setup> //zonder setup moet je meer code schrijven
    const emit = defineEmits(['playnext'])

    const props = defineProps({
        src: {
            type: String,
            required: true
        }
    });
</script>

<template>
    <div>
        <h2>VideoPlayer</h2>
        <video :src="props.src" controls muted loop></video>
        <a class="next" @click.prevent="emit('playnext')" href="#">⬇️</a>
    </div>
</template>

<style>
    video{
        max-width: 90%;
    }

    .next{
        display: block;
        text-align: center;
        font-size: 2rem;
        text-decoration: none;
    }
</style>