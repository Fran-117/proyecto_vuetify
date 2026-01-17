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
import { ref } from 'vue';
import { listaUsuarios } from './ListaUsuarios';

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

const enviarDatos = async () => {

    const { valid } = await formulario.value.validate();
    if (!valid) return;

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
