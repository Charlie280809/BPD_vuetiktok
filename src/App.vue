<script setup>
  import { onMounted, ref, reactive } from 'vue';   //on mounted (wanneer de pagina laad) moet de video geimporteerd worden
  
  import VideoPlayer from './components/Video/VideoPlayer.vue'
  import Chat from './components/Chat/Chat.vue';
  import VideoDetails from './components/Video/VideoDetails.vue';

  let videoSrc = ref("");
  let videoTitle = ref("Loading...");
  let counter = ref(0);
  let videos = reactive([]);

  onMounted(async ()=>{
    //fetch video data from external source
    const response = await fetch('https://api.jsonbin.io/v3/b/670ccbfaad19ca34f8b81951')
    const data = await response.json(); //zet response om naar json (parse naar json)

    videos.push(...data.record.data.videos); ///... zorgt ervoor dat ze afzonderlijk staan
    //videoTitle en videoSrc aanpassen naar die van de api (bovenstaande link)
    videoSrc.value = data.record.data.videos[0].video;
    videoTitle.value = data.record.data.videos[0].description //niet vergeten .value aan te passen
    counter.value = 0;
  })

  function playNextVideo() {
    counter.value ++;
    if(counter.value >= videos.length){
      counter.value = 0;
    }
    videoSrc.value = videos[counter.value].video;
    videoTitle.value = videos[counter.value].description;
  }
</script>

<template>
  <div class="container">
    <div class="video">
      <VideoPlayer @playnext="playNextVideo" :src="videoSrc" />
    </div>
    <div class="details">
      <VideoDetails :title="videoTitle" />
      <Chat />
    </div>
  </div>
</template>

<style scoped>
  .container{
    display: grid;
    grid-template-columns: 1fr 1fr;
  }
</style>