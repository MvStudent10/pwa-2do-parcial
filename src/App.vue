<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import dayjs from 'dayjs'

const deferredPrompt = ref(null)
const canInstall = ref(false)
const installMessage = ref('La app esta lista para instalarse desde el navegador.')
const online = ref(navigator.onLine)

const formattedNow = computed(() => dayjs().format('DD/MM/YYYY HH:mm:ss'))

const handleBeforeInstallPrompt = (event) => {
  event.preventDefault()
  deferredPrompt.value = event
  canInstall.value = true
}

const handleInstalled = () => {
  installMessage.value = 'Aplicacion instalada correctamente.'
  canInstall.value = false
}

const syncOnlineStatus = () => {
  online.value = navigator.onLine
}

const installApp = async () => {
  if (!deferredPrompt.value) {
    installMessage.value = 'El navegador no muestra el prompt de instalacion en este momento.'
    return
  }

  deferredPrompt.value.prompt()
  const choiceResult = await deferredPrompt.value.userChoice

  installMessage.value =
    choiceResult.outcome === 'accepted'
      ? 'Instalacion aceptada. Puedes abrir la app instalada.'
      : 'Instalacion cancelada por el usuario.'

  deferredPrompt.value = null
  canInstall.value = false
}

onMounted(() => {
  window.addEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.addEventListener('appinstalled', handleInstalled)
  window.addEventListener('online', syncOnlineStatus)
  window.addEventListener('offline', syncOnlineStatus)
})

onBeforeUnmount(() => {
  window.removeEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.removeEventListener('appinstalled', handleInstalled)
  window.removeEventListener('online', syncOnlineStatus)
  window.removeEventListener('offline', syncOnlineStatus)
})
</script>

<template>
  <main class="shell">
    <section class="panel">
      <p class="eyebrow">Actividad practica</p>
      <h1>PWA inicial con Vue + Day.js</h1>
      <p class="lead">
        Framework integrado: <strong>Vue 3</strong>. Libreria integrada:
        <strong>Day.js</strong>.
      </p>

      <div class="grid">
        <article class="card">
          <h2>Instalacion</h2>
          <p>{{ installMessage }}</p>
          <button :disabled="!canInstall" @click="installApp">Instalar aplicacion</button>
        </article>

        <article class="card">
          <h2>Estado de red</h2>
          <p>
            {{ online ? 'En linea' : 'Sin conexion' }}
          </p>
          <small>Si ya abriste la app una vez, este contenido debe seguir accesible offline.</small>
        </article>

        <article class="card">
          <h2>Hora actual (Day.js)</h2>
          <p>{{ formattedNow }}</p>
          <small>Comprobacion visible de que se esta usando la libreria.</small>
        </article>
      </div>
    </section>
  </main>
</template>
