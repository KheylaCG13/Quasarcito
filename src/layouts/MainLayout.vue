<template>
  <q-layout view="lHh Lpr lFf" class="bg-white text-dark">
    <!-- ENCABEZADO -->
    <q-header elevated class="bg-purple text-white">
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          @click="toggleLeftDrawer"
        />

        <q-toolbar-title class="text-h6">
          Kheyla Condor | Portafolio
        </q-toolbar-title>

        <div class="text-caption q-mr-md">
          Lima, Perú
        </div>
      </q-toolbar>
    </q-header>

    <!-- MENÚ LATERAL -->
    <q-drawer v-model="leftDrawerOpen" show-if-above bordered class="bg-purple-1">
      <q-list>
        <q-item-label header class="text-purple text-bold">
          Navegación Personal
        </q-item-label>

        <q-item
          clickable
          v-ripple
          tag="a"
          href="#"
        >
          <q-item-section avatar>
            <q-icon name="person" color="purple" />
          </q-item-section>
          <q-item-section>Sobre mí</q-item-section>
        </q-item>

        <!-- GitHub -->
        <q-item
          clickable
          v-ripple
          tag="a"
          href="https://github.com/KheylaCG13"
          target="_blank"
        >
          <q-item-section avatar>
            <img
              src="/icons/github.png"
              alt="GitHub"
              width="24"
              height="24"
              style="border-radius: 4px"
            />
          </q-item-section>
          <q-item-section>GitHub</q-item-section>
        </q-item>

        <!-- LinkedIn -->
        <q-item
          clickable
          v-ripple
          tag="a"
          href="https://www.linkedin.com/in/kheyla-condor-741226298/"
          target="_blank"
        >
          <q-item-section avatar>
            <img
              src="/icons/social.png"
              alt="LinkedIn"
              width="24"
              height="24"
              style="border-radius: 4px"
            />
          </q-item-section>
          <q-item-section>LinkedIn</q-item-section>
        </q-item>

        <!-- Instagram -->
        <q-item
          clickable
          v-ripple
          tag="a"
          href="https://www.instagram.com/kheylac137/"
          target="_blank"
        >
          <q-item-section avatar>
            <img
              src="/icons/instagram.png"
              alt="Instagram"
              width="24"
              height="24"
              style="border-radius: 4px"
            />
          </q-item-section>
          <q-item-section>Instagram</q-item-section>
        </q-item>

        <q-item clickable v-ripple tag="a" href="mailto:kheylacg123@gmail.com">
          <q-item-section avatar>
            <q-icon name="email" color="purple" />
          </q-item-section>
          <q-item-section>Correo</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <!-- CONTENEDOR DE PÁGINA -->
    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from "vue";

const leftDrawerOpen = ref(false);

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value;
}
</script>

<style scoped>
body {
  font-family: "Poppins", sans-serif;
}
.q-header {
  background-color: #8e44ad !important;
}
.q-item:hover {
  background-color: #f3e5f5;
}
</style>

