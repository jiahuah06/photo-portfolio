<script setup>
import { RouterLink } from 'vue-router'

const featured = [
  { src: '/images/featured/photo-1.jpg', alt: 'Alpine lake at sunrise with mist', title: 'Alpine lake at sunrise' },
  { src: '/images/featured/photo-2.jpg', alt: 'Describe photo 2', title: 'Title for photo 2' },
  { src: '/images/featured/photo-3.jpg', alt: 'Describe photo 3', title: 'Title for photo 3' },
]
</script>

<template>
  <section class="hero-fullscreen">
    <img class="hero-bg" src="/images/hero-bg.jpg" alt="" width="1920" height="1080" fetchpriority="high" />
    <div class="hero-content">
      <h1>Jiahua Huang</h1>
      <p>Landscape photography hobbyist</p>
    </div>

    <RouterLink :to="{ hash: '#featured-work' }" class="scroll-down" aria-label="Scroll down">
      <span class="mouse"><span class="wheel"></span></span>
    </RouterLink>
  </section>

  <section id="featured-work" class="featured" aria-labelledby="featured-heading">
    <h2 class="section-title" id="featured-heading">Featured Work</h2>

    <div class="featured-grid">
      <RouterLink v-for="photo in featured" :key="photo.src" to="/gallery" class="featured-item">
        <figure>
          <div class="featured-img">
            <img :src="photo.src" :alt="photo.alt" width="1200" height="800" loading="lazy" />
          </div>
          <figcaption>{{ photo.title }}</figcaption>
        </figure>
      </RouterLink>
    </div>

    <p class="view-all"><RouterLink to="/gallery">View full gallery</RouterLink></p>
  </section>
</template>