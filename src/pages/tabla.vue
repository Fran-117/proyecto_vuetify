<template>
    <v-data-table :items="listaUsuarios"></v-data-table>

    <div class="text-center mt-4">
        <v-btn to="/Editar">Editar tabla</v-btn>
    </div>
</template>

<script lang="ts" setup>
    import { listaUsuarios } from '@/components/ListaUsuarios';
</script>
