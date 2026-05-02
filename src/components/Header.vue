<template>
  <header class="site-header">
    <nav class="navbar" aria-label="Головна навігація">
      <router-link class="logo" to="/">Tamara Korol</router-link>

      <ul class="nav-list">
        <li>
          <router-link to="/">Main page</router-link>
        </li>
        <li>
          <router-link to="/projects">Projects</router-link>
        </li>
        <li>
          <router-link to="/contacts">Contacts</router-link>
        </li>
      </ul>

      <button class="theme-button" type="button" @click="$emit('toggle-theme')">
        {{ isDarkTheme ? "Light theme" : "Dark theme" }}
      </button>
    </nav>
  </header>
</template>

<script setup>
defineProps({
  isDarkTheme: {
    type: Boolean,
    required: true
  }
});

defineEmits(["toggle-theme"]);
</script>