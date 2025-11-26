<script setup>
import { ref } from 'vue'

const childMessage = ref('Hello from Parent')

const handleClick = () => {
    childMessage.value = 'Hello from Child'
}
const emit = defineEmits(['MyEvent']);
const handleClickFromParent = () => {
    emit('MyEvent', 'Hello from child');
}

</script>

<template>
    <h2>Parent Components</h2>
    <p>{{ childMessage }}</p>
    <button @click="handleClick">Click Me</button>
    <button @click="handleClickFromParent">Click Me From Parent</button>
    <slot name="myHeader">Default Header</slot>
</template>
