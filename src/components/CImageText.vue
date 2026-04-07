<script setup lang="ts"></script>
<template>
  <div class="c-image-text">
    <div class="c-image-text__inner">
      <div class="c-image-text__container o-container">
        <div class="c-image-text__col o-col-5@md o-col-4@sm o-col-4@xs">
          <div class="c-image-text__wrapper-image">
            <img
              class="c-image-text__image"
              src="../../public/images/canSeguraImage1.jpg"
              alt=""
              srcset=""
            />
          </div>
        </div>
        <div class="c-image-text__content o-col-6@md o-col-push-1@md o-col-4@sm o-col-4@xs">
          <div class="c-image-text__wrapper-overline">
            <p class="c-image-text__overline o-font-overline">nuestra historia</p>
          </div>
          <div class="c-image-text__wrapper-title">
            <h2 class="c-image-text__title o-font-display-2">
              Un Oasis de lujo y tranquilidad en la <br /><span>Costa Brava</span>
            </h2>
          </div>
          <div class="c-image-text__wrapper-text">
            <p class="c-image-text__text o-font-body">
              La historia comienza el <b>18 de diciembre de 1960</b>, cuando los abuelos
              <b>Pere Segura</b> y <b>Cinta Sayols</b> abrieron una pequeña taberna llamada
              <b>La Masía</b> en plena transformación turística de la Costa Brava. Con una cocina
              sencilla y de proximidad basada en productos del mar y recetas caseras, el negocio
              creció poco a poco hasta convertirse en la pensión familiar Can Segura. Con el paso
              del tiempo, la siguiente generación tomó el relevo: <b>Jordi Segura</b> y
              <b>Consol Pérez</b> dedicaron años de esfuerzo y trabajo constante para hacer crecer
              el proyecto sin perder su esencia de cercanía, sencillez y amor por la cocina.
            </p>
            <p class="c-image-text__text o-font-body">
              Hoy, la tercera generación continúa este legado familiar, manteniendo los valores que
              dieron origen al negocio y agradeciendo la confianza de quienes lo han acompañado
              durante el camino. <b>Can Segura</b> sigue siendo un pequeño hotel restaurante
              familiar, centrado en la cocina casera de proximidad, el cuidado de los detalles y el
              objetivo de que cada persona se sienta como en casa, con la ilusión de seguir
              mejorando y continuar este viaje durante muchos años más.
            </p>
          </div>
          <div class="c-image-text__wrapper-icons">
             <div class="c-image-text__wrapper-icon">
                <div class="c-image-text__icon-title o-font-display-3">70+</div>
                <div class="c-image-text__icon-subtitle">Años de historia</div>
             </div>
             <div class="c-image-text__wrapper-icon">
                <div class="c-image-text__icon-title o-font-display-3">20</div>
                <div class="c-image-text__icon-subtitle">Habitaciones</div>
             </div>
             <div class="c-image-text__wrapper-icon">
                <div class="c-image-text__icon-title o-font-display-3">5</div>
                <div class="c-image-text__icon-subtitle">Calificación</div>
             </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<style lang="scss" scoped>
@use '../scss/mixins/mixins' as mixins;
.c-image-text {
  &__inner {
    display: flex;
    align-items: center;
    padding: 4rem 0;
  }
  &__wrapper-image {
    position: relative;
    width: 100%;
    display: block;
    margin-bottom: 24px;
    &::after {
      content: '';
      width: 100%;
      height: 100%;
      position: absolute;
      top: 15px;
      left: 15px;
      z-index: -1;
      border: 2px solid var(--color-secondary);
    }

    @include mixins.av-aspect-ratio(110%);
  }
  &__image {
    position: absolute;
    top: 0px;
    left: 0px;
    height: 100%;
    width: 100%;
    object-fit: cover;
    left: 50%;
    transform: translateX(-50%);
  }
  &__content {
    padding: 2rem;
  }
  &__title {
    margin-bottom: 1rem;
    color: var(--color-primary);
    // text-transform: uppercase;
    span {
      color: var(--color-secondary);
    }
  }
  &__text {
    color: var(--color-text);
    line-height: 1.6;
  }
  &__overline {
    color: var(--color-secondary);
    text-transform: uppercase;
    position: relative;
    &::before {
      content: '';
      position: absolute;
      width: 30%;
      height: 1px;
      background-color: var(--color-secondary);
      margin-left: auto;
      margin-right: auto;
      bottom: -10px;
    }
  }
  &__wrapper-icons {
    display: flex;
    margin-top: 2rem;
    justify-content: center;
  }
  &__wrapper-icon {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-right: 2rem;
  }
  &__icon-title {
    color: var(--color-primary);
  }
  &__icon-subtitle {
    color: var(--color-secondary);
    text-transform: uppercase;
  }
}
</style>
