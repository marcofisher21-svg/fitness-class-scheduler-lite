<template>
  <div class="fit-card">
    <h2>Schedule a Class</h2>

    <!-- Coach selection: smaller boxes -->
    <div class="coach-list">
      <div
        v-for="coach in Object.keys(coaches)"
        :key="coach"
        class="coach-item"
        :class="{ selected: newSession.coach === coach }"
        @click="newSession.coach = coach"
      >
        <img :src="coaches[coach]" :alt="coach" />
        <p>{{ coach }}</p>
      </div>
    </div>

    <form @submit.prevent="addSession" class="session-form">
      <input v-model="newSession.name" type="text" placeholder="Class Name" />
      <input v-model="newSession.date" type="date" />
      <input v-model="newSession.time" type="time" />
      <input v-model.number="newSession.capacity" type="number" min="1" placeholder="Capacity" />
      <input v-model="newSession.image" type="text" placeholder="Image URL (optional)" />
      <button type="submit">Add Class</button>
    </form>

    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const emit = defineEmits(['add-session']);

const coaches = {
  "Coach Zanele": "https://i.postimg.cc/RhTN0DcF/images_q_tbn_ANd9Gc_Tx_QOc03Fx_Rwfqf5j_JGK7mdgf_Ob_Mj4ht_FXQ_s.jpg",
  "Coach Liam": "https://i.postimg.cc/XqgpvzwG/images-q-tbn-ANd9Gc-SXCZLTWHDo-Kb-DEnx-Jg-Yx-D4LEYJLf-UUxq5k-DA-s.jpg",
  "Coach Rin": "https://i.postimg.cc/kGyB5pxq/images-q-tbn-ANd9Gc-Q-n-D44vahgmbx-ceg39zdeh5bf-Yms-B72-Tu-Q-s.jpg",
  "Coach Max": "https://i.postimg.cc/J4188nts/images-q-tbn-ANd9Gc-Stkpqp-THce0l6j2jsx2-CCQye451x-Symw1Kw-s.jpg",
  "Coach Emily": "https://i.postimg.cc/J49sKZPD/images-q-tbn-ANd9Gc-TFzdnw-Guxo-a1bic-ZSm0wg-Ag-N2UToxpnkd-LA-s.jpg"
};

const newSession = ref({
  name: '',
  coach: '',
  date: '',
  time: '',
  capacity: null,
  image: '',
  customers: []
});

const error = ref('');

function addSession() {
  if (!newSession.value.name || !newSession.value.coach || !newSession.value.date || !newSession.value.time || !newSession.value.capacity) {
    error.value = 'Please fill in all required fields.';
    return;
  }
  emit('add-session', { ...newSession.value });
  newSession.value = { name: '', coach: '', date: '', time: '', capacity: null, image: '', customers: [] };
  error.value = '';
}
</script>

<style scoped>
.fit-card {
  background: rgba(255, 255, 255, 0.95);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.1);
}

/* Coach list: smaller boxes */
.coach-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.coach-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 50px;
  cursor: pointer;
  transition: transform 0.2s;
}

.coach-item.selected {
  transform: scale(1.1);
  border: 2px solid #ff6b6b;
  border-radius: 8px;
  padding: 2px;
}

.coach-item img {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 4px;
}

.coach-item p {
  font-size: 11px;
  text-align: center;
  margin: 0;
}

.session-form input,
.session-form button {
  width: 100%;
  padding: 12px;
  margin-bottom: 10px;
  border-radius: 8px;
  border: 1px solid #ddd;
  font-size: 14px;
  box-sizing: border-box;
}

.session-form button {
  background: #ff6b6b;
  color: white;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s;
}

.session-form button:hover {
  background: #ff4a4a;
}

.error {
  color: #d64545;
  margin-top: 6px;
}
</style>
