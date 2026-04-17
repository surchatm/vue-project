<template>
  <main>
    <h1>Vue 3 ⭐ Composition API</h1>
    <br />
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

    <br/><br/>
    
    <h2>Blog Posts</h2>
    <PostsList :posts="posts" />
  </main>
</template>

<script lang="ts">
  import PostList from '../components/PostList.vue';
  import { computed, ref, watch, watchEffect } from 'vue'

  export default {
    name: 'Home',
    components: { PostsList: PostList },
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
      const names = ref(['Alice', 'Bob', 'Charlie', 'David', 'Eve', 'Frank', 'Grace', 'Heidi', 'Ivan', 'Judy', 'Loic', 'Marc'])

      watch(search, (newValue) => {
        console.log('Search term changed:', newValue)
      })

      watchEffect(() => {
        console.log('Search term is now:', search.value)
      })

      const matchingNames = computed(() => {
        return names.value.filter(name => name.toLowerCase().includes(search.value.toLowerCase()))
      })

      const posts = ref([
        { id: 1, title: 'Vue 3 Composition API', body: 'Learn about the new Composition API in Vue 3.' },
        { id: 2, title: 'Reactivity in Vue 3', body: 'Explore the reactivity system in Vue 3.' },
        { id: 3, title: 'Vue 3 vs Vue 2', body: 'Compare the differences between Vue 3 and Vue 2.' }
      ])

      return { name, job, handleClick, p, names, search, matchingNames, posts }
    }
  }
</script>