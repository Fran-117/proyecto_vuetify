<template>
    <div class="forms">
        <v-form>
            <v-text-field label="Nombre" v-model="usuarioNuevo.Nombre" required>
            </v-text-field>
            <v-text-field label="Correo Electrónico" v-model="usuarioNuevo.Correo" required></v-text-field>
            <v-text-field label="Teléfono" v-model="usuarioNuevo.Telefono" required></v-text-field>
            <v-btn color="primary" @click="enviarDatos">Registrarse</v-btn>
        </v-form>
    </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue';
import { listaUsuarios } from './ListaUsuarios';

if (!listaUsuarios) {
    throw new Error("La lista de usuarios no está definida.");
}

const usuarioNuevo = ref ({
    Nombre: '',
    Correo: '',
    Telefono: ''
});

const enviarDatos = () => {
    listaUsuarios.value.push({
        nombre: usuarioNuevo.value.Nombre,
        correo: usuarioNuevo.value.Correo,
        telefono: usuarioNuevo.value.Telefono
    });

    usuarioNuevo.value.Nombre = '';
    usuarioNuevo.value.Correo = '';
    usuarioNuevo.value.Telefono = '';
};

console.log("Datos enviados:", listaUsuarios.value);

</script>

<style scoped>
.forms {
    max-width: 400px;
    margin: auto;
    padding: 20px;
    text-align: center;
}
</style>
