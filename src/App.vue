<script setup>
const contact = {
    firstName: 'Camille',
    lastName: 'Durand',
    service: 'Accueil',
    email: 'camille.durand@exemple.fr',
    remote: true,
    skills: ['Accueil du public', 'Prise de rendez-vous', 'Bureautique'],
};

const contacts = [
    { id: 1, firstName: 'Camille', lastName: 'Durand', service: 'Accueil', email: 'camille.durand@exemple.fr', remote: true },
    { id: 2, firstName: 'Lucas', lastName: 'Martin', service: 'Comptabilité', email: 'lucas.martin@exemple.fr', remote: false },
    { id: 3, firstName: 'Inès', lastName: 'Bernard', service: 'Informatique', email: 'ines.bernard@exemple.fr', remote: true },
    { id: 4, firstName: 'Hugo', lastName: 'Petit', service: 'Accueil', email: 'hugo.petit@exemple.fr', remote: false },
    { id: 5, firstName: 'Léa', lastName: 'Robert', service: 'Ressources humaines', email: 'lea.robert@exemple.fr', remote: false },
];
</script>

<template>
    <h1>Annuaire du service</h1>

    <article class="contact-card" :class="{ 'contact-card--remote': contact.remote }">
        <h2 class="contact-card__name">{{ contact.firstName }} {{ contact.lastName.toUpperCase() }}</h2>
        <p>Service : {{ contact.service }}</p>
        <a :href="'mailto:' + contact.email">{{ contact.email }}</a>

        <p v-if="contact.remote" class="badge badge--remote">En télétravail</p>
        <p v-else class="badge">Sur site</p>

        <h3 class="contact-card__subtitle">Compétences</h3>
        <ul class="contact-card__skills">
            <li v-for="skill in contact.skills" :key="skill">{{ skill }}</li>
        </ul>
    </article>

    <h2>Tous les contacts ({{ contacts.length }})</h2>
    <div class="table-wrapper">
        <table class="contacts-table">
            <thead>
                <tr>
                    <th>Nom</th>
                    <th>Service</th>
                    <th>E-mail</th>
                    <th>Présence</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="person in contacts" :key="person.id">
                    <td>{{ person.firstName }} {{ person.lastName }}</td>
                    <td>{{ person.service }}</td>
                    <td><a :href="'mailto:' + person.email">{{ person.email }}</a></td>
                    <td>{{ person.remote ? "Télétravail" : "Sur site" }}</td>
                </tr>
            </tbody>
        </table>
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

.badge {
    display: block;
    width: fit-content;
    margin-top: 0.5rem;
    padding: 0.1rem 0.6rem;
    border-radius: 999px;
    background: #eef0f3;
    color: var(--muted);
    font-size: 0.85rem;
    font-weight: 600;
}

.badge--remote {
    background: #e8f6eb;
    color: var(--green);
}

.table-wrapper {
    overflow-x: auto;
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 10px;
}

.contacts-table {
    width: 100%;
    border-collapse: collapse;
}

.contacts-table th,
.contacts-table td {
    padding: 0.6rem 0.75rem;
    border-bottom: 1px solid var(--border);
    text-align: left;
    white-space: nowrap;
}

.contacts-table th {
    background: #f8f9fb;
}
</style>
