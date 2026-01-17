<template>
  <v-app>
    <v-app-bar color="primary" elevation="2">
      <v-app-bar-title>Banco la Segura</v-app-bar-title>
      
      <v-spacer></v-spacer> <v-btn to="/" variant="text">Inicio</v-btn>
      <v-btn to="/tabla" variant="text">Tabla Usuarios</v-btn>
    </v-app-bar>

    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>

<script lang="ts" setup>
  //
</script>
