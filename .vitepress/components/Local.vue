<script setup>
import { ref, onMounted, watch, nextTick } from 'vue';

const videoUrl = ref('')
const subsUrl = ref('')
const subsTrack = ref(null);

defineProps({
  videoPlaybackLabel: {
    required: true, // required: passed from localized .md files
    type: String
  },
  subtitlesLabel: {
    required: true, // required: passed from localized .md files
    type: String
  }
})

function getVideoFile(e) {
  setFile(e, videoUrl)
}

function getSubsFile(e) {
  setFile(e, subsUrl)
}

function setFile(e, targetRef) {
  const file = e.target.files[0]
  if (!file) return

  targetRef.value = URL.createObjectURL(file)
}

watch(subsUrl, async (newUrl) => {
  await enableCaptions(newUrl);
});

async function enableCaptions(newUrl) {
  await nextTick();

  const trackEl = subsTrack.value;
  if (!trackEl) return;

  trackEl.src = newUrl;
  trackEl.track.mode = 'showing';
}

onMounted(() => {
  if (typeof window === 'undefined' || typeof document === 'undefined') return;
  window.videoTogetherWebsiteSettingUrl = "/v2_website.html";
  const script = document.createElement('script');
  script.src = '/release/extension.website.user.js';
  document.head.appendChild(script);
});

</script>
<template>
  <div style="margin: 20px;">
    <span>{{ videoPlaybackLabel }}</span><input style="" type="file" ref="file" @change="getVideoFile($event)" />
  </div>
   <div style="margin: 20px;">
    <span>{{ subtitlesLabel }}</span><input style="" type="file" ref="file" accept=".vtt" @change="getSubsFile($event)" />
  </div>

  <div>
    <video :src="videoUrl" style="width: 720px; height: 480px;" controls autoplay loop playsinline>
      <track
      ref="subsTrack"
      kind="subtitles"
      srclang="en"
      label="English"
      type="text/vtt"
      >
    </video>
  </div>
</template>
<style scoped>
.btn {
  border: 1px solid #e6e6e6;
  padding: 5px 10px;
  border-radius: 5px;
}

.btn:hover {
  background-color: #efefef;
}
</style>
