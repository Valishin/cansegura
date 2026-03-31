<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'

// Ref para detectar si hemos hecho scroll suficiente
const scrolled = ref(false)
const scrollThreshold = 100 // px desde arriba para activar cambios

// Función que revisa el scroll
const handleScroll = () => {
  scrolled.value = window.scrollY > scrollThreshold
}

// Computed para clases dinámicas
const headerClasses = computed(() => ({
  'header-top': !scrolled.value, // estilo cuando está arriba
  'header-scrolled': scrolled.value, // estilo cuando scrolleas
}))

// Eventos
onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
<template>
  <header :class="['b-header', headerClasses]">
    <div class="b-header__inner">
      <div class="b-header__container o-container">
        <div class="b-header__wrapper-content">
          <div class="b-header__wrapper-logo">
            <div class="b-header__wrapper-logo-title">
              <div class="b-header__logo-title o-font-display-3">Can Segura</div>
            </div>
            <div class="b-header__wrapper-logo-subtitle">
              <div class="b-header__logo-subtitle o-font-display-body">Luxury Retreat</div>
            </div>
          </div>
          <nav class="b-header__nav">
            <ul class="b-header__list">
              <li class="b-header__item"><a href="#">Home</a></li>
              <li class="b-header__item"><a href="#">Rooms</a></li>
              <li class="b-header__item"><a href="#">Facilities</a></li>
              <li class="b-header__item"><a href="#">Contact</a></li>
            </ul>
          </nav>
        </div>
      </div>
    </div>
  </header>
</template>
<style lang="scss" scoped>
.b-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 10;
  &__inner {
    display: flex;
    align-items: center;
    height: 80px;
    transition: all 0.3s ease-in-out;
    .header-scrolled & {
      background-color: var(--color-white);
    }
  }
  &__nav {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    flex-grow: 1;
  }
  &__list {
    display: flex;
    gap: 2rem;
    list-style: none;
  }
  &__item a {
    color: var(--color-white);
    text-decoration: none;
    font-weight: bold;
    transition: color 0.3s ease;
    .header-scrolled & {
      color: var(--color-primary);
    }

    &:hover {
      color: var(--color-secondary);
    }
  }
  &__wrapper-content {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
  }
  &__wrapper-logo {
    display: flex;
    flex-direction: column;
  }
  &__logo-title {
    color: var(--color-white);
    transition: all 0.3s ease-in-out;
    .header-scrolled & {
      color: var(--color-primary);
    }
  }
  &__logo-subtitle {
    color: var(--color-secondary);
  }
}
</style>
