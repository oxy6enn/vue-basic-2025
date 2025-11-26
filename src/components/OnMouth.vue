<script setup>
    import { ref , onMounted } from 'vue';
    const mounth = ref('January');
    onMounted(()=> {
        mounth.value = 'Febuary';
    })

</script>

<template> 
    <p>selected month : {{ mounth }}</p>
</template>