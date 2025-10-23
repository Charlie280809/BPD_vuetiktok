<script setup>
    import { ref, reactive } from 'vue';
    
    const messageText = ref("");
    const emit = defineEmits(['sendMessage']);

    const sendMessage = async () => {
        if(messageText.value !== ''){
        
            const newMessage = {
                user: "Charles",
                text: messageText.value
            };

            try {
                const response = await fetch('https://lab5-p379.onrender.com/api/v1/messages', {
                    method: 'POST',
                    headers: {'Content-Type': 'application/json'},
                    body: JSON.stringify(newMessage)
                });

                if(response.ok){
                    const savedMessage = await response.json();
                    emit('sendMessage', newMessage);
                    messageText.value = "";
                    // console.log('Message sent successfully');
                } else {
                    console.error('Failed to send message:');
                }
            } catch (error) {
                console.error('Error sending message:', error);
            }
    }};
</script>

<template>
    <div>
        <input v-model="messageText" type="text" placeholder="Write your comment...">
        <button @click="sendMessage" >Send</button>
    </div>
</template>

<style scoped>

</style>