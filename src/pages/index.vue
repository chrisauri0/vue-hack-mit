<!-- filepath: src/App.vue -->
<template>
  <div class="container">
    <h1 class="title">Coach AI - ElevenLabs</h1>

    <!-- <div class="messages">
      <div v-for="(m, i) in messages" :key="i" class="message">
        <b>{{ m.role }}:</b> {{ m.text }}
      </div>
    </div> -->

    <button @click="startListening" class="talk-btn">🎙 Talk</button>

    <div v-if="showWorkouts" class="workouts">
      <h3>Pending Workouts</h3>
      <ul>
        <li v-for="(w, idx) in workouts" :key="idx">{{ w }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from "vue";

type Message = { role: "user" | "agent"; text: string };


const messages = ref<Message[]>([]);
const showWorkouts = ref(false);
const workouts = ref<string[]>(["Push-ups", "Squats", "Plank"]);


// Llama a la API de ElevenLabs para obtener respuesta y audio
const callElevenLabsAPI = async (text: string) => {
  // Cambia la URL y payload según tu backend/proxy o integración directa
  const res = await fetch('/api/elevenlabs', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text })
  });
  if (!res.ok) throw new Error('API error');
  return await res.json(); // { text: string, audio: string }
};

const playBase64Audio = (base64: string) => {
  const byteString = atob(base64.split(",").pop() || base64);
  const ab = new ArrayBuffer(byteString.length);
  const ia = new Uint8Array(ab);
  for (let i = 0; i < byteString.length; i++) ia[i] = byteString.charCodeAt(i);
  const blob = new Blob([ab], { type: "audio/mpeg" });
  const url = URL.createObjectURL(blob);
  const audio = new Audio(url);
  audio.play();
};


const sendToAgent = async (text: string) => {
  messages.value.push({ role: "user", text });
  try {
    const response = await callElevenLabsAPI(text);
    if (response.text) {
      messages.value.push({ role: "agent", text: response.text });
    }
    if (response.audio) {
      playBase64Audio(response.audio);
    }
  } catch (err) {
    messages.value.push({ role: "agent", text: 'Error contacting ElevenLabs API.' });
  }
};

const startListening = () => {
  const SpeechRecognition = (window as any).SpeechRecognition || (window as any).webkitSpeechRecognition;
  if (!SpeechRecognition) {
    alert("Tu navegador no soporta SpeechRecognition");
    return;
  }

  const recog = new SpeechRecognition();
  recog.lang = "en-US";
  recog.interimResults = false;

  recog.onresult = (e: any) => {
    const transcript = e.results[0][0].transcript;
    console.log("You said:", transcript);
    const lower = transcript.toLowerCase();

    if (lower.includes("workout")) {
      showWorkouts.value = true;
      const workoutText = `Your pending workouts are: ${workouts.value.join(", ")}`;
      sendToAgent(workoutText);
    } else if (lower.includes("close")) {
      console.log("Close workout command detected");
      showWorkouts.value = false;
      sendToAgent("Closing the workout list now.");
    }
  };

  recog.onerror = (e: any) => console.error("STT error", e);
  recog.start();
};


// No se necesita lógica de WebSocket ni ciclo de vida para ElevenLabs API REST
</script>

<style>
@import './index.module.scss';
</style>