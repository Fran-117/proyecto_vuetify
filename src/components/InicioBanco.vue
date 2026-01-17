<template>
  <v-container class=" d-flex align-start justify-center pt-15" max-width="900">
    <div>
      <v-img
        class="mb-4"
        height="150"
        src="@/assets/Banco.png"
      />

      <div class="logo-text">
        <h1 class="text-h2 my-0 font-weight-bold">Banco la Segura</h1>
        <div class="text-body-2 font-weight-light mb-n1 text-center">Cuida tu dinero, cuida tu futuro</div>
      </div>
    </div>
  </v-container>

  <froms-registro />
  
</template>

<script setup lang="ts">
import FromsRegistro from './FromsRegistro.vue';


</script>
