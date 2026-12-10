<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { RouterLink } from 'vue-router'

const open = ref(false)
const header = ref(null)
const toggleBtn = ref(null)

function onKeydown(e) {
  if (e.key === 'Escape' && open.value) {
    open.value = false
    toggleBtn.value?.focus()
  }
}

function onDocClick(e) {
  if (header.value && !header.value.contains(e.target)) open.value = false
}

const mq = window.matchMedia('(min-width: 701px)')
function onResize(e) {
  if (e.matches) open.value = false
}

onMounted(() => {
  document.addEventListener('keydown', onKeydown)
  document.addEventListener('click', onDocClick)
  mq.addEventListener('change', onResize)
})

onUnmounted(() => {
  document.removeEventListener('keydown', onKeydown)
  document.removeEventListener('click', onDocClick)
  mq.removeEventListener('change', onResize)
})
</script>

<template>
  <header class="site-header" ref="header">
    <nav class="nav" aria-label="Main">
      <RouterLink to="/" class="logo">
        <img src="/images/logo.svg" alt="Jiahua Huang – Home" height="45" />
      </RouterLink>

      <button
        ref="toggleBtn"
        class="nav-toggle"
        aria-label="Toggle menu"
        :aria-expanded="open"
        aria-controls="nav-links"
        @click="open = !open"
      >
        <span></span><span></span><span></span>
      </button>

      <ul class="nav-links" :class="{ open }" id="nav-links" @click="open = false">
        <li><RouterLink to="/">Home</RouterLink></li>
        <li><RouterLink to="/gallery">Gallery</RouterLink></li>
        <li><RouterLink to="/about">About</RouterLink></li>
        <li><RouterLink to="/contact">Contact</RouterLink></li>
      </ul>
    </nav>
  </header>
</template>