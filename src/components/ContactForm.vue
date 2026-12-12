<script setup>
import { ref } from "vue";

const emit = defineEmits(["create"]);

const form = ref({ firstName: "", lastName: "", service: "Accueil", email: "" });
const error = ref("");

function onSubmit() {
    if (form.value.firstName !== "" && form.value.lastName !== "") {
        emit("create", { ...form.value });

        form.value = { firstName: "", lastName: "", service: "Accueil", email: "" };
        error.value = "";
    } else {
        error.value = "Le prénom et le nom sont obligatoires.";
    }
}
</script>

<template>
    <form class="contact-form" @submit.prevent="onSubmit">
        <input v-model.trim="form.firstName" type="text" placeholder="Prénom">
        <input v-model.trim="form.lastName" type="text" placeholder="Nom">
        <select v-model="form.service">
            <option>Accueil</option>
            <option>Comptabilité</option>
            <option>Informatique</option>
            <option>Ressources humaines</option>
        </select>
        <input v-model.trim="form.email" type="email" placeholder="E-mail">
        <button type="submit" class="btn">Ajouter</button>
    </form>
    <p v-if="error" class="error">{{ error }}</p>
</template>

<style scoped>
.contact-form {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

@media (min-width: 640px) {
    .contact-form {
        flex-direction: row;
        flex-wrap: wrap;
    }

    .contact-form input,
    .contact-form select {
        flex: 1 1 180px;
        width: auto;
    }
}
</style>
