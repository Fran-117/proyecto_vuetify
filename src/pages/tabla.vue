<template>
    <v-data-table :items="listaUsuarios"></v-data-table>

    <v-btn to="/Editar">Editar tabla</v-btn>
</template>

<script lang="ts" setup>
    import { listaUsuarios } from '@/components/ListaUsuarios';
</script>
