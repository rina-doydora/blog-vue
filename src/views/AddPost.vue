<script setup>
import { reactive, computed } from 'vue'
import Wrapper from '@/components/Wrapper.vue'

const props = defineProps({
  addPost: Function
})

const dummyPost = {
  name: 'Admin',
  date: new Date().toISOString().slice(0, 10),
  title: 'Add New Post',
  body: ''
}
const post = reactive({
  title: '',
  body: ''
})

const isFormInvalid = computed(() => post.title === '' || post.body === '')

function handleSubmit() {
  props.addPost({
    title: post.title,
    body: post.body
  })
  post.title = ''
  post.body = ''
  alert('Post Added!')
}
</script>

<template>
  <div class="container">
    <div class="card">
      <Wrapper :post="dummyPost">
        <form @submit.prevent="handleSubmit">
          
          <div>
            <label>Post Title</label>
            <input
              type="text"
              placeholder="Enter post title"
              v-model="post.title"
            />
          </div>
          <div>
            <label>Post Content</label>
            <textarea
              rows="5"
              placeholder="Write your post..."
              v-model="post.body"
            ></textarea>
          </div>
          <div class="actions">
            <button type="submit" :disabled="isFormInvalid">Add</button>
          </div>
        </form>
      </Wrapper>
    </div>
  </div>
</template>

<style lang="scss" scoped>
$maroon: #800000;
$maroon-light: #a94442;
$maroon-bg: #fbeaea;

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  background: linear-gradient(135deg, $maroon-bg 0%, #fff 100%);
  padding-top: 48px;
}

.card {
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 6px 32px rgba(128,0,0,0.13);
  padding: 2.5rem 2.5rem 2rem 2.5rem;
  width: 100%;
  max-width: 540px;
  border: 2px solid $maroon-light;
}

form {
  width: 100%;

  h3 {
    margin-bottom: 2rem;
    font-size: 2rem;
    color: $maroon;
    font-weight: 700;
    letter-spacing: 0.5px;
    text-align: center;
  }

  div {
    margin-bottom: 1.5rem;

    label {
      display: block;
      margin-bottom: 0.5rem;
      font-weight: 600;
      color: $maroon-light;
      font-size: 1.05rem;
    }

    input,
    textarea {
      width: 100%;
      padding: 0.85rem 1rem;
      border: 1.5px solid $maroon-light;
      border-radius: 8px;
      font-size: 1.08rem;
      background-color: #fdf6f6;
      transition: border-color 0.2s, box-shadow 0.2s;

      &:focus {
        border-color: $maroon;
        box-shadow: 0 0 0 2px #f8d7da;
        outline: none;
        background-color: #fff;
      }
    }
  }

  .actions {
    display: flex;
    justify-content: flex-end;
  }

  button {
    padding: 0.85rem 2rem;
    background-color: $maroon;
    color: #fff;
    font-size: 1.08rem;
    font-weight: 600;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    box-shadow: 0 2px 8px rgba(128,0,0,0.10);
    transition: background-color 0.2s, box-shadow 0.2s;

    &:hover {
      background-color: $maroon-light;
      box-shadow: 0 4px 16px rgba(128,0,0,0.18);
    }

    &:disabled {
      background-color: #ccc;
      cursor: not-allowed;
      color: #fff;
    }
  }
}
</style>