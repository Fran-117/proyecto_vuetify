<template>
    <v-card class="pa-4">
    <v-data-table
        :headers="headers"
        :items="listaUsuarios"
        class="elevation-0"
    >
    <template v-slot:item.actions="{ item }">
        <v-icon
            class="me-2"
            size="small"
            color="blue"
            @click="prepararEdicion(item)">mdi-pencil</v-icon>

        <v-icon
            size="small"
            color="red"
            @click="eliminarUsuario(item)">mdi-delete</v-icon>
    </template>
    </v-data-table>
</v-card>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { listaUsuarios, editar } from '@/components/ListaUsuarios'; // Tu estado compartido
import { useRouter } from 'vue-router';

const router = useRouter();

const headers = [
    { title: 'Nombre', key: 'nombre' },
    { title: 'Correo', key: 'correo' },
    { title: 'Teléfono', key: 'telefono' },
    { title: 'Acciones', key: 'actions', sortable: false },
];

const prepararEdicion = (item: any) => {
    editar.value = { ...item, originalIndex: listaUsuarios.value.indexOf(item) };
    router.push('/'); 
    };

const eliminarUsuario = (item: any) => {
    if (confirm('¿Deseas eliminar este usuario?')) {
        const index = listaUsuarios.value.indexOf(item);
        listaUsuarios.value.splice(index, 1);
    }
};

</script>