<script setup>
defineProps(["contact"]);
const emit = defineEmits(["toggle-favorite", "remove"]);
</script>

<template>
    <article class="contact-card" :class="{ 'contact-card--remote': contact.remote }">
        <h2 class="contact-card__name">
            <span v-if="contact.favorite" class="contact-card__star">★</span>
            {{ contact.firstName }} {{ contact.lastName.toUpperCase() }}
        </h2>
        <p>Service : {{ contact.service }}</p>
        <a :href="'mailto:' + contact.email">{{ contact.email }}</a>

        <div class="contact-card__actions">
            <button type="button" class="btn btn--light" @click="emit('toggle-favorite', contact.id)">
                {{ contact.favorite ? "Retirer des favoris" : "Ajouter aux favoris" }}
            </button>
            <button type="button" class="btn btn--danger" @click="emit('remove', contact.id)">Supprimer</button>
        </div>
    </article>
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
</style>
