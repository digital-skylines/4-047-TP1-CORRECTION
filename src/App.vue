<script setup>
import { ref, computed } from "vue";

// Données
const contacts = ref([
    { id: 1, firstName: 'Camille', lastName: 'Durand', service: 'Accueil', email: 'camille.durand@exemple.fr', remote: true, favorite: false },
    { id: 2, firstName: 'Lucas', lastName: 'Martin', service: 'Comptabilité', email: 'lucas.martin@exemple.fr', remote: false, favorite: true },
    { id: 3, firstName: 'Inès', lastName: 'Bernard', service: 'Informatique', email: 'ines.bernard@exemple.fr', remote: true, favorite: false },
    { id: 4, firstName: 'Hugo', lastName: 'Petit', service: 'Accueil', email: 'hugo.petit@exemple.fr', remote: false, favorite: false },
    { id: 5, firstName: 'Léa', lastName: 'Robert', service: 'Ressources humaines', email: 'lea.robert@exemple.fr', remote: false, favorite: false },
]);

// Recherche
const search = ref("");

// Formulaire
const form = ref({ firstName: "", lastName: "", service: "Accueil", email: "" });
const error = ref("");

const favoritesCount = computed(() => contacts.value.filter(contact => contact.favorite).length);

const filteredContacts = computed(() => {
    return contacts.value.filter(contact => {
        const fullName = contact.firstName + " " + contact.lastName;
        return fullName.toLowerCase().includes(search.value.toLowerCase());
    });
});

function onToggleFavorite(contact) {
    contact.favorite = !contact.favorite;
}

function onRemove(id) {
    contacts.value = contacts.value.filter(contact => contact.id !== id);
}

function onCreate() {
    if (form.value.firstName !== "" && form.value.lastName !== "") {
        contacts.value.push({ id: Date.now(), ...form.value, remote: false, favorite: false });

        form.value = { firstName: "", lastName: "", service: "Accueil", email: "" };
        error.value = "";
    } else {
        error.value = "Le prénom et le nom sont obligatoires.";
    }
}
</script>

<template>
    <h1>Annuaire du service</h1>
    <p class="muted">{{ contacts.length }} contacts, dont {{ favoritesCount }} en favori.</p>

    <form class="contact-form" @submit.prevent="onCreate">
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

    <input v-model="search" type="search" class="search-bar" placeholder="Rechercher un contact">

    <p v-if="filteredContacts.length === 0" class="muted">Aucun contact trouvé.</p>

    <div class="contact-list">
        <article
            v-for="contact in filteredContacts"
            :key="contact.id"
            class="contact-card"
            :class="{ 'contact-card--remote': contact.remote }"
        >
            <h2 class="contact-card__name">
                <span v-if="contact.favorite" class="contact-card__star">★</span>
                {{ contact.firstName }} {{ contact.lastName.toUpperCase() }}
            </h2>
            <p>Service : {{ contact.service }}</p>
            <a :href="'mailto:' + contact.email">{{ contact.email }}</a>

            <div class="contact-card__actions">
                <button type="button" class="btn btn--light" @click="onToggleFavorite(contact)">
                    {{ contact.favorite ? "Retirer des favoris" : "Ajouter aux favoris" }}
                </button>
                <button type="button" class="btn btn--danger" @click="onRemove(contact.id)">Supprimer</button>
            </div>
        </article>
    </div>
</template>

<style scoped>
.contact-card {
    padding: 1rem 1.25rem;
    background: #fff;
    border: 2px solid var(--border);
    border-radius: 10px;
}

.contact-card--remote {
    border-color: var(--green);
}

.contact-card p {
    margin: 0 0 0.25rem;
}

.contact-card__name {
    margin-top: 0;
    font-size: 1.15rem;
}

.contact-card__star {
    color: var(--yellow);
}

.contact-card__subtitle {
    margin: 0.75rem 0 0.25rem;
    font-size: 1rem;
}

.contact-card__skills {
    margin: 0;
    padding-left: 1.25rem;
}

.contact-card__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 0.75rem;
}

.contact-list {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 640px) {
    .contact-list {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 960px) {
    .contact-list {
        grid-template-columns: repeat(3, 1fr);
    }
}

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

.search-bar {
    margin: 1rem 0;
}
</style>
