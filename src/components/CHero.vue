<script setup lang="ts"></script>

<template>
  <div class="c-hero">
    <div class="c-hero__inner">
      <div>
        <div class="c-hero__velo"></div>
        <img class="c-hero__image" src="../../public/images/Slide-Home.jpg" alt="" srcset="" />
      </div>
      <div class="c-hero__container o-container">
        <div class="c-hero__col o-col-10@md o-col-push-1@md o-col-8@sm o-col-4@xs">
          <div class="c-hero__wrapper-overline">
            <p class="c-hero__overline o-font-overline">BIENVENIDOS A</p>
          </div>
          <div class="c-hero__wrapper-title">
            <h1 class="c-hero__title o-font-display-1">Hotel Can Segura</h1>
          </div>
          <div class="c-hero__wrapper-subtitle">
            <p class="c-hero__subtitle">
              Una experiencia de lujo y elegancia en el corazón de la costa Brava
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.c-hero {
  height: 100vh;

  &__inner {
    display: flex;
    align-items: center;
    height: 100%;
  }
  &__wrapper-title {
    text-align: center;
  }
  &__title {
    color: var(--color-white);
  }
  &__subtitle {
    text-align: center;
    color: var(--color-secondary);
  }
  &__wrapper-overline {
    text-align: center;
    &::before {
      content: '';
      display: block;
      width: 30%;
      height: 1px;
      background-color: var(--color-secondary);
      margin-bottom: 0.5rem;
      margin-left: auto;
      margin-right: auto;
    }
  }
  &__overline {
    color: var(--color-secondary);
  }
  &__image {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    z-index: -2;
  }
  &__velo {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(31, 58, 74, 0.5);
    z-index: -1;
  }
}
</style>
