<script setup>
import { computed, ref } from "vue";
import socksGreenImg from "@/assets/images/socks_green.jpeg";
import socksBlueImg from "@/assets/images/socks_blue.jpeg";
import ReviewForm from "./ReviewForm.vue";
import ReviewList from "./ReviewList.vue";

const product = ref("Products");
const reviews = ref([]);
const selectedVariant = ref(0);
const brand = ref("Bobur Akh");
const details = ref(["50% cotton", "30% wool", "20% polyester"]);
const emit = defineEmits(["increment"]);
const incrementCart = () => {
  emit("increment");
};

const addReview = (review) => {
  reviews.value.push(review);
};
const props = defineProps({
  premium: {
    type: Boolean,
    required: true,
  },
});

const variants = ref([
  { id: 1, color: "green", image: socksGreenImg, quantity: 50 },
  { id: 2, color: "blue", image: socksBlueImg, quantity: 0 },
]);

const title = computed(() => {
  return brand.value + " " + product.value;
});

// To'g'rilangan image mantiqi
const image = computed(() => {
  return variants.value[selectedVariant.value].image;
});

const shipping = computed(() => {
  if (props.premium) {
    return "Free";
  } else {
    return 2.99 + "$";
  }
});

const inStock = computed(() => {
  return variants.value[selectedVariant.value].quantity > 0;
});
// const a = () => cart.value++;
const updateVariant = (index) => {
  selectedVariant.value = index;
};
</script>
<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <img :src="image" alt="socks" />
      </div>
      <div class="product-info">
        <h1>{{ title }}</h1>
        <!-- Dinamik yozuv -->
        <p v-if="inStock">In stock</p>
        <p v-else style="color: red">Out of stock</p>
        <p>shipping {{ shipping }}</p>
        <ul>
          <li v-for="detail in details" :key="detail">{{ detail }}</li>
        </ul>
        <div
          class="color-circle"
          :style="{ backgroundColor: variant.color }"
          v-for="(variant, index) in variants"
          :key="variant.id"
          @mouseover="updateVariant(index)"
        ></div>
        <button
          class="button"
          :class="{ disabledButton: !inStock }"
          @click="incrementCart"
          :disabled="!inStock"
        >
          Add to cart
        </button>
      </div>
    </div>
    <ReviewList :reviews="reviews"></ReviewList>
    <ReviewForm @review-submitted="addReview"></ReviewForm>
  </div>
</template>
