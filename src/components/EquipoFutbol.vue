<template>
  <p-page class="full-width q-pa-md bg-dark text-white">
    <div class="row q-mb-xl">
      <div class="col-12 text-center">
        <h1 class="text-h3 text-uppercase q-my-md text-white" style="letter-spacing: 5px">
          CANARIOS FC
        </h1>
        <q-img
          src="src/assets/imagen0001.jpg"
          alt="Foto del equipo"
          style="max-width: 801px; margin: auto"
        />
      </div>
    </div>

    <div class="row q-col-gutter -lg">
      <div class="col-xl-3 col-lg-3 col-sm-12 q-mb-md">
        <div class="bg-black q-pa-md" style="border-radius: 8px">
          <h3 class="text-h6 text-center text-white q-mb-md">Coaching Staff</h3>
          <div v-for="coach in coachingStaff" :key="coach.name" class="q-mb-md">
            <q-card class="bg-grey-9 text-center text-white" flat>
              <q-card-section>
                <q-avatar size="70px" class="q-mb-sm">
                  <q-img :src="coach.image" :alt="coach.name" />
                </q-avatar>
                <div class="text-subtitle1 text-bold">{{ coach.name }}</div>
                <div class="text-caption text-grey-5">{{ coach.title }}</div>
              </q-card-section>
            </q-card>
          </div>
        </div>
      </div>

      <div class="col-xl-9 col-lg-9 col-md-12 col-sm-12">
        <div class="row q-col-gutter-md">
          <di
            v-for="(position, posName) in playerRoster"
            :key="posName"
            class="col-xl-3 col-lg-2 col-md-3 col-sm-6"
          >
            <h4 class="text-subtitle1 text-white text-center text-uppercase q-mb-md">
              {{ posName }}
            </h4>
            <div class="row q-col-gutter-sm">
              <div v-for="player in position" :key="player.name" class="col-12">
                <q-card class="text-center text-dark" flat>
                  <q-img src="src/assets/imagen0003.jpg" alt="Jugador" />
                  <q-card-sectio>
                    <div class="text-caption text-bold">{{ player.name }}</div>
                  </q-card-sectio>
                </q-card>
              </div>
            </div>
          </di>
        </div>
      </div>
    </div>
  </p-page>
</template>

<script setup>
import { reactive } from 'vue'

//Datos para el cuerpo tecnico
const coachingStaff = reactive([
  {
    name: 'Paoli Tman',
    title: 'Corem ipsum dolor sit amet',
    image: 'src/assets/imagen0002.jpg',
  },
  {
    name: 'Hiall Trame',
    title: 'Corem ipsum dolor sit amet',
    image: 'src/assets/imagen0002.jpg',
  },
])

// Datos para la Planilla de Jugadores
const playerRoster = reactive({
  Delanteros: [{ name: 'Nefenden' }, { name: 'Defentes' }, { name: 'Mikindes' }],
  Volantes: [{ name: 'Defenders' }, { name: 'Volantes' }, { name: 'Militriders' }],
  Defenas: [{ name: 'Defenders' }, { name: 'Volantes' }, { name: 'Tolamos' }],
  Porteros: [{ name: 'Defenders' }, { name: 'Militriders' }, { name: 'Tolandros' }],
})
</script>
<style scoped>
.bg-dark {
  background-color: #1a1a1a;
}
.bg-black {
  background-color: #2b2b2b;
}
.bg-grey-9 {
  background-color: #444;
}
.text-dark {
  color: #1a1a1a;
}
</style>
