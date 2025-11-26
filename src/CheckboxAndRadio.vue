<script setup>
    import { ref } from 'vue';
    const isChecked = ref(false);
    const selectedOption = ref('');
    const options = ref([
        {key: '100', value : 'Java'},
        {key: '200', value : 'PHP'},
        {key: '300', value : 'Python'}
    ])
</script>

<template>
    <input type="checkbox" v-model="isChecked" /> Agree to terms and conditions
    <p>Is checked : {{ isChecked  }}</p>
    <span v-for="option in options" :key="option.key">
        <input type="radio" :value="option.value" v-model="selectedOption" /> 
        {{ option.value }}
    </span>
    <p>Selected Option : {{ selectedOption }}</p>
</template> 