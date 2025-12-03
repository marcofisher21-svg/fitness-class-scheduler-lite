<template>
  <div class="app-container">
    <!-- LEFT COLUMN: Form + Coaches -->
    <div class="column left-column">
      <FitCard @add-session="handleAddSession" />
    </div>

    <!-- RIGHT COLUMN: Filters + Upcoming + Session List -->
    <div class="column right-column">
      <input
        v-model="coachFilter"
        type="text"
        placeholder="Filter by coach..."
        class="filter-input"
      />

      <div v-if="nextSession" class="next-session">
        Next Class:
        <strong>{{ nextSession.name }}</strong> with {{ nextSession.coach }}
        on {{ nextSession.date }} at {{ nextSession.time }}
      </div>

      <FitList
        :sessions="filteredSessions"
        :coaches="coaches"
        @delete-session="deleteSession"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";
import FitCard from "./components/FitCard.vue";
import FitList from "./components/FitList.vue";

const coaches = {
  "Coach Zanele":"https://i.postimg.cc/RhTN0DcF/images_q_tbn_ANd9Gc_Tx_QOc03Fx_Rwfqf5j_JGK7mdgf_Ob_Mj4ht_FXQ_s.jpg",
  "Coach Liam": "https://i.postimg.cc/XqgpvzwG/images-q-tbn-ANd9Gc-SXCZLTWHDo-Kb-DEnx-Jg-Yx-D4LEYJLf-UUxq5k-DA-s.jpg",
  "Coach Rin": "https://i.postimg.cc/kGyB5pxq/images-q-tbn-ANd9Gc-Q-n-D44vahgmbx-ceg39zdeh5bf-Yms-B72-Tu-Q-s.jpg",
  "Coach Max": "https://i.postimg.cc/J4188nts/images-q-tbn-ANd9Gc-Stkpqp-THce0l6j2jsx2-CCQye451x-Symw1Kw-s.jpg",
  "Coach Emily": "https://i.postimg.cc/J49sKZPD/images-q-tbn-ANd9Gc-TFzdnw-Guxo-a1bic-ZSm0wg-Ag-N2UToxpnkd-LA-s.jpg"
};

const defaultSessions = [
  {
    id: 1,
    name: "Morning Yoga",
    coach: "Coach Emily",
    date: "2025-12-10",
    time: "08:30",
    capacity: 25,
    customers: Array(5).fill("Registered"),
    image: "https://i.postimg.cc/J49sKZPD/images-q-tbn-ANd9Gc-TFzdnw-Guxo-a1bic-ZSm0wg-Ag-N2UToxpnkd-LA-s.jpg",
    type: "Yoga"
  },
  {
    id: 2,
    name: "Strength Training",
    coach: "Coach Max",
    date: "2025-12-11",
    time: "10:00",
    capacity: 15,
    customers: [],
    image: "https://i.postimg.cc/J4188nts/images-q-tbn-ANd9Gc-Stkpqp-THce0l6j2jsx2-CCQye451x-Symw1Kw-s.jpg",
    type: "Strength"
  },
  {
    id: 3,
    name: "Evening HIIT",
    coach: "Coach Zanele",
    date: "2025-12-12",
    time: "18:00",
    capacity: 20,
    customers: Array(10).fill("Registered"),
    image: "https://i.postimg.cc/RhTN0DcF/images_q_tbn_ANd9Gc_Tx_QOc03Fx_Rwfqf5j_JGK7mdgf_Ob_Mj4ht_FXQ_s.jpg",
    type: "HIIT"
  },
  {

  id: 4,
    name: "Cardio Blast",
    coach: "Coach Liam",
    date: "2025-12-13",
    time: "17:00",
    capacity: 30,
    customers: Array(8).fill("Registered"),
    image: "https://i.postimg.cc/XqgpvzwG/images-q-tbn-ANd9Gc-SXCZLTWHDo-Kb-DEnx-Jg-Yx-D4LEYJLf-UUxq5k-DA-s.jpg",
    type: "Cardio"
  },
  {
    id: 5,
    name: "Flexibility Focus",
    coach: "Coach Rin",
    date: "2025-12-14",
    time: "09:00",
    capacity: 20,
    customers: Array(3).fill("Registered"),
    image: "https://i.postimg.cc/kGyB5pxq/images-q-tbn-ANd9Gc-Q-n-D44vahgmbx-ceg39zdeh5bf-Yms-B72-Tu-Q-s.jpg",
    type: "Flexibility"
  }
];

const sessions = ref([]);
const coachFilter = ref("");

const stored = localStorage.getItem("sessions");
sessions.value = stored ? JSON.parse(stored) : defaultSessions;

watch(
  sessions,
  (val) => localStorage.setItem("sessions", JSON.stringify(val)),
  { deep: true }
);

const filteredSessions = computed(() => {
  if (!coachFilter.value) return sessions.value;
  return sessions.value.filter((s) =>
    s.coach.toLowerCase().includes(coachFilter.value.toLowerCase())
  );
});

const nextSession = computed(() => {
  const now = new Date();
  const upcoming = sessions.value
    .filter((s) => new Date(`${s.date}T${s.time}`) > now)
    .sort(
      (a, b) => new Date(`${a.date}T${a.time}`) - new Date(`${b.date}T${b.time}`)
    );
  return upcoming[0] || null;
});

function handleAddSession(session) {
  session.id = Date.now();
  session.customers = [];
  sessions.value.push(session);
}

function deleteSession(index) {
  sessions.value.splice(index, 1);
}
</script>

<style>
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin: 0;
  padding: 0;
  background: radial-gradient(circle, rgba(110,58,21,1) 0%, rgba(199,44,44,1) 100%);
  color: #333;
}

.app-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.column {
  width: 100%;
}

@media (min-width: 900px) {
  .app-container {
    flex-direction: row;
    align-items: flex-start;
  }
  .left-column {
    width: 35%;
  }
  .right-column {
    width: 65%;
  }
}

.filter-input {
  padding: 12px;
  width: 100%;
  margin-bottom: 16px;
  border-radius: 8px;
  border: 1px solid #ddd;
  font-size: 16px;
}

.next-session {
  background: rgba(255, 255, 255, 0.9);
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 16px;
  box-shadow: 0 3px 12px rgba(0,0,0,0.1);
  font-weight: 500;
}
</style>
