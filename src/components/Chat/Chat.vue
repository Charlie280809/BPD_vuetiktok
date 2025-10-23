<script setup>
    import { onMounted, ref, reactive } from 'vue';   //on mounted (wanneer de pagina laad) moet de video geimporteerd worden
    import ChatMessages from './ChatMessages.vue';
    import ChatForm from './ChatForm.vue';

    let comments = reactive([]);

    const addMessage = (newMessage) => {
        comments.push(newMessage);
        // comments.push({ user: newMessage.user, text: newMessage.text });
        // console.log(newMessage);
        // console.log('---');
    }

    onMounted (async()=>{
        const response = await fetch('https://lab5-p379.onrender.com/api/v1/messages')
        const data = await response.json();
        // console.log(data);

        comments.push(...data.splice(-10));
    })

    

</script>

<template>
    <div>
        <ChatMessages :comments="comments" />
        <ChatForm @sendMessage="addMessage" />
    </div>
</template>

<style scoped>

</style>