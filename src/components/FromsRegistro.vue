<template>
    <div class="forms">
        <v-form ref="formulario">
            <v-text-field 
            label="Nombre" 
            v-model="usuarioNuevo.Nombre" 
            :rules="[reglas.requerido]"></v-text-field>
            <v-text-field 
            label="Correo Electrónico" 
            v-model="usuarioNuevo.Correo" 
            :rules="[reglas.requerido, reglas.email]"></v-text-field>
            <v-text-field 
            label="Teléfono" 
            v-model="usuarioNuevo.Telefono" 
            :rules="[reglas.requerido, reglas.telefono]"></v-text-field>
            <v-btn color="primary" @click="enviarDatos">Registrarse</v-btn>
        </v-form>
    </div>
</template>

<script lang="ts" setup>
import { ref, onMounted } from 'vue';
import { listaUsuarios, editar } from './ListaUsuarios';

const reglas ={
    requerido: (valor: string) => !!valor || 'Este campo es requerido.',

    email: (valor: string) => {
        const patron = /.+@.+\..+/;
        return patron.test(valor) || 'Correo electrónico inválido.';
    },
    telefono: (valor: string) => {
        const patron = /^\d{10}$/;
        return patron.test(valor) || 'Número de teléfono inválido.';
    }
}

const formulario=ref<any>(null);

const usuarioNuevo = ref ({
    Nombre: '',
    Correo: '',
    Telefono: ''
});

onMounted(() => {
    if (editar.value) {
        usuarioNuevo.value.Nombre = editar.value.nombre;
        usuarioNuevo.value.Correo = editar.value.correo;
        usuarioNuevo.value.Telefono = editar.value.telefono;
    }
});

const enviarDatos = async () => {

    const { valid } = await formulario.value.validate();
    if (!valid) return;

if (editar.value !== null) {
        const index = editar.value.originalIndex;
        listaUsuarios.value[index] = {
            nombre: usuarioNuevo.value.Nombre,
            correo: usuarioNuevo.value.Correo,
            telefono: usuarioNuevo.value.Telefono
        };
        editar.value = null;
    } 
    else {
        listaUsuarios.value.push({
            nombre: usuarioNuevo.value.Nombre,
            correo: usuarioNuevo.value.Correo,
            telefono: usuarioNuevo.value.Telefono
    });

    usuarioNuevo.value.Nombre = '';
    usuarioNuevo.value.Correo = '';
    usuarioNuevo.value.Telefono = '';
}
}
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
