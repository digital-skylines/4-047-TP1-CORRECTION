<template>
    <section class="page-section">
        <h2 class="page-section__title">
            <slot name="title" />
        </h2>
        <slot />
    </section>
</template>

<style scoped>
.page-section {
    margin-top: 2rem;
}

.page-section__title {
    padding-bottom: 0.5rem;
    border-bottom: 2px solid var(--border);
    font-size: 1.35rem;
}
</style>
