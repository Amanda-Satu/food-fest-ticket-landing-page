<template>
  <div class="app">
    <HeaderSection />
    <TicketList />
  </div>
</template>

<script setup>
import HeaderSection from "./components/HeaderSection.vue";
import TicketList from "./components/TicketList.vue";
</script>

<style>
body {
  background: #808080;
  margin: 0;
  font-family: "Inter", sans-serif;
}
</style>
