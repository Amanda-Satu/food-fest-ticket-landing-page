<script setup>
const props = defineProps({
  id: Number,
  name: String,
  price: Number,
  benefits: Array,
  featured: Boolean,
  favourited: Boolean
});

const emit = defineEmits(["toggle-favourite"]);
</script>

<template>
  <div :class="['card', featured ? 'featured' : '']">
    <h2>{{ name }}</h2>
    <p class="price">R{{ price }}</p>
    <ul>
      <li v-for="b in benefits" :key="b">{{ b }}</li>
    </ul>

    <button 
      class="fav-btn"
      @click="emit('toggle-favourite', id)"
    >
      {{ favourited ? '★ Favourited' : '☆ Favourite' }}
    </button>
  </div>
</template>

<style scoped>
.card {
  background: #696969;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}
.card:hover {
  transform: translateY(-5px);
}
.featured {
  border: 3px solid #ff9800;
  background: #fcc96f;
}
.fav-btn {
  margin-top: 1rem;
  background: none;
  border: 1px solid #333;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  cursor: pointer;
}
</style>
