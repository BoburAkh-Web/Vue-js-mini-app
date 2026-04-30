<script setup>
defineProps({
  reviews: {
    type: Array,
    required: true,
  },
});
</script>

<template>
  <div class="review-container">
    <h2>Reviews</h2>
    <ul>
      <li v-for="(review, index) in reviews" :key="index">
        <span>{{ review.name }} gave this {{ review.rating }} stars</span>
        <br />
        <br />
        <span>{{ review.content }}</span>
      </li>
    </ul>
  </div>
</template>
