<script setup>
import TicketCard from "./TicketCard.vue";
import { ref } from "vue";
import { tickets as ticketData } from "../tickets.js";

const tickets = ref(ticketData);

function toggleFavourite(id) {
  const tier = tickets.value.find(t => t.id === id);
  tier.favourited = !tier.favourited;
}
</script>

<template>
  <div class="ticket-container">
    <TicketCard
      v-for="t in tickets"
      :key="t.id"
      v-bind="t"
      @toggle-favourite="toggleFavourite"
    />
  </div>
</template>

<style scoped>
.ticket-container {
  display: grid;
  gap: 1.5rem;
  padding: 1rem;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
</style>
