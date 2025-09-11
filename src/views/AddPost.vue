<script setup>
import Wrapper from '@/components/Wrapper.vue';

const dummyPost = {
  name: 'Admin',
  date: '2025-09-10',
  title: 'Add New Post',
  body: ''
};
</script>

<template>
  <div class="container">
    <div class="card">
      <Wrapper :post="dummyPost">
        <form>
          <h3>Add a New Post</h3>
          <div>
            <label>Post Title</label>
            <input type="text" placeholder="Enter post title"/>
          </div>
          <div>
            <label>Post Content</label>
            <textarea rows="5" placeholder="Write your post..."></textarea>
          </div>
          <div class="actions">
            <button type="submit">Add</button>
          </div>
        </form>
      </Wrapper>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  background: linear-gradient(135deg, #e0e7ff 0%, #fff 100%);
  padding-top: 48px;
}

.card {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.10);
  padding: 2.5rem 2.5rem 2rem 2.5rem;
  width: 100%;
  max-width: 540px;
}

form {
  width: 100%;

  h3 {
    margin-bottom: 2rem;
    font-size: 2rem;
    color: #2d3748;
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
      color: #4a5568;
      font-size: 1.05rem;
    }

    input,
    textarea {
      width: 100%;
      padding: 0.85rem 1rem;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 1.08rem;
      background-color: #f8fafc;
      transition: border-color 0.2s, box-shadow 0.2s;

      &:focus {
        border-color: #6366f1;
        box-shadow: 0 0 0 2px #a5b4fc;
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
    background-color: #6366f1;
    color: #fff;
    font-size: 1.08rem;
    font-weight: 600;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    box-shadow: 0 2px 8px rgba(99,102,241,0.08);
    transition: background-color 0.2s;

    &:hover {
      background-color: #4338ca;
    }
  }
}
</style>