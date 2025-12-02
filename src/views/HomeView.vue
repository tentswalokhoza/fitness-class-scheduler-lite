<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'

const form = reactive({
  name: '',
  coach: '',
  date: '',
  time: '',
  capacity: ''
})

const sessions = ref([])
const errors = ref([])

const loadSessions = () => {
  try {
    const raw = localStorage.getItem('fz_sessions')
    if (raw) sessions.value = JSON.parse(raw)
  } catch (e) {
    console.error('Failed to load sessions from localStorage:', e)
    sessions.value = []
  }
}

onMounted(() => {
  loadSessions()
})

watch(sessions, (val) => {
  try {
    localStorage.setItem('fz_sessions', JSON.stringify(val))
  } catch (e) {
    console.error('Failed to save sessions to localStorage:', e)
  }
}, { deep: true })

const validate = () => {
  errors.value = []
  if (!form.name.trim()) errors.value.push('Class name is required.')
  if (!form.coach.trim()) errors.value.push('Coach name is required.')
  if (!form.date) errors.value.push('Date is required.')
  if (!form.time) errors.value.push('Time is required.')
  const cap = Number(form.capacity)
  if (!form.capacity || Number.isNaN(cap) || cap <= 0 || !Number.isInteger(cap)) {
    errors.value.push('Capacity must be a positive whole number.')
  }
  return errors.value.length === 0
}

const addSession = () => {
  if (!validate()) return

  const id = Date.now()
  const session = {
    id,
    name: form.name.trim(),
    coach: form.coach.trim(),
    date: form.date,
    time: form.time,
    capacity: Number(form.capacity)
  }

  sessions.value.unshift(session)

  // reset form
  form.name = ''
  form.coach = ''
  form.date = ''
  form.time = ''
  form.capacity = ''
}

const removeSession = (id) => {
  sessions.value = sessions.value.filter(s => s.id !== id)
}

const totalSessions = computed(() => sessions.value.length)
</script>

<template>
  <main class="scheduler">
    <h1>FlexZone Fitness — Class Scheduler (Lite)</h1>

    <section class="scheduler-grid">
      <form class="add-form" @submit.prevent="addSession" novalidate>
        <h2>Add Class</h2>

        <div class="form-row">
          <label>Class name<input v-model="form.name" placeholder="e.g. Pilates" /></label>
        </div>

        <div class="form-row">
          <label>Coach<input v-model="form.coach" placeholder="e.g. Waathiqa" /></label>
        </div>

        <div class="form-row form-inline">
          <label>Date<input type="date" v-model="form.date" /></label>
          <label>Time<input type="time" v-model="form.time" /></label>
        </div>

        <div class="form-row">
          <label>Capacity<input type="number" min="1" v-model="form.capacity" /></label>
        </div>

        <div class="form-row">
          <button type="submit">Add Class</button>
        </div>

        <ul class="errors" v-if="errors.length">
          <li v-for="(e, i) in errors" :key="i">{{ e }}</li>
        </ul>
      </form>

      <section class="sessions">
        <div class="sessions-header">
          <h2>Scheduled Sessions</h2>
          <div class="count">Total: {{ totalSessions }}</div>
        </div>

        <p v-if="sessions.length === 0" class="empty">No sessions scheduled — add your first class.</p>

        <ul v-else class="session-list">
          <li v-for="s in sessions" :key="s.id" class="session-item">
            <div class="meta">
              <div class="title">{{ s.name }}</div>
              <div class="coach">Coach: {{ s.coach }}</div>
            </div>
            <div class="when">
              <div>{{ s.date }} @ {{ s.time }}</div>
              <div>Capacity: {{ s.capacity }}</div>
            </div>
            <div class="actions">
              <button @click="removeSession(s.id)" class="delete">Delete</button>
            </div>
          </li>
        </ul>
      </section>
    </section>
  </main>
</template>

<style scoped>
.scheduler { padding: 1rem; max-width: 420px; margin: 0 auto; }
.scheduler h1 { text-align: center; margin-bottom: 1rem; }
.scheduler-grid { display: grid; grid-template-columns: 1fr; gap: 1rem; }
.add-form { border: 1px solid var(--color-border, #ddd); padding: 1rem; border-radius: 6px; }
.add-form h2 { margin-top: 0; }
.form-row { margin-bottom: 0.75rem; }
.form-row label { display: flex; flex-direction: column; font-size: 0.9rem; }
.form-inline { display: flex; gap: 0.5rem; }
.form-inline label { flex: 1; }
.input, input { padding: 0.4rem; border: 1px solid var(--color-border, #ccc); border-radius: 4px; background: transparent; color: var(--color-text); }
button { background: var(--vt-c-indigo); color: #000; border: 0; padding: 0.5rem 0.75rem; border-radius: 4px; cursor: pointer; }
.errors { color: #ffb4b4; margin-top: 0.5rem; }
.sessions { border: 1px solid var(--color-border, #ddd); padding: 1rem; border-radius: 6px; }
.sessions-header { display:flex; justify-content:space-between; align-items:center; }
.empty { color: #666; font-style: italic; }
.session-list { list-style: none; padding: 0; margin: 0; }
.session-item { display:flex; gap:1rem; align-items:center; justify-content:space-between; padding:0.5rem 0; border-bottom:1px dashed #eee; }
.session-item:last-child { border-bottom: 0; }
.meta { flex: 1; }
.title { font-weight:600; }
.when { text-align:right; min-width:180px; }
.actions { margin-left: 1rem; }
.delete { background: var(--vt-c-indigo-dark); color: #fff; }

@media (min-width: 768px) {
  .scheduler-grid { grid-template-columns: 380px 1fr; }
}
</style>
