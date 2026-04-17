<template>
  <main>
    <h1>Home</h1>
    <p ref="p">My name is {{ name }} and I'm {{ job }}</p>
    <br/>
    <p><input type="text" size="30" v-model="name" placeholder="Type your name..."></p>
    <p><input type="text" size="30" v-model="job" placeholder="Type your job..."></p>
    <br/>
    <button @click="handleClick">Click me</button>

    <br/><br/>
    
    <input type="text" v-model="search" placeholder="Search for a name...">
    <br/><br/>
    <p>Searching for: {{ search }}</p>
    <div v-for="name in matchingNames" :key="name">{{ name }}</div>
  </main>
</template>

<script lang="ts">
  import { computed, ref } from 'vue'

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

      const search = ref('')
      const names = ref(['Alice', 'Bob', 'Charlie', 'David', 'Eve ', 'Frank', 'Grace', 'Heidi', 'Ivan', 'Judy', 'Loic', 'Marc'])

      const matchingNames = computed(() => {
        return names.value.filter(name => name.toLowerCase().includes(search.value.toLowerCase()))
      })

      return { name, job, handleClick, p, names, search, matchingNames }
    },
    created() {
      console.log('Home component created');
    },
    mounted() { 
      console.log('Home component mounted');
    },
  }
</script>