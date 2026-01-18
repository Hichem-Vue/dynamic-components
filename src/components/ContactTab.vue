<template>
  <div class="tab-content">
    <h2>Contact Us</h2>
    <form>
      <input type="text" v-model="name" placeholder="Name" />

      <input type="email" v-model="email" placeholder="Email" />

      <textarea cols="30" rows="10" v-model="text" placeholder="Your Text"></textarea>

      <div class="btns">
        <button @click="$emit('backHome')">Back Home</button>
        <button>Send</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const text = ref('')
</script>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 20px;
}
form input,
form textarea {
  border: 1px solid #eee;
  border-radius: 5px;
  padding: 10px;
}

form input:focus,
form textarea:focus {
  outline-color: #42b983;
}

form .btns {
  display: flex;
  gap: 10px;
}
</style>
