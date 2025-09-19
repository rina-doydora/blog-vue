<script setup>
const props = defineProps({
  post: Object
})
const emit = defineEmits(['delete', 'save'])
</script>

<template>
  <div>
    <div class="header">
      <span>Written by {{ post.name }} on {{ post.date }}</span>
      <div>
        <button class="del" @click="$emit('delete')">Delete</button>
        <button class="save" @click="$emit('save')">
          {{ post.saved ? 'Saved' : 'Save' }}
        </button>
      </div>
    </div>
    <h1>{{ post.title }}</h1>
    <p>{{ post.body }}</p>
    <slot />
  </div>
</template>

<style scoped lang="scss">
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;

  span {
    color: #888;
    font-size: 0.95rem;
  }

  button {
    background: #fbeaea;
    border: none;
    border-radius: 6px;
    padding: 8px 16px;
    margin-left: 8px;
    font-weight: 600;
    color: #800000;
    cursor: pointer;
    transition: background 0.2s;
  }
  .del:hover {
    background: #a94442;
    color: #fff;
  }
  .save:hover {
    background: #800000;
    color: #fff;
  }
}
</style>