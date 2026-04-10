<template>
  <main>
    <h1>Home</h1>
    <p ref="p">My name is {{ name }} and I'm {{ job }}</p>
    <button @click="handleClick">Click me</button>
  </main>
</template>

<script lang="ts">
  import { ref } from 'vue'

  export default {
    name: 'Home',
    setup() {
      console.log('Home component setup');

      const p = ref<HTMLParagraphElement | null>(null)

      const name = ref("Loic")
      const job = ref("the CEO of CustomsBridge")

      const handleClick = () => {
        if (!p.value) return

        console.log(p, p.value);

        if (p.value.style.color === 'red') {
          p.value.style.color = 'black'
          name.value = "Loic"
          job.value = "the CEO of CustomsBridge"
        } else {
          p.value.style.color = 'red'
          name.value = "Lolo the boss"
          job.value = "the best bidouilleur!"
        }
      }

      return { name, job, handleClick, p }
    },
    created() {
      console.log('Home component created');
    },
    mounted() { 
      console.log('Home component mounted');
    },
  }
</script>