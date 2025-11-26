<script setup>
    import { ref } from 'vue';

    const isDisabled = ref(false);
</script>

<template>
    <input type="checkbox" v-model="isDisabled" /> Disable Button
    <button :disabled="isDisabled">Submit</button>
    <p>Is disabled : {{ isDisabled }}</p>
</template>