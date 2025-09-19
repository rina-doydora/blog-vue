<script setup>
import { ref } from 'vue'
import { RouterLink, RouterView } from 'vue-router'

const posts = ref([])

function addPost(newPost) {
  posts.value.unshift({
    ...newPost,
    id: Date.now(),
    name: 'Admin',
    date: new Date().toISOString().slice(0, 10),
    saved: false
  })
}

function deletePost(id) {
  posts.value = posts.value.filter(post => post.id !== id)
}

function toggleSavePost(id) {
  const post = posts.value.find(post => post.id === id)
  if (post) post.saved = !post.saved
}
</script>

<template>
  <header>
    <nav>
      <div class="nav-left">
        <span class="logo">BlogVue</span>
      </div>
      <div class="nav-right">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/add-post">Add Post</RouterLink>
      </div>
    </nav>
  </header>

  <RouterView
    :posts="posts"
    :add-post="addPost"
    :delete-post="deletePost"
    :toggle-save-post="toggleSavePost"
  />
</template>

<style lang="scss" scoped>
header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: linear-gradient(90deg, #90caf9 0%, #64b5f6 100%);
  box-shadow: 0 2px 8px rgba(100,181,246,0.08);
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  border-bottom: 1px solid #90caf9;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: #fff;
  letter-spacing: 1px;
}

nav a {
  color: #fff;
  padding: 7px 18px;
  border-radius: 6px;
  transition: background 0.2s, color 0.2s;
  margin-right: 0.5rem;
  text-decoration: none;
  font-weight: 500;
  font-size: 1.08rem;
}

nav a:last-child {
  margin-right: 0;
}

nav a:hover {
  background-color: #42a5f5;
  color: #e3f2fd;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
</style>