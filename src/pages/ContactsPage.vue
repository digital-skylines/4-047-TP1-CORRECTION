<script setup>
import { ref, computed } from "vue";
import ContactCard from '@/components/ContactCard.vue';
import SearchBar from '@/components/SearchBar.vue';
import ContactForm from '@/components/ContactForm.vue';
import PageSection from '@/components/PageSection.vue';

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

const favoritesCount = computed(() => contacts.value.filter(contact => contact.favorite).length);

const filteredContacts = computed(() => {
    return contacts.value.filter(contact => {
        const fullName = contact.firstName + " " + contact.lastName;
        return fullName.toLowerCase().includes(search.value.toLowerCase());
    });
});

function onToggleFavorite(id) {
    const contact = contacts.value.find(contact => contact.id === id);
    contact.favorite = !contact.favorite;
}

function onRemove(id) {
    contacts.value = contacts.value.filter(contact => contact.id !== id);
}

function onCreate(contact) {
    contacts.value.push({ id: Date.now(), ...contact, remote: false, favorite: false });
}
</script>

<template>
    <h1>Annuaire du service</h1>
    <p class="muted">{{ contacts.length }} contacts, dont {{ favoritesCount }} en favori.</p>

    <PageSection>
        <template #title>Nouveau contact</template>
        <ContactForm @create="onCreate" />
    </PageSection>

    <PageSection>
        <template #title>Contacts</template>
        <SearchBar v-model="search" />

        <p v-if="filteredContacts.length === 0" class="muted">Aucun contact trouvé.</p>

        <div class="contact-list">
            <ContactCard
                v-for="contact in filteredContacts"
                :key="contact.id"
                :contact="contact"
                @toggle-favorite="onToggleFavorite"
                @remove="onRemove"
            />
        </div>
    </PageSection>
</template>

<style scoped>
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
</style>
