<script setup>
import ProductDisplay from "./components/ProductDisplay.vue";
import { ref } from "vue";
import ReviewForm from "./components/ReviewForm.vue";
const cart = ref(0);
const premium = ref(false);
const upDateCart = (id) => {
  cart.value++;
};
</script>

<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart({{ cart }})</div>
  <ProductDisplay :premium="premium" @increment="upDateCart"></ProductDisplay>
</template>
