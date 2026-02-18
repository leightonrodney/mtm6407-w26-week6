<script setup>

import { ref } from 'vue';

const siteName = ref('MyCoolSite');
const greeting = ref(`Welcome to ${siteName.value}, where everything about this site is super cool!`);

const lowBalanceGreeting = "Interest rates for our Savings accounts are 1.3%";
const highBalanceGreeting = "Invest in the S&P 500 with our managaed/un-managed plans";

const userBalance = 200;

const menuItems = ref([
  {
    name: 'Home',
    url: '/'
  },
  {
    name: 'About',
    url: '/about'
  },
  {
    name: 'Portfolio',
    url: '/portfolio'
  },
  {
    name: 'Contact',
    url: '/contact'
  }
]);


</script>

<template>

  <main>

    <nav>
      <ul>
        <li v-for="menuItem in menuItems" :key="menuItem.url">
          <a v-bind:href="menuItem.url" :title="menuItem.name">{{ menuItem.name }}</a>
        </li>
      </ul>
    </nav>

    <section id="content">

      <h1>{{ siteName }}</h1>
      <p>{{ greeting }}</p>
      
      <div>
        <h2 v-if="userBalance < 1000">{{ lowBalanceGreeting }}</h2>
        <h2 v-else>{{ highBalanceGreeting }}</h2>
      </div>

    </section>


  </main>

</template>

<style scoped>

nav {
  display: flex;
}

ul {
  display: flex;
  gap: 30px;
  list-style: none;
  font-family: sans-serif;
}

</style>
