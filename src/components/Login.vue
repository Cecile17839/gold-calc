<template>
    <div class="card">
      <h2>Login</h2>
  
      <label>Username</label>
      <input v-model="username" />
  
      <label>Password</label>
      <input v-model="password" type="password" />
  
      <button @click="login">Login</button>
    </div>
  </template>
  
  <script>
  export default {
    emits: ["logged-in"],
    data() {
      return {
        username: "customer",
        password: "1234"
      };
    },
    methods: {
      login() {
        this.$emit("logged-in");
      }
    }
  };
  </script>

