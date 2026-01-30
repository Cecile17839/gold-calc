<template>
  <Login v-if="!loggedIn" @logged-in="loggedIn = true" />

  <div v-else>
    <GoldCalculator purity="24k" :rate="9890.88" />
    <GoldCalculator purity="22k" :rate="9079.83" />
    <GoldCalculator purity="21k" :rate="8654.52" />
    <GoldCalculator purity="18k" :rate="7418.16" />
    <GoldCalculator purity="14k" :rate="5786.17" />
    <GoldCalculator purity="10k" :rate="4124.50" />
    <GoldCalculator purity="6k"  :rate="2472.72" />
  </div>
</template>

<script>
import Login from "./components/Login.vue";
import GoldCalculator from "./components/GoldCalculator.vue";

export default {
  components: { Login, GoldCalculator },
  data() {
    return {
      loggedIn: false
    };
  }
};
</script>

