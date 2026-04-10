<template>
  <main>
    Home
  </main>
</template>

<script lang="ts">
  export default {
    name: 'Home',
    setup() {
      console.log('Home component setup');
    },
    created() {
      console.log('Home component created');
    },
    mounted() { 
      console.log('Home component mounted');
    },
  }
</script>