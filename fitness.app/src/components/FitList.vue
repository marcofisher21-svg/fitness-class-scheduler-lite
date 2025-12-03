<template>
  <div class="fit-list">
    <h2>Scheduled Classes ({{ totalSessions }})</h2>

    <transition-group name="session" tag="div">
      <div
        v-for="(session, index) in sessions"
        :key="session.id"
        class="session-card"
      >
        <!-- Image wrapper -->
        <div class="session-img-wrapper">
          <img
            :src="session.image || coaches[session.coach] || placeholder"
            :alt="session.name"
            class="session-img"
          />
        </div>

        <div class="session-text">
          <div class="coach-row">
            <img
              v-if="coaches[session.coach]"
              :src="coaches[session.coach]"
              :alt="session.coach"
              class="coach-badge"
            />
            <span class="coach-name">{{ session.coach }}</span>
          </div>

          <h3>{{ session.name }}</h3>
          <p><strong>Date:</strong> {{ session.date }}</p>
          <p><strong>Time:</strong> {{ session.time }}</p>
          <p><strong>Capacity:</strong> {{ session.capacity }}</p>
          <p><strong>Registered:</strong> {{ session.customers.length }}</p>

          <button @click="$emit('delete-session', index)">Delete</button>
        </div>
      </div>
    </transition-group>

    <p v-if="sessions.length === 0" class="no-sessions">
      No sessions scheduled yet.
    </p>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  sessions: { type: Array, required: true },
  coaches: { type: Object, required: true }
});

const totalSessions = computed(() => props.sessions.length);
</script>

<style scoped>
.fit-list {
  max-width: 1000px;
  margin: 20px auto;
  padding: 0 10px;
}

.cards-container {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
}

.session-card {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 10px;
  padding: 8px 12px;
  max-width: 480px;
  width: 100%;
  box-shadow: 0 2px 6px rgba(0,0,0,0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.session-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.session-img-wrapper {
  flex-shrink: 0;
  width: 100px;
  height: 100px;
}

.session-img {
  width: 100%;
  height: 100%;
  object-fit: contain; /* maintains full image ratio */
  border-radius: 6px;
  background: #f8f8f8;
}

.session-text {
  display: flex;
  flex-direction: column;
  font-size: 13px;
  flex: 1; /* take remaining horizontal space */
}

h3 {
  font-size: 14px;
  margin: 2px 0;
}

.coach-row {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}

.coach-badge {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 2px solid #ff6b6b;
  object-fit: cover;
}

.coach-name {
  font-weight: 500;
  font-size: 12px;
}

button {
  margin-top: 6px;
  padding: 4px 8px;
  font-size: 12px;
  border-radius: 6px;
  cursor: pointer;
  background: #ff6b6b;
  color: white;
  border: none;
}

.no-sessions {
  text-align: center;
  color: #555;
  margin-top: 15px;
}
</style>
