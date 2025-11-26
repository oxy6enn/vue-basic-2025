<script setup>
    import { ref } from 'vue';
    const selectedOption = ref('');
    const options = ref(['Option 1', 'Option 2', 'Option 3']);
</script>

<template>
    <select v-model="selectedOption">
        <option v-for="option in options" :key="option">
            {{ option }}
        </option>
    </select>

    <p>Selected Option : {{ selectedOption }}</p>
</template>