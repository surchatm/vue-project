<template>
    <div class="post-list">
        <div v-for="post in posts" :key="post.id" class="post-item">
            <SinglePost :post="post" />
        </div>
    </div>
</template>

<script>
import SinglePost from './SinglePost.vue';

export default {
    name: 'postList',
    props: ['posts'],
    components: { SinglePost },
    setup(props) {
        console.log('PostList component setup with posts:', props.posts);
    }
};
</script>

<style scoped>
.post-list {
    padding-top: 15px;
    padding-bottom: 15px;
}

.post-item {
    border: 1px solid #ddd;
    padding: 15px;
    margin-bottom: 10px;
    border-radius: 4px;
}
</style>