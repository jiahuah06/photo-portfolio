<script setup>
import { RouterLink } from 'vue-router'

const featured = [
  { src: '/images/featured/photo-1.jpg', alt: 'Hooker Lake Sunset', title: 'Hooker Lake Sunset' },
  { src: '/images/featured/photo-2.jpg', alt: 'Cathedral Cove Sunset', title: 'Cathedral Cove Sunset' },
  { src: '/images/featured/photo-3.jpg', alt: 'Wanaka Tree Sunrise', title: 'Wanaka Tree Sunrise' },
]
</script>

<template>
  <section class="hero-fullscreen">
    <img class="hero-bg" src="/images/hero-bg.jpg" alt="" width="1920" height="1080" fetchpriority="high" />
    <div class="hero-content">
      <h1>Jiahua Huang</h1>
      <p>Landscape photography hobbyist</p>
    </div>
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