<script setup>
import Wrapper from '@/components/Wrapper.vue'
const props = defineProps({
  posts: Array,
  deletePost: Function,
  toggleSavePost: Function
})
</script>

<template>
  <main>
    <div class="container">
      <div class="posts">
        <div v-for="post in posts" :key="post.id" class="post-card">
          <Wrapper
            :post="post"
            @delete="() => props.deletePost(post.id)"
            @save="() => props.toggleSavePost(post.id)"
          />
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped lang="scss">
$maroon: #800000;
$maroon-light: #a94442;
$maroon-bg: #fbeaea;

.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 0 16px;
}

.posts {
  display: flex;
  flex-wrap: wrap;
  gap: 32px;
  justify-content: center;
}

.post-card {
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 6px 32px rgba(128,0,0,0.13);
  padding: 2rem 2.5rem 1.5rem 2.5rem;
  width: 100%;
  max-width: 400px;
  border: 2px solid $maroon-light;
  transition: box-shadow 0.2s, transform 0.2s;
  margin-bottom: 16px;
}

.post-card:hover {
  box-shadow: 0 8px 32px rgba(128,0,0,0.18);
  transform: translateY(-4px) scale(1.02);
  border-color: $maroon;
  background: $maroon-bg;
}
</style>